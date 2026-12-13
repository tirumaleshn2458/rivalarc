# Lambdas: overview

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Lambdas: overview
← [Deploy: Dockerfile, Compose, nginx templates and deploy script](../deploy/docker-and-deploy.md)  ·  [Lambda: account operations](account-operations.md) →
<!-- nav:end -->

Seven Lambda functions do the work that must not run inside an API request: media processing, result decisions, the weekly cycle clock, deletion, replays, notification replay and attempt cleanup. A folder named `leaderboard/` exists as an empty placeholder (no code).

## <img src="../../../assets/icons/map.svg" width="22" height="22" align="top"> Map

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/README/map-1-dark.svg">
  <img alt="Diagram: FastAPI backend → compress-validation → account-operations → EventBridge Scheduler" src="../../../assets/pages/10-code/lambdas/README/map-1-light.svg" width="100%">
</picture>

## The seven functions

| Lambda | Does | Triggered by | Touches |
|---|---|---|---|
| [compress-validation](compress-validation.md) | Compress, moderate and create media; render and publish Instagram posts | API invoke; tournament handler | S3, Mongo, Meta, OneSignal, Scheduler |
| [faceoff-win-check](faceoff-win-check.md) | Decide results; entry timeout; arcCoin expiry; notification sweep | EventBridge Scheduler | Mongo, Scheduler, OneSignal, Meta (poll read) |
| [tournament-handle](tournament-handle.md) | Rounds, weekly cycle clock, pairing, leaderboard publish | EventBridge Scheduler | Mongo, Scheduler, Lambda, GitHub, Secrets Manager |
| [account-operations](account-operations.md) | Deactivation cleanup and permanent deletion | API invoke; Scheduler | Mongo, S3 |
| [generate-content](generate-content.md) | Create replay face-offs | Manual or scheduled (outside repo) | Mongo, Scheduler |
| [notification-outbox-replay](notification-outbox-replay.md) | Re-send undelivered notifications | Scheduled or manual (outside repo) | Mongo, OneSignal |
| [faceoff-attempt-cleanup](faceoff-attempt-cleanup.md) | Remove abandoned creation attempts | Scheduled or manual (outside repo) | Mongo, S3 |

## Shared patterns

- **Payload parsing.** The scheduler-driven functions read their payload through a small `parse_event` helper and switch on `trigger_type`, `action`, `operation` or `mode`.
- **Environment names.** All use `SERVER_MODE` plus `MONGODB_URI`, `MONGODB_DATABASE`, `MONGODB_TEST_URI` and `MONGODB_TEST_DATABASE` to choose a database, and `AWS_REGION` for clients. Values are not recorded.
- **Idempotency.** Each function either checks a stored status first (win check, media tracker), upserts by a deterministic key (schedules), or treats a missing target as success (deletion).
- **Schedules are code, not infrastructure.** Schedules are created at run time by upsert ([scheduling](../../05-systems/scheduling-and-win-check.md)); only the functions themselves are deployed.
- **Packaging.** Four functions have a Dockerfile on `public.ecr.aws/lambda/python:3.12` (compress-validation adds Chromium, FFmpeg and ML libraries). The other three have no packaging file in the repository.
- **Duplicated helpers.** Schedule-name, `at()` expression, id generation and notification helpers are copied between Lambdas, because each function deploys alone.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> How they connect to the rest

See the [connection map](../connection-map.md) for the backend, cloud and external links, the [backend scheduling helpers](../backend/scheduled-tasks.md) for the API side, and the [infrastructure](../../07-infra-ops/infrastructure.md) overview.

<!-- related:start -->
---
## Related documents

**Core systems**
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)

**Infrastructure and operations**
- [Infrastructure](../../07-infra-ops/infrastructure.md)

**Code reference**
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../backend/scheduled-tasks.md)
- [Connection map](../connection-map.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../deploy/docker-and-deploy.md)
- [Lambda: account operations](account-operations.md)
- [Lambda: compress, validate and render (media and Instagram posts)](compress-validation.md)
- [Lambda: face-off attempt cleanup](faceoff-attempt-cleanup.md)
- [Lambda: face-off win check](faceoff-win-check.md)
- [Lambda: generate content (replay face-offs)](generate-content.md)
- [Lambda: notification outbox replay](notification-outbox-replay.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](tournament-handle.md)
- [Map 3: Lambdas and cloud services](../maps/3-lambdas-and-cloud-services.md)
- [Route logic: face-off creation and media upload](../routes/faceoff-upload-and-creation.md)

<!-- related:end -->
