# ADR-003: AWS Lambda for heavy and time-based work

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-003: AWS Lambda for heavy and time-based work
← [ADR-002: MongoDB Atlas as the primary store](002-mongodb-atlas.md)  ·  [ADR-004: Moderation state moved from DynamoDB into MongoDB](004-dynamodb-to-mongodb-moderation.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Async compute

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Async work split**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/003-lambda-for-async-work/ataglanc-1-dark.svg">
  <img alt="Diagram: API → Media Lambda → EventBridge → Win check, tournaments, replay" src="../../assets/pages/04-decisions/003-lambda-for-async-work/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Three kinds of work don't belong on a small API host:
1. **CPU/memory-heavy media work**: FFmpeg compression, NSFW detection (NudeNet + OpenCV), headless-Chromium rendering of carousel slides.
2. **Exact-time work**: deciding a face-off at its deadline, advancing a tournament round, closing a submission cycle.
3. **Maintenance and housekeeping**: abandoned-attempt cleanup, account operations, notification replay.

Traffic was **spiky and mostly idle**, so always-on capacity would be mostly wasted.

## Options

| Option | For | Against |
|---|---|---|
| **Celery workers on the API host** | Familiar | Competes with the API for RAM; ML + Chromium would dominate the box |
| **Separate always-on worker VM** | Isolation | Fixed monthly cost for idle capacity; another host to patch |
| **AWS Lambda** | Zero idle cost; isolated memory; per-invocation scaling | 15-minute ceiling; cold starts; container build pipeline |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

**Seven Lambda functions packaged as container images**:

| Function | Role | Size |
|---|---|---|
| Media pipeline | Compress, thumbnail, moderate, render | ~9 |
| Tournament / cycle engine | Matching, brackets, leaderboards, scheduling | ~4,400 |
| Win check | Decide results, rewards, notify | ~1,250 |
| Account operations | Deletion, data operations | ~800 |
| Content generation | Generated content jobs | ~380 |
| Notification replay | Re-deliver the outbox | ~240 |
| Attempt cleanup | Release abandoned entries | ~150 |

Container images were necessary because **FFmpeg and Chromium** are far outside the zip-package limits.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Zero cost while idle; heavy work cannot starve the API.
- Each function scales independently and fails independently.

**Negative**
- The **15-minute ceiling** forced explicit time budgeting and resumable workflows ([ADR-016](016-resumable-publish-state-machine.md)).
- **Cold starts** on large images.
- Lambdas share no code with the API automatically; shared logic is duplicated or vendored.
- Celery is still configured in the API (Redis broker) but is not the primary async path.

## Operational rules adopted

- Every handler is **idempotent** and safe to retry.
- Every job reaches a **terminal state** on every path ([incident 007](../08-incidents/007-stuck-job-trackers.md)).
- Work checks its **remaining time** before starting a step it can't finish.

## Revisit when

Media processing needs to be split into independent functions, per-function concurrency becomes a constraint, or the platform choice changes ([ADR-013](013-oracle-cloud-migration-on-hold.md)). The idempotent job design would carry over to any worker platform.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)
- [System design](../01-architecture/system-design.md)

**Decisions**
- [ADR-001: One FastAPI monolith](001-monolithic-fastapi.md)
- [ADR-005: One-shot EventBridge schedules per face-off](005-eventbridge-one-shot-schedules.md)
- [ADR-013: Oracle Cloud migration started, then put on hold](013-oracle-cloud-migration-on-hold.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](016-resumable-publish-state-machine.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Content moderation](../05-systems/moderation.md)
- [Notifications](../05-systems/notifications.md)
- [Carousel rendering pipeline](../05-systems/rendering-pipeline.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)

**Infrastructure and operations**
- [Deployment and rollback](../07-infra-ops/deployment.md)
- [Infrastructure](../07-infra-ops/infrastructure.md)

**Incidents**
- [007: Upload jobs stuck in "processing" forever](../08-incidents/007-stuck-job-trackers.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../10-code/backend/app-bootstrap.md)
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Lambda: account operations](../10-code/lambdas/account-operations.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)
- [Lambda: face-off attempt cleanup](../10-code/lambdas/faceoff-attempt-cleanup.md)

**Overview**
- [Engineering by the numbers](../00-overview/engineering-by-the-numbers.md)
- [Tech stack, and why](../00-overview/tech-stack.md)

<!-- related:end -->
