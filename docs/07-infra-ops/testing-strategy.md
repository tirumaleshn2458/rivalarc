# Testing strategy

<!-- nav:start -->
[Home](../../README.md) › [07 Infrastructure and operations](README.md) › Testing strategy
← [Scaling and cost](scaling-and-cost.md)
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-lambda-redis-jest-dark.svg">
  <img alt="Built with Instagram, AWS Lambda, Redis, Jest" src="../../assets/stacks/instagram-lambda-redis-jest-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Test layers**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/07-infra-ops/testing-strategy/ataglanc-1-dark.svg">
  <img alt="Diagram: Unit and logic tests → Config and deployment contract tests → Service tests: voting, notifications → Lambda sc" src="../../assets/pages/07-infra-ops/testing-strategy/ataglanc-1-light.svg" width="100%">
</picture>

## Philosophy

Tests are the project's **memory of what broke**. Roughly half of the suite is named after a specific production or development bug, so each failure stays checked forever ([engineering lessons](../09-product/engineering-lessons.md)). The other half guards the edges people forget: contracts, configuration and deploy invariants.

## Size

- **files and 157 test functions** in the core backend suite, plus 40 tests beside the face-off and Instagram packages.
- **318 test functions** across the in-scope code: 197 backend, 66 Lambda-side and 55 in the mobile app ([by the numbers](../00-overview/engineering-by-the-numbers.md)).
- The largest files cover **leaderboard ranking** (about 48 tests between logic and sample data), **cycle format and lifecycle** behaviour, and **face-off flow regressions**.

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> What is tested, by kind

### 1. Regression suites named after real bugs
| Area | Protects against |
|---|---|
| Face-off flow regressions | State-transition and creation bugs in the core flow |
| Instagram auth and web OAuth regressions | Login, handoff and state handling failures ([incident 005](../08-incidents/005-instagram-app-id-config.md)) |
| Creator credentials regressions | Identity and token handling for creator accounts ([ADR-008](../04-decisions/008-creator-accounts-separate.md)) |
| Notification system regressions | Delivery and dedupe failures ([incident 010](../08-incidents/010-lost-result-notifications.md)) |
| Cycle entry lifecycle, window, sessions, categories | Submission windows, eligibility, review mode ([submission cycles](../05-systems/submission-cycles.md)) |
| Cycle format regressions | The largest regression file in the cycle suite |

### 2. Contract tests
| Contract | Examples of what it pins |
|---|---|
| **API and routes** | Event v2 routes exist; their response shape; pagination normalises timestamp types; **no duplicate method + path across routers**; the default server mode is production; the refresh response contains a revoked-reason |
| **Deployment** | Supported modes, a process-only health route, stdout logging never opens an empty file path, production logging is file-backed, container health probe every ten minutes |
| **Configuration layout** | Config files are valid, **no secret defaults**, the backend reads only the repository `.env`, `.env` survives an update, review mode is explicit and defaults to automatic |

### 3. Pure-logic tests
Ranking, rank-change trends, captions, Instagram face-off pure functions, category-to-media rules and mail-provider selection run with no database or network. Pure logic was deliberately kept separable from I/O to make this possible ([leaderboard](../05-systems/leaderboard.md)).

### 4. Pipeline tests
DM intake state machine and credentials ([DM intake](../05-systems/dm-entry-intake.md), [incident 008](../08-incidents/008-dm-session-inheritance.md)), webhook hardening (signatures, duplicates; [ADR-017](../04-decisions/017-store-then-process-webhooks.md)), Instagram publishing, Instagram account handling, and web sign-in options.

### 5. Lambda-side tests
Voting modes in the win check; tournament data generation and **round completion with votes**; leaderboard publishing; direct Instagram face-off runs. These are scripts that build data and invoke handlers, closer to integration checks than unit tests.

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> Techniques beyond unit tests

- **Shadow mode.** DM intake ran in shadow (record, never reply) against real traffic before it replied to anyone.
- **Dry-run mode.** Instagram publishing has a dry-run configuration, so the whole pipeline can run without posting ([ADR-016](../04-decisions/016-resumable-publish-state-machine.md)).
- **Dummy data.** Leaderboard posts can render with sample data, so layout can be verified without real creators ([rendering](../05-systems/rendering-pipeline.md)).
- **Test database mode.** `local_testing` points at a separate test database and local Redis, so tests never touch production data ([deployment](deployment.md)).
- **Test-data generators** that build a tournament, create face-offs, then complete a round with votes, exercising the bracket engine end to end ([tournaments](../05-systems/tournaments.md)).

## Principles

1. **Every production bug becomes a named test.**
2. **Keep pure logic pure**, so it can be tested without infrastructure.
3. **Contract-test the edges**: route paths the apps depend on, deploy invariants, configuration shape.
4. **Prefer a real failure mode over a coverage number.**
5. **Test the recovery path**, not just the happy path ([incident 007](../08-incidents/007-stuck-job-trackers.md), [incident 010](../08-incidents/010-lost-result-notifications.md)).

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Gaps

| Gap | Consequence |
|---|---|
| No load testing | Capacity limits are estimated, not measured ([scaling](scaling-and-cost.md)) |
| Thin mobile UI tests | Jest is configured; regressions like [incident 004](../08-incidents/004-faceoff-viewer-freeze.md) were found by hand |
| Lambdas not in an automated gate | Verified by crafted-event invocations |
| No chaos or fault-injection suite | Crash-between-commit-and-notify (incident 010) is covered by reasoning and targeted tests, not systematic fault injection |
| Nothing runs automatically | Depends on [CI](ci-cd.md), which doesn't exist |

## What I would add next

A fault-injection harness that kills handlers at every step boundary, a concurrent-vote stress test asserting the one-voter-one-vote invariant, and a smoke suite runnable against staging.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Content moderation](../05-systems/moderation.md)
- [Real-time voting](../05-systems/voting.md)

**Infrastructure and operations**
- [CI/CD](ci-cd.md)
- [Deployment and rollback](deployment.md)

**Incidents**
- [003: Duplicate votes under concurrent requests](../08-incidents/003-duplicate-vote-race.md)
- [004: ~750 ms UI freeze opening the face-off viewer](../08-incidents/004-faceoff-viewer-freeze.md)
- [005: Wrong-length Instagram app id broke OAuth](../08-incidents/005-instagram-app-id-config.md)
- [006: Undecodable videos passed moderation (fail-open)](../08-incidents/006-moderation-fail-open.md)
- [008: A new DM inherited a finished session's category](../08-incidents/008-dm-session-inheritance.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Backend: test suite (pytest)](../10-code/backend/tests.md)
- [Mobile: build configuration, scripts, patches and tests](../10-code/mobile/build-release-tests.md)
- [Mobile project: engineering tooling and generated audit documents](../10-code/mobile/engineering-tooling-and-audits.md)
- [TestOps: backend (internal admin API)](../10-code/testops/backend.md)
- [TestOps: frontend and configuration](../10-code/testops/frontend-and-config.md)

**Overview**
- [Engineering by the numbers](../00-overview/engineering-by-the-numbers.md)

<!-- related:end -->
