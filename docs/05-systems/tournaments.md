# Tournaments

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Tournaments
← [Scheduling and the win check](scheduling-and-win-check.md)  ·  [Leaderboards](leaderboard.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/lambda-eventbridge-dark.svg">
  <img alt="Built with AWS Lambda, EventBridge" src="../../assets/stacks/lambda-eventbridge-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

Events and tournaments turn the one-on-one face-off into a **multi-round bracket**. A tournament is a themed event with an entry window, then rounds of face-offs, then a declared winner. It reuses the same engine as ordinary face-offs: the same entries, the same vote storage, the same win check ([voting](voting.md), [scheduling and win check](scheduling-and-win-check.md)). The tournament engine's only job is **advancing rounds**: collecting winners, pairing them, creating the next face-offs, scheduling the next deadline, and telling people.

It lives in the tournament Lambda (about 4), alongside the weekly-cycle engine ([submission cycles](submission-cycles.md)) and the leaderboard publisher ([leaderboard](leaderboard.md)).

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Lifecycle

```mermaid
%%{init: {"theme":"neutral"}}%%
stateDiagram-v2
  [*] --> accepting: event created, entry window open
  accepting --> ongoing: entry window closes (round 0 processed)
  ongoing --> live: round N face-offs created
  live --> live: all round N face-offs decided, round N+1 created
  live --> declared: final decided
  live --> stalled: inconsistent data (missing refs, undecided results)
  stalled --> live: reconcile retries and succeeds
  accepting --> canceled: no entries
  live --> canceled: no advancing entrants
  declared --> [*]
  canceled --> [*]
```

| Status | Meaning |
|---|---|
| `accepting` | Entry window open |
| `ongoing` / `live` | Rounds running |
| `stalled` | The engine found inconsistent data and **refused to guess**; recorded with a reason |
| `declared` | A winner (or winners, on a tie) has been announced |
| `canceled` | No entries, or no one left to advance |

## Round 0: entry becomes round one

When the entry window closes, round 0 takes the entrants as **sources** (each a username plus the media they entered) and pairs them. A tournament can be configured with **`pair_selection`**: pairs follow a defined order. Otherwise sources are **shuffled** randomly.

## Advancing a round

`process_tournament_round(tournament_id)` is the single entry point. It is invoked by a one-shot schedule at the round's deadline, by the reconcile sweep, or manually.

1. **Short-circuit on terminal or finished states.** `declared` and `canceled` return immediately. If the next round's references already exist, it returns `created-round` (the work was done by an earlier invocation).
2. **Take the round lock** (below). If it can't, another invocation is working: return `in-progress`.
3. **Load the round's face-offs** from the reference collection. If the working references are missing, **restore them from the persistent copy**. If neither exists, cancel (round 0 with no entries) or stall.
4. **Verify every face-off document exists.** Missing documents stall the tournament.
5. **Extract winners** from each decided face-off. If any face-off in the round is undecided, **stall** (`incomplete-round-results`) rather than advance on partial information.
6. **Eliminate and notify losers**, remove them from the active-users set.
7. **Pair the winners.** Fewer than two survivors means the tournament is over (or canceled if nobody survives).
8. **Create the next round**: insert face-offs, references and user references; update the tournament document; delete the previous round's working references.
9. **Schedule** a win check per new face-off, the next round advancement, and a reconcile.
10. **Announce** and **notify** (below).

### Detecting the final
The next round is the **final** when it contains exactly one pair and no bye. A single survivor with no pairs is the winner outright.

### Byes
An odd number of survivors produces a **bye**: the leftover entrant advances without playing. The bye is stored as an already-completed placeholder with no voting window, so no win check is scheduled for it, and the entrant receives a dedicated "you drew a bye" notification (never the "your face-off is live" one).

## Reading a face-off's winner

`winners_for_faceoff` is deliberately defensive about where a result might be recorded. In order, it tries:
1. the face-off's `winners` list,
2. `result.winner_entry_id`,
3. the maximum in `result.votes_by_entry`,
4. for completed face-offs only, the maximum of stored `total_votes`.

All comparisons use **normalised usernames** (see "Bugs found and fixed"). A tie yields several winners, and all of them advance.

## Concurrency and recovery

### The round lock
The tournament document carries `round_progression` with a status, round number and start time. Taking the lock is a **single conditional update** that succeeds only if the progression is not in progress for this round, or **is** in progress but older than `ROUND_LOCK_STALE_MINUTES` (15). A crashed invocation can therefore never block a tournament permanently.

### Failure marking
If processing raises, progression is immediately set to `failed`, so the next invocation can retry at once instead of waiting out the stale window, and the failure is visible on the document itself.

### Lock scope
The lock is released as soon as the database state is **fully consistent** (the round created, the tournament advanced, references written). Everything afterward (notifications, announcements, schedules) is best-effort and **idempotent through dedupe keys**, so a retry cannot create duplicate face-offs or duplicate notifications.

### Reconcile sweep
A scheduled `reconcile-tournament-rounds` action (every **10 minutes**, up to 25 tournaments per run) finds tournaments that are `live`, `ongoing` or `stalled`, or still accepting entries. For accepting tournaments it waits until the entry window plus one hour has passed. For the rest it calls the same `process_tournament_round`. This is the safety net behind [ADR-005](../04-decisions/005-eventbridge-one-shot-schedules.md): a missed schedule delays a round by at most one sweep interval.

## Declaring the winner

`declare_tournament` totals votes across all completed face-offs, writes a `FINAL_RESULT` announcement, sets status `declared`, clears active users and working references, updates the event's round history, and notifies:
- winners with a high-priority "won" notification,
- every other finalist with a "lost" notification.

## Notifications

Every message goes through the **outbox** with a **dedupe key** built from tournament, round, face-off and user, so re-running any step cannot double-send ([notifications](notifications.md), [incident 010](../08-incidents/010-lost-result-notifications.md)):

| Moment | Recipient | Priority |
|---|---|---|
| Eliminated | Losers of the round | High |
| Bye drawn | Bye recipient | Normal |
| Face-off created / round live | Each entrant | High |
| Final round live | Finalists | High |
| Round advancement announcement | Survivors, plus a hashtag-wide announcement | |
| Tournament won / lost | Winners / other finalists | High / Normal |

## <img src="../../assets/icons/layers.svg" width="22" height="22" align="top"> Data touched

Tournament, event, face-off, tournament reference (persistent and working copies), user-face-off references, active-tournament-users, announcements, tournament hashtags. See the [database schema](../02-data/database-schema.md).

## Bugs found and fixed (from the code's own comments)

| Bug | Effect | Fix |
|---|---|---|
| **Lock never released after a crash** | Tournament stuck `in_progress` forever | Staleness escape hatch (15 min) plus immediate `failed` marking |
| **Case mismatch in winner lookup** | A real winner silently dropped, round treated as undecided | Normalise both sides of the comparison |
| **Odd entrant dropped** (pair-selection mode) | Participant vanished: no face-off, no elimination, no notice | Explicit bye |
| **Odd entrant merged into previous pair** (random mode) | A three-entry "duo" face-off | Explicit bye; a face-off never has more than two entries |
| **Reference rows leaking** | Round references for later rounds accumulated forever | Delete previous-round references unconditionally |
| **Lock held across notification tail** | A retry could re-derive a lockable state and reprocess a created round | Release the lock once database state is consistent |

Each one is the same lesson as [incident 007](../08-incidents/007-stuck-job-trackers.md) and [incident 010](../08-incidents/010-lost-result-notifications.md): make every path end in a defined state, and recover by *checking* instead of assuming.

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and known gaps

- Each round's face-offs must **all** be decided before advancing; a single undecided face-off stalls the bracket (deliberately) until it resolves or an operator intervenes.
- Pairing is random or ordered; there is no seeding by skill.
- The state is spread over several collections, so consistency depends on the order of writes above. There is no multi-document transaction around round creation.
- Round advancement relies on the same one-shot scheduling as win checks; the sweep bounds the damage of a missed schedule.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-005: One-shot EventBridge schedules per face-off](../04-decisions/005-eventbridge-one-shot-schedules.md)
- [ADR-014: Weekly submission cycles with blind category matching](../04-decisions/014-weekly-cycles-blind-matching.md)

**Core systems**
- [Admin tooling](admin-tooling.md)
- [Leaderboards](leaderboard.md)
- [Notifications](notifications.md)
- [Scheduling and the win check](scheduling-and-win-check.md)
- [Weekly submission cycles and blind matching](submission-cycles.md)
- [Real-time voting](voting.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: competition events and tournaments](../10-code/backend/events.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../10-code/backend/scheduled-tasks.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../10-code/lambdas/tournament-handle.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)
- [Route logic: events, tournament events and event entries](../10-code/routes/events-and-tournament-entries.md)
- [Web: leaderboard data feed (JSON files)](../10-code/web/leaderboard-data-feed.md)

<!-- related:end -->
