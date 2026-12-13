# Map 4: integrations

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Map 4: integrations
← [Map 3: Lambdas and cloud services](3-lambdas-and-cloud-services.md)  ·  [Mobile: build configuration, scripts, patches and tests](../mobile/build-release-tests.md) →
<!-- nav:end -->

Every external service or in-image tool the in-scope code talks to, in which direction, and which components do it.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Read this with [Meta and Instagram integration](../../06-integrations-security/meta-instagram-integration.md) and [auth and security](../../06-integrations-security/auth-security.md). Credentials for all of these are held in a secrets store and never appear in these docs.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/maps/4-integrations/purposea-1-dark.svg">
  <img alt="Diagram: Meta webhooks → FastAPI backend → Lambda functions → Meta Graph API" src="../../../assets/pages/10-code/maps/4-integrations/purposea-1-light.svg" width="100%">
</picture>

## Integration table

| Integration | Direction | Components referencing it | Files |
|---|---|---|---|
| Meta Graph API (publish, DM, insights) | outbound | `backend`, `lambda:compress-validation`, `lambda:faceoff_win_check` | 11 |
| Meta OAuth (Instagram login) | outbound | `backend` | 3 |
| Meta webhooks | inbound | `backend` | 3 |
| Google sign-in | outbound verify | `backend` | 1 |
| Apple sign-in | outbound verify | `backend` | 5 |
| OneSignal push | outbound | `backend`, `lambda:account_operations`, `lambda:compress-validation`, `lambda:faceoff_win_check`, `lambda:generate_content`, `lambda:notification_outbox_replay`, `lambda:tournament_handle` | 7 |
| SMTP email | outbound | `backend` | 11 |
| GitHub (leaderboard files) | outbound | `lambda:tournament_handle` | 1 |
| AWS S3 / CloudFront | outbound | `backend`, `lambda:account_operations`, `lambda:compress-validation`, `lambda:faceoff_attempt_cleanup`, `lambda:tournament_handle` | 6 |
| FFmpeg / NudeNet / Chromium | in-process | `lambda:compress-validation` | 1 |

## Where each integration is documented

| Integration | Documents |
|---|---|
| Meta Graph API, OAuth, webhooks | [Meta integration](../../06-integrations-security/meta-instagram-integration.md), [Instagram publish package](../backend/instagram-publish.md), [ADR-007](../../04-decisions/007-instagram-business-login-identity.md), [ADR-017](../../04-decisions/017-store-then-process-webhooks.md) |
| Google and Apple sign-in | [Authentication](../backend/authentication.md), [auth and security](../../06-integrations-security/auth-security.md) |
| OneSignal | [Notifications](../../05-systems/notifications.md), [notification replay Lambda](../lambdas/notification-outbox-replay.md) |
| GitHub leaderboard push | [Tournament Lambda](../lambdas/tournament-handle.md), [leaderboard data feed](../web/leaderboard-data-feed.md) |
| S3, CloudFront, media tools | [Media pipeline](../../05-systems/media-pipeline.md), [compress and validate Lambda](../lambdas/compress-validation.md) |
| SMTP email | [Authentication](../backend/authentication.md) (verification and reset mail), [account operations Lambda](../lambdas/account-operations.md) |

## How this page was produced

Source files in the backend and Lambdas were searched for each integration's endpoints, library names or signature headers. The table lists the components where at least one file matches.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits of this page

This map shows presence, not volume or reliability. In-process tools (FFmpeg, NudeNet, Chromium) are listed because they act like integrations in the media Lambda. The mobile app's own SDKs (OneSignal, Google, Apple, Facebook) are listed in [dependencies](../reference/dependencies.md).

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](../../04-decisions/007-instagram-business-login-identity.md)
- [ADR-017: Store webhooks first, process from a claimable queue](../../04-decisions/017-store-then-process-webhooks.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../../05-systems/media-pipeline.md)
- [Notifications](../../05-systems/notifications.md)

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)
- [Meta / Instagram integration guide](../../06-integrations-security/meta-instagram-integration.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../backend/authentication.md)
- [Backend: Instagram publishing and DM entry intake](../backend/instagram-publish.md)
- [Connection map](../connection-map.md)
- [Lambda: account operations](../lambdas/account-operations.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../lambdas/compress-validation.md)
- [Lambda: notification outbox replay](../lambdas/notification-outbox-replay.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../lambdas/tournament-handle.md)
- [Map 3: Lambdas and cloud services](3-lambdas-and-cloud-services.md)
- [Mobile: build configuration, scripts, patches and tests](../mobile/build-release-tests.md)
- [Dependency inventory](../reference/dependencies.md)
- [Web: leaderboard data feed (JSON files)](../web/leaderboard-data-feed.md)

<!-- related:end -->
