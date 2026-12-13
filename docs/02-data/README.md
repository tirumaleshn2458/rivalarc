# Data

<!-- nav:start -->
[Home](../../README.md) › 02 Data
<!-- nav:end -->

# Data

The persistence layer: **67 MongoDB collections** and **74 index declarations**, plus Redis for short-lived state and object storage for media.

| Document | What it covers |
|---|---|
| [Database schema](database-schema.md) | Collections, key fields, indexes and the invariants they enforce, TTLs, relationships |

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/mongo-redis-dark.svg">
  <img alt="Built with MongoDB, Redis" src="../../assets/stacks/mongo-redis-light.svg" width="100%">
</picture>
</a>

## Read this section for

- **Why uniqueness lives in indexes.** One vote per voter, one notification per dedupe key, one active publish run per account: each is a unique index, not application code ([voting](../05-systems/voting.md), [notifications](../05-systems/notifications.md), [ADR-016](../04-decisions/016-resumable-publish-state-machine.md)).
- **Which fields are derived caches** (vote totals, leaderboard entries) and which are the source of truth ([ADR-006](../04-decisions/006-derived-vote-totals.md)).
- **How data expires.** TTL indexes on notifications, webhook events, direct-message sessions, locks and counters, and expiry on every Redis key ([caching](../05-systems/caching.md), [privacy](../06-integrations-security/privacy-data-handling.md)).
- **Why MongoDB** ([ADR-002](../04-decisions/002-mongodb-atlas.md)).
