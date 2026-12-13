# ADR-006: Vote totals are derived, never incremented

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-006: Vote totals are derived, never incremented
← [ADR-005: One-shot EventBridge schedules per face-off](005-eventbridge-one-shot-schedules.md)  ·  [ADR-007: Instagram Business Login as the creator identity layer](007-instagram-business-login-identity.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Voting integrity

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Source of truth and cache**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/006-derived-vote-totals/ataglanc-1-dark.svg">
  <img alt="Diagram: Votes collection: source of truth → Reconcile → Entry totals on the face-off: derived cache → Win check recoun" src="../../assets/pages/04-decisions/006-derived-vote-totals/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Early versions incremented `entry_details.<user>.total_votes` with `$inc`. In practice this drifted:
- **Retries** double-counted.
- **Vote switching** (moving a vote from entry A to entry B) needed a decrement and an increment that could be separated by a failure.
- **Concurrent requests** could overwrite each other ([incident 002](../08-incidents/002-stale-count-overwrite.md)).
- **Dotted usernames** corrupted the update path ([incident 001](../08-incidents/001-dotted-usernames.md)).

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

The **votes collection is the only source of truth**: one document per voter per face-off, enforced by a unique `(faceoff_id, voted_by)` index.

After every vote write, a **reconcile** step:
1. reads votes (newest first),
2. keeps one per voter,
3. rewrites all entry totals on the face-off.

The **win check recounts from raw votes** again before deciding, ignoring stored totals entirely.

Percentages are computed server-side with the **largest-remainder method**, so displayed percentages always sum to exactly 100.

## Semantics

- **Toggle**: voting for the same entry again removes the vote.
- **Switch**: voting for a different entry moves the vote.
- **Voting modes** determine whether app votes are accepted at all (Instagram-voting face-offs return 409 for app votes).

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Counts cannot drift; any bug self-corrects on the next vote.
- Re-running the win check is always safe.
- Totals are a cache that can be rebuilt on demand.

**Negative**
- **O(votes) work per vote write.** Fine at this scale.

## Revisit when

A single face-off sees tens of thousands of votes. The next step is an aggregation pipeline, or a counter rebuilt asynchronously with the votes collection still authoritative.

## Options considered

| Option | For | Against |
|---|---|---|
| Increment a counter per vote | Cheap writes | Counters can drift and lose updates ([incident 002](../08-incidents/002-stale-count-overwrite.md)) |
| Read-modify-write the whole counts object | Simple | Last writer wins under concurrency |
| **Votes are the truth; totals are rebuilt** | Always correct, self-healing | Reconcile reads all votes for the face-off on each vote |

## Revisit when

A hot face-off makes the recount too slow. Move to an asynchronous rebuild or an aggregated count, keeping the votes collection as the source of truth ([scaling](../07-infra-ops/scaling-and-cost.md)).

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System design](../01-architecture/system-design.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-002: MongoDB Atlas as the primary store](002-mongodb-atlas.md)

**Core systems**
- [Real-time voting](../05-systems/voting.md)

**Incidents**
- [001: Dotted usernames corrupted face-off documents](../08-incidents/001-dotted-usernames.md)
- [002: Vote counts overwritten from a stale copy](../08-incidents/002-stale-count-overwrite.md)
- [003: Duplicate votes under concurrent requests](../08-incidents/003-duplicate-vote-race.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)
- [Features](../09-product/features.md)

**Code reference**
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: database layer, models and schemas](../10-code/backend/database-layer.md)
- [Lambda: face-off win check](../10-code/lambdas/faceoff-win-check.md)

<!-- related:end -->
