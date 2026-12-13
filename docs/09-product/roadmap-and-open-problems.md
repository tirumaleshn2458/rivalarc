# Roadmap and open problems

<!-- nav:start -->
[Home](../../README.md) › [09 Product](README.md) › Roadmap and open problems
← [Product spec](product-spec.md)  ·  [User flows and design](user-flows-and-design.md) →
<!-- nav:end -->

RivalArc is **parked**. This is the honest list of what would come next, why, and what is still unsolved. Items come from three sources: the product's open questions, gaps recorded in each system's own document, and bugs that were fixed with a known follow-up.

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Priority order**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/09-product/roadmap-and-open-problems/ataglanc-1-dark.svg">
  <img alt="Diagram: P0 security and compliance → P1 correctness and visibility → P2 capability and cost → P3 structure" src="../../assets/pages/09-product/roadmap-and-open-problems/ataglanc-1-light.svg" width="100%">
</picture>

## How to read the priorities

| Priority | Meaning |
|---|---|
| **P0** | Do before any public growth or any new contributor touches the system: security posture and compliance |
| **P1** | Do before scaling users: correctness, observability, data integrity |
| **P2** | Do when the product direction is settled: capability and cost |
| **P3** | Refactors that pay off only at larger scale |

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Open problems (product)

These are **not engineering problems**, and no amount of code settles them ([post-mortem](post-mortem.md)).
1. **Cold start.** A two-sided contest product needs creators and voters at the same moment, in one niche, without paid incentives. Weekly submission cycles with blind category matching and real-time fan voting solved matching, but not demand.
2. **Distribution.** Which single channel the product should be built around. Instagram is both the source of creators and the place their audience already lives, which makes leaving it for an in-app vote a hard ask.
3. **Core value.** What makes a face-off worth watching for a fan who doesn't know either creator.

## Engineering backlog

### P0: security and compliance
| Item | Why | Related |
|---|---|---|
| CI pipeline with **secret scanning** and dependency audit on every push | Nothing automated currently stops a credential or a vulnerable package landing | [ci-cd](../07-infra-ops/ci-cd.md) |
| **Secrets hygiene and rotation**: keep all secrets in a secrets store, remove defaults from code, rotate on a schedule | Reduces the blast radius of any single leak | [auth](../06-integrations-security/auth-security.md) |
| Wire the **security-headers** module as middleware; default session cookies to HTTPS-only in production | Browser-side protections are written but not active | [auth](../06-integrations-security/auth-security.md) |
| Confirm or build the Meta **data-deletion callback** | Required for apps using Meta login | [privacy](../06-integrations-security/privacy-data-handling.md) |
| **Log hygiene**: field-level redaction rules for request logs | Logs are retained and analysed, so what goes in matters | [observability](../07-infra-ops/observability.md) |
| Add a **user-facing data export** | Completes the access and deletion story | [privacy](../06-integrations-security/privacy-data-handling.md) |

### P1: correctness, integrity and visibility
| Item | Why | Related |
|---|---|---|
| **Idempotency key on leaderboard snapshots** (one per cycle) | A deliberate re-run still creates a duplicate ([incident 009](../08-incidents/009-duplicate-leaderboard-snapshots.md)) | [leaderboard](../05-systems/leaderboard.md) |
| **Attempt cap and terminal state** for notification replay | Replay has no attempt limit, so a permanent failure is retried forever | [notifications](../05-systems/notifications.md) |
| **Metrics and alerting**: latency percentiles, error rate, uptime paging | Failures are currently found by looking | [observability](../07-infra-ops/observability.md) |
| First-class **analytics events** instead of deriving everything from request logs | Funnels shouldn't depend on URL patterns | [analytics](../05-systems/analytics.md) |
| Move mobile tokens to the platform **Keychain or Keystore** | Refresh tokens are long-lived | [auth](../06-integrations-security/auth-security.md) |
| Migrate username references to an **immutable user id** | Usernames are foreign keys, so renames are risky | [schema](../02-data/database-schema.md) |
| Explicit **fail-closed** behaviour for the main API rate limiter | Events limiter already fails closed; the main one follows library defaults | [rate limiting](../06-integrations-security/rate-limiting-abuse.md) |

### P2: capability and cost
| Item | Why | Related |
|---|---|---|
| **Staging environment** with automated deploy and rollback | Releases are scripted but not rehearsed | [deployment](../07-infra-ops/deployment.md) |
| **Vote-farm detection** using device ids and voting patterns | Device ids are recorded but unused for scoring | [voting](../05-systems/voting.md) |
| **Time-decayed or windowed overall ranking** | Lifetime totals favour early winners | [leaderboard](../05-systems/leaderboard.md) |
| Cover **non-visual moderation** (text, audio, violence) | Only nudity is detected automatically | [moderation](../05-systems/moderation.md) |
| Retire **legacy v1 endpoints** and the unused socket layer | Duplicate routes inflate the surface area | [API reference](../03-api/api-reference.md) |

### P3: structure
| Item | Why | Related |
|---|---|---|
| **Split the media function** into compress, moderate and render | Independent scaling and failure | [scaling](../07-infra-ops/scaling-and-cost.md) |
| Aggregate vote totals without recounting per vote | Hot face-offs get expensive | [voting](../05-systems/voting.md) |
| Shard or archive completed face-offs | Collection growth | [scaling](../07-infra-ops/scaling-and-cost.md) |
| Revisit the cloud migration decision | Cost, if usage ever justified it | [ADR-013](../04-decisions/013-oracle-cloud-migration-on-hold.md) |

## What is deliberately *not* on the list

- **Rewriting in microservices.** The monolith is a recorded decision ([ADR-001](../04-decisions/001-monolithic-fastapi.md)) and nothing measured argues against it.
- **WebSockets.** Polling was chosen on purpose ([ADR-015](../04-decisions/015-polling-over-websockets.md)).
- **More features before the P0 list is done.**

## Parked product threads

- **Artist platform** (portfolios, then events, then matching): explored, not built.

## If revived: a first-week plan

1. Run the P0 list end to end; nothing else ships first.
2. Stand up metrics and alerting so the next decisions use data.
3. Pick one niche and one channel, then rebuild the growth experiment around them, not the feature set.
4. Only then spend engineering time on P1 and P2 items that the data supports.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-015: Poll for live counts instead of WebSockets](../04-decisions/015-polling-over-websockets.md)
- [ADR-018: Publish documentation, not source code](../04-decisions/018-docs-not-code.md)

**Core systems**
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Infrastructure and operations**
- [CI/CD](../07-infra-ops/ci-cd.md)
- [Scaling and cost](../07-infra-ops/scaling-and-cost.md)

**Product**
- [Engineering lessons](engineering-lessons.md)
- [Post-mortem](post-mortem.md)
- [Product evolution](product-evolution.md)

<!-- related:end -->
