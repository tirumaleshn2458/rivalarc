# Post-mortem

<!-- nav:start -->
[Home](../../README.md) › [09 Product](README.md) › Post-mortem
← [Engineering lessons](engineering-lessons.md)  ·  [Product evolution](product-evolution.md) →
<!-- nav:end -->

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**The cold-start loop**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/09-product/post-mortem/ataglanc-1-dark.svg">
  <img alt="Diagram: Creators need an audience → Audience needs creators worth watching" src="../../assets/pages/09-product/post-mortem/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

RivalArc was built as a complete, production-grade system: iOS and Android apps, a FastAPI backend, a serverless processing layer, automated moderation, an Instagram integration, an Instagram publish dashboard, and a competition-events feature. It did not find organic demand, and the project is parked.

The reason is **one product problem, not an engineering one: a two-sided cold start**. A contest product needs creators and voters at the same moment, and neither side has a reason to arrive first. The engineering held up. What follows separates the two clearly, then records what the build produced.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> The product problem: a two-sided cold start

| Side | What it needs | Why it didn't compound |
|---|---|---|
| **Creators (supply)** | A reason to submit before there is an audience | Without voters, a face-off has little to win |
| **Voters (demand)** | Face-offs worth watching, from creators they know | Without recognisable creators, a face-off has little to watch |
Each side's value depends on the other. Every format change attacked a different friction in that loop (coordination between creators, matching, distribution, install friction), but none removed the dependency itself ([product evolution](product-evolution.md)). No amount of additional engineering would have changed that, and the system's measured stability and correctness are evidence the failure was not technical.

## The engineering outcome

The system was designed to be correct under concurrency, failure and retries, and each of those properties is documented with its mechanism:

| Property | How it was achieved | Document |
|---|---|---|
| Exactly one vote per voter, even under races | Unique index plus recount from raw votes, with totals treated as a derived cache | [voting](../05-systems/voting.md), [incident 003](../08-incidents/003-duplicate-vote-race.md) |
| Unsafe media never public, errors never mistaken for approval | Three-outcome moderation, ordering guarantees | [moderation](../05-systems/moderation.md), [ADR-011](../04-decisions/011-fail-closed-moderation.md) |
| A public post is never duplicated | Resumable state machine with leases and recovery after uncertain publishes | [ADR-016](../04-decisions/016-resumable-publish-state-machine.md) |
| Results reproducible | Decisions recomputed from source records by scheduled jobs | [scheduling](../05-systems/scheduling-and-win-check.md) |
| Notifications neither lost nor duplicated | Dedupe-keyed writes with an outbox fallback | [notifications](../05-systems/notifications.md) |
| Sessions resistant to token theft | Rotating refresh tokens with replay detection | [auth](../06-integrations-security/auth-security.md) |
| Deletion that respects other users | Anonymise finished contests rather than erase shared history | [privacy](../06-integrations-security/privacy-data-handling.md) |
| Overload contained | Configurable limits, fail-closed limiter on the anonymous surface | [rate limiting](../06-integrations-security/rate-limiting-abuse.md) |
The scale of what was built is measured in [engineering by the numbers](../00-overview/engineering-by-the-numbers.md).

## What the build proved technically

1. **A monolith plus serverless workers is enough** for this problem shape. Request-path work stayed in one deployable; heavy, time-based and failure-prone work moved to functions ([ADR-001](../04-decisions/001-monolithic-fastapi.md), [ADR-003](../04-decisions/003-lambda-for-async-work.md)).
2. **Idempotency is a design input, not a patch.** Every asynchronous path got a key, a terminal state and a safe retry ([engineering lessons](engineering-lessons.md)).
3. **Time-based behaviour belongs in schedules and sweeps**, with a reconcile pass as a safety net ([ADR-005](../04-decisions/005-eventbridge-one-shot-schedules.md), [tournaments](../05-systems/tournaments.md)).
4. **Derived data needs a source of truth and a rebuild path** ([ADR-006](../04-decisions/006-derived-vote-totals.md)).
5. **External platforms are a dependency to be designed around**, including their permissions, quotas and failure modes ([Meta integration](../06-integrations-security/meta-instagram-integration.md)).
6. **Observability and security must be built in early.** Gaps found late, such as missing alerting and secret scanning, are recorded in the [roadmap](roadmap-and-open-problems.md).

## What would change on the next product

These are engineering consequences of the cold-start lesson, not a story:
- **Build the smallest end-to-end loop first** and put the heavy infrastructure behind it only when usage justifies it. The architecture is reusable; its cost, at near-zero usage, was not ([scaling and cost](../07-infra-ops/scaling-and-cost.md), [ADR-013](../04-decisions/013-oracle-cloud-migration-on-hold.md)).
- **Choose portable primitives early** where migration cost matters.
- **Instrument the core loop from day one**, with first-class events, so product questions are answered with data rather than inferred from request logs ([analytics](../05-systems/analytics.md)).
- **Define the demand signal that justifies the next phase of engineering** before building it.

## What carries forward

The reusable parts are the patterns, not the product: idempotent job design, three-outcome safety checks, resumable workflows, a snapshot-and-publish pipeline, token rotation with replay detection, safe account deletion, and a documented approach to incidents and decisions. The [skills map](../00-overview/skills-demonstrated.md) ties each to its evidence.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-013: Oracle Cloud migration started, then put on hold](../04-decisions/013-oracle-cloud-migration-on-hold.md)
- [ADR-014: Weekly submission cycles with blind category matching](../04-decisions/014-weekly-cycles-blind-matching.md)
- [ADR-018: Publish documentation, not source code](../04-decisions/018-docs-not-code.md)

**Infrastructure and operations**
- [Scaling and cost](../07-infra-ops/scaling-and-cost.md)

**Product**
- [Engineering lessons](engineering-lessons.md)
- [Product evolution](product-evolution.md)
- [Product spec](product-spec.md)
- [Roadmap and open problems](roadmap-and-open-problems.md)

**Overview**
- [Engineering by the numbers](../00-overview/engineering-by-the-numbers.md)
- [Changelog](../../CHANGELOG.md)

<!-- related:end -->
