# Lambda: face-off win check

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Lambda: face-off win check
← [Lambda: face-off attempt cleanup](faceoff-attempt-cleanup.md)  ·  [Lambda: generate content (replay face-offs)](generate-content.md) →
<!-- nav:end -->

Decides the winner of a face-off when its voting time ends: counts unique votes, picks winners (or a draw), awards arcCoins, updates counters and notifies participants. It also handles entry timeouts, arcCoin expiry and redelivery of stuck notifications.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-mongo-instagram-eventbridge-onesignal-dark.svg">
  <img alt="Built with AWS Lambda, MongoDB, Instagram, EventBridge, OneSignal" src="../../../assets/stacks/lambda-mongo-instagram-eventbridge-onesignal-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

This is the Lambda behind every face-off result. The API arms a one-shot schedule per face-off ([scheduling helpers](../backend/scheduled-tasks.md)) and the schedule invokes this Lambda ([scheduling and win check](../../05-systems/scheduling-and-win-check.md), [voting](../../05-systems/voting.md)).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/faceoff-win-check/fit-1-dark.svg">
  <img alt="Diagram: EventBridge Scheduler (one-shot) → faceoff_win_check → Votes → Faceoff" src="../../../assets/pages/10-code/lambdas/faceoff-win-check/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/faceoff-win-check/flow-dark.svg">
  <img alt="Step by step flow of Lambda: face-off win check" src="../../../assets/pages/10-code/lambdas/faceoff-win-check/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | `parse_event` reads `faceoff_id` and `trigger_type` (default `win_check`). |
| 2 | **win_check:** collect unique votes (`collect_unique_votes`), build counts (`build_vote_counts`, plus Instagram poll counts via `collect_instagram_vote_counts` for Instagram-voted face-offs), choose the winners or a draw (`resolve_faceoff_result`, `build_compat_winners`), calculate arcCoins (`calculate_arcoins`), write the result, update hashtag counts, and send notifications. `record_win_check_schedule_status` stores the schedule status on the face-off. |
| 3 | **entry_check:** closes the entry period of a group face-off and starts voting (with `voting_days`, default 7). |
| 4 | **expire_arcoins:** expires arcCoin records that passed their window. |
| 5 | **redeliver_notifications:** sweeps completed face-offs whose notifications were never marked dispatched and delivers them, up to a limit (default 50). |
| 6 | `schedule_win_check` creates or updates the one-shot schedule (used by the entry check to arm the voting deadline). |

</details>

## <img src="../../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Input and output

**Input**

| Trigger value | Meaning | Handler |
|---|---|---|
| `trigger_type = win_check` + `faceoff_id` | Decide the result | `resolve_faceoff_result` path |
| `trigger_type = entry_check` + `faceoff_id` | End entry, start voting (`voting_days`) | entry timeout path |
| `trigger_type = expire_arcoins` | Expire arcCoins past their window | arcCoin expiry |
| `trigger_type = redeliver_notifications` | Re-send stuck notifications (`limit`) | `redeliver_stuck_notifications` |

Image: `public.ecr.aws/lambda/python:3.12` with `pymongo`, `certifi` and `requests`.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- EventBridge Scheduler invocations created by the API and by other Lambdas; the same code is copied into a small `trigger_win_check` helper used when arming.

**Talks to**

- MongoDB, EventBridge Scheduler, the Lambda client, OneSignal, and the Meta Graph API for Instagram poll results.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **boto3** | AWS SDK for Python | [Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **certifi** | Trusted TLS certificates | [Docs](https://pypi.org/project/certifi/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `arccoins_redeem_collection`, `deleted_creator_identities_collection`, `eligible_faceoffs_ref_collection`, `faceoff_collection`, `faceoff_requests_collection`, `hashtags_collection`, `notification_ledger_collection`, `notifications_collection`, `outbox_collection`, `reward_ledger_collection`, `votes_collection`, `won_faceoff_ref_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`AWS_REGION`, `META_GRAPH_VERSION`, `MONGODB_DATABASE`, `MONGODB_PRODUCTION_TESTING_DATABASE`, `MONGODB_TEST_DATABASE`, `MONGODB_TEST_URI`, `MONGODB_URI`, `ONESIGNAL_API_KEY`, `ONESIGNAL_APP_ID`, `SCHEDULER_INVOKE_ROLE_ARN`, `SERVER_MODE`, `WINNER_DECIDER_LAMBDA`, `WINNER_DECIDER_LAMBDA_ARN`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Counts derived from vote documents**, not counters, after the [stale-count incident](../../08-incidents/002-stale-count-overwrite.md) ([ADR-006](../../04-decisions/006-derived-vote-totals.md)).
- **Idempotent result writes.** A face-off already completed is not re-decided, so a duplicate invocation is harmless, and a separate sweep delivers notifications a crash left behind.
- **Voting modes.** In-app voting and Instagram-poll voting share one result function; `voting_mode` selects the source.
- **Draws are counted** (`draw_faceoffs` is incremented with `$inc`).

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

The win check runs 10 minutes after the voting deadline (`WIN_CHECK_DELAY_MINUTES`) and a stuck claim is released after 30 minutes. Default coins for a win 20, minimum votes 20 ([configuration files](../backend/config-files.md)). Timeout and memory are set on the deployed function and are not recorded in the repository.

| Constant | Value | Defined in |
|---|---|---|
| `MIN_TOTAL_VOTES_FOR_ARCOINS` | `10` | lambda function |
| `RESULT_PERCENT_PRECISION` | `1` | lambda function |
| `NOTIFICATION_REASON_CONCLUDE` | `faceoff_conclusion` | lambda function |
| `ARCCOINS_REDEEM_WINDOW_DAYS` | `30` | lambda function |
| `WIN_CHECK_DELAY_MINUTES` | `10` | lambda function |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Duplicate invocation: a face-off already `completed` is logged as `already_completed` and skipped; an unexpected status is also skipped.
- Crash after the result is written: the notification sweep finds completed face-offs whose notifications were never dispatched.
- Push provider failure: the notification stays in the outbox for [replay](notification-outbox-replay.md).

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- OneSignal credentials and the Mongo connection come from environment variables (names above); none is recorded here.
- Vote data is read-only here except result fields.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** the most tested numeric logic in the system and a clean trigger switch; per-face-off schedules mean no polling.

**Weaknesses:** one 1,182-line file with 52 functions covers four unrelated trigger types; the schedule helper is duplicated in three Lambdas and the backend.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-005: One-shot EventBridge schedules per face-off](../../04-decisions/005-eventbridge-one-shot-schedules.md)
- [ADR-006: Vote totals are derived, never incremented](../../04-decisions/006-derived-vote-totals.md)

**Core systems**
- [Leaderboards](../../05-systems/leaderboard.md)
- [Notifications](../../05-systems/notifications.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)
- [Real-time voting](../../05-systems/voting.md)

**Integrations and security**
- [Meta / Instagram integration guide](../../06-integrations-security/meta-instagram-integration.md)

**Incidents**
- [002: Vote counts overwritten from a stale copy](../../08-incidents/002-stale-count-overwrite.md)
- [003: Duplicate votes under concurrent requests](../../08-incidents/003-duplicate-vote-race.md)

**Code reference**
- [Backend: configuration files and settings loader](../backend/config-files.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../backend/scheduled-tasks.md)
- [Lambdas: overview](README.md)
- [Lambda: face-off attempt cleanup](faceoff-attempt-cleanup.md)
- [Lambda: generate content (replay face-offs)](generate-content.md)
- [Lambda: notification outbox replay](notification-outbox-replay.md)

<!-- related:end -->
