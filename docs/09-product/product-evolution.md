# Product evolution

<!-- nav:start -->
[Home](../../README.md) › [09 Product](README.md) › Product evolution
← [Post-mortem](post-mortem.md)  ·  [Product spec](product-spec.md) →
<!-- nav:end -->

This document tracks how the **product concept** changed and, more importantly, what each change required from the **system**. Dates are recorded only where the code or commit history supports them.

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
  subgraph SV1[" "]
    direction TB
    V1["<b>🥊 v1 · Direct challenges</b>"]
    V10["App-only voting"]
    V1 ~~~ V10
    V11["Relational basics"]
    V10 ~~~ V11
  end
  subgraph SV2[" "]
    direction TB
    V2["<b>🌐 v2 · Open platform</b>"]
    V20["Clans, events, tournaments"]
    V2 ~~~ V20
    V21["Stories and rewards"]
    V20 ~~~ V21
  end
  subgraph SV3[" "]
    direction TB
    V3["<b>🗓️ v3 · Weekly cycles</b>"]
    V30["Weekly submission cycles"]
    V3 ~~~ V30
    V31["Blind matching"]
    V30 ~~~ V31
    V32["Instagram identity"]
    V31 ~~~ V32
  end
  subgraph SV4[" "]
    direction TB
    V4["<b>📸 v4 · Instagram-native</b>"]
    V40["DM intake"]
    V4 ~~~ V40
    V41["Rendered carousels with polls"]
    V40 ~~~ V41
    V42["Result and leaderboard posts"]
    V41 ~~~ V42
  end
  subgraph SV5[" "]
    direction TB
    V5["<b>⏱️ v5 · Web-first test</b>"]
    V50["Round-based format"]
    V5 ~~~ V50
    V51["Timed reveal"]
    V50 ~~~ V51
  end
  subgraph SPK[" "]
    direction TB
    PK["<b>🧊 Now · Parked</b>"]
    PK0["Engineering documentation published"]
    PK ~~~ PK0
  end
  V1 ==> V2 ==> V3 ==> V4 ==> V5 ==> PK
  style SV1 fill:#dbeafe,stroke:#2563eb,stroke-width:3px,color:#111827
  style V1 fill:#2563eb,stroke:#2563eb,color:#ffffff,stroke-width:0px
  style V10 fill:#ffffff,stroke:#2563eb,stroke-width:2px,color:#111827
  style V11 fill:#ffffff,stroke:#2563eb,stroke-width:2px,color:#111827
  style SV2 fill:#d1fae5,stroke:#059669,stroke-width:3px,color:#111827
  style V2 fill:#059669,stroke:#059669,color:#ffffff,stroke-width:0px
  style V20 fill:#ffffff,stroke:#059669,stroke-width:2px,color:#111827
  style V21 fill:#ffffff,stroke:#059669,stroke-width:2px,color:#111827
  style SV3 fill:#fef3c7,stroke:#d97706,stroke-width:3px,color:#111827
  style V3 fill:#d97706,stroke:#d97706,color:#ffffff,stroke-width:0px
  style V30 fill:#ffffff,stroke:#d97706,stroke-width:2px,color:#111827
  style V31 fill:#ffffff,stroke:#d97706,stroke-width:2px,color:#111827
  style V32 fill:#ffffff,stroke:#d97706,stroke-width:2px,color:#111827
  style SV4 fill:#fee2e2,stroke:#dc2626,stroke-width:3px,color:#111827
  style V4 fill:#dc2626,stroke:#dc2626,color:#ffffff,stroke-width:0px
  style V40 fill:#ffffff,stroke:#dc2626,stroke-width:2px,color:#111827
  style V41 fill:#ffffff,stroke:#dc2626,stroke-width:2px,color:#111827
  style V42 fill:#ffffff,stroke:#dc2626,stroke-width:2px,color:#111827
  style SV5 fill:#ede9fe,stroke:#7c3aed,stroke-width:3px,color:#111827
  style V5 fill:#7c3aed,stroke:#7c3aed,color:#ffffff,stroke-width:0px
  style V50 fill:#ffffff,stroke:#7c3aed,stroke-width:2px,color:#111827
  style V51 fill:#ffffff,stroke:#7c3aed,stroke-width:2px,color:#111827
  style SPK fill:#e2e8f0,stroke:#475569,stroke-width:3px,color:#111827
  style PK fill:#475569,stroke:#475569,color:#ffffff,stroke-width:0px
  style PK0 fill:#ffffff,stroke:#475569,stroke-width:2px,color:#111827
```

## Version by version

| Version | Product change | Engineering it required | Where it lives now |
|---|---|---|---|
| **v1 Direct challenges** | A creator picks or invites an opponent; fans vote in the app | Face-off model, vote write path, JWT auth, media upload and compression, notifications | [voting](../05-systems/voting.md), [media pipeline](../05-systems/media-pipeline.md), [auth](../06-integrations-security/auth-security.md) |
| **v2 Open platform** | Clans, events and tournaments, stories, direct messages, ArcCoins rewards, search | Bracket engine with round locks and reconcile, outbox notifications, TTL-based expiry, reward bookkeeping, moderation moved to MongoDB | [tournaments](../05-systems/tournaments.md), [notifications](../05-systems/notifications.md), [ADR-004](../04-decisions/004-dynamodb-to-mongodb-moderation.md) |
| **v3 Weekly cycles and blind matching** | Submit once per category per cycle and be matched without choosing | Matching engine, uniqueness constraints, scheduled cycle processing, Instagram Business Login with separate creator accounts | [submission cycles](../05-systems/submission-cycles.md), [ADR-014](../04-decisions/014-weekly-cycles-blind-matching.md), [ADR-007](../04-decisions/007-instagram-business-login-identity.md), [ADR-008](../04-decisions/008-creator-accounts-separate.md) |
| **v4 Instagram-native** | Entry by direct message; face-offs as rendered carousels with native polls; results and leaderboards posted automatically | Webhook intake with store-then-process, conversation state machine, rendering pipeline, resumable publish state machine, per-lane API metering, two Meta auth paths | [DM intake](../05-systems/dm-entry-intake.md), [rendering](../05-systems/rendering-pipeline.md), [ADR-016](../04-decisions/016-resumable-publish-state-machine.md), [ADR-017](../04-decisions/017-store-then-process-webhooks.md), [ADR-010](../04-decisions/010-two-meta-auth-paths.md) |
| **v5 Web-first format test** | A round-based format with results revealed after a timer, usable without an app install | Static web surfaces, JSON feeds committed by the tournament function, one-time login handoff | [web](../05-systems/web-and-marketing.md) |

## How the system absorbed each change

- **The data model stayed stable.** The face-off, entry, vote and user collections carried every version; changes were additive fields and new collections, not rewrites ([database schema](../02-data/database-schema.md)).
- **Features were added as modules**, not services. The monolith's module boundaries made new areas (events, Instagram publishing, tournaments) additive ([ADR-001](../04-decisions/001-monolithic-fastapi.md)).
- **New asynchronous work reused the same pattern**: a job record, an idempotency key, a conditional claim, a scheduled or event trigger, and a notification with a dedupe key ([engineering lessons](engineering-lessons.md)).
- **Decisions moved from request time to schedule time**, which is what made weekly cycles and result posting cheap ([scheduling](../05-systems/scheduling-and-win-check.md)).
- **Security and privacy rules tightened as surface grew**: minimal Instagram scopes, separate creator accounts, safe deletion ([ADR-009](../04-decisions/009-minimal-instagram-scopes.md), [privacy](../06-integrations-security/privacy-data-handling.md)).

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> The constant across all versions

Every version changed *what was voted on and how entries arrived*. None changed the core dependency: a contest needs creators and voters at the same time. That is the single product reason the system did not reach organic demand ([post-mortem](post-mortem.md)).

## Dates

The commit history supports the broad timeline in the [changelog](../../CHANGELOG.md): repository start in October 2024, weekly cycles and Instagram identity through mid 2026, the busiest month October 2026, last commits in November 2026.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-014: Weekly submission cycles with blind category matching](../04-decisions/014-weekly-cycles-blind-matching.md)

**Core systems**
- [Weekly submission cycles and blind matching](../05-systems/submission-cycles.md)

**Product**
- [Features](features.md)
- [Post-mortem](post-mortem.md)
- [Product spec](product-spec.md)
- [Roadmap and open problems](roadmap-and-open-problems.md)
- [User flows and design](user-flows-and-design.md)

**Overview**
- [Changelog](../../CHANGELOG.md)

<!-- related:end -->
