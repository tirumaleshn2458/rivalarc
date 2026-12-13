# 010: Results decided but never notified

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 010: Results decided but never notified
← [009: A retry created duplicate leaderboard snapshots](009-duplicate-leaderboard-snapshots.md)
<!-- nav:end -->

| | |
|---|---|
| **Category** | Crash consistency · distributed side effects |
| **Severity** | High: users never learned they won or lost |
| **Area** | Win check, notifications |
| **Status** | Fixed |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Cause and fix**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/010-lost-result-notifications/ataglanc-1-dark.svg">
  <img alt="Diagram: Commit result → Crash or timeout → Retry sees completed, exits early → Notifications never sent" src="../../assets/pages/08-incidents/010-lost-result-notifications/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

Face-offs showed correct final results in the app, but entrants and voters never received the won/lost notifications.

## Impact

Entrants and voters were not told the result of a face-off, even though the result itself was correct.

## Symptoms

- Correct final result in the app.
- No won or lost notification.
- Retries that completed without sending anything.

## Root cause

The win check commits the result transaction, **then** dispatches notifications. If the function crashed or timed out in between, the result existed but the notifications did not. On retry, the face-off was already `completed`, so the handler saw "already done" and exited early. The notification step was therefore skipped permanently.

```text
commit result  ──►  [ crash / timeout ]  ──►  send notifications
                         retry: face-off already completed → return
```

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

The data was right, and the retry reported success because the face-off was already completed, so the missing step hid behind a successful-looking outcome.

## Fix

- When the win check finds an **already-completed** face-off it re-runs **only** notification delivery.
- Delivery is idempotent through the notification **ledger and dedupe keys**, so re-sending cannot double-notify.
- A scheduled **redeliver** trigger sweeps for results with undelivered notifications, so recovery doesn't depend on a retry happening to land.

## Prevention

- Whenever a crash can fall between a commit and its side effects, make the side effect **resumable** and give it a durable record of what is still owed (the outbox pattern; see [notifications](../05-systems/notifications.md)).
- An "already done" check must distinguish *the decision is made* from *everything that follows from it is done*.
- Chaos-style tests that kill the handler after commit and assert delivery still completes.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

Idempotent handlers are not enough on their own. Early-exit on "already done" is where retries go to die.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-005: One-shot EventBridge schedules per face-off](../04-decisions/005-eventbridge-one-shot-schedules.md)

**Core systems**
- [Notifications](../05-systems/notifications.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)
- [Real-time voting](../05-systems/voting.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

<!-- related:end -->
