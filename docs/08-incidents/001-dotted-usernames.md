# 001: Dotted usernames corrupted face-off documents

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 001: Dotted usernames corrupted face-off documents
[002: Vote counts overwritten from a stale copy](002-stale-count-overwrite.md) →
<!-- nav:end -->

| | |
|---|---|
| **Category** | Data modelling · MongoDB update semantics |
| **Severity** | High: silent data corruption on live documents |
| **Area** | Voting, face-off documents |
| **Status** | Fixed; rule adopted project-wide |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**What went wrong**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/001-dotted-usernames/ataglanc-1-dark.svg">
  <img alt="Diagram: Username contains a dot → Update path built from the name → Database reads dot as path separator → Data writte" src="../../assets/pages/08-incidents/001-dotted-usernames/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

A face-off stores per-entrant data in an `entry_details` map keyed by **username**. Vote updates addressed those keys with dotted update paths. When a username itself contained a dot, MongoDB interpreted the dot as a path separator and wrote data into the wrong place instead of failing.

## Impact

Vote data for entrants whose usernames contained a dot was written under the wrong keys, so their counts were wrong and could corrupt the face-off's entry map. The effect was confined to dotted usernames.

## Symptoms

- Votes for some entrants appeared to vanish; totals did not match the votes collection.
- Face-off documents contained unexpected nested sub-objects that no schema described.
- Only users with a `.` in their handle were affected, which is why it wasn't caught by ordinary testing with handles like `alex` or `sam_22`.

## Root cause

MongoDB update operators address nested fields with dotted paths. An increment written with the username interpolated into the path (entry map, then username, then vote counter) is fine for `alex`, but for `john.doe` the path gains an extra level and reads as if the entry were `john` with a nested field `doe`. MongoDB does not know where the key ends and the path begins, so it **creates** `entry_details.john` as a new sub-document containing `doe`, and increments a counter nobody reads. The real entrant's counter never moves.

There was no error, because creating missing intermediate documents is exactly what `$inc` is specified to do.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

- The write succeeds, so no exception, no log line, no failed request.
- The corruption looks like a *vote counting* bug, not a *key naming* bug.
- Usernames with dots are a minority, so the failure rate was low and uneven.

It surfaced by comparing stored totals against the votes collection (the source of truth) and noticing mismatches that correlated with username shape.

## Fix

1. Stopped constructing update paths from user-controlled strings. Updates address the key **by name** using aggregation-pipeline update operators (`$setField` / `$getField`), which treat the key as data, not as a path.
2. Moved vote totals to a **derive-and-rewrite** model: recompute totals from the votes collection and rewrite the `entry_details` object, so even a corrupted document heals on the next reconcile ([ADR-006](../04-decisions/006-derived-vote-totals.md)).
3. Wrote a repair routine that finds face-offs with stray sub-documents and rebuilds them from source votes.

## Prevention

- **Rule: user-controlled strings are never part of a document key path.**
- Regression tests that use handles with dots, dashes and underscores for every code path that touches `entry_details`.
- Design note carried into the [schema doc](../02-data/database-schema.md): references between documents should use immutable ids, not mutable, user-chosen names. (Using usernames as keys remains a known weakness; see the [roadmap](../09-product/roadmap-and-open-problems.md).)

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

Databases that auto-create structure will happily turn a data problem into a schema problem. Treat anything a user can type as hostile to your path syntax.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-002: MongoDB Atlas as the primary store](../04-decisions/002-mongodb-atlas.md)
- [ADR-006: Vote totals are derived, never incremented](../04-decisions/006-derived-vote-totals.md)

**Core systems**
- [Real-time voting](../05-systems/voting.md)

**Incidents**
- [002: Vote counts overwritten from a stale copy](002-stale-count-overwrite.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)

<!-- related:end -->
