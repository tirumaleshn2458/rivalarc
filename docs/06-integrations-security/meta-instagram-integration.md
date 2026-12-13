# Meta / Instagram integration guide

<!-- nav:start -->
[Home](../../README.md) › [06 Integrations and security](README.md) › Meta / Instagram integration guide
← [Auth and security model](auth-security.md)  ·  [Privacy and data handling](privacy-data-handling.md) →
<!-- nav:end -->

This is what it took to build on Instagram's APIs, written for the next engineer who tries it.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-s3-dark.svg">
  <img alt="Built with Instagram, Amazon S3" src="../../assets/stacks/instagram-s3-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Integration map**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/06-integrations-security/meta-instagram-integration/ataglanc-1-dark.svg">
  <img alt="Diagram: Login with Instagram → Identity and media listing → Webhooks and DMs → Entry intake" src="../../assets/pages/06-integrations-security/meta-instagram-integration/ataglanc-1-light.svg" width="100%">
</picture>

## Three distinct integrations

| Integration | API | Token | Used for |
|---|---|---|---|
| **Creator login** | Instagram API with Instagram Login (Business Login), `graph.instagram.com` | creator's long-lived user token (~60 d) | identity, listing the creator's own media for submission |
| **Host DMs and webhooks** | Instagram Login for the host account | host long-lived token | receiving DMs (entries), sending replies |
| **Publishing with polls** | Instagram API with **Facebook Login**, `graph.facebook.com` | host Page token | carousel posts with a **native poll**, reading poll results |

Native caption polls exist **only** on the Facebook Login path. That one fact drove the two-path design ([ADR-010](../04-decisions/010-two-meta-auth-paths.md)).

## Scopes and App Review

- Scopes per flow, as requested in code ([ADR-009](../04-decisions/009-minimal-instagram-scopes.md)):

| Flow | Scopes |
|---|---|
| Creator login (Instagram Business Login) | `instagram_business_basic`, `instagram_business_content_publish` (the latter for the isolated publisher) |
| Host DM connection (Instagram Login) | `instagram_business_basic`, `instagram_business_manage_messages` |
| Publishing with polls (Facebook Login) | `instagram_basic`, `instagram_content_publish`, `pages_show_list`, `pages_read_engagement`, `business_management` |

- `public_profile` is a Facebook Login permission; the code explicitly keeps it out of the Instagram Business Login request.
- Each permission needed a written use-case justification, a screencast of the exact flow, and answers to data-handling compliance questions.
- **Lesson:** approval is for the use case you demonstrate, not the product you plan. Meta approved the login, and the face-off format still had to stand on its own.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Token lifecycle

| Step | Detail |
|---|---|
| Exchange | code → short-lived → **long-lived** token |
| Storage | server-side only. Host DM credentials are encrypted at rest with Fernet. Never sent to a browser |
| Refresh | host DM tokens are refreshed by a leased scheduled task once within **14 days** of expiry; a warning alert opens at **7 days** |
| Failure policy | a refresh that Meta rejects as invalid marks the DM connection `needs_reconnect` and opens an alert; the host must reconnect |
| Health | per-account `token-check` and `health` admin endpoints |

## Webhooks

- `GET /ig/webhook`: verification challenge (`hub.verify_token` checked against configured tokens).
- `POST /ig/webhook`: `X-Hub-Signature-256` HMAC-SHA256 checked against the configured app-secret profiles (constant-time compare; the delivery is rejected and no body stored if none matches), bodies over 256 KB rejected with 413, store-then-process, duplicates dropped by event key and message mid. See [ADR-017](../04-decisions/017-store-then-process-webhooks.md).
- **What the app subscribes to:** the DM host account is subscribed to the `messages` field only.
- **Checked against Meta's webhook documentation:** the verification handshake (`hub.mode`, `hub.challenge`, `hub.verify_token`), the `X-Hub-Signature-256` header with a `sha256=` prefix computed with the app secret, and the need for HTTPS with a valid certificate all match the behaviour above. Meta documents that a failed delivery is retried immediately and then at decreasing frequency for 36 hours, after which it is dropped, so a handler must be duplicate-safe; this is the reason for storing events under a unique key before processing.
- **Two things the code decides that Meta's page does not:** the 256 KB body limit is the app's own choice (Meta's page gives no maximum size and says several updates (up to 1,000) may arrive in one delivery, so a very large delivery would be refused and then retried by Meta); and signature validation, which Meta calls optional, is mandatory here.
- **Not covered by Meta's page:** whether an app in development mode receives events only from users with a role. The page does not say, so this documentation makes no claim about it.

## Publishing protocol (carousel with poll)

1. Upload rendered slides to S3 so each has a public URL Meta can fetch.
2. Create one **child container** per slide. Poll its status until `FINISHED`; `ERROR` and `EXPIRED` end the attempt (the in-API client waits up to 90 s with backoff).
3. Create the **carousel container** with the caption and the `poll_attachment` payload (optionally with an extended poll duration).
4. **Publish** the carousel container. Publishing runs as a leased, resumable state machine so a lost response is resolved before any second publish ([ADR-016](../04-decisions/016-resumable-publish-state-machine.md)).
5. **Verify the poll** exists on the published media.
6. Record the permalink. Create the mirrored native face-off and notify the creators (in the app and by DM).

## Reading results

For Instagram-voted face-offs, the win check reads the poll's option counts from the published media and maps option labels back to entry keys. The media id and labels were persisted under `external_vote` at publish time.

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Quotas and limits

- API calls are counted per account per **lane** per hour (`ig_api_usage`, 3-day TTL). The configured lanes are publish, ingest, background and admin, and their sum may not exceed the hourly Meta call budget, so one kind of traffic can't starve another.
- Signed CDN media URLs expire, so media is archived immediately or refreshed through the Graph API.
- The Graph API version is pinned by configuration (an environment override with a default).

## Gotchas collected

- A wrong-length app id in configuration failed silently at OAuth time. The fix was config validation and environment diagnostics logged at startup ([incident 005](../08-incidents/005-instagram-app-id-config.md)).
- OAuth callback routes must **always** be mounted. Gating them behind a feature flag made valid Meta redirects 404.
- Personal Instagram accounts can't use Business Login. Creators must switch to a professional account.
- Webhook deliveries can arrive before the media is downloadable. The DM state machine has an explicit `awaiting_media_delivery` state.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Sequence diagrams](../01-architecture/sequence-diagrams.md)
- [System architecture](../01-architecture/system-architecture.md)
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](../04-decisions/007-instagram-business-login-identity.md)
- [ADR-009: Request only the scopes you can justify](../04-decisions/009-minimal-instagram-scopes.md)
- [ADR-010: A separate Facebook Login path for publishing with polls](../04-decisions/010-two-meta-auth-paths.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](../04-decisions/016-resumable-publish-state-machine.md)
- [ADR-017: Store webhooks first, process from a claimable queue](../04-decisions/017-store-then-process-webhooks.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Leaderboards](../05-systems/leaderboard.md)
- [Carousel rendering pipeline](../05-systems/rendering-pipeline.md)
- [Web properties](../05-systems/web-and-marketing.md)

**Integrations and security**
- [Auth and security model](auth-security.md)
- [Privacy and data handling](privacy-data-handling.md)
- [Rate limiting and abuse prevention](rate-limiting-abuse.md)

**Incidents**
- [005: Wrong-length Instagram app id broke OAuth](../08-incidents/005-instagram-app-id-config.md)
- [008: A new DM inherited a finished session's category](../08-incidents/008-dm-session-inheritance.md)
- [009: A retry created duplicate leaderboard snapshots](../08-incidents/009-duplicate-leaderboard-snapshots.md)

**Product**
- [Features](../09-product/features.md)
- [Product spec](../09-product/product-spec.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../10-code/backend/scheduled-tasks.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)
- [Lambda: face-off win check](../10-code/lambdas/faceoff-win-check.md)
- [Map 4: integrations](../10-code/maps/4-integrations.md)
- [Route logic: Instagram face-off publishing and the message webhook](../10-code/routes/instagram-publishing-and-webhook.md)
- [Web: Instagram publish dashboard (ig-publish)](../10-code/web/publish-page.md)
- [Web: Instagram submission wizard (ig-submit)](../10-code/web/submission-wizard.md)

**Overview**
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
