# Map 3: Lambdas and cloud services

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Map 3: Lambdas and cloud services
← [Map 2: endpoints to data](2-endpoints-to-data.md)  ·  [Map 4: integrations](4-integrations.md) →
<!-- nav:end -->

Which AWS service or tool each Lambda and the backend uses, and how the pieces call each other.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Read this with [infrastructure](../../07-infra-ops/infrastructure.md) and the [Lambdas overview](../lambdas/README.md) to see what depends on what in the cloud.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/maps/3-lambdas-and-cloud-services/purposea-1-dark.svg">
  <img alt="Diagram: Backend (FastAPI) → compress-validation → account-operations → EventBridge Scheduler" src="../../../assets/pages/10-code/maps/3-lambdas-and-cloud-services/purposea-1-light.svg" width="100%">
</picture>

The diagram shows the flows confirmed in the code and the [Lambda pages](../lambdas/README.md); the table below lists every service a component references.

## Service use by component

| Component | CloudFront | EventBridge Scheduler | FFmpeg | GitHub API | Headless Chromium | Lambda invoke | Meta Graph API | MongoDB | NudeNet | OneSignal | Redis | S3 | Secrets Manager |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `account_operations` |  |  |  |  |  |  |  | ✓ |  | ✓ |  | ✓ |  |
| `backend (FastAPI)` | ✓ | ✓ |  |  |  | ✓ | ✓ | ✓ |  | ✓ | ✓ | ✓ |  |
| `compress-validation` | ✓ | ✓ | ✓ |  | ✓ |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| `faceoff_attempt_cleanup` |  |  |  |  |  |  |  | ✓ |  |  |  | ✓ |  |
| `faceoff_win_check` |  | ✓ |  |  |  | ✓ | ✓ | ✓ |  | ✓ |  |  |  |
| `generate_content` |  | ✓ |  |  |  | ✓ |  | ✓ |  | ✓ | ✓ |  |  |
| `notification_outbox_replay` |  |  |  |  |  |  |  | ✓ |  | ✓ |  |  |  |
| `tournament_handle` | ✓ | ✓ |  | ✓ |  | ✓ |  | ✓ |  | ✓ | ✓ |  | ✓ |

## <img src="../../../assets/icons/link.svg" width="22" height="22" align="top"> Invocation links

| From | To | How |
|---|---|---|
| backend | compress-validation | Lambda invoke from the finalize routes for face-offs, native cycle uploads, event face-offs and profile pictures, and from the Instagram result-post, leaderboard-publish, retry and DM-notify routes |
| backend | account-operations | Lambda invoke from the deactivate-account and delete-account routes |
| backend, generate-content, tournament-handle, win-check | EventBridge Scheduler schedules | one-shot schedules created or replaced by name |
| EventBridge Scheduler | faceoff-win-check, tournament-handle, account-operations | scheduled invoke with a JSON payload |
| tournament-handle | media Lambda (compress-validation) | Lambda invoke for Instagram leaderboard posts; target chosen by environment variable |
| tournament-handle | GitHub | contents API push of leaderboard JSON |
| compress-validation, account-operations, faceoff-attempt-cleanup | S3 | object read, copy and delete |

Routed Lambda invocations from backend routes: 11 (see the [endpoints to data map](2-endpoints-to-data.md)).

## How this page was produced

Each Lambda source and the backend were scanned for client construction and library names (`boto3.client('s3')`, Secrets Manager, Playwright, and so on). The invocation table repeats links verified when each Lambda page was written.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits of this page

A check mark means the source references the service, not how heavily. Link targets that are configured by environment variable (function names, bucket names) are not recorded; see [environment variables](../reference/environment-variables.md) for names.

<!-- related:start -->
---
## Related documents

**Core systems**
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)

**Infrastructure and operations**
- [Infrastructure](../../07-infra-ops/infrastructure.md)

**Code reference**
- [Connection map](../connection-map.md)
- [Lambdas: overview](../lambdas/README.md)
- [Map 2: endpoints to data](2-endpoints-to-data.md)
- [Map 4: integrations](4-integrations.md)
- [Environment variables: names and who reads them](../reference/environment-variables.md)

<!-- related:end -->
