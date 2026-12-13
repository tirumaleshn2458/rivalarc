# Backend: scheduling helpers (EventBridge Scheduler clients)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: scheduling helpers (EventBridge Scheduler clients)
← [Backend: Instagram publishing and DM entry intake](instagram-publish.md)  ·  [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](services.md) →
<!-- nav:end -->

Four small modules that create, update and delete one-shot EventBridge schedules, and one that refreshes Instagram creator tokens. They are how the API arms the win-check and tournament Lambdas.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-instagram-eventbridge-mongo-dark.svg">
  <img alt="Built with AWS Lambda, Instagram, EventBridge, MongoDB" src="../../../assets/stacks/lambda-instagram-eventbridge-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

This package is the API-side half of the scheduling design in [ADR-005](../../04-decisions/005-eventbridge-one-shot-schedules.md): the API never runs a timer itself, it asks EventBridge Scheduler to invoke a Lambda at a time. The Lambdas re-arm themselves when needed ([scheduling](../../05-systems/scheduling-and-win-check.md)).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/scheduled-tasks/fit-1-dark.svg">
  <img alt="Diagram: API handlers → trigger_win_check: schedule_win_check, initiate_entry_timeout → Tournaments: schedule round, sc" src="../../../assets/pages/10-code/backend/scheduled-tasks/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/scheduled-tasks/flow-dark.svg">
  <img alt="Step by step flow of Backend: scheduling helpers (EventBridge Scheduler clients)" src="../../../assets/pages/10-code/backend/scheduled-tasks/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | A helper builds an `at(...)` expression for a UTC time (`generate_at_expression`). |
| 2 | It calls `get_schedule`; if the schedule exists it updates it, and on `ResourceNotFoundException` it creates it. This makes scheduling an upsert, so a retry or a second call is safe. |
| 3 | The target is the Lambda named in configuration (win check, tournament handler or account operations). |
| 4 | `delete_schedule` removes a schedule and treats a missing schedule as success. |
| 5 | `refresh_expiring_instagram_tokens` finds users whose creator token expires within the refresh window (10 days) and who are not already flagged, and refreshes each. On success it stores the new token data and clears the failure counters. On failure it counts the failure and keeps the last error (cut to 250 characters); a permanent OAuth error flags the user for re-authentication at once, and so does reaching the configured failure count (3). |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Face-off creation and start-voting handlers call `schedule_win_check`; join handlers call `initiate_entry_timeout`; the account lifecycle calls `schedule_delete_account`; tournament creation calls the round schedulers.

**Talks to**

- Internal packages imported: `config`, `connections`, `database`, `tracker`
- EventBridge Scheduler (`get_schedule`, `update_schedule`, `create_schedule`, `delete_schedule`), the Lambda client, MongoDB users, and the Instagram Login token refresh endpoint.

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `faceoff_collection`, `users_collection`

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Upsert, not create.** Schedules are named deterministically from the subject and identifier, so re-arming never duplicates ([scheduling](../../05-systems/scheduling-and-win-check.md)).
- **One-shot schedules, not cron.** Each face-off, round or deletion gets its own schedule, so idle cost is near zero ([scaling and cost](../../07-infra-ops/scaling-and-cost.md)).
- **Token refresh is separate from the DM token refresh** that runs inside the Instagram face-off sub-package ([Meta integration](../../06-integrations-security/meta-instagram-integration.md)).

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Creator-token refresh window 10 days and 3 failures, both from the auth config ([configuration files](config-files.md)). Schedule names are lower-cased and cut to 64 characters (see [scheduling](../../05-systems/scheduling-and-win-check.md)).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Scheduler API error: the exception reaches the caller; the win-check Lambda also re-arms its own schedule ([face-off win check Lambda](../lambdas/faceoff-win-check.md)).
- Refresh failure: counted per user; a permanent error or three failures flag the user to sign in again.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- No credentials in this package; AWS access comes from the shared client module.
- The Instagram token being refreshed is read from the user document and never logged.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** tiny, idempotent and easy to test.

**Weaknesses:** leaderboard set holds two helpers (`start_timer_for_faceoff`, `create_exclusive_faceoff`) whose names do not describe the module, and the two `generate_at_expression` copies in different files are duplicated code.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-005: One-shot EventBridge schedules per face-off](../../04-decisions/005-eventbridge-one-shot-schedules.md)

**Core systems**
- [Leaderboards](../../05-systems/leaderboard.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)
- [Tournaments](../../05-systems/tournaments.md)

**Integrations and security**
- [Meta / Instagram integration guide](../../06-integrations-security/meta-instagram-integration.md)

**Infrastructure and operations**
- [Deployment and rollback](../../07-infra-ops/deployment.md)
- [Scaling and cost](../../07-infra-ops/scaling-and-cost.md)

**Code reference**
- [Backend: configuration files and settings loader](config-files.md)
- [Backend: Instagram publishing and DM entry intake](instagram-publish.md)
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](services.md)
- [Lambdas: overview](../lambdas/README.md)
- [Lambda: account operations](../lambdas/account-operations.md)
- [Lambda: face-off win check](../lambdas/faceoff-win-check.md)

<!-- related:end -->
