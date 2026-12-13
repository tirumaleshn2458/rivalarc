# ADR-005: One-shot EventBridge schedules per face-off

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-005: One-shot EventBridge schedules per face-off
← [ADR-004: Moderation state moved from DynamoDB into MongoDB](004-dynamodb-to-mongodb-moderation.md)  ·  [ADR-006: Vote totals are derived, never incremented](006-derived-vote-totals.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Scheduling

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Timer per face-off**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/005-eventbridge-one-shot-schedules/ataglanc-1-dark.svg">
  <img alt="Diagram: Face-off goes live → One-time schedule at end time plus delay → Win check Lambda → Result and notifications" src="../../assets/pages/04-decisions/005-eventbridge-one-shot-schedules/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Every face-off must be decided shortly after its `end_time`. Tournament rounds and submission cycles also advance at exact times. Results trigger notifications, rewards, stats and leaderboards, so timing matters, and so does never deciding the same face-off twice.

## Options

| Option | For | Against |
|---|---|---|
| **Cron Lambda every N minutes** scanning for expired face-offs | Simple | Result latency up to N minutes; a scan query over live face-offs forever; thundering herd at popular deadlines; every tick pays even when idle |
| **Delayed queue messages** | Per-item timing | Max delay limits; harder to inspect or cancel |
| **One-shot schedule per face-off** | Exact timing; nothing to scan; inspectable and cancellable | Many schedule objects; a missed schedule needs a safety net |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

**EventBridge Scheduler `at(...)` one-shot schedules**, created when a face-off goes live.

- The win check runs at **`end_time + 10 minutes`** (`WIN_CHECK_DELAY_MINUTES = 10`): a deliberate buffer so late in-flight votes land before the recount.
- Schedules are **upserted by name**, so scheduling twice, or after an edit, is idempotent.
- A `win_check_schedule_status` field records scheduling failures.
- A **sweep** finds live face-offs that have no schedule and creates one. Tournaments additionally **reconcile every 10 minutes**.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why a delay at all

Deciding at the exact deadline would race the last votes. Ten minutes also gives retries room, and the handler is idempotent so a late or repeated invocation is harmless.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Results arrive within minutes of the deadline, at no idle cost.
- Each face-off has its own retry behaviour and a visible schedule.

**Negative**
- Many schedule objects to create, update and clean.
- A missed or failed schedule is invisible unless something looks for it, which is why the sweep exists and why [incident 010](../08-incidents/010-lost-result-notifications.md) led to resumable delivery.

## Revisit when

Schedule volume or cost becomes meaningful; a single recurring scan with an index on `end_time` could then be cheaper.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](003-lambda-for-async-work.md)
- [ADR-014: Weekly submission cycles with blind category matching](014-weekly-cycles-blind-matching.md)

**Core systems**
- [Notifications](../05-systems/notifications.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)
- [Weekly submission cycles and blind matching](../05-systems/submission-cycles.md)
- [Tournaments](../05-systems/tournaments.md)

**Incidents**
- [010: Results decided but never notified](../08-incidents/010-lost-result-notifications.md)

**Code reference**
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../10-code/backend/scheduled-tasks.md)
- [Lambda: face-off win check](../10-code/lambdas/faceoff-win-check.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../10-code/lambdas/tournament-handle.md)

<!-- related:end -->
