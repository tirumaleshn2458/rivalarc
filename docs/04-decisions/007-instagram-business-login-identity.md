# ADR-007: Instagram Business Login as the creator identity layer

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-007: Instagram Business Login as the creator identity layer
← [ADR-006: Vote totals are derived, never incremented](006-derived-vote-totals.md)  ·  [ADR-008: Creator accounts are permanently separate](008-creator-accounts-separate.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Identity, Meta integration

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Creator identity**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/007-instagram-business-login-identity/ataglanc-1-dark.svg">
  <img alt="Diagram: Creator → Login with Instagram → Short-lived then long-lived token → Creator account keyed by Instagram accoun" src="../../assets/pages/04-decisions/007-instagram-business-login-identity/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Creators already live on Instagram. When the product moved to sourcing entries from creators' Instagram posts, **proving ownership of an Instagram account** mattered more than any RivalArc password: it is what makes an entry trustworthy and lets the platform list a creator's real media.

## Options

| Option | For | Against |
|---|---|---|
| **Email/password for creators** | Fully in our control | Doesn't prove Instagram ownership; one more password |
| **Facebook Login for everything** | One path | Requires Pages linkage; heavier permissions; worse conversion |
| **Instagram API with Instagram Login (Business Login)** | Direct proof of account ownership; media access; fewer permissions | Professional accounts only; subject to Meta App Review |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

**"Login with Instagram" (Business Login)** is the identity for creators, using the minimal scopes in [ADR-009](009-minimal-instagram-scopes.md).

## Token handling

- Long-lived tokens (**~60 days**) are stored **server-side**, never sent to the client.
- Host DM tokens are refreshed by a scheduled task once they are within **14 days of expiry**, with a warning alert at **7 days**; an invalid token flags the account as needing reconnect and raises an alert.
- Web flows use a **one-time handoff code** (GETDEL, short TTL) so tokens never appear in URLs.
- OAuth `state` is stored in Redis (600 s) and consumed once.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Ownership is cryptographically proven; media can be listed for submission.
- No password for creators to forget.

**Negative**
- Depends on Meta App Review and platform policy; a policy change can break the product.
- **Personal** (non-professional) Instagram accounts can't use Business Login.
- Token expiry creates an operational chore (monitoring and refresh).

## Revisit when

Meta changes the Instagram Login product or its scopes, or the product needs creators who don't have a professional account. Any change must keep the rule that one Instagram identity maps to one account ([ADR-008](008-creator-accounts-separate.md)).

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-008: Creator accounts are permanently separate](008-creator-accounts-separate.md)
- [ADR-009: Request only the scopes you can justify](009-minimal-instagram-scopes.md)
- [ADR-010: A separate Facebook Login path for publishing with polls](010-two-meta-auth-paths.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Web properties](../05-systems/web-and-marketing.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Map 4: integrations](../10-code/maps/4-integrations.md)
- [Web: Instagram publish dashboard (ig-publish)](../10-code/web/publish-page.md)
- [Web: Instagram submission wizard (ig-submit)](../10-code/web/submission-wizard.md)

<!-- related:end -->
