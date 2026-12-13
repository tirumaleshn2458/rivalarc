# Content moderation

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Content moderation
← [Media pipeline: upload → compress → moderate → serve](media-pipeline.md)  ·  [Carousel rendering pipeline](rendering-pipeline.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/lambda-mongo-instagram-dark.svg">
  <img alt="Built with AWS Lambda, MongoDB, Instagram" src="../../assets/stacks/lambda-mongo-instagram-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Moderation flow**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/moderation/ataglanc-1-dark.svg">
  <img alt="Diagram: Original upload → Compress → Moderate compressed copy → Verdict" src="../../assets/pages/05-systems/moderation/ataglanc-1-light.svg" width="100%">
</picture>

## What runs

- **Detector:** NudeNet (an open NSFW detector) inside the media Lambda container, with OpenCV for frame extraction.
- **Policy:** a detection in an "exposed" class with score **> 0.5** marks the media unsafe.
- **Video sampling:** about **two frames per second** (frame interval = fps / 2, floor 1). The first frame is also saved as the cover. Sampling twice a second makes it less likely that a brief flash of content falls entirely between sampled frames.

## Verdicts: three, not two

| Verdict | Meaning | Outcome |
|---|---|---|
| `safe` | evaluated, nothing above threshold | media moves to serving; face-off can go live |
| `unsafe` | evaluated, flagged | quarantined with flagged frames and a report; `content-check` record for human review; creator told "rejected" |
| `error` | **could not evaluate** | processing failure, retryable; never published, never labelled unsafe |

`ModerationUnavailable` is raised for: model not loaded, video that can't be opened, detector exceptions. See [ADR-011](../04-decisions/011-fail-closed-moderation.md).

## Bugs that shaped it

| Before | Problem | Fix |
|---|---|---|
| Undecodable video → 0 frames → empty report | read as **safe** (fail-open) | raise `ModerationUnavailable` → `error` |
| Variable/zero frame rate → `% 0` | `ZeroDivisionError`, caught and mislabelled **unsafe** | frame interval floored at 1 |
| Broad `except` around the whole job | infrastructure faults reported to users as "your content was rejected" | unexpected exceptions map to `error`, not `unsafe` |

## Human review

Flagged items land in the content-check collection, with media type, filename, username and timestamp. No moderation review screen exists in the code documented here, so the queue is read from the database directly. Reports from users (face-offs, comments, users, clans) feed separate report collections.

## <img src="../../assets/icons/clock.svg" width="22" height="22" align="top"> History

v1 ran checks in a per-request Lambda with flags in DynamoDB. v2 consolidated the state into MongoDB ([ADR-004](../04-decisions/004-dynamodb-to-mongodb-moderation.md)).

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why this design (engineering detail)

### Detection model and labels
Detection uses a lightweight open model that returns **labelled regions with confidence scores**. Only a defined set of **"exposed" classes** counts; classes for covered or non-explicit content are ignored, so ordinary swimwear or gym photos aren't flagged. The threshold is **0.5**, and the report records every detection above it, with its class, score and frame index, which gives reviewers evidence rather than a bare flag.

### Images versus video
- **Images** are checked once, on the **compressed output**, not the original. What is moderated is exactly what would be served.
- **Video** is decoded with OpenCV and sampled at **two frames per second of footage** (the interval is half the frame rate, floored at one). Only frames with a hit are written out as evidence.
- The **first frame always becomes the cover picture** and is uploaded to the cover bucket, so moderation and thumbnail generation share one decode pass.
- Detection runs on a **PNG-encoded frame**, avoiding lossy re-compression artefacts that could change scores.

### Order of operations matters
```text
download original → compress → copy compressed file to serving key
   → download the compressed copy → moderate that copy
   → verdict: safe | unsafe | error
```
Compression runs **first**, so moderation sees the final bytes and so oversized files never reach the detector. Content is uploaded to its serving location before the verdict only because the face-off **row is not marked live** until the verdict is safe; nothing links to it before then ([media pipeline](media-pipeline.md)).

### What happens on `unsafe`
1. A **content-check record** is upserted (type, id, filename, media type, username, timestamp), which is the queue human reviewers work from. Upserting makes repeats harmless.
2. Evidence is shipped to **two separate quarantine buckets**: flagged frames (a folder per file) and the CSV report. Evidence is kept apart from public media.
3. The entry is marked **unsafe** with a **conditional update** (`source_validation` not already `unsafe`), so duplicate processing doesn't produce duplicate side effects.
4. Only if that update actually changed something, the creator gets **one** notification, with a dedupe key built from the file and user, so a retry can't notify twice ([notifications](notifications.md)).

### What happens on `error`
Moderation errors map to a retryable failure with a machine code, the upload attempt is cleaned up, and the creator sees a generic "try again" rather than an accusation. An infrastructure fault must never be presented as the user's mistake ([ADR-011](../04-decisions/011-fail-closed-moderation.md), [incident 006](../08-incidents/006-moderation-fail-open.md)).

### Scratch space and resource hygiene
Every job works in a **scratch directory object** that is removed on exit, so a warm Lambda container never accumulates user media. Extracted frames, reports and temporary copies all live there.

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Operational limits and honest gaps

- **Automated, not human, at first pass.** The model has false positives and false negatives, which is why every unsafe verdict is reviewable.
- **Frame sampling can miss very brief content** between samples. Doubling the sampling rate reduced this; it can't eliminate it.
- **Only visual nudity is detected.** Violence, hate symbols, text overlays and audio are **not** covered by the automated check; those rely on user reports and admin review ([admin tooling](admin-tooling.md)).
- **Profile pictures** pass through a take-over path with their own handling.
- **Moderation cost scales with video length.** Long videos mean more frames; the 60-second cap on Instagram carousel video and the compression step bound it.
- **Thresholds are code constants**, not per-category configuration; tuning requires a redeploy.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Failure modes

| Failure | Result |
|---|---|
| Detector not loaded, media undecodable, frame rate zero, detector exception | `ModerationUnavailable`, so the verdict is `error`, never `safe` and never `unsafe` |
| Duplicate processing of an unsafe item | The review record is upserted, the entry update is conditional, and the notification has a dedupe key |
Limits and gaps are listed above under "Operational limits and honest gaps".

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-004: Moderation state moved from DynamoDB into MongoDB](../04-decisions/004-dynamodb-to-mongodb-moderation.md)
- [ADR-011: Moderation fails closed](../04-decisions/011-fail-closed-moderation.md)

**Core systems**
- [Admin tooling](admin-tooling.md)
- [Media pipeline: upload → compress → moderate → serve](media-pipeline.md)
- [Mobile app (iOS + Android)](mobile-app.md)
- [Weekly submission cycles and blind matching](submission-cycles.md)

**Integrations and security**
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Infrastructure and operations**
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Incidents**
- [006: Undecodable videos passed moderation (fail-open)](../08-incidents/006-moderation-fail-open.md)

**Product**
- [Features](../09-product/features.md)
- [Product spec](../09-product/product-spec.md)

**Code reference**
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: cycle submission package (weekly entries)](../10-code/backend/cycle-submission-package.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)

<!-- related:end -->
