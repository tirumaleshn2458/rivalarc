# 006: Undecodable videos passed moderation (fail-open)

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 006: Undecodable videos passed moderation (fail-open)
← [005: Wrong-length Instagram app id broke OAuth](005-instagram-app-id-config.md)  ·  [007: Upload jobs stuck in "processing" forever](007-stuck-job-trackers.md) →
<!-- nav:end -->

| | |
|---|---|
| **Category** | Safety · error handling |
| **Severity** | Critical in principle: unmoderated media could go public |
| **Area** | Media pipeline |
| **Status** | Fixed; design rule adopted |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Cause and fix**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/006-moderation-fail-open/ataglanc-1-dark.svg">
  <img alt="Diagram: Undecodable video or zero frame rate → Zero frames or divide error → Treated as safe, or mislabelled unsafe → " src="../../assets/pages/08-incidents/006-moderation-fail-open/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

Found in review, not by a user. Two separate paths in the moderation step could turn "I couldn't evaluate this file" into a *verdict*.

## Path 1: empty report read as "clean"

If the video library could not open a malformed file, the frame-sampling loop ran **zero iterations**. Zero detections was then interpreted as "nothing unsafe found" and the file was marked **safe**.

## Path 2: a division error swallowed

A file reporting a frame rate of `0` caused a divide-by-zero while computing the sampling interval. A broad `except` caught it and converted it into **unsafe**, which is the opposite failure: legitimate uploads rejected for a decoder quirk.

## Impact

Potentially unreviewed media could pass as safe, and some files could be wrongly labelled unsafe. Found in review before any reported harm.

## Symptoms

- An unreadable video produced an empty report and was approved.
- A file with a zero frame rate raised an error that was reported as unsafe.
- A confident verdict in both cases, with no error recorded.

## Root cause

The code had two outcomes (safe, unsafe) for a question that has **three** answers: *safe*, *unsafe*, and *could not determine*. Missing evidence was being treated as evidence of absence.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

Both paths produced a plausible-looking verdict instead of an error, so nothing looked wrong in logs or in the app.

## Fix

- Introduced a **`ModerationUnavailable`** exception. Every "couldn't evaluate" path (unreadable file, zero frame rate, zero frames, model failure) raises it, and the handler maps it to a distinct **`error`** state that is neither published nor permanently rejected, and can be retried.
- Frame interval **floored at 1** so a bad frame rate cannot divide by zero.
- Sampling raised to roughly **2 frames per second** with a detection threshold of 0.5.
- Moderation runs **before** any public asset exists ([ADR-011](../04-decisions/011-fail-closed-moderation.md)).

## Prevention

- Rule: **absence of evidence is not a verdict.** Safety checks return three states.
- Tests with truncated files, zero-length files, zero-fps files and files in odd containers, asserting the result is `error`, never `safe`.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

A safety check that fails open is a decoration. Decide what "I don't know" does before you write the happy path.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-004: Moderation state moved from DynamoDB into MongoDB](../04-decisions/004-dynamodb-to-mongodb-moderation.md)
- [ADR-011: Moderation fails closed](../04-decisions/011-fail-closed-moderation.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Content moderation](../05-systems/moderation.md)

**Infrastructure and operations**
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)

<!-- related:end -->
