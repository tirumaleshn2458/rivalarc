# Scheduling and the win check

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Scheduling and the win check
← [Weekly submission cycles and blind matching](submission-cycles.md)  ·  [Tournaments](tournaments.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/lambda-instagram-eventbridge-dark.svg">
  <img alt="Built with AWS Lambda, Instagram, EventBridge" src="../../assets/stacks/lambda-instagram-eventbridge-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Timeline**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/scheduling-and-win-check/ataglanc-1-dark.svg">
  <img alt="Diagram: Live → Voting window opens → One-time schedule created → End time" src="../../assets/pages/05-systems/scheduling-and-win-check/ataglanc-1-light.svg" width="100%">
</picture>

## Scheduler model

All time-based work uses **EventBridge Scheduler**:

| Schedule | Kind | Target |
|---|---|---|
| Win check per face-off | one-shot `at(end_time + 10 min)` | win-check Lambda |
| Tournament round advance | one-shot per round | tournament Lambda |
| Tournament reconcile | recurring (10 min) | tournament Lambda |
| Cycle rollover / processing | one-shot chain or weekly cron | cycle engine |
| Leaderboard publish | one-shot after processing, and on cadence | cycle engine → media Lambda for Instagram posts |
| Attempt cleanup | recurring | cleanup Lambda |
| Account deletion | per account at the grace-period end, plus a sweep | account-ops Lambda |
| Notification replay, ArcCoins expiry | recurring | win-check / replay Lambdas |
| Instagram token refresh | recurring | API scheduled task |

Schedules are **upserted by deterministic name** (`{prefix}-{subject}-{identifier}`, lowercased and cut to 64 characters, the scheduler's name limit), so re-scheduling replaces rather than duplicates. Each face-off records `win_check_schedule_status`. A sweep finds live face-offs with no schedule and re-arms them.

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> Win-check Lambda: one entry point, several triggers

| `trigger_type` | Action |
|---|---|
| `win_check` | conclude a face-off |
| `entry_check` | check entries for a pending face-off |
| `expire_arcoins` | expire unredeemed ArcCoins (30-day window) |
| `redeliver_notifications` | resend notifications stuck in the outbox |

## Concluding a face-off

1. Load the face-off. If it's **already completed**, re-run only the notification delivery (self-heal), then exit. If it isn't `live`, exit.
2. Collect **active entries** (not disabled). Fewer than 2 means no decision.
3. Count votes according to `voting_mode` (app recount, Instagram poll via the Graph API, or both).
4. Resolve: highest wins, ties and zero votes are draws.
5. **Transaction** (retried up to 3× on `TransientTransactionError`):
   - guarded update `status: live → completed` with the result (if 0 documents are modified, another run won, so exit)
   - per-entrant stats via `$inc`: `in_decided_faceoffs`, `total_votes`, `won_faceoffs` / `draw_faceoffs`
   - won and eligible refs for winners
   - **ArcCoins** award for the winner
   - Instagram creators who were permanently deleted are anonymised ("Deleted User", media cleared) and receive no stats or payout
6. Build notification intents: entrants get won/lost/draw with their percentage, and **voters** are told whether their side won. Dispatch them through the outbox.

Transactions run only in production modes. Local testing runs the same function without a session.

## ArcCoins formula

Zero unless total votes ≥ 10, the winner has votes, and there are at least 2 entries. Otherwise:
```text
coins = 10
      + floor(0.3 × total_votes)              # milestone
      + 5 × entries                           # competition
      + floor(total_votes / entries)          # density
      + floor(0.3 × winner_share)             # share
      + floor(log_1.5(total_votes + 1))       # performance
```
Awards create a redeem record with a 30-day window, and a scheduled job expires the unclaimed ones.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Failure modes

| Failure | What happens | Why it is safe |
|---|---|---|
| The same win check is delivered twice | The second run finds the face-off already completed and, if needed, only re-runs notification delivery | The status change is a conditional update from `live` to `completed` (the transition guard), so only one run can decide |
| Crash or timeout after the result is committed | A scheduled redeliver sweep finds completed face-offs not marked as dispatched, up to 50 per run, and sends their notifications | Delivery is idempotent through the notification ledger and dedupe keys ([incident 010](../08-incidents/010-lost-result-notifications.md)) |
| The one-time schedule could not be created | The failure is recorded on the face-off, and a sweep finds live face-offs with no schedule (up to 50 per run) and schedules them | Nothing depends on the schedule being created in the same request |
| The Instagram poll can't be read (missing media id or publishing account, unusable response, poll labels that don't match the stored face-off) | The function raises instead of deciding | A result is never computed from data that could not be verified |
| Required configuration is missing or invalid | The function refuses to start with a clear error | A misconfigured environment can't decide results |
| Vote counts look stale | Stored totals are ignored | The decision recounts unique votes from the votes collection ([ADR-006](../04-decisions/006-derived-vote-totals.md)) |
| A tie or zero votes | Recorded as a draw | No winner is invented |

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and known gaps

- The decision is **driven by a schedule**. If both the schedule and the sweep were unavailable, results would be late, not wrong.
- Sweeps are **bounded per run** (50), so a large backlog drains over several runs.
- The ArcCoins formula and expiry are part of the same function, so a change to rewards ships with the decision code ([ArcCoins formula above](#arccoins-formula)).
- Result percentages are rounded to one decimal place, so displayed shares can differ from exact shares in the last digit.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Sequence diagrams](../01-architecture/sequence-diagrams.md)
- [System architecture](../01-architecture/system-architecture.md)
- [System design](../01-architecture/system-design.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-005: One-shot EventBridge schedules per face-off](../04-decisions/005-eventbridge-one-shot-schedules.md)

**Core systems**
- [Leaderboards](leaderboard.md)
- [Notifications](notifications.md)
- [Weekly submission cycles and blind matching](submission-cycles.md)
- [Tournaments](tournaments.md)
- [Real-time voting](voting.md)

**Infrastructure and operations**
- [Infrastructure](../07-infra-ops/infrastructure.md)
- [Observability](../07-infra-ops/observability.md)

**Incidents**
- [002: Vote counts overwritten from a stale copy](../08-incidents/002-stale-count-overwrite.md)
- [009: A retry created duplicate leaderboard snapshots](../08-incidents/009-duplicate-leaderboard-snapshots.md)
- [010: Results decided but never notified](../08-incidents/010-lost-result-notifications.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: cycle submission package (weekly entries)](../10-code/backend/cycle-submission-package.md)
- [Backend: competition events and tournaments](../10-code/backend/events.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../10-code/backend/scheduled-tasks.md)
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](../10-code/backend/services.md)
- [Lambdas: overview](../10-code/lambdas/README.md)
- [Lambda: account operations](../10-code/lambdas/account-operations.md)
- [Lambda: face-off win check](../10-code/lambdas/faceoff-win-check.md)
- [Lambda: generate content (replay face-offs)](../10-code/lambdas/generate-content.md)
- [Lambda: notification outbox replay](../10-code/lambdas/notification-outbox-replay.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../10-code/lambdas/tournament-handle.md)
- [Map 3: Lambdas and cloud services](../10-code/maps/3-lambdas-and-cloud-services.md)
- [Web: leaderboard data feed (JSON files)](../10-code/web/leaderboard-data-feed.md)

**Overview**
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
