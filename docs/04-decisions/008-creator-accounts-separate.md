# ADR-008: Creator accounts are permanently separate

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-008: Creator accounts are permanently separate
← [ADR-007: Instagram Business Login as the creator identity layer](007-instagram-business-login-identity.md)  ·  [ADR-009: Request only the scopes you can justify](009-minimal-instagram-scopes.md) →
<!-- nav:end -->

**Status:** Accepted (locked) · **Area:** Identity, security

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Two account kinds, never merged**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/008-creator-accounts-separate/ataglanc-1-dark.svg">
  <img alt="Diagram: Regular account: email, Google, Apple → no → merge → Creator account: Instagram only" src="../../assets/pages/04-decisions/008-creator-accounts-separate/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Users could already sign up with email, Google or Apple. Adding Instagram creator login raised an account-linking problem: if a creator's Instagram identity could be **merged** into an existing account, who controls which login? Merge flows are a classic account-takeover vector (attacker links their identity to a victim's account, or the reverse).

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Decision (locked)

- Instagram creator accounts are **distinct and never merged** with regular accounts.
- **Instagram login is the only way into a creator account.**
- Tapping "Login with Instagram" from a regular session shows an **explicit alert** before proceeding.
- A creator account may **add email** as an extra login method, and nothing else.

## Enforcement in the data layer

- **Unique sparse indexes** on each provider's account id, so one external identity can map to only one account.
- A **`deleted-creator-identities` registry** stops a deleted creator from being silently re-created by a later DM or hashtag entry.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- No merge-based takeover vectors.
- Clean semantics for deletion and data export.
- Simpler mental model for support.

**Negative**
- Some users end up with two accounts (a regular one and a creator one).
- Features must work for both account types.

## Revisit when

Never silently. A merge flow would require a verified, two-sided proof of ownership and its own threat model.

## Options considered

| Option | For | Against |
|---|---|---|
| Merge creator identity into an existing account | One account per person | Takeover risk if ownership is not proven on both sides |
| Let Instagram create a regular account | Simple | Blurs two account kinds and complicates deletion |
| **Keep creator accounts separate and permanent** | No merge-based takeover, clean deletion semantics | Some people hold two accounts |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](007-instagram-business-login-identity.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Web properties](../05-systems/web-and-marketing.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Product**
- [Features](../09-product/features.md)
- [User flows and design](../09-product/user-flows-and-design.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](../10-code/mobile/requests-layer.md)

**Overview**
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
