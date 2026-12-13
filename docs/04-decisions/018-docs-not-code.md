# ADR-018: Publish documentation, not source code

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-018: Publish documentation, not source code
← [ADR-017: Store webhooks first, process from a claimable queue](017-store-then-process-webhooks.md)
<!-- nav:end -->

**Status:** Accepted · **Area:** Publishing strategy

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Choice**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/018-docs-not-code/ataglanc-1-dark.svg">
  <img alt="Diagram: Open-source code → Credential history, audit burden → Keep private → Work stays invisible" src="../../assets/pages/04-decisions/018-docs-not-code/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

RivalArc is parked. The engineering is worth sharing, but publishing the code would require work that has nothing to do with the goal:
- The **history** of a long-lived private repository may contain credentials; a rewrite and rotation would be needed before it could be public.
- It contains **partner and platform details** (Meta app configuration, payment-provider integration specifics).
- It would need a **full audit** for licensing and third-party content.

## Options

| Option | For | Against |
|---|---|---|
| **Open-source the code** | Maximum transparency | Credential history, audit burden, support expectations |
| **Keep everything private** | Zero risk | The work stays invisible |
| **Publish documentation** | Shows depth and judgement; no code exposure | Readers can't run it |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

Publish architecture, design, decisions, flows, incidents and lessons as documentation under **CC BY 4.0**.

Rules followed while writing it:
- Every claim was **checked against the code**.
- Secrets and identifiers were **excluded**: no keys, bucket names, account ids, hostnames or tokens.
- Anything unverified is **left out** instead of guessed.
- Known weaknesses are documented as honestly as strengths.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Shareable learning without security exposure.
- Documentation is a stronger signal than code for architecture-level thinking, since it shows *why*, not just *what*.

**Negative**
- Readers can't run it; diagrams and contracts have to carry the weight.

## Revisit when

Every historical secret has been rotated and the repository history has been audited, or a clean-room extract of non-sensitive parts could be published. Until then documentation remains the public artifact ([roadmap](../09-product/roadmap-and-open-problems.md)).

<!-- related:start -->
---
## Related documents

**Integrations and security**
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Product**
- [Post-mortem](../09-product/post-mortem.md)
- [Roadmap and open problems](../09-product/roadmap-and-open-problems.md)

**Code reference**
- [Backend: test suite (pytest)](../10-code/backend/tests.md)
- [Mobile project: engineering tooling and generated audit documents](../10-code/mobile/engineering-tooling-and-audits.md)
- [TestOps: backend (internal admin API)](../10-code/testops/backend.md)

**Overview**
- [Engineering by the numbers](../00-overview/engineering-by-the-numbers.md)
- [Skills demonstrated](../00-overview/skills-demonstrated.md)

<!-- related:end -->
