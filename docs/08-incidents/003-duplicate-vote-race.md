# 003: Duplicate votes under concurrent requests

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 003: Duplicate votes under concurrent requests
← [002: Vote counts overwritten from a stale copy](002-stale-count-overwrite.md)  ·  [004: ~750 ms UI freeze opening the face-off viewer](004-faceoff-viewer-freeze.md) →
<!-- nav:end -->

| | |
|---|---|
| **Category** | Concurrency · invariants |
| **Severity** | High: breaks the core promise (one voter, one vote) |
| **Area** | Voting |
| **Status** | Fixed with a database constraint |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Check-then-insert race**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/003-duplicate-vote-race/ataglanc-1-dark.svg">
  <img alt="Diagram: Request A: no vote found → A inserts → Request B: no vote found → B inserts" src="../../assets/pages/08-incidents/003-duplicate-vote-race/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

A double-tap, a client retry after a slow network, or two devices voting at the same instant could create **two vote records** for one voter on one face-off.

## Impact

A voter could end up counted twice on one face-off, which skews totals and results by one vote per occurrence.

## Symptoms

- Two vote records for the same voter and face-off.
- Totals one higher than the number of distinct voters.

## Root cause

The vote path was "check, then insert": it looked up whether the voter already had a vote on the face-off and, if not, inserted one with a plain insert.

Two requests can both run `checkVote`, both see nothing, and both insert. Application-level checks cannot be atomic across processes. And the API runs **two worker processes** behind gunicorn, so this was a realistic interleaving, not a theoretical one.

## Detection

Reconciliation found face-offs whose vote count exceeded the number of distinct voters.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

Every request was correct when run alone. The defect needs two requests interleaved across the two worker processes, so single-user testing never shows it and a double-tap on a slow connection can.

## Fix

- Added a **unique compound index on `(faceoff_id, voted_by)`**. The database now refuses the second insert.
- The vote logic treats a duplicate-key error as "vote already exists" and proceeds to the correct toggle or switch behaviour instead of surfacing an error.
- `insertVote` is now a single **upsert** keyed on `(faceoff_id, voted_by)`, so even the write itself is idempotent per voter.
- A cleanup pass removed historical duplicates before the index could be built.

## Prevention

- **Principle: enforce invariants in the database.** Application checks are an optimisation and a nicer error message; the constraint is the guarantee. This is [system design principle 2](../01-architecture/system-design.md) and part of why the project has [79 index definitions](../00-overview/engineering-by-the-numbers.md).
- Tests that fire the same vote concurrently and assert exactly one record.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

If a rule must never be broken, encode it somewhere that cannot be raced.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System design](../01-architecture/system-design.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-002: MongoDB Atlas as the primary store](../04-decisions/002-mongodb-atlas.md)
- [ADR-006: Vote totals are derived, never incremented](../04-decisions/006-derived-vote-totals.md)

**Core systems**
- [Real-time voting](../05-systems/voting.md)

**Infrastructure and operations**
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Incidents**
- [002: Vote counts overwritten from a stale copy](002-stale-count-overwrite.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: database layer, models and schemas](../10-code/backend/database-layer.md)
- [Lambda: face-off win check](../10-code/lambdas/faceoff-win-check.md)
- [Route logic: voting, follows, blocks and comments](../10-code/routes/voting-and-social.md)

<!-- related:end -->
