# Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)
← [Lambda: notification outbox replay](notification-outbox-replay.md)  ·  [Map 1: libraries and modules](../maps/1-libraries-and-modules.md) →
<!-- nav:end -->

The scheduler brain. It advances tournament rounds, rolls the weekly submission cycle over, matches pending cycle entries into face-offs, builds the leaderboard snapshots and pushes the public leaderboard data files.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-github-instagram-eventbridge-mongo-dark.svg">
  <img alt="Built with AWS Lambda, GitHub, Instagram, EventBridge, MongoDB" src="../../../assets/stacks/lambda-github-instagram-eventbridge-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

This Lambda owns the weekly cycle clock ([submission cycles](../../05-systems/submission-cycles.md)) and tournaments ([tournaments](../../05-systems/tournaments.md)). The API reads the entry window it writes ([cycle submission package](../backend/cycle-submission-package.md)), and the public site reads the files it pushes ([leaderboard data feed](../web/leaderboard-data-feed.md)).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/tournament-handle/fit-1-dark.svg">
  <img alt="Diagram: EventBridge Scheduler → tournament_handle → Tournaments, tournament refs, faceoffs → Pending cycle entries" src="../../../assets/pages/10-code/lambdas/tournament-handle/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/tournament-handle/flow-dark.svg">
  <img alt="Step by step flow of Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)" src="../../../assets/pages/10-code/lambdas/tournament-handle/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | `parse_event` reads `action` and, for rounds, `tournament_id`. |
| 2 | **Round:** `process_tournament_round` takes a round lock (`acquire_round_lock`, stale locks expire after `ROUND_LOCK_STALE_MINUTES`), loads the round's face-offs, finds winners (`winners_for_faceoff`), builds the next round (`pair_sources`, `build_faceoff_doc`, `build_bye_faceoff_doc`, `insert_next_round`), schedules the next round and the win checks, announces, and declares the tournament when it is decided (`declare_tournament`). New face-off documents use `DAYS_TO_DECLARE` (7) as their voting window. |
| 3 | **Reconcile:** `reconcile_tournament_rounds` re-arms rounds that should have fired. |
| 4 | **Cycle rollover:** `rollover_instagram_cycle_window` writes the next entry window to the application config and re-arms the rollover; `set-…-deadline` lets an admin move the deadline; `ensure-…-schedule` creates missing schedules. |
| 5 | **Cycle processing:** `process_instagram_cycle` (limit 500 per run) claims pairs of eligible pending entries (`_claim_cycle_pair`, `_release_cycle_pair`), checks category and media type, and creates face-offs (`_create_instagram_cycle_faceoff`). |
| 6 | **Leaderboard publish:** `publish_leaderboard` builds weekly, overall and category data (`build_weekly_leaderboard`, `build_overall_rankings` with a rank cap of 500, `build_leaderboard_categories`), saves snapshots, pushes the JSON files to the site repository with retry (`github_put_file`, `_github_request_with_retry`), and queues the Instagram leaderboard posts if enabled. |

</details>

## <img src="../../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Input and output

**Input**

| Trigger value | Meaning | Handler |
|---|---|---|
| `action = create-single-source-round` + `tournament_id` | Advance one round | `process_tournament_round` |
| `action = reconcile-tournament-rounds` | Re-arm missed rounds (`limit`, default 25) | `reconcile_tournament_rounds` |
| `action = rollover-…-cycle` | Open the next weekly window | `rollover_instagram_cycle_window` |
| `action = process-…-cycle` | Match pending entries (`limit`, default 500) | `process_instagram_cycle` |
| `action = set-…-deadline` | Admin moves the deadline | `set_instagram_cycle_deadline` |
| `action = ensure-…-schedule` | Create missing cycle schedules | `schedule_instagram_cycle` |
| `action = publish-leaderboard` | Build and push leaderboard files | `publish_leaderboard` |

In the on-wire action strings and function names the word "cycle" appears under its older name; this table uses "cycle".

Image: `public.ecr.aws/lambda/python:3.12` with `pymongo`, `certifi` and `requests`.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- EventBridge Scheduler (round, reconcile, cycle rollover, processing, leaderboard publish) and administrative invokes.

**Talks to**

- MongoDB, EventBridge Scheduler and Lambda clients, the compress-validation Lambda (leaderboard rendering), the GitHub contents API (leaderboard files), AWS Secrets Manager (the GitHub token), OneSignal.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **boto3** | AWS SDK for Python | [Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **certifi** | Trusted TLS certificates | [Docs](https://pypi.org/project/certifi/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `accepted_faceoff_requests_collection`, `active_tournament_users_collection`, `announcements_collection`, `application_config_collection`, `cycle_entries_collection`, `check_content_collection`, `events_collection`, `faceoff_collection`, `faceoff_requests_collection`, `hashtags_collection`, `job_tracker_collection`, `leaderboard_snapshots_collection`, `notifications_collection`, `outbox_collection`, `tournament_collection`, `tournament_hashtag_collection`, `tournament_ref_collection`, `tournament_ref_temp_collection`, `tournaments_collection`, `user_collection`, `user_faceoff_ref_collection`, `users_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`AWS_REGION`, `COVER_PICTURES_CDN_DOMAIN`, `IG_LEADERBOARD_LAMBDA_ARN`, `IG_OVERALL_LEADERBOARD_LAMBDA_ARN`, `IG_OVERALL_LEADERBOARD_PUBLISH_ENABLED`, `IG_WEEKLY_LEADERBOARD_PUBLISH_ENABLED`, `IMAGE_CDN_DOMAIN`, `INSTAGRAM_CYCLE_CYCLE_DAYS`, `LEADERBOARD_GITHUB_BRANCH`, `LEADERBOARD_GITHUB_PAT`, `LEADERBOARD_GITHUB_PAT_SECRET_NAME`, `LEADERBOARD_GITHUB_REPO`, `MEDIA_COMPRESSOR_LAMBDA_ARN`, `MEDIA_COMPRESSOR_LAMBDA_NAME`, `MONGODB_DATABASE`, `MONGODB_PRODUCTION_TESTING_DATABASE`, `MONGODB_TEST_DATABASE`, `MONGODB_TEST_URI`, `MONGODB_URI`, `ONESIGNAL_API_KEY`, `ONESIGNAL_APP_ID`, `ROUND_LOCK_STALE_MINUTES`, `SCHEDULER_INVOKE_ROLE_ARN`, `SERVER_MODE`, `TOURNAMENT_DEBUG`, `TOURNAMENT_RECONCILE_INTERVAL_MINUTES`, `TOURNAMENT_ROUND_LAMBDA_ARN`, `WEEKLY_LEADERBOARD_WINDOW_DAYS`, `WINNER_DECIDER_LAMBDA_ARN`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **One owner for the cycle clock.** The window document is written here and only read by the API.
- **Lock per round and claim per pair.** Round advance and pairing are guarded by locks and claims so two invocations cannot double-advance.
- **Reconcile loop.** A periodic reconcile fixes rounds missed by a failed schedule ([ADR-005](../../04-decisions/005-eventbridge-one-shot-schedules.md)).
- **Leaderboard as data files.** Static files pushed to a repository mean the public site needs no API call ([leaderboard](../../05-systems/leaderboard.md)).
- **Resumable publishing** relies on the media Lambda ([ADR-016](../../04-decisions/016-resumable-publish-state-machine.md)).

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

| Constant or setting | Value |
|---|---|
| Face-off voting window used for new documents (`DAYS_TO_DECLARE`) | 7 days |
| Minimum days to next cycle window | 3 |
| Leaderboard rank cap | 500 |
| Cycle processing limit per run | 500 |
| Reconcile limit per run | 25 |
| Round lock stale time | 15 minutes by default (`ROUND_LOCK_STALE_MINUTES`) |
| GitHub API request timeout / retries | 15 s / one retry after 2 s on a 5xx, 429 or exception |
| Reconcile interval | `TOURNAMENT_RECONCILE_INTERVAL_MINUTES` (environment) |
| Weekly leaderboard window | `WEEKLY_LEADERBOARD_WINDOW_DAYS` (environment) |

| Constant | Value | Defined in |
|---|---|---|
| `DAYS_TO_DECLARE` | `7` | lambda function |
| `INSTAGRAM_CYCLE_MIN_NEXT_WINDOW_DAYS` | `3` | lambda function |
| `LEADERBOARD_RANK_CAP` | `500` | lambda function |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Stale round lock: released after the configured minutes.
- GitHub API failure: retried once after 2 seconds, then the action raises; the snapshot is saved first so a later publish repeats the push.
- Missed schedule: reconcile re-arms it.
- Unknown action: returns nothing.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- The GitHub token is read from the environment or from a named secret in AWS Secrets Manager; it is never recorded here.
- The repository, branch and CDN domain settings are environment variables listed above by name only.
- Pushed files contain only public leaderboard data.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** every clock in the product is in one place with locks and a reconcile loop.

**Weaknesses:** a 2,620-line file with 110 functions mixes tournaments, weekly cycles, notifications and GitHub publishing. An exception in an action propagates as a raw Lambda error, so failure handling depends on the scheduler's retry. A `lambda_function copy` and a `backup` folder exist beside it and are not part of the deployed code.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../../03-api/api-reference.md)

**Decisions**
- [ADR-005: One-shot EventBridge schedules per face-off](../../04-decisions/005-eventbridge-one-shot-schedules.md)
- [ADR-014: Weekly submission cycles with blind category matching](../../04-decisions/014-weekly-cycles-blind-matching.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](../../04-decisions/016-resumable-publish-state-machine.md)

**Core systems**
- [Leaderboards](../../05-systems/leaderboard.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)
- [Weekly submission cycles and blind matching](../../05-systems/submission-cycles.md)
- [Tournaments](../../05-systems/tournaments.md)

**Code reference**
- [Backend: cycle submission package (weekly entries)](../backend/cycle-submission-package.md)
- [Lambdas: overview](README.md)
- [Lambda: notification outbox replay](notification-outbox-replay.md)
- [Map 1: libraries and modules](../maps/1-libraries-and-modules.md)
- [Map 4: integrations](../maps/4-integrations.md)
- [Web: leaderboard data feed (JSON files)](../web/leaderboard-data-feed.md)
- [Web: marketing home, rankings, showcase and legal pages](../web/static-pages.md)

<!-- related:end -->
