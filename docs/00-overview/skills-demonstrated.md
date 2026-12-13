# Skills demonstrated

<!-- nav:start -->
[Home](../../README.md) › [00 Overview](README.md) › Skills demonstrated
← [Engineering by the numbers](engineering-by-the-numbers.md)  ·  [Tech stack, and why](tech-stack.md) →
<!-- nav:end -->

What building and operating RivalArc required, with the document that shows each one. Nothing here is claimed without a write-up behind it.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-mongo-lambda-s3-redis-dark.svg">
  <img alt="Built with Instagram, MongoDB, AWS Lambda, Amazon S3, Redis" src="../../assets/stacks/instagram-mongo-lambda-s3-redis-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Capability map**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/00-overview/skills-demonstrated/ataglanc-1-dark.svg">
  <img alt="Diagram: Backend and APIs → Systems docs → Distributed systems and async work → ADRs and incidents" src="../../assets/pages/00-overview/skills-demonstrated/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Backend and API engineering

| Capability | Evidence |
|---|---|
| Designing and operating a **305-route API** with auth, rate limiting, validation and versioning | [API reference](../03-api/api-reference.md) · [ADR-001](../04-decisions/001-monolithic-fastapi.md) |
| **Data modelling** for a changing product, 67 collections, 74 indexes as invariants | [Database schema](../02-data/database-schema.md) · [ADR-002](../04-decisions/002-mongodb-atlas.md) |
| **Concurrency correctness**: unique constraints, derived totals, guarded transitions, transaction retries | [Voting](../05-systems/voting.md) · [Incidents 002, 003](../08-incidents/README.md) |
| **Caching**: Redis sessions and blacklists, per-worker snapshot caches | [Caching](../05-systems/caching.md) |

## Distributed systems and reliability

| Capability | Evidence |
|---|---|
| **Idempotent, resumable, leased workflows** that survive timeouts and retries | [ADR-016](../04-decisions/016-resumable-publish-state-machine.md) |
| **Exact-time scheduling** at scale without polling | [ADR-005](../04-decisions/005-eventbridge-one-shot-schedules.md) · [Scheduling](../05-systems/scheduling-and-win-check.md) |
| **Outbox and replay** for crash-safe notifications | [Notifications](../05-systems/notifications.md) · [Incident 010](../08-incidents/010-lost-result-notifications.md) |
| **Webhook ingestion** that is duplicate-safe, signed and replayable | [ADR-017](../04-decisions/017-store-then-process-webhooks.md) |
| **Matching algorithm** with atomic claims and recovery | [Submission cycles](../05-systems/submission-cycles.md) |

## Cloud, infrastructure and operations

| Capability | Evidence |
|---|---|
| **Serverless architecture** on Lambda container images with FFmpeg and Chromium | [ADR-003](../04-decisions/003-lambda-for-async-work.md) · [Media pipeline](../05-systems/media-pipeline.md) |
| **Containers, Compose profiles, nginx, Cloudflare**, scripted deploy and rollback | [Deployment](../07-infra-ops/deployment.md) · [ADR-012](../04-decisions/012-single-docker-host.md) |
| **Cost engineering** and an honest hosting trade-off analysis | [ADR-013](../04-decisions/013-oracle-cloud-migration-on-hold.md) · [Scaling and cost](../07-infra-ops/scaling-and-cost.md) |
| **Observability** and logging design | [Observability](../07-infra-ops/observability.md) |

## <img src="../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and trust & safety

| Capability | Evidence |
|---|---|
| **Token security**: short-lived access, rotating refresh with reuse detection, per-device sessions | [Auth and security](../06-integrations-security/auth-security.md) |
| **Account-linking threat modelling** | [ADR-008](../04-decisions/008-creator-accounts-separate.md) |
| **Fail-closed content moderation** with ML in the loop | [ADR-011](../04-decisions/011-fail-closed-moderation.md) · [Incident 006](../08-incidents/006-moderation-fail-open.md) |
| **Rate limiting and abuse resistance** | [Rate limiting](../06-integrations-security/rate-limiting-abuse.md) |
| **Privacy and data handling**, retention, deletion | [Privacy](../06-integrations-security/privacy-data-handling.md) |
| **Honest security gaps**, documented rather than hidden | [Roadmap](../09-product/roadmap-and-open-problems.md) |

## Platform integration

| Capability | Evidence |
|---|---|
| **Meta / Instagram Graph API** end to end: Business Login, webhooks, DM state machine, publishing, polls, **App Review** | [Meta integration](../06-integrations-security/meta-instagram-integration.md) · [ADR-007](../04-decisions/007-instagram-business-login-identity.md), [009](../04-decisions/009-minimal-instagram-scopes.md), [010](../04-decisions/010-two-meta-auth-paths.md) |

## Mobile, web and product

| Capability | Evidence |
|---|---|
| **React Native** app at ~65: navigation, server state, auth refresh, performance work | [Mobile app](../05-systems/mobile-app.md) · [Incident 004](../08-incidents/004-faceoff-viewer-freeze.md) |
| **Operator tooling and usage data** | [Admin tooling](../05-systems/admin-tooling.md) · [Analytics](../05-systems/analytics.md) |
| **Rendering pipeline** (HTML/CSS → image/video) | [Rendering](../05-systems/rendering-pipeline.md) |
| **Product thinking**: mechanic design, pivots, and an honest post-mortem | [Product evolution](../09-product/product-evolution.md) · [Post-mortem](../09-product/post-mortem.md) |

## Engineering judgement

Visible in the **18 decision records** (each lists options and costs), the **10 incident write-ups** (each ends in a prevention rule), and [engineering lessons](../09-product/engineering-lessons.md). The ability to say what you'd do differently is part of the evidence.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-018: Publish documentation, not source code](../04-decisions/018-docs-not-code.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Overview**
- [Engineering by the numbers](engineering-by-the-numbers.md)
- [Tech stack, and why](tech-stack.md)

<!-- related:end -->
