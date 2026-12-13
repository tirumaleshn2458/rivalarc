# ADR-013: Oracle Cloud migration started, then put on hold

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-013: Oracle Cloud migration started, then put on hold
← [ADR-012: A single Docker host behind nginx and Cloudflare](012-single-docker-host.md)  ·  [ADR-014: Weekly submission cycles with blind category matching](014-weekly-cycles-blind-matching.md) →
<!-- nav:end -->

**Status:** On hold (decision dated 13 Oct 2026) · **Area:** Hosting, cost

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Why the migration stalled**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/013-oracle-cloud-migration-on-hold/ataglanc-1-dark.svg">
  <img alt="Diagram: Move only the API host → Small saving: serverless layer stays on AWS → Move everything → Rewrite scheduling, c" src="../../assets/pages/04-decisions/013-oracle-cloud-migration-on-hold/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

With almost no users, AWS was still billing roughly **$100–130 per month**. The goal was to bring hosting cost close to zero.

## Plan

An **Oracle Cloud Always Free ARM instance** (4 OCPU / 24 GB) was provisioned as the migration target for the API host. AWS stayed up until cutover so the move was reversible.

## What changed

The Instagram face-off publishing system had been built **AWS-native**: Lambda, EventBridge Scheduler, S3, CloudFront. That changed the maths:
- Moving **only the API host** saved little, because the serverless layer would still be on AWS, so most of the bill would stay.
- Moving **everything** meant rewriting scheduling (EventBridge), compute (Lambda container images), storage and CDN, a project of its own.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

**Put the migration on hold** rather than do a half-move.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

- Cost stayed where it was.
- The migration target remained available.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Lessons

1. **Decide hosting before building deeply on one provider's serverless primitives.** Portability is cheapest at the start.
2. **Size infrastructure to actual traffic**, not expected traffic.
3. Cost optimisation of a product with no demand is the wrong lever; demand was the real problem ([post-mortem](../09-product/post-mortem.md)).

## Options considered

| Option | Saves | Costs |
|---|---|---|
| Stay as is | Nothing | The fixed monthly bill continues |
| Move only the API host to the free-tier instance | A portion of the bill | Still pay for the serverless and storage layer; adds a cross-provider hop between the API and the media functions |
| **Move everything (rewrite scheduling, compute, storage, CDN)** | Most of the bill | A migration project comparable to a new build |
| **Hold the migration** | Engineering time | Cost stays |

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why holding was reasonable

The plan was reversible only while AWS stayed up, and the serverless layer (scheduler, container-image functions, CDN) is exactly the part that is **not portable**. The decision recorded here is that a half-move would have added complexity for little saving, while a full move would only be worth it if the product had users.

## What the system would need to move

| Concern | AWS-native piece | What replaces it |
|---|---|---|
| One-shot, time-based work | EventBridge one-time schedules | A durable scheduler or a database-driven due-job sweep ([ADR-005](005-eventbridge-one-shot-schedules.md)) |
| Heavy media work | Container-image functions | Containers or a worker service with a queue |
| Storage and delivery | Object storage and CDN | Any S3-compatible store plus a CDN |
| Secrets | Secrets manager | Another secrets store |

## Revisit when

There is real usage that justifies a migration, or a cost review shows the fixed bill outweighing the value. Until then the target instance stays provisioned and unused.

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Related

[scaling and cost](../07-infra-ops/scaling-and-cost.md) · [infrastructure](../07-infra-ops/infrastructure.md) · [ADR-012](012-single-docker-host.md)

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](003-lambda-for-async-work.md)
- [ADR-012: A single Docker host behind nginx and Cloudflare](012-single-docker-host.md)

**Infrastructure and operations**
- [Deployment and rollback](../07-infra-ops/deployment.md)
- [Infrastructure](../07-infra-ops/infrastructure.md)
- [Scaling and cost](../07-infra-ops/scaling-and-cost.md)

**Product**
- [Post-mortem](../09-product/post-mortem.md)

**Code reference**
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../10-code/deploy/docker-and-deploy.md)

**Overview**
- [Changelog](../../CHANGELOG.md)

<!-- related:end -->
