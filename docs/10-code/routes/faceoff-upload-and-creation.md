# Route logic: face-off creation and media upload

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Route logic: face-off creation and media upload
← [Route logic: events, tournament events and event entries](events-and-tournament-entries.md)  ·  [Route logic: Instagram face-off publishing and the message webhook](instagram-publishing-and-webhook.md) →
<!-- nav:end -->

How an entry gets from a phone to a live face-off: the three upload routes, the record-creation route, and the rules each one enforces. Written from the handler code; the one-line summary of every route is in the [route index](../reference/route-index.md), and what happens after the upload is in [media Lambda](../lambdas/compress-validation.md).

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Media never passes through the API. The API hands the app a presigned upload target, tracks the attempt in a job record, and later starts the media Lambda once the file is in object storage. Every step is keyed by a client-supplied `create_attempt_id`, so a retry after a dropped connection finds the work already in progress instead of starting it again.

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  participant A as App
  participant API as API
  participant S as Object storage
  participant J as Job record
  participant L as Media Lambda
  A->>API: entry/url/init (post type, media type, size, attempt id)
  API->>J: create job: pending_upload
  API-->>A: presigned upload URL, job id, filename
  A->>S: upload file directly
  A->>API: entry/finalize (same fields + filename)
  API->>J: create job: processing
  API->>L: invoke asynchronously
  API-->>A: job id
  loop every few seconds
    A->>API: upload/track (job id)
    API-->>A: status, face-off id, failure code, retryable
  end
```

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> The routes

| Route | Input | What it decides | Output |
|---|---|---|---|
| `POST /api/faceoff/entry/url/init` | `postType` (`create`, `join`, `face-entry`, `event-tournament`), `type` or `mediaType` (`image` or `video`), `create_attempt_id`, media metadata, plus fields specific to the post type | Rejects a bad body, an unknown post type, a locked feature, an unsupported media type or bad metadata; then applies the post-type rules below; reuses the filename of an earlier attempt so a retry targets the same object; creates the job record in `pending_upload` with a cleanup deadline. | `upload_url`, `upload_headers`, bucket, object key, `filename`, `validation_url`, `create_attempt_id`, `job_tracker_id` |
| `POST /api/faceoff/entry/finalize` | the same fields plus `filename` | Repeats the validations (it does not trust that init ran), requires a filename, checks the post-type fields are present, creates a `processing` job and invokes the media Lambda with `InvocationType=Event`, so the call returns immediately. | `job_tracker_id`, `create_attempt_id` |
| `POST /api/faceoff/upload/track` | `tracker_id` | Looks the job up **scoped to the signed-in user**, so one user cannot read another's job. Rate-limited to 12 per minute. | `job_status`, `faceoff_id`, `create_attempt_id`, `retryable`, `failure_code`, `message`, `cleanup_after` (an internal detail field is left out on purpose) |
| `POST /api/faceoff/create/new/v1` (also the event and clan entry-finish routes) | hashtag, media type, entry details, attempt id | Creates the face-off record. **Idempotent on the attempt id**: if a face-off already exists for it, that face-off's id is returned and nothing is inserted. | the face-off id |

### Post-type rules in `url/init` and `finalize`

| `postType` | Required | Rejected when |
|---|---|---|
| `create` | a hashtag, `mode` of `invite` or `challenge` | invite mode with no usernames; after de-duplication and removing the caller's own name, none remain |
| `join` | `faceoff_id` | the person already accepted this invite for this media type, or the invite is no longer available |
| `event-tournament` | `event_id` | the event's tournament does not exist, or the person already has an entry for that media type |
| `face-entry` | `faceoff_id` and `opponent_username` | either is missing |

### Media checks

All values come from the `faceoffs` configuration file, not constants in the handler:

| Check | Failure code |
|---|---|
| MIME type must start with `image/` or `video/` to match the declared type | `INVALID_MIME_TYPE` |
| File size greater than zero and within the image or video limit | `MEDIA_FILE_TOO_LARGE`, `INVALID_FILE_SIZE` |
| Video duration greater than zero and within the limit | `MEDIA_DURATION_EXCEEDED`, `INVALID_DURATION` |
| Unknown post type or media type | `INVALID_POST_TYPE`, `INVALID_MEDIA_TYPE` |
| Missing filename at finalize | `MISSING_FILENAME` |
| Tracker could not be created | `TRACKER_INIT_FAILED` (HTTP 500, marked retryable) |

Feature lock: post types listed as protected in the configuration need the creator's access flag. The server-wide switch is checked **before** the per-user cache, so turning the feature off takes effect at the next restart even for people with a cached grant. The refusal carries a fixed code with HTTP 403 and `retryable: false`.

## How the record is created

`create/new/v1` inserts the face-off in status `initiated` with an `expireAt` set a lease period ahead. If the media step never completes, the document expires on its own and no half-made face-off stays visible. The id is a long random string with a suffix derived from the media type; the insert loop regenerates the id if it already exists.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design notes

- **Everything is idempotent on the attempt id.** Init reuses the earlier filename, create returns the earlier face-off, and tracking returns the same job. That is the reason the app can retry any step blindly.
- **Cleanup is part of the job record.** Each job carries `cleanup_required` and a `cleanup_after` time, which the [cleanup Lambda](../lambdas/README.md) reads to remove abandoned uploads.
- **Validation is repeated at finalize** because the client controls the calls; the only trusted facts are the ones the server re-checks.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- The size and duration limits are checked from numbers the client sends, not from the uploaded object; the media Lambda is what verifies the real file.
- The route handlers for upload init and tracking share a function name in the source, which makes stack traces harder to read.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| App retries init after a timeout | same filename, new or same job record per attempt id; no duplicate object |
| App retries finalize | a second job record and a second Lambda invocation are possible; the job record is keyed by the attempt id |
| User never finalizes | job stays `pending_upload` until its cleanup time |
| Lambda fails | `failure_code` and `retryable` on the job tell the app whether to offer a retry |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../../03-api/api-reference.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../../05-systems/media-pipeline.md)

**Code reference**
- [Lambdas: overview](../lambdas/README.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../lambdas/compress-validation.md)
- [Route index: all 305 HTTP routes](../reference/route-index.md)
- [Route logic: events, tournament events and event entries](events-and-tournament-entries.md)
- [Route logic: voting, follows, blocks and comments](voting-and-social.md)

<!-- related:end -->
