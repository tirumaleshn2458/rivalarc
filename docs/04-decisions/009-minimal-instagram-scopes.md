# ADR-009: Request only the scopes you can justify

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-009: Request only the scopes you can justify
← [ADR-008: Creator accounts are permanently separate](008-creator-accounts-separate.md)  ·  [ADR-010: A separate Facebook Login path for publishing with polls](010-two-meta-auth-paths.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Meta App Review, privacy

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Who holds which access**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/009-minimal-instagram-scopes/ataglanc-1-dark.svg">
  <img alt="Diagram: Creator login: basic profile and media → Identity and post selection → Host account permissions → Receive entr" src="../../assets/pages/04-decisions/009-minimal-instagram-scopes/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Meta App Review requires, for **every permission**, a written justification and a **screencast** showing the permission's use. Early plans included `instagram_manage_comments` and a wider messaging scope for creators; messaging is now requested only on the host account's own DM connection.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision drivers

- Every extra scope is an extra review item, an extra rejection risk and extra data to protect.
- Users see the permission list at consent; a longer list lowers conversion.
- Privacy by minimisation: don't collect what you won't use.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

For creator login through Instagram Business Login, request the smallest set the flow needs: **`instagram_business_basic`** for identity and media listing, plus **`instagram_business_content_publish`** only in the isolated publisher flow. `public_profile` is a Facebook Login permission and is not requested from the Instagram Login endpoint.

## What that implies

- Anything beyond profile and media must be designed around the **host account's own permissions**, not by asking every creator for more.
- DM-based entry works because creators message the host account, which is an inbound-message flow the host account handles (see [DM entry intake](../05-systems/dm-entry-intake.md)).

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Faster, cleaner review; smaller data footprint; better consent conversion.

**Negative**
- Features needing broader access had to be redesigned, not requested.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Lesson

Platform approval covers exactly what you asked for, not the product you hoped to build on top of it. Design the product to fit the permissions, then ask for the permissions you can defend.

## Options considered

| Option | For | Against |
|---|---|---|
| Request every scope that might be useful | Fewer redesigns later | Longer consent screen, more review items, more data to protect, higher rejection risk |
| Request scopes per feature, as needed | Flexible | Repeated consent prompts and repeated review cycles |
| **Request the minimum for login and design everything else around the host account** | Fast review, clean consent, small data footprint | Some features had to be designed differently |

## What each side holds

| Holder | Access | Used for |
|---|---|---|
| Creator (login) | Basic profile and media listing | Identity and choosing a post to submit |
| Host account | Inbound messages, publishing | Receiving entries, posting carousels and results |
Anything a creator's content must do beyond that happens through the host account's own permissions, which is why entry by direct message and publishing both run from the host side.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences for engineering

- Creator tokens are **long-lived but narrow**, refreshed inside a window before expiry by a scheduled task, with a cap on consecutive failures ([Meta integration](../06-integrations-security/meta-instagram-integration.md)).
- Because creator tokens can't publish, **no creator token is ever needed on the publishing path**, which simplifies secret handling ([auth](../06-integrations-security/auth-security.md)).

## Revisit when

A feature genuinely cannot be built through the host account. Then add the single scope that feature needs, with its own review submission, rather than widening the default.

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Related

[ADR-007](007-instagram-business-login-identity.md) · [ADR-010](010-two-meta-auth-paths.md) · [privacy](../06-integrations-security/privacy-data-handling.md)

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](007-instagram-business-login-identity.md)
- [ADR-010: A separate Facebook Login path for publishing with polls](010-two-meta-auth-paths.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Incidents**
- [005: Wrong-length Instagram app id broke OAuth](../08-incidents/005-instagram-app-id-config.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)
- [Web: Instagram submission wizard (ig-submit)](../10-code/web/submission-wizard.md)

<!-- related:end -->
