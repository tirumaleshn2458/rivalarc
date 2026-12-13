# Engineering by the numbers

<!-- nav:start -->
[Home](../../README.md) › [00 Overview](README.md) › Engineering by the numbers
[Skills demonstrated](skills-demonstrated.md) →
<!-- nav:end -->

Measured directly from the in-scope source trees (comments and blank lines included; `node_modules`, build output, generated files and older or experimental folders excluded). These are counts, not estimates. The generated inventories under [code reference](../10-code/README.md) are the source for route, collection, index and dependency counts.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/lambda-instagram-python-fastapi-eventbridge-dark.svg">
  <img alt="Built with AWS Lambda, Instagram, Python, FastAPI, EventBridge" src="../../assets/stacks/lambda-instagram-python-fastapi-eventbridge-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Size by area (lines of code)**

```mermaid
%%{init: {"theme":"neutral"}}%%
xychart-beta
  title "Lines of code by area"
  x-axis ["Mobile app", "Backend API", "Lambdas", "Web", "TestOps"]
  y-axis "Lines" 0 --> 70000
  bar [67836, 36783, 16322, 5554, 5043]
```

## Size

| Component | What it is | Measured size |
|---|---|---|
| **Backend API** | FastAPI monolith | **36,783 lines** of Python across **156 files** (tests excluded; 2,200 lines of tests besides) |
| **Serverless functions** | 7 Lambda functions | **16,322 lines** of Python (media pipeline 9,108 · tournament and cycle engine 4,389 · win check 1,247 · account ops 805 · content generation 383 · notification replay 243 · attempt cleanup 147) |
| **Mobile app** | React Native (iOS + Android) | **67,548 lines** of JS/TS across **388 source files**, plus 288 lines of native Kotlin, Swift and Objective-C; 87 runtime and 21 development dependencies |
| **Web** | Marketing site, Instagram submission wizard, publish dashboard | **5,554 lines** across 11 static files |
| **TestOps** | Developer tool: FastAPI backend and React dashboard | **5,043 lines** across 42 files |
| **Total hand-written code** | | **≈ 133,700 lines** (backend and tests, Lambdas, mobile, web, TestOps); generated reports and the app's own audit documents are not counted |

## Surface area

| Measure | Count |
|---|---|
| HTTP routes in the API | **305** in 15 packages ([route index](../10-code/reference/route-index.md)) |
| MongoDB collections | **67** distinct, 44 with a shared handle ([collections and indexes](../10-code/reference/collections-and-indexes.md)) |
| Index declarations in code | **74** (47 unique, 7 time-to-live) |
| Environment variable names read | **146** ([environment variables](../10-code/reference/environment-variables.md)) |
| Automated test functions | **318**: 157 in the core backend suite (21 files), 40 beside the face-off and Instagram packages (6 files), 66 in Lambda folders (4 files), 55 in the mobile app (16 files) |
| Architecture decision records | **18** |
| Documented production and development incidents | **10** |
| Commits on the backend repository | **509**, Oct 2024 → Nov 2026 (busiest month: 148) |

## Systems that had to be built, not installed

Each of these is a real subsystem with its own failure modes. Most products ship one or two.

1. **Authentication**: email, Google, Apple and Instagram login; HS256 JWTs; rotating refresh tokens with reuse detection; per-device sessions; token blacklist.
2. **Voting engine**: unique-per-voter invariant, switch and withdraw semantics, derived totals, reconciliation, three voting modes.
3. **Scheduler**: one EventBridge schedule per deadline, upserted by name, idempotent handlers.
4. **Matching engine**: grouping, shuffling, no self-pairing, two-phase claims, deterministic ids, stale-claim recovery, carry-over.
5. **Win-check and rewards**: recount from source, tie and draw handling, ArcCoin formula, resumable notifications.
6. **Media pipeline**: FFmpeg transcoding, thumbnail and sprite generation, ML moderation with fail-closed semantics.
7. **Rendering pipeline**: headless Chromium plus a Pillow fallback producing carousels and leaderboards.
8. **Instagram integration**: Business Login, a second Facebook-login path, signed webhooks, DM state machine, resumable publisher with leases.
9. **Leaderboards**: computed offline, snapshotted, cached per worker, pushed to GitHub and Instagram.
10. **Notifications**: outbox pattern, push via OneSignal, replay Lambda, dedupe keys.
11. **Operator tooling**: the Instagram publish dashboard, cycle administration routes and the TestOps developer tool.
12. **Events and tournaments**: multi-round brackets built on the same face-off engine.
13. **Infra and delivery**: Docker, Compose profiles, nginx, Cloudflare, container-image Lambdas, deployment scripts.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why the numbers matter

Line counts aren't quality. What they show is **breadth with depth**: one engineer owning the data model, the API, the async infrastructure, the ML-adjacent media work, two external platform integrations, the mobile app, the web pages, a developer tool and the operations, then writing down the failures. The incident write-ups and decision records in this repository are the evidence that the system was understood, not just assembled: every one of them describes a bug that only appears when you operate the thing.

See [skills demonstrated](skills-demonstrated.md) for the capability map, and [engineering lessons](../09-product/engineering-lessons.md) for what it taught.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)

**Decisions**
- [ADR-001: One FastAPI monolith](../04-decisions/001-monolithic-fastapi.md)
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-018: Publish documentation, not source code](../04-decisions/018-docs-not-code.md)

**Infrastructure and operations**
- [Scaling and cost](../07-infra-ops/scaling-and-cost.md)
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)
- [Post-mortem](../09-product/post-mortem.md)

**Overview**
- [Skills demonstrated](skills-demonstrated.md)
- [Tech stack, and why](tech-stack.md)
- [Changelog](../../CHANGELOG.md)

<!-- related:end -->
