# ADR-004: Moderation state moved from DynamoDB into MongoDB

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-004: Moderation state moved from DynamoDB into MongoDB
← [ADR-003: AWS Lambda for heavy and time-based work](003-lambda-for-async-work.md)  ·  [ADR-005: One-shot EventBridge schedules per face-off](005-eventbridge-one-shot-schedules.md) →
<!-- nav:end -->

**Status:** Accepted (supersedes the first design) · **Area:** Data consistency

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Before and after**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/004-dynamodb-to-mongodb-moderation/ataglanc-1-dark.svg">
  <img alt="Diagram: Per-request Lambda → DynamoDB flags → Media Lambda → MongoDB: content-check queue and entry state" src="../../assets/pages/04-decisions/004-dynamodb-to-mongodb-moderation/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

The first moderation design ran an NSFW check in a Lambda invoked **per API request**, with the resulting flags stored in **DynamoDB**. The face-off itself lived in **MongoDB**.

One user action, "create a face-off", therefore spanned two datastores and a synchronous Lambda call inside a request.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> The problem

- **Two consistency domains** for one logical object. The API had to join a DynamoDB flag with a MongoDB face-off, and a partial failure could leave them disagreeing (a face-off live with no moderation record, or a flag with no face-off).
- **Request latency** included a Lambda invocation.
- **Operational surface**: two stores to back up, index and monitor for a feature that is really a state of the face-off.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

Make moderation a **state of the face-off** in MongoDB:
- a content-check collection for per-asset results,
- `source_validation` / `safe` fields on the face-off,
- a **creation job tracker** the app polls.

Moderation runs **asynchronously** in the media pipeline, and a face-off cannot go live before a `safe` verdict ([ADR-011](011-fail-closed-moderation.md)).

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- One source of truth; moderation transitions happen alongside the face-off's own state transitions.
- No cross-store join; no cross-store partial failure.
- Creation became asynchronous, with an explicit "processing" state in the UI.

**Negative**
- Gave up DynamoDB's pay-per-request pricing for that table (negligible at this scale).
- Required a migration and backfill of existing flags.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Lesson

When two pieces of data must always agree, keep them in the same transaction boundary.

## Options considered

| Option | For | Against |
|---|---|---|
| Keep flags in DynamoDB | Already working | A second datastore with a different query model, and state split from the face-off data |
| **Move moderation state into MongoDB** | One datastore, transactional updates alongside face-off state, queries in the same language | A migration |

## Revisit when

Moderation volume needs a store with different scaling characteristics, or the review queue grows beyond what a single collection serves comfortably.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-002: MongoDB Atlas as the primary store](002-mongodb-atlas.md)
- [ADR-011: Moderation fails closed](011-fail-closed-moderation.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Content moderation](../05-systems/moderation.md)

**Incidents**
- [006: Undecodable videos passed moderation (fail-open)](../08-incidents/006-moderation-fail-open.md)

**Code reference**
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)

**Overview**
- [Changelog](../../CHANGELOG.md)

<!-- related:end -->
