# 002: Vote counts overwritten from a stale copy

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 002: Vote counts overwritten from a stale copy
← [001: Dotted usernames corrupted face-off documents](001-dotted-usernames.md)  ·  [003: Duplicate votes under concurrent requests](003-duplicate-vote-race.md) →
<!-- nav:end -->

| | |
|---|---|
| **Category** | Concurrency · read-modify-write |
| **Severity** | High: visible wrong totals |
| **Area** | Voting |
| **Status** | Fixed by changing the data model |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Lost update**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/002-stale-count-overwrite/ataglanc-1-dark.svg">
  <img alt="Diagram: Request A reads counts → A writes whole counts back → Request B reads same counts → B writes whole counts back" src="../../assets/pages/08-incidents/002-stale-count-overwrite/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

Under bursts of concurrent votes on the same face-off, totals could go **down** or miss votes. Two requests would each read the face-off, change the counts in memory, and write the whole sub-document back; the last writer silently discarded the other's change.

## Impact

During bursts of votes on one face-off, displayed totals could drop or miss votes. The fix also made the win check recount from raw votes, so stored totals never decide a result ([voting](../05-systems/voting.md)).

## Symptoms

- A face-off's displayed total dipped after a burst of activity, or was lower than the number of vote records.
- The pattern appeared only under concurrency; single-user testing never reproduced it.

## Root cause

Classic lost update:

Both requests start from the same stored counts (10 and 8). Request A adds one to the first entrant and writes the whole pair back as 11 and 8. Request B, which read the old pair, adds one to the second entrant and writes 10 and 9. B's write lands last, so the stored result is 10 and 9 and A's vote is gone.

The handler treated the face-off document as the source of truth for counts, and wrote derived data back as if it were primary data.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

Each handler looked correct in isolation, and passed tests that ran one request at a time. The bug is in the **interleaving**, which only happens in production traffic shapes: a face-off going live, a share link being posted, a push notification landing.

## Fix

Changed what is authoritative:
- The **votes collection** is the single source of truth, one document per (face-off, voter).
- Totals on the face-off are **derived** from that collection after each write, and can be rebuilt at any time by a reconcile.
- The win check ignores stored totals entirely and **recounts from raw votes**, so a transient wrong number can never decide a result.

See [voting](../05-systems/voting.md) and [ADR-006](../04-decisions/006-derived-vote-totals.md).

## Prevention

- Counters are caches, never truth. Every cached number has a documented way to be rebuilt.
- Review rule: no read-modify-write of a shared document without either an atomic operator, a version check, or a recompute-from-source.
- Concurrency tests that fire many votes at one face-off and assert totals equal the vote-record count.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

If a number can be recomputed from records, store the records as truth and treat the number as a view.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-006: Vote totals are derived, never incremented](../04-decisions/006-derived-vote-totals.md)

**Core systems**
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)
- [Real-time voting](../05-systems/voting.md)

**Incidents**
- [001: Dotted usernames corrupted face-off documents](001-dotted-usernames.md)
- [003: Duplicate votes under concurrent requests](003-duplicate-vote-race.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: database layer, models and schemas](../10-code/backend/database-layer.md)
- [Lambda: face-off win check](../10-code/lambdas/faceoff-win-check.md)
- [Route logic: voting, follows, blocks and comments](../10-code/routes/voting-and-social.md)

<!-- related:end -->
