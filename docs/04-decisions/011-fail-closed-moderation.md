# ADR-011: Moderation fails closed

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-011: Moderation fails closed
← [ADR-010: A separate Facebook Login path for publishing with polls](010-two-meta-auth-paths.md)  ·  [ADR-012: A single Docker host behind nginx and Cloudflare](012-single-docker-host.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Safety

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Three outcomes**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/011-fail-closed-moderation/ataglanc-1-dark.svg">
  <img alt="Diagram: Moderate media → Could it evaluate? → Error: not published, not accused, retryable → Flagged?" src="../../assets/pages/04-decisions/011-fail-closed-moderation/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Two defects in the first moderation step ([incident 006](../08-incidents/006-moderation-fail-open.md)):
- An undecodable video produced **zero frames** and therefore an **empty report**, which read as "safe".
- A **zero frame rate** caused a division error that a broad `except` mislabelled "unsafe".

Both come from the same mistake: a safety check with two outcomes for a question with three answers.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

Moderation returns **three outcomes**:

| Outcome | Meaning | Effect |
|---|---|---|
| `safe` | Evaluated, nothing found | May proceed |
| `unsafe` | Evaluated, content found | Rejected, creator told |
| `error` | **Could not evaluate** | Not published, not accused, retryable |

Any failure to *evaluate* (model not loaded, unreadable media, detector exception) raises **`ModerationUnavailable`** and maps to `error`. It is **never `safe`** (fail-open) and **never `unsafe`** (a false accusation).

## Structural guarantees

- Media reaches the **serving bucket only after** compression and moderation.
- A face-off **never goes live before** a `safe` verdict.
- Detection threshold **0.5**, sampling about **2 frames per second**, frame interval floored at 1.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- No unreviewed media goes public.
- Creators aren't told "rejected" for infrastructure faults.

**Negative**
- Infrastructure failures show as processing errors the user must retry.
- Sampling at 2 fps can miss a very short unsafe segment (a documented limitation, accepted because the cost of denser sampling grows linearly).

## Principle

Absence of evidence is not evidence of absence.

## Options considered

| Option | For | Against |
|---|---|---|
| Fail open (treat errors as safe) | Never blocks a creator | Unreviewed media could go public; it is the original defect |
| Fail closed with a single "rejected" outcome | Safe | Tells creators their content was bad when infrastructure failed |
| **Three outcomes: safe, unsafe, error** | Safe, explicit, retryable | Callers must handle a third case |

## Where the guarantee is enforced

- **In the type system of the flow, not only in a comment.** The evaluation functions raise a dedicated exception when they cannot produce a verdict; the caller maps it to `error`, and the unsafe-handling function is only reachable from the confirmed-unsafe branch.
- **In ordering.** The face-off row is not marked live until a safe verdict, so even a bug elsewhere cannot make unreviewed media visible ([media pipeline](../05-systems/media-pipeline.md)).
- **In side-effect safety.** Unsafe handling uses an upsert for the review queue, a conditional update for the entry state, and a dedupe key for the notification, so a retry cannot double-notify ([moderation](../05-systems/moderation.md)).

## Revisit when

A second detector (text, audio or violence) is added. The same three-outcome contract should apply to each, and the overall verdict should be unsafe if any says unsafe, error if any errors and none says unsafe, otherwise safe.

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Related

[incident 006](../08-incidents/006-moderation-fail-open.md) · [engineering lessons](../09-product/engineering-lessons.md) · [roadmap](../09-product/roadmap-and-open-problems.md)

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-004: Moderation state moved from DynamoDB into MongoDB](004-dynamodb-to-mongodb-moderation.md)

**Core systems**
- [Admin tooling](../05-systems/admin-tooling.md)
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Content moderation](../05-systems/moderation.md)

**Integrations and security**
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Incidents**
- [006: Undecodable videos passed moderation (fail-open)](../08-incidents/006-moderation-fail-open.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)

<!-- related:end -->
