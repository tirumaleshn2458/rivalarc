# Lambda: compress, validate and render (media and Instagram posts)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Lambda: compress, validate and render (media and Instagram posts)
← [Lambda: account operations](account-operations.md)  ·  [Lambda: face-off attempt cleanup](faceoff-attempt-cleanup.md) →
<!-- nav:end -->

The biggest Lambda. It compresses and moderates uploaded media, creates the face-off once the media is accepted, and renders and publishes Instagram posts: face-off carousels, leaderboard slides and result posts.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-instagram-mongo-ffmpeg-python-dark.svg">
  <img alt="Built with AWS Lambda, Instagram, MongoDB, FFmpeg, Python" src="../../../assets/stacks/lambda-instagram-mongo-ffmpeg-python-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

It is the media pipeline's worker ([media pipeline](../../05-systems/media-pipeline.md), [moderation](../../05-systems/moderation.md), [rendering pipeline](../../05-systems/rendering-pipeline.md)). The API invokes it after an upload finishes; the tournament handler invokes it to render leaderboard posts.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/compress-validation/fit-1-dark.svg">
  <img alt="Diagram: API: create / entry / event / publish → compress_validation → tournament_handle → S3 media buckets" src="../../../assets/pages/10-code/lambdas/compress-validation/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/compress-validation/flow-dark.svg">
  <img alt="Step by step flow of Lambda: compress, validate and render (media and Instagram posts)" src="../../../assets/pages/10-code/lambdas/compress-validation/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | Read the request (`postType`, `type`, `filename`, `username`, `caption`, `featured_hashtag`, `invited_usernames`, `event_id`, `opponent_username`, `faceoff_id`, `job_tracker_id`, `create_attempt_id`). |
| 2 | **Idempotency:** `get_job_tracker` first; a tracker already `completed` returns the earlier result, and `failed` or `rejected` returns the earlier failure. |
| 3 | Compress (`compress_video` with FFmpeg after `detect_and_fix_format`, `compress_image` with Pillow; HEIF support is a flag) and upload. |
| 4 | **Moderate:** NudeNet detection on video frames or the image (`video_validation`, `image_validation`, `process_frame`, score threshold 0.5). Rejected media is stored for review and the user is told (`conclude_video_nsfw`, `conclude_image_nsfw`, `upload_nsfw_content`). |
| 5 | **Create:** `create_new_faceoff`, `create_new_challenge`, `enter_new_faceoff`, `join_new_faceoff`, `create_event_faceoff_with_entries` or `create_event_tournament_entry` depending on `postType`, inside a database transaction where needed (`_run_in_transaction`); `schedule_win_check` arms the result check. |
| 6 | Notify (`set_notification`, `queue_outbox_event`, `send_push_notification`) and record the tracker result. Any failure goes through `_processing_failure` so the tracker never stays `processing`. |

</details>

**Dispatch.** `lambda_handler` unwraps a `body` if present and switches on `mode`: `faceoff`, `overall-leaderboard`, `weekly-leaderboard`, `result-post`. Anything else is the media path.

**Media path.**

## <img src="../../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Input and output

**Input**

| Trigger value | Meaning | Handler |
|---|---|---|
| `mode = faceoff` + `faceoff_id` | Render and publish an Instagram face-off | `run_instagram_faceoff` |
| `mode = overall-leaderboard` | Overall leaderboard post (`snapshot_id`, `account_id`, `trigger`) | `run_instagram_overall_leaderboard` |
| `mode = weekly-leaderboard` | Weekly leaderboard post | `run_instagram_weekly_leaderboard` |
| `mode = result-post` + `publication_id` | Post a face-off result | `run_instagram_result_post` |
| no mode, `postType` set | Media compress, validate and create | `start_compress_and_validation` path |

Image: multi-stage build on `public.ecr.aws/lambda/python:3.12`; stage one copies Chromium from Playwright 1.49.1, stage two installs system libraries, FFmpeg, and the Python packages (`boto3`, `pymongo`, `numpy<2`, `pandas<2.2`, `Pillow`, `pillow-heif`, `opencv-python-headless`, `ffmpeg-python`, `nudenet`, `requests`, `bcrypt`).

**Output**

Returns the earlier result, and `failed` or `rejected` returns the earlier failure.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The API (face-off creation and finalisation, event entries, cycle native uploads, the Instagram publisher, settings) and the tournament handler Lambda.

**Talks to**

- S3, MongoDB, EventBridge Scheduler, the Meta Graph API, OneSignal, CDN domains (environment), FFmpeg and headless Chromium inside the image.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Pillow** | Image processing | [Docs](https://pillow.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **bcrypt** | Password hashing | [Docs](https://pypi.org/project/bcrypt/) |
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **boto3** | AWS SDK for Python | [Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **botocore** | Low-level AWS client | [Docs](https://botocore.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **certifi** | Trusted TLS certificates | [Docs](https://pypi.org/project/certifi/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **OpenCV** | Image and video processing | [Docs](https://docs.opencv.org/) |
| <img src="../../../assets/icons/ffmpeg-icon.svg" width="18" height="18"> | **FFmpeg** | Video transcoding | [Docs](https://ffmpeg.org/documentation.html) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **NudeNet** | On-device nudity detection | [Docs](https://pypi.org/project/nudenet/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **NumPy** | Numeric arrays | [Docs](https://numpy.org/doc/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **pandas** | Tabular data | [Docs](https://pandas.pydata.org/docs/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **pillow-heif** | HEIC image support | [Docs](https://pypi.org/project/pillow-heif/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `_ig_overall_leaderboard_collection`, `_ig_result_post_collection`, `accepted_faceoff_requests_collection`, `check_content_collection`, `events_collection`, `faceoff_collection`, `faceoff_requests_collection`, `hashtags_collection`, `job_tracker_collection`, `ledger_collection`, `notifications_collection`, `outbox_collection`, `tournament_ref_temp_collection`, `tournaments_collection`, `user_collection`, `user_faceoff_ref_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`IG_CHROMIUM_ARGS`, `IG_CHROMIUM_PATH`, `IG_FACEOFF_FONT_DIR`, `IG_FACEOFF_FONT_PATH`, `IG_INTERNAL_API_BASE_URL`, `IG_OVERALL_LEADERBOARD_CAPTION`, `IG_OVERALL_LEADERBOARD_ENABLED`, `IG_OVERALL_LEADERBOARD_TOP_N`, `IG_POLL_ATTACHMENT_ENABLED`, `IG_TEMPLATE_RENDERER`, `IG_VIDEO_SLIDES_ENABLED`, `IG_WEEKLY_LEADERBOARD_CAPTION`, `IG_WEEKLY_LEADERBOARD_ENABLED`, `IG_WEEKLY_LEADERBOARD_TOP_N`, `IMAGE_CDN_DOMAIN`, `META_GRAPH_VERSION`, `MONGODB_DATABASE`, `MONGODB_PRODUCTION_TESTING_DATABASE`, `MONGODB_TEST_DATABASE`, `MONGODB_TEST_URI`, `MONGODB_URI`, `ONESIGNAL_API_KEY`, `ONESIGNAL_APP_ID`, `SCHEDULER_INVOKE_ROLE_ARN`, `SERVER_MODE`, `VIDEO_CDN_DOMAIN`, `WINNER_DECIDER_LAMBDA_ARN`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Tracker-first idempotency.** The job tracker makes a redelivered invocation return the stored result instead of repeating work or double-creating a face-off ([ADR-003](../../04-decisions/003-lambda-for-async-work.md)).
- **Fail closed on moderation.** If the NudeNet detector fails to load, moderation calls fail closed until it is available, so the media is not accepted ([ADR-011](../../04-decisions/011-fail-closed-moderation.md), [incident 6](../../08-incidents/006-moderation-fail-open.md)).
- **Time-budgeted Instagram steps.** Each publish step checks the remaining Lambda time (`IG_STEP_MIN_REMAINING_MS` 45 s, `IG_PUBLISH_MIN_REMAINING_MS` 75 s) before starting, so it never begins a step it cannot finish ([ADR-016](../../04-decisions/016-resumable-publish-state-machine.md)).
- **Container image.** FFmpeg, Chromium (Playwright 1.49.1), NudeNet, OpenCV and Pillow rule out a zip package.
- **Two renderers.** The setting `IG_TEMPLATE_RENDERER` can force `pillow` or `chromium`; by default Chromium is used when its binary exists, otherwise Pillow.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

| Constant | Value |
|---|---|
| NSFW score threshold | 0.5 |
| Max image pixels / max dimension | 40,000,000 / 4,096 |
| Max invited usernames | 20 |
| Attempt retry window | 12 hours |
| Win check delay | 10 minutes |
| Instagram voting days / poll days | 7 / 3 |
| Instagram max video seconds | 60 |
| Instagram lease | 600 seconds |
| Container wait / publish settle | 150 s / 120 s |
| Instagram HTTP timeout | 25 s |
| Chromium run timeout / final reserve | 120 s / 60 s |
| Leaderboard rows per slide / max slides | 10 / 10 |
| Default coins for a win / default vote count | 20 / 20 |

Function timeout and memory are set on the deployed function; the Instagram face-off sub-package assumes the AWS maximum (900 s, 3,008 MB) in limits ([Instagram publish](../backend/instagram-publish.md)).

| Constant | Value | Defined in |
|---|---|---|
| `HEIF_SUPPORT_ENABLED` | `False` | lambda function |
| `THRESHOLD_SCORE` | `0.5` | lambda function |
| `MAX_INVITED_USERNAMES` | `20` | lambda function |
| `IG_FACEOFF_RUNTIME_VERSION` | `2026-10-19-media-diagnostics-2` | lambda function |
| `IG_OVERALL_LEADERBOARD_ROWS_PER_SLIDE` | `10` | lambda function |
| `IG_OVERALL_LEADERBOARD_MAX_SLIDES` | `10` | lambda function |
| `FACEOFF_STATUS_INITIATED` | `initiated` | lambda function |
| `FACEOFF_STATUS_PROCESSING` | `processing` | lambda function |
| `FACEOFF_STATUS_REQUEST_AWAITING` | `request-awaiting` | lambda function |
| `FACEOFF_STATUS_WAITING_FOR_VOTE` | `waiting-for-vote` | lambda function |
| `FACEOFF_STATUS_LIVE` | `live` | lambda function |
| `FACEOFF_STATUS_COMPLETED` | `completed` | lambda function |
| `FACEOFF_STATUS_FAILED` | `failed` | lambda function |
| `FACEOFF_STATUS_REJECTED` | `rejected` | lambda function |
| `ATTEMPT_RETRY_WINDOW_HOURS` | `12` | lambda function |
| `IG_STANDARD_VOTING_DAYS` | `7` | lambda function |
| `IG_STANDARD_INSTAGRAM_POLL_DAYS` | `3` | lambda function |
| `WIN_CHECK_DELAY_MINUTES` | `10` | lambda function |
| `DEFAULT_COINS_FOR_WIN` | `20` | lambda function |
| `DEFAULT_VOTE_COUNT` | `20` | lambda function |
| `MAX_IMAGE_PIXELS` | `40000000` | lambda function |
| `MAX_IMAGE_DIMENSION` | `4096` | lambda function |
| `IG_LEASE_SECONDS` | `600` | lambda function |
| `IG_STEP_MIN_REMAINING_MS` | `45000` | lambda function |
| `IG_PUBLISH_MIN_REMAINING_MS` | `75000` | lambda function |
| `IG_HTTP_TIMEOUT` | `25` | lambda function |
| `IG_CONTAINER_MAX_WAIT_SECONDS` | `150` | lambda function |
| `IG_PUBLISH_SETTLE_SECONDS` | `120` | lambda function |
| `IG_DEFAULT_POLL_CAPTION` | `Who wins this face-off?` | lambda function |
| `_IG_CREATOR_EMAIL_DOMAIN` | `oauth.rivalarc.invalid` | lambda function |
| `IG_TEMPLATE_VERSION` | `5` | lambda function |
| `IG_MAX_VIDEO_SECONDS` | `60` | lambda function |
| `IG_CHROMIUM_RUN_TIMEOUT_SECONDS` | `120` | lambda function |
| `IG_CHROMIUM_FINAL_RESERVE_SECONDS` | `60` | lambda function |
| `IG_CHROMIUM_BACKDROP` | `0x0c0c0c` | lambda function |
| `IG_SS` | `3` | lambda function |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Moderation error: media rejected, tracker `rejected`, uploaded objects cleaned (`cleanup_uploaded_objects`).
- Any exception: `_processing_failure` writes `failed` with a code and a retry flag.
- Instagram publish time budget exhausted: the step stops and the job resumes on the next invocation ([ADR-016](../../04-decisions/016-resumable-publish-state-machine.md)).
- No Chromium binary: the Pillow renderer is used, unless the renderer setting forces `chromium`, in which case the render fails with `RENDER_FAILED`.
- Redelivery: tracker returns the stored result.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Moderation images and rejected media are stored for review; access rules are in [moderation](../../05-systems/moderation.md).
- Meta tokens are read from the database at run time and never logged (`_ig_scrub` removes secrets from logged values).
- Environment variable names are listed above; no values are recorded.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** the media path is idempotent and ends in a recorded status; rendering and moderation are in the same image as the media work.

**Weaknesses:** a single 9,108-line file with 203 functions is the largest risk in the code base: three separate jobs (media, Instagram face-off render, leaderboard posts) share one handler and one image. The folder holds unused artefacts (`yolov8n.pt`, a sample script, a sample image and an FFmpeg archive) that are not imported by the handler.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../../04-decisions/003-lambda-for-async-work.md)
- [ADR-004: Moderation state moved from DynamoDB into MongoDB](../../04-decisions/004-dynamodb-to-mongodb-moderation.md)
- [ADR-011: Moderation fails closed](../../04-decisions/011-fail-closed-moderation.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](../../04-decisions/016-resumable-publish-state-machine.md)

**Core systems**
- [Leaderboards](../../05-systems/leaderboard.md)
- [Media pipeline: upload → compress → moderate → serve](../../05-systems/media-pipeline.md)
- [Content moderation](../../05-systems/moderation.md)
- [Carousel rendering pipeline](../../05-systems/rendering-pipeline.md)

**Integrations and security**
- [Meta / Instagram integration guide](../../06-integrations-security/meta-instagram-integration.md)

**Incidents**
- [006: Undecodable videos passed moderation (fail-open)](../../08-incidents/006-moderation-fail-open.md)
- [007: Upload jobs stuck in "processing" forever](../../08-incidents/007-stuck-job-trackers.md)
- [009: A retry created duplicate leaderboard snapshots](../../08-incidents/009-duplicate-leaderboard-snapshots.md)

**Code reference**
- [Backend: Instagram publishing and DM entry intake](../backend/instagram-publish.md)
- [Lambdas: overview](README.md)
- [Lambda: account operations](account-operations.md)
- [Lambda: face-off attempt cleanup](faceoff-attempt-cleanup.md)
- [Map 4: integrations](../maps/4-integrations.md)
- [Route logic: face-off creation and media upload](../routes/faceoff-upload-and-creation.md)

<!-- related:end -->
