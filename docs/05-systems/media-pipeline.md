# Media pipeline: upload → compress → moderate → serve

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Media pipeline: upload → compress → moderate → serve
← [Leaderboards](leaderboard.md)  ·  [Content moderation](moderation.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/s3-lambda-instagram-ffmpeg-dark.svg">
  <img alt="Built with Amazon S3, AWS Lambda, Instagram, FFmpeg" src="../../assets/stacks/s3-lambda-instagram-ffmpeg-light.svg" width="100%">
</picture>
</a>

## Principles

- **The API never proxies bytes.** Clients upload straight to S3 with presigned URLs.
- **Nothing is public before moderation.** Media moves to its serving location only after compression and a `safe` verdict.
- **Every creation is idempotent** (`create_attempt_id`) and **observable** (a job tracker the client polls).

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Flow

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  autonumber
  participant App
  participant API
  participant S3
  participant L as Media Lambda
  participant DB
  App->>API: url/init {type, size, duration, create_attempt_id}
  API->>API: validate limits + creation access (cached 5 min)
  API-->>App: presigned PUT URL(s), object key
  App->>S3: PUT original (background upload)
  App->>API: finalize {key, create_attempt_id}
  API->>DB: job tracker {job_id, status: processing}
  API->>L: invoke async {postType, filename, job_tracker_id, ...}
  L->>L: compress (FFmpeg / Pillow), normalise format
  L->>L: moderate (NudeNet)
  alt safe
    L->>S3: write to the serving bucket
    L->>DB: create/join face-off → live, schedule the win check
    L->>DB: tracker → completed {faceoff_id}
  else unsafe
    L->>S3: quarantine copy + flagged frames
    L->>DB: content-check record, tracker → rejected (MEDIA_REJECTED)
  else error
    L->>DB: tracker → failed {failure_code, retryable}
  end
  App->>API: upload/track (poll) → final state
```

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits (config)

| Limit | Value |
|---|---|
| Image upload | 25 MB |
| Video upload | 250 MB, ≤ 60 s |
| Group face-off size | ≤ 5 entrants |
| Decoded image guard | 40 MP and 4096 px max dimension (decompression-bomb protection) |
| Caption | truncated to 300 chars |
| Entry claim lease | 30 min |
| Creation retry window | 12 h |

## Idempotency and cleanup

- The job tracker has a unique `job_id` and a unique `(username, create_attempt_id)`. A tracker already `completed`, `failed` or `rejected` returns its recorded outcome on re-invocation and doesn't reprocess.
- Uploaded objects are recorded against the attempt. The **attempt-cleanup Lambda** deletes objects and partial face-off records for attempts that never completed within the retry window.
- Every exit path of the media Lambda goes through `success_status` / `failed_status`. *Bug fixed:* an uncaught exception used to leave trackers stuck in `processing`, so clients polled forever.

## Post types handled

`create` (invite or open challenge), `join`, `face-entry`, event and tournament entries, event host entries, and `profile-picture`. Profile pictures go through the same compress-and-moderate path before replacing the current one, tracked with `profile_picture_pending*`.

## Serving

Compressed media and rendered slides are served through CloudFront. Instagram-sourced entries reference Instagram's CDN, whose signed URLs expire, so dedicated refresh-media endpoints re-fetch them through the Graph API when needed.

## Stage detail (engineering notes)

### Compression
- **Videos** are re-encoded with H.264 to a **target of about 8 MB**. The bitrate is *computed from the duration* (target size in megabits divided by seconds), capped at 2.2 Mbps, with a **0.6 Mbps floor only for clips of 12 seconds or less** so tiny clips don't look broken. The max rate is 1.2× target with a small buffer. Output is scaled to at most **720 px wide with even dimensions**, `yuv420p`, AAC audio at 80 kbps, and `faststart` so playback begins before the download completes. The preset is `veryfast` because a Lambda has no time budget for slow encodes.
- **A real bug is recorded in the code**: an earlier minimum bitrate of 1 Mbps guaranteed anything over about a minute exceeded the size target. The floor was narrowed to short clips only. Another comment records that mixing constant-quality and bitrate modes made the quality setting meaningless, so it was removed.
- **Images** are normalised to RGB JPEG, EXIF rotation is applied, oversized images are **downscaled** (bounded to a maximum pixel count to defeat decompression bombs, and to a maximum dimension) rather than only lowering quality, and **HEIC** photos are supported by detecting the real format from header bytes and not trusting the file extension.
- **Mislabelled files** are caught by content sniffing.

### Storage rules
- The compressed output is written to a **new key**, not over the original, so a retry never recompresses an already compressed file (quality loss would compound) and "processed" can be told apart from "not yet processed" by inspecting objects.
- Every uploaded object is **tracked against the job**, so a failed attempt can delete exactly what it created ([incident 007](../08-incidents/007-stuck-job-trackers.md)).
- Buckets are separated by purpose: image and video serving, cover pictures, profile pictures, quarantined frames, quarantined reports.

### Face-off creation after a safe verdict
Creation, joining and challenge flows (new face-off, enter, join, event tournament entry) run **inside database transactions where several documents change**, update counters atomically, and **schedule the win check** at the face-off's end time, with a verify-and-retry step and a sweep that finds live face-offs missing a schedule ([scheduling](scheduling-and-win-check.md)).

### Retry and cleanup
- A client-supplied **create attempt id** makes creation idempotent.
- An attempt has a **12-hour retry window**; abandoned attempts are cleaned up (uploaded objects and half-created rows) by a scheduled cleanup function.
- Failures carry a **machine code and a retryable flag**, and the creator-facing text is generic.

### Notifications from the pipeline
Moderation outcomes and creation results use the same dedupe-keyed notification writer as the rest of the system, with the outbox fallback ([notifications](notifications.md)).

### Limits worth knowing
| Limit | Value |
|---|---|
| Compressed video target | ~8 MB |
| Output video width | ≤ 720 px |
| Image size guard | ~40 megapixels, ≤ 4096 px per side after resize |
| Invited opponents per face-off | 20 |
| Standard voting window | 7 days |
| Win-check delay after end | 10 minutes |

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Failure modes

| Failure | What happens | Why it is safe |
|---|---|---|
| Compression fails (unreadable file, no duration, unsupported HEIC decoder) | The job returns an error detail and a terminal failed status | Nothing is made public |
| Moderation can't evaluate | Result is `error`, retryable | Never treated as safe or unsafe ([moderation](moderation.md)) |
| An unexpected exception anywhere | A top-level handler writes a terminal status | The app never spins forever ([incident 007](../08-incidents/007-stuck-job-trackers.md)) |
| The upload attempt is abandoned | A cleanup function removes tracked objects and half-created rows after the 12-hour window | Orphans don't accumulate |
| The function is re-invoked | A terminal tracker returns its recorded outcome instead of reprocessing | Retries are no-ops |
| Retry after partial success | Output goes to a new key, so the original is never recompressed | Quality does not degrade with retries |

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and known gaps

- Compression, moderation and rendering share one function, so they scale and fail together ([roadmap](../09-product/roadmap-and-open-problems.md)).
- Video work is bounded by the Lambda time limit, which is why the encoder uses a fast preset.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Sequence diagrams](../01-architecture/sequence-diagrams.md)
- [System architecture](../01-architecture/system-architecture.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-004: Moderation state moved from DynamoDB into MongoDB](../04-decisions/004-dynamodb-to-mongodb-moderation.md)
- [ADR-011: Moderation fails closed](../04-decisions/011-fail-closed-moderation.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](../04-decisions/016-resumable-publish-state-machine.md)

**Core systems**
- [Mobile app (iOS + Android)](mobile-app.md)
- [Content moderation](moderation.md)
- [Carousel rendering pipeline](rendering-pipeline.md)
- [Weekly submission cycles and blind matching](submission-cycles.md)

**Integrations and security**
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Infrastructure and operations**
- [Deployment and rollback](../07-infra-ops/deployment.md)
- [Infrastructure](../07-infra-ops/infrastructure.md)
- [Scaling and cost](../07-infra-ops/scaling-and-cost.md)
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Incidents**
- [006: Undecodable videos passed moderation (fail-open)](../08-incidents/006-moderation-fail-open.md)
- [007: Upload jobs stuck in "processing" forever](../08-incidents/007-stuck-job-trackers.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: cycle submission package (weekly entries)](../10-code/backend/cycle-submission-package.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)
- [Lambda: face-off attempt cleanup](../10-code/lambdas/faceoff-attempt-cleanup.md)
- [Lambda: generate content (replay face-offs)](../10-code/lambdas/generate-content.md)
- [Map 4: integrations](../10-code/maps/4-integrations.md)
- [Mobile: utilities, hooks, camera and styles](../10-code/mobile/utils-hooks-styles.md)
- [Route logic: face-off creation and media upload](../10-code/routes/faceoff-upload-and-creation.md)

<!-- related:end -->
