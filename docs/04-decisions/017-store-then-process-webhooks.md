# ADR-017: Store webhooks first, process from a claimable queue

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-017: Store webhooks first, process from a claimable queue
← [ADR-016: Instagram publishing as a leased, resumable state machine](016-resumable-publish-state-machine.md)  ·  [ADR-018: Publish documentation, not source code](018-docs-not-code.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Webhooks

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Webhook handling**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/017-store-then-process-webhooks/ataglanc-1-dark.svg">
  <img alt="Diagram: Meta delivery → Signature valid? → 403, nothing stored → Store with unique event key" src="../../assets/pages/04-decisions/017-store-then-process-webhooks/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Meta expects a **fast 200**, retries on failure, and deliveries can arrive **duplicated or out of order**. Doing real work (DM parsing, validation, replies) inside the request risks timeouts, which cause retries, which cause duplicate processing.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

`POST /ig/webhook` does only the minimum:

1. **Verify** `X-Hub-Signature-256` (HMAC-SHA256) against **every configured app secret**, so a second, development Meta app can deliver to the same endpoint.
2. **Store** the delivery with a unique **`event_key`** and unique message **`mid`**.
3. **Return immediately.**

Processing happens separately:
- Workers **claim** ready events by `(status, next_attempt_at)`.
- Failures retry with **backoff**.
- A **TTL** purges old events.
- A **replay tool** reprocesses stored events.

### Security behaviour
Invalid signatures get **403**, and **no payload is retained**.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why

- **Duplicates** collapse on the unique keys.
- A crash mid-processing leaves a claimable event, not a lost one.
- Production issues can be **investigated** from stored events and **replayed** after a fix.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Duplicate-safe, crash-safe, auditable, replayable.

**Negative**
- A second moving part (the processor sweep) to monitor.
- Stored payloads are personal data and are governed by retention ([privacy](../06-integrations-security/privacy-data-handling.md)).

## Options considered

| Option | For | Against |
|---|---|---|
| Process inside the request | Simplest | Timeouts cause retries, retries cause duplicates, and a slow dependency blocks the sender |
| Queue between receiver and worker | Standard pattern | A new piece of infrastructure to run for modest volume |
| **Store in the database, process by sweep** | No new infrastructure; the database is already the source of truth; events are inspectable | Needs a sweep and retention |

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works in detail

- **Two layers of duplicate protection.** The delivery has a unique `event_key`, and message events also have a unique message id (`mid`). A repeated delivery from Meta, or the same message arriving in two different event shapes, collapses into one record.
- **Signature check before storage.** The HMAC is verified against every configured app secret, so the production app and a development app can share an endpoint. An invalid signature returns 403 and nothing is stored.
- **Claiming.** A worker claims events whose status is ready and whose next attempt time has arrived, using a conditional update, so two workers never process the same event.
- **Backoff.** Failures set a later next-attempt time rather than retrying immediately.
- **Retention.** A TTL index removes old event records; a replay tool reprocesses stored ones after a fix.

## Revisit when

Event volume makes a sweep too slow or too costly, at which point a managed queue between the receiver and the processor is the natural next step. The stored-event format would not need to change.

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Related

[Meta integration](../06-integrations-security/meta-instagram-integration.md) · [DM entry intake](../05-systems/dm-entry-intake.md) · [engineering lessons](../09-product/engineering-lessons.md)

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-016: Instagram publishing as a leased, resumable state machine](016-resumable-publish-state-machine.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Infrastructure and operations**
- [Observability](../07-infra-ops/observability.md)

**Incidents**
- [008: A new DM inherited a finished session's category](../08-incidents/008-dm-session-inheritance.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)
- [Lambda: notification outbox replay](../10-code/lambdas/notification-outbox-replay.md)
- [Map 4: integrations](../10-code/maps/4-integrations.md)

<!-- related:end -->
