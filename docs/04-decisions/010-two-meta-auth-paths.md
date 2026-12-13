# ADR-010: A separate Facebook Login path for publishing with polls

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-010: A separate Facebook Login path for publishing with polls
← [ADR-009: Request only the scopes you can justify](009-minimal-instagram-scopes.md)  ·  [ADR-011: Moderation fails closed](011-fail-closed-moderation.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Meta integration

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Two isolated paths**

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
  subgraph "Instagram Login"
    A1["Creator identity"]
    A2["Host DMs"]
  end
  subgraph "Facebook Login"
    B1["Publishing carousels with native polls"]
  end
```

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Meta exposes Instagram functionality through two different APIs:

| | Instagram API with **Instagram Login** | Instagram API with **Facebook Login** |
|---|---|---|
| Host | `graph.instagram.com` | `graph.facebook.com` |
| Token | Instagram user token | Facebook **Page** token |
| Used here for | Creator identity, host account DMs | Publishing carousels **with native caption polls** |

Native polls on carousel posts are supported only on the Facebook Login path.

## Options

- **Use Facebook Login for everything:** one path, but heavier permissions and Page linkage for every creator.
- **Skip native polls:** simplest, but loses real-time Instagram voting, a core part of the product.
- **Run both paths, isolated.**

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

Keep **two isolated auth paths that share no tokens**:
1. **Instagram Login**: creator identity and the host account's DMs.
2. **Facebook Login**: publishing carousels with polls for the host account.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Each path requests only what it needs.
- A failure in one (expired token, revoked permission) does not break the other.
- Creator onboarding stays light.

**Negative**
- **Two token lifecycles** to monitor; token-check and health endpoints exist per account.
- Two sets of environment configuration, which was the setting for [incident 005](../08-incidents/005-instagram-app-id-config.md).

## Revisit when

Meta adds native polls to the Instagram Login path, or retires either API. If polls become available on one path, the publishing side can move to it and one token lifecycle can be removed.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](007-instagram-business-login-identity.md)
- [ADR-009: Request only the scopes you can justify](009-minimal-instagram-scopes.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](016-resumable-publish-state-machine.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Leaderboards](../05-systems/leaderboard.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Incidents**
- [005: Wrong-length Instagram app id broke OAuth](../08-incidents/005-instagram-app-id-config.md)

**Code reference**
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)

<!-- related:end -->
