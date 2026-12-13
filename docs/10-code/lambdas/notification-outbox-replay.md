# Lambda: notification outbox replay

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Lambda: notification outbox replay
← [Lambda: generate content (replay face-offs)](generate-content.md)  ·  [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](tournament-handle.md) →
<!-- nav:end -->

Re-sends notifications and pushes that were queued in the outbox but not delivered.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-mongo-onesignal-python-dark.svg">
  <img alt="Built with AWS Lambda, MongoDB, OneSignal, Python" src="../../../assets/stacks/lambda-mongo-onesignal-python-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

The API and other Lambdas write notification and push events to an outbox collection before sending ([notifications](../../05-systems/notifications.md), [services](../backend/services.md)). If sending failed, this Lambda replays those rows.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/notification-outbox-replay/fit-1-dark.svg">
  <img alt="Diagram: Trigger (limit) → notification_outbox_replay → Outbox → Notifications, users" src="../../../assets/pages/10-code/lambdas/notification-outbox-replay/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/notification-outbox-replay/flow-dark.svg">
  <img alt="Step by step flow of Lambda: notification outbox replay" src="../../../assets/pages/10-code/lambdas/notification-outbox-replay/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | `limit` defaults to 100. |
| 2 | It reads outbox rows whose `event_type` is `notification` or `push` and whose status is `PENDING` or `FAILED`, oldest first. |
| 3 | `replay_push_event` or `replay_notification_event` sends each one. |
| 4 | A result of `sent` or `duplicate` counts as sent; anything else counts as failed and the row stays for the next run. |
| 5 | It returns `processed`, `sent` and `failed` counts. |

</details>

## <img src="../../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Input and output

**Input**

`{ "limit": <int> }` (optional, default 100).

**Output**

Returns `processed`, `sent` and `failed` counts.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- A scheduled or manual trigger; the schedule is configured outside the repository.

**Talks to**

- MongoDB (outbox, notifications, users) and OneSignal.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **certifi** | Trusted TLS certificates | [Docs](https://pypi.org/project/certifi/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `notifications_collection`, `outbox_collection`, `users_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`MONGODB_DATABASE`, `MONGODB_TEST_DATABASE`, `MONGODB_TEST_URI`, `MONGODB_URI`, `ONESIGNAL_API_KEY`, `ONESIGNAL_APP_ID`, `SERVER_MODE`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Dedupe keys make replay safe.** A notification already created is reported as `duplicate`, not created twice ([ADR-017](../../04-decisions/017-store-then-process-webhooks.md) describes the same store-then-process idea).

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Default `limit` 100 rows per run.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Push provider down: rows stay `PENDING` or `FAILED` and are picked up on the next run.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- OneSignal credentials come from environment variables (names above only).

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** small, safe to run repeatedly.

**Weaknesses:** no retry count or backoff visible in this Lambda, so a permanently failing row is retried on every run.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-017: Store webhooks first, process from a claimable queue](../../04-decisions/017-store-then-process-webhooks.md)

**Core systems**
- [Notifications](../../05-systems/notifications.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)

**Code reference**
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](../backend/services.md)
- [Lambdas: overview](README.md)
- [Lambda: face-off win check](faceoff-win-check.md)
- [Lambda: generate content (replay face-offs)](generate-content.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](tournament-handle.md)
- [Map 4: integrations](../maps/4-integrations.md)

<!-- related:end -->
