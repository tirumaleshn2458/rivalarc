# ADR-002: MongoDB Atlas as the primary store

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-002: MongoDB Atlas as the primary store
← [ADR-001: One FastAPI monolith](001-monolithic-fastapi.md)  ·  [ADR-003: AWS Lambda for heavy and time-based work](003-lambda-for-async-work.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Data

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**What the database provides**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/002-mongodb-atlas/ataglanc-1-dark.svg">
  <img alt="Diagram: Document model → Face-off with nested entry details → Unique indexes → One vote per voter, one notification pe" src="../../assets/pages/04-decisions/002-mongodb-atlas/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Face-off shapes changed constantly: duo vs group, image vs video, app vs Instagram sources, tournaments, events, cycles. Each entry carries per-source metadata (where it came from, how it's voted, its moderation state). The product direction itself changed several times, and the data model had to follow.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision drivers

- **Schema flexibility** while the product was still being discovered.
- **Read shape.** The most frequent read is "give me a face-off with its entries", and it should be one lookup.
- **Operations.** No time to run or patch a database.
- **Integrity** must still be enforceable somewhere.

## Options

| Option | For | Against |
|---|---|---|
| **PostgreSQL** | Foreign keys, strong constraints, mature tooling | Frequent schema migrations during pivots; entry metadata is naturally nested; joins on the hottest read |
| **DynamoDB** | Serverless, pay-per-request | Access patterns must be known up front; weak ad-hoc querying for admin and analytics |
| **MongoDB Atlas** | Document model matches the data; flexible; managed; rich indexes; transactions | No foreign keys; integrity has to be built from indexes and code |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

**MongoDB Atlas**, with integrity rebuilt deliberately:
- **Unique and partial indexes as invariants** (one vote per voter per face-off; one active publish run per account; unique provider ids). There are **74 index declarations** in the in-scope backend, 47 of them unique.
- **TTL indexes** for expiring data (stories, direct messages, webhook events, handoff records).
- **Multi-document transactions**, with retry on `TransientTransactionError`, where a change must be atomic.
- **Guarded state transitions**: updates carry the expected current state, so a stale actor cannot move a record.

**67 collections** at the end.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- A face-off and its `entry_details` read in one document.
- Fast iteration: new fields needed no migrations.
- Zero database operations.

**Negative**
- **No foreign keys.** Using usernames as references became fragile; renames are risky. Immutable ids should have been used from day one.
- Embedding usernames as map keys caused a real bug ([incident 001](../08-incidents/001-dotted-usernames.md)).
- Some invariants exist only in application code, so every path must be audited.

## Revisit when

Reporting and analytics needs outgrow Mongo aggregations (a warehouse export would come first, not a database swap).

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-004: Moderation state moved from DynamoDB into MongoDB](004-dynamodb-to-mongodb-moderation.md)
- [ADR-006: Vote totals are derived, never incremented](006-derived-vote-totals.md)

**Core systems**
- [Real-time voting](../05-systems/voting.md)

**Incidents**
- [001: Dotted usernames corrupted face-off documents](../08-incidents/001-dotted-usernames.md)
- [003: Duplicate votes under concurrent requests](../08-incidents/003-duplicate-vote-race.md)

**Code reference**
- [Backend: database layer, models and schemas](../10-code/backend/database-layer.md)

**Overview**
- [Tech stack, and why](../00-overview/tech-stack.md)

<!-- related:end -->
