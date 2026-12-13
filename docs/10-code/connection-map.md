# Connection map

<!-- nav:start -->
[Home](../../README.md) › [10 Code reference](README.md) › Connection map
← [Backend: request logging, error logs and client IP handling](backend/tracker-and-logs.md)  ·  [Deploy: Dockerfile, Compose, nginx templates and deploy script](deploy/docker-and-deploy.md) →
<!-- nav:end -->

How every part of RivalArc connects: who calls whom, what each part reads and writes, and where each call goes. Every line below is generated from the code (imports, route definitions, Lambda invocations and collection use), not drawn by hand.

An interactive version of the same data (click a node to see where it comes from and where it goes) is in [assets/connection-map](../../assets/connection-map/index.html). It is a static page, so it works on GitHub Pages as is.

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

| What | Count |
|---|---|
| Mobile screen groups | 16 |
| Mobile request modules | 11 |
| Web pages that call the API | 2 |
| Backend packages | 25 |
| Lambdas | 7 |
| MongoDB collections touched | 47 |
| Cloud services | 7 |
| External services | 3 |
| Connections (all kinds) | 396 |

Connection kinds: imports (170), data (117), http (51), cloud (30), external (16), invoke (11), webhook (1).

## 1. The whole system

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
  subgraph Clients
    MOB["Mobile app"]
    WEB["Web pages"]
  end
  API["FastAPI backend"]
  subgraph Lambdas
    lam_compress_validation["Compress, validate, render, publish"]
    lam_faceoff_win_check["Win check"]
    lam_tournament_handle["Tournament and leaderboard handler"]
    lam_account_operations["Account operations"]
    lam_generate_content["Content generator"]
    lam_notification_outbox_replay["Notification outbox replay"]
    lam_faceoff_attempt_cleanup["Attempt cleanup"]
  end
  subgraph Cloud
    cloud_s3["Amazon S3"]
    cloud_scheduler["EventBridge Scheduler"]
    cloud_secrets["AWS Secrets Manager"]
    cloud_cdn["CloudFront"]
    cloud_mongo["MongoDB Atlas"]
    cloud_redis["Redis"]
    cloud_edge["Cloudflare + nginx + Docker host"]
  end
  subgraph External
    ext_meta_graph["Meta Graph API"]
    ext_onesignal["OneSignal"]
    ext_github["GitHub (leaderboard snapshot)"]
  end
  API -->|uses| cloud_cdn
  API -->|uses| cloud_mongo
  API -->|uses| cloud_redis
  API -->|uses| cloud_s3
  API -->|calls| ext_meta_graph
  API -->|calls| ext_onesignal
  API -->|invokes| lam_account_operations
  API -->|invokes| lam_compress_validation
  API -->|invokes| lam_faceoff_win_check
  API -->|invokes| lam_tournament_handle
  MOB -->|HTTP| API
  MOB -->|calls| ext_onesignal
  WEB -->|HTTP| API
  cloud_edge -->|uses| API
  ext_github -->|data| WEB
  ext_meta_graph -->|webhook| API
  lam_account_operations -->|uses| cloud_s3
  lam_account_operations -->|calls| ext_onesignal
  lam_compress_validation -->|uses| cloud_s3
  lam_compress_validation -->|uses| cloud_scheduler
  lam_compress_validation -->|calls| ext_meta_graph
  lam_compress_validation -->|calls| ext_onesignal
  lam_faceoff_attempt_cleanup -->|uses| cloud_s3
  lam_faceoff_win_check -->|uses| cloud_scheduler
  lam_faceoff_win_check -->|calls| ext_meta_graph
  lam_faceoff_win_check -->|calls| ext_onesignal
  lam_generate_content -->|uses| cloud_scheduler
  lam_generate_content -->|calls| ext_onesignal
  lam_generate_content -->|invokes| lam_faceoff_win_check
  lam_notification_outbox_replay -->|calls| ext_onesignal
  lam_tournament_handle -->|uses| cloud_scheduler
  lam_tournament_handle -->|uses| cloud_secrets
  lam_tournament_handle -->|calls| ext_github
  lam_tournament_handle -->|calls| ext_onesignal
  lam_tournament_handle -->|invokes| lam_compress_validation
```

Reading it: the mobile app and the web pages call the FastAPI backend. The backend invokes Lambdas for heavy and scheduled work. Lambdas and the backend use S3, EventBridge Scheduler, MongoDB, Redis and the external APIs.

## 2. Mobile screens to backend packages

Each arrow is a screen group that calls at least one route in that package. The label is how many distinct endpoints it uses directly or through the shared endpoint table.

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
  be_authentication["Authentication (signup, login, OTP)"]
  be_base["Base routes (profile, search, settings, leaderboard)"]
  be_core_content["Content and face-off feeds"]
  be_core_cycle_submission["Cycle submission"]
  be_core_faceoffs["Face-off creation"]
  be_core_interactions["Interactions (votes, comments, follows)"]
  be_core_services["Core services (face-off creation, clans, tournaments)"]
  be_events["Events"]
  be_services["Services (accounts, notifications, leaderboard)"]
  mob_authentication["Authentication"]
  mob_compete["Compete"]
  mob_createPost["Create post"]
  mob_cycle_submission["Weekly cycle submission"]
  mob_events["Events"]
  mob_feed["Feed"]
  mob_native_upload["Native upload"]
  mob_notifications["Notifications"]
  mob_profile["Profile"]
  mob_saved["Saved"]
  mob_settings["Settings"]
  mob_authentication -->|"14 endpoint(s)"| be_authentication
  mob_authentication -->|"1 endpoint(s)"| be_services
  mob_feed -->|"1 endpoint(s)"| be_authentication
  mob_feed -->|"6 endpoint(s)"| be_core_content
  mob_compete -->|"2 endpoint(s)"| be_base
  mob_compete -->|"1 endpoint(s)"| be_core_content
  mob_compete -->|"1 endpoint(s)"| be_services
  mob_createPost -->|"3 endpoint(s)"| be_core_faceoffs
  mob_createPost -->|"1 endpoint(s)"| be_core_services
  mob_profile -->|"1 endpoint(s)"| be_authentication
  mob_profile -->|"5 endpoint(s)"| be_core_interactions
  mob_profile -->|"1 endpoint(s)"| be_base
  mob_profile -->|"4 endpoint(s)"| be_core_content
  mob_settings -->|"3 endpoint(s)"| be_authentication
  mob_settings -->|"6 endpoint(s)"| be_base
  mob_settings -->|"1 endpoint(s)"| be_core_faceoffs
  mob_notifications -->|"3 endpoint(s)"| be_core_services
  mob_events -->|"6 endpoint(s)"| be_events
  mob_events -->|"1 endpoint(s)"| be_base
  mob_saved -->|"1 endpoint(s)"| be_core_content
  mob_cycle_submission -->|"9 endpoint(s)"| be_core_cycle_submission
  mob_native_upload -->|"6 endpoint(s)"| be_core_cycle_submission
```

Some screen groups reach the backend only through a request module. They are listed in the table below.

| Screen group | Request modules it uses | Backend packages it reaches |
|---|---|---|
| Authentication | requests/core, requests/feed, requests/register | Authentication (signup, login, OTP), Services (accounts, notifications, leaderboard) |
| Compete | requests/core | Base routes (profile, search, settings, leaderboard), Content and face-off feeds, Services (accounts, notifications, leaderboard) |
| Create post | requests/core | Core services (face-off creation, clans, tournaments), Face-off creation |
| Weekly cycle submission | requests/core, requests/profile | Cycle submission |
| Events | requests/core, requests/endpoints | Base routes (profile, search, settings, leaderboard), Events |
| Explore | requests/search | through request modules |
| Feed | requests/core, requests/faceoffs, requests/feed | Authentication (signup, login, OTP), Content and face-off feeds |
| Instagram connect | requests/core | through request modules |
| Leaderboard | requests/leaderboard | through request modules |
| Marketplace | requests/profile | through request modules |
| Messages | requests/core, requests/endpoints | through request modules |
| Native upload | requests/core | Cycle submission |
| Notifications | requests/core, requests/notifications | Core services (face-off creation, clans, tournaments) |
| Profile | requests/core, requests/endpoints, requests/faceoffs, requests/profile | Authentication (signup, login, OTP), Base routes (profile, search, settings, leaderboard), Content and face-off feeds, Interactions (votes, comments, follows) |
| Saved | requests/core | Content and face-off feeds |
| Settings | requests/core, requests/settings | Authentication (signup, login, OTP), Base routes (profile, search, settings, leaderboard), Face-off creation |

| Request module | Backend packages it reaches |
|---|---|
| requests/core | shared client or endpoint table |
| requests/endpoints | Authentication (signup, login, OTP) (1 endpoint(s)), Base routes (profile, search, settings, leaderboard) (7 endpoint(s)), Core services (face-off creation, clans, tournaments) (1 endpoint(s)), Events (3 endpoint(s)), Interactions (votes, comments, follows) (4 endpoint(s)) |
| requests/faceoffs | Base routes (profile, search, settings, leaderboard) (1 endpoint(s)), Core services (face-off creation, clans, tournaments) (5 endpoint(s)), Instagram publish and DM entry (1 endpoint(s)), Interactions (votes, comments, follows) (6 endpoint(s)) |
| requests/feed | Content and face-off feeds (13 endpoint(s)), Core services (face-off creation, clans, tournaments) (4 endpoint(s)) |
| requests/leaderboard | shared client or endpoint table |
| requests/messaging | shared client or endpoint table |
| requests/notifications | Core services (face-off creation, clans, tournaments) (2 endpoint(s)) |
| requests/profile | Authentication (signup, login, OTP) (1 endpoint(s)), Base routes (profile, search, settings, leaderboard) (5 endpoint(s)), Content and face-off feeds (3 endpoint(s)), Interactions (votes, comments, follows) (4 endpoint(s)) |
| requests/register | Authentication (signup, login, OTP) (1 endpoint(s)) |
| requests/search | Base routes (profile, search, settings, leaderboard) (12 endpoint(s)), Content and face-off feeds (1 endpoint(s)), Interactions (votes, comments, follows) (1 endpoint(s)) |
| requests/settings | Auth routes (1 endpoint(s)), Authentication (signup, login, OTP) (1 endpoint(s)), Base routes (profile, search, settings, leaderboard) (8 endpoint(s)), Core services (face-off creation, clans, tournaments) (1 endpoint(s)), Interactions (votes, comments, follows) (2 endpoint(s)), Services (accounts, notifications, leaderboard) (3 endpoint(s)) |

## 3. Backend packages: who imports whom

An arrow from A to B means code in A imports code from B. Config, models and status helpers are left out of the picture because nearly everything imports them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/10-code/connection-map/3backend-1-dark.svg">
  <img alt="Diagram: Auth routes → Authentication (signup, login, OTP) → Base routes (profile, search, settings, leaderboard) → Con" src="../../assets/pages/10-code/connection-map/3backend-1-light.svg" width="100%">
</picture>

Imported by almost every package: Config, App bootstrap, Models, Status.

## 4. Backend, Lambdas, cloud and external services

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
  be_authentication["Authentication (signup, login, OTP)"]
  be_base["Base routes (profile, search, settings, leaderboard)"]
  be_connections["Connections"]
  be_core_content["Content and face-off feeds"]
  be_core_cycle_submission["Cycle submission"]
  be_core_faceoffs["Face-off creation"]
  be_core_instagram_publish["Instagram publish and DM entry"]
  be_core_interactions["Interactions (votes, comments, follows)"]
  be_core_services["Core services (face-off creation, clans, tournaments)"]
  be_database["Database layer"]
  be_events["Events"]
  be_main["App bootstrap"]
  be_models["Models"]
  be_scheduled_tasks["Scheduled-task triggers"]
  be_services["Services (accounts, notifications, leaderboard)"]
  be_sessions_tokens["Session tokens"]
  be_tracker["Request logging and geo"]
  cloud_cdn["CloudFront"]
  cloud_edge["Cloudflare + nginx + Docker host"]
  cloud_mongo["MongoDB Atlas"]
  cloud_redis["Redis"]
  cloud_s3["Amazon S3"]
  cloud_scheduler["EventBridge Scheduler"]
  cloud_secrets["AWS Secrets Manager"]
  ext_github["GitHub (leaderboard snapshot)"]
  ext_meta_graph["Meta Graph API"]
  ext_onesignal["OneSignal"]
  lam_account_operations["Account operations"]
  lam_compress_validation["Compress, validate, render, publish"]
  lam_faceoff_attempt_cleanup["Attempt cleanup"]
  lam_faceoff_win_check["Win check"]
  lam_generate_content["Content generator"]
  lam_notification_outbox_replay["Notification outbox replay"]
  lam_tournament_handle["Tournament and leaderboard handler"]
  mob_notifications["Notifications"]
  lam_compress_validation -->|"objects"| cloud_s3
  lam_compress_validation -->|"one-shot schedules"| cloud_scheduler
  lam_compress_validation -->|"calls"| ext_meta_graph
  lam_compress_validation -->|"calls"| ext_onesignal
  lam_faceoff_win_check -->|"one-shot schedules"| cloud_scheduler
  lam_faceoff_win_check -->|"calls"| ext_meta_graph
  lam_faceoff_win_check -->|"calls"| ext_onesignal
  lam_tournament_handle -->|"one-shot schedules"| cloud_scheduler
  lam_tournament_handle -->|"secrets"| cloud_secrets
  lam_tournament_handle -->|"calls"| ext_onesignal
  lam_tournament_handle -->|"calls"| ext_github
  lam_account_operations -->|"objects"| cloud_s3
  lam_account_operations -->|"calls"| ext_onesignal
  lam_generate_content -->|"one-shot schedules"| cloud_scheduler
  lam_generate_content -->|"calls"| ext_onesignal
  lam_notification_outbox_replay -->|"calls"| ext_onesignal
  lam_faceoff_attempt_cleanup -->|"objects"| cloud_s3
  be_core_instagram_publish -->|"invokes"| lam_compress_validation
  be_core_cycle_submission -->|"invokes"| lam_compress_validation
  be_core_faceoffs -->|"invokes"| lam_compress_validation
  be_events -->|"invokes"| lam_compress_validation
  be_base -->|"invokes"| lam_compress_validation
  be_scheduled_tasks -->|"invokes"| lam_faceoff_win_check
  be_scheduled_tasks -->|"invokes"| lam_tournament_handle
  be_scheduled_tasks -->|"invokes"| lam_account_operations
  be_services -->|"invokes"| lam_account_operations
  lam_tournament_handle -->|"invokes (leaderboard render)"| lam_compress_validation
  lam_generate_content -->|"looks up and arms schedule for"| lam_faceoff_win_check
  be_base -->|"presigned URLs, objects"| cloud_s3
  be_connections -->|"presigned URLs, objects"| cloud_s3
  be_core_cycle_submission -->|"presigned URLs, objects"| cloud_s3
  be_core_faceoffs -->|"presigned URLs, objects"| cloud_s3
  be_core_instagram_publish -->|"presigned URLs, objects"| cloud_s3
  be_core_services -->|"presigned URLs, objects"| cloud_s3
  be_events -->|"presigned URLs, objects"| cloud_s3
  be_main -->|"presigned URLs, objects"| cloud_s3
  be_models -->|"presigned URLs, objects"| cloud_s3
  be_authentication -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_base -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_core_content -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_core_interactions -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_core_services -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_database -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_main -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_services -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_sessions_tokens -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_tracker -->|"sessions, limits, one-time codes, cache"| cloud_redis
  be_database -->|"connects"| cloud_mongo
  be_services -->|"push"| ext_onesignal
  be_core_instagram_publish -->|"OAuth, DMs, publish"| ext_meta_graph
  ext_meta_graph -->|"webhooks"| be_core_instagram_publish
  mob_notifications -->|"push registration"| ext_onesignal
  be_models -->|"builds media URLs on CDN domains"| cloud_cdn
  cloud_edge -->|"nginx proxies to the API container"| be_main
```

| From | Kind | To | What |
|---|---|---|---|
| Authentication (signup, login, OTP) | cloud | Redis | sessions, limits, one-time codes, cache |
| Base routes (profile, search, settings, leaderboard) | cloud | Redis | sessions, limits, one-time codes, cache |
| Base routes (profile, search, settings, leaderboard) | cloud | Amazon S3 | presigned URLs, objects |
| Connections | cloud | Amazon S3 | presigned URLs, objects |
| Content and face-off feeds | cloud | Redis | sessions, limits, one-time codes, cache |
| Cycle submission | cloud | Amazon S3 | presigned URLs, objects |
| Face-off creation | cloud | Amazon S3 | presigned URLs, objects |
| Instagram publish and DM entry | cloud | Amazon S3 | presigned URLs, objects |
| Interactions (votes, comments, follows) | cloud | Redis | sessions, limits, one-time codes, cache |
| Core services (face-off creation, clans, tournaments) | cloud | Redis | sessions, limits, one-time codes, cache |
| Core services (face-off creation, clans, tournaments) | cloud | Amazon S3 | presigned URLs, objects |
| Database layer | cloud | MongoDB Atlas | connects |
| Database layer | cloud | Redis | sessions, limits, one-time codes, cache |
| Events | cloud | Amazon S3 | presigned URLs, objects |
| App bootstrap | cloud | Redis | sessions, limits, one-time codes, cache |
| App bootstrap | cloud | Amazon S3 | presigned URLs, objects |
| Models | cloud | CloudFront | builds media URLs on CDN domains |
| Models | cloud | Amazon S3 | presigned URLs, objects |
| Services (accounts, notifications, leaderboard) | cloud | Redis | sessions, limits, one-time codes, cache |
| Session tokens | cloud | Redis | sessions, limits, one-time codes, cache |
| Request logging and geo | cloud | Redis | sessions, limits, one-time codes, cache |
| Cloudflare + nginx + Docker host | cloud | App bootstrap | nginx proxies to the API container |
| Account operations | cloud | Amazon S3 | objects |
| Compress, validate, render, publish | cloud | Amazon S3 | objects |
| Compress, validate, render, publish | cloud | EventBridge Scheduler | one-shot schedules |
| Attempt cleanup | cloud | Amazon S3 | objects |
| Win check | cloud | EventBridge Scheduler | one-shot schedules |
| Content generator | cloud | EventBridge Scheduler | one-shot schedules |
| Tournament and leaderboard handler | cloud | EventBridge Scheduler | one-shot schedules |
| Tournament and leaderboard handler | cloud | AWS Secrets Manager | secrets |
| Instagram publish and DM entry | external | Meta Graph API | OAuth, DMs, publish |
| Services (accounts, notifications, leaderboard) | external | OneSignal | push |
| Account operations | external | OneSignal | calls |
| Compress, validate, render, publish | external | Meta Graph API | calls |
| Compress, validate, render, publish | external | OneSignal | calls |
| Win check | external | Meta Graph API | calls |
| Win check | external | OneSignal | calls |
| Content generator | external | OneSignal | calls |
| Notification outbox replay | external | OneSignal | calls |
| Tournament and leaderboard handler | external | GitHub (leaderboard snapshot) | calls |
| Tournament and leaderboard handler | external | OneSignal | calls |
| Notifications | external | OneSignal | push registration |
| Base routes (profile, search, settings, leaderboard) | invoke | Compress, validate, render, publish | invokes |
| Cycle submission | invoke | Compress, validate, render, publish | invokes |
| Face-off creation | invoke | Compress, validate, render, publish | invokes |
| Instagram publish and DM entry | invoke | Compress, validate, render, publish | invokes |
| Events | invoke | Compress, validate, render, publish | invokes |
| Scheduled-task triggers | invoke | Account operations | invokes |
| Scheduled-task triggers | invoke | Win check | invokes |
| Scheduled-task triggers | invoke | Tournament and leaderboard handler | invokes |
| Services (accounts, notifications, leaderboard) | invoke | Account operations | invokes |
| Content generator | invoke | Win check | looks up and arms schedule for |
| Tournament and leaderboard handler | invoke | Compress, validate, render, publish | invokes (leaderboard render) |
| Meta Graph API | webhook | Instagram publish and DM entry | webhooks |

## 5. Who reads and writes which collection

| Collection | Backend packages | Lambdas |
|---|---|---|
| `accepted-faceoff-requests` |  | Account operations, Compress, validate, render, publish, Tournament and leaderboard handler |
| `active_tournament_users` |  | Account operations, Tournament and leaderboard handler |
| `annoucements-collection` |  | Tournament and leaderboard handler |
| `application-config` |  | Tournament and leaderboard handler |
| `arccoins-redeem-collection` |  | Account operations, Win check |
| `block-details` |  | Account operations |
| `comments-collection` |  | Account operations |
| `content-check-collection` |  | Compress, validate, render, publish, Tournament and leaderboard handler |
| `declined-faceoff-requests` |  | Account operations |
| `deleted-creator-identities` |  | Account operations, Win check |
| `eligible-faceoffs-ref-collection` |  | Account operations, Win check |
| `events-collection` | Base routes (profile, search, settings, leaderboard) | Account operations, Compress, validate, render, publish, Tournament and leaderboard handler |
| `events-consent-collection` |  | Account operations |
| `faceoff-creation-tracker-collection` | Cycle submission | Attempt cleanup, Compress, validate, render, publish, Tournament and leaderboard handler |
| `faceoff-details` | Cycle submission, Events | Account operations, Attempt cleanup, Compress, validate, render, publish, Content generator, Tournament and leaderboard handler, Win check |
| `faceoff-notification-ledger` |  | Account operations, Win check |
| `faceoff-outbox` |  | Account operations, Compress, validate, render, publish, Notification outbox replay, Tournament and leaderboard handler, Win check |
| `faceoff-requests` |  | Account operations, Attempt cleanup, Compress, validate, render, publish, Content generator, Tournament and leaderboard handler, Win check |
| `faceoffs-content-collection` |  | Content generator |
| `hashtags-collection` |  | Compress, validate, render, publish, Content generator, Tournament and leaderboard handler, Win check |
| `ig_accounts` |  | Compress, validate, render, publish, Win check |
| `ig_entries` |  | Compress, validate, render, publish |
| `ig_faceoffs` |  | Compress, validate, render, publish |
| `ig_leaderboard_publications` |  | Compress, validate, render, publish |
| `ig_notification_ledger` |  | Compress, validate, render, publish |
| `ig_result_post_publications` |  | Compress, validate, render, publish |
| `instagram-profile-taps` | Base routes (profile, search, settings, leaderboard) |  |
| `leaderboard-snapshots` |  | Compress, validate, render, publish, Tournament and leaderboard handler |
| `messages` |  | Account operations |
| `notification-collection` |  | Account operations, Compress, validate, render, publish, Notification outbox replay, Tournament and leaderboard handler, Win check |
| `pending-cycle-entries` | Cycle submission, Instagram publish and DM entry | Account operations, Tournament and leaderboard handler |
| `report-faceoff-details` |  | Account operations |
| `report-user-details` |  | Account operations |
| `reward-collection` |  | Account operations, Win check |
| `saved-faceoffs` |  | Account operations |
| `searches-collection` |  | Account operations |
| `social-connections` |  | Account operations |
| `source-collection` |  | Content generator |
| `stories-collection` |  | Account operations |
| `tournament-hashtags-collection` |  | Content generator, Tournament and leaderboard handler |
| `tournaments-collection` |  | Account operations, Compress, validate, render, publish, Content generator, Tournament and leaderboard handler |
| `tournaments-ref-collection` |  | Account operations, Content generator, Tournament and leaderboard handler |
| `tournaments-ref-temp-collection` |  | Account operations, Attempt cleanup, Compress, validate, render, publish, Content generator, Tournament and leaderboard handler |
| `user-details` | Authentication (signup, login, OTP), Base routes (profile, search, settings, leaderboard), Cycle submission, Instagram publish and DM entry, Services (accounts, notifications, leaderboard) | Account operations, Compress, validate, render, publish, Content generator, Notification outbox replay, Tournament and leaderboard handler, Win check |
| `user-faceoff-ref-collection` |  | Account operations, Attempt cleanup, Compress, validate, render, publish, Content generator, Tournament and leaderboard handler |
| `votes-collection` |  | Account operations, Win check |
| `won-faceoff-ref-collection` |  | Account operations, Win check |

Backend links come from collection variables used inside route handlers. Collections touched only by non-route helper code do not appear on the backend side.

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> Detailed maps

- [Map 1: libraries and modules](maps/1-libraries-and-modules.md): package imports and third-party libraries per package, Lambda and mobile app.
- [Map 2: endpoints to data](maps/2-endpoints-to-data.md): route packages to collections, Redis, Lambda invokes and external services.
- [Map 3: Lambdas and cloud services](maps/3-lambdas-and-cloud-services.md): which service each Lambda and the backend uses, and the invocation links.
- [Map 4: integrations](maps/4-integrations.md): Meta, Google, Apple, OneSignal, SMTP, GitHub, S3 and in-image media tools.
- Inventories: [route index](reference/route-index.md), [environment variables](reference/environment-variables.md), [collections and indexes](reference/collections-and-indexes.md), [dependencies](reference/dependencies.md).

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> How this map was built, and what it does not show

- Routes, imports and collection use come from parsing the backend source. Lambda wiring comes from the Lambdas' own code and the settings the backend uses to name them. Mobile links come from matching endpoint paths in the app source to routes defined in the backend.
- It shows **direction and kind** of each connection, not call volume or latency.
- It stops at package and module level. Function-level detail lives in the code reference pages.
- Sample-data generators, older folders and backups are not part of it.

<!-- related:start -->
---
## Related documents

**Code reference**
- [Backend: application bootstrap and connection clients](backend/app-bootstrap.md)
- [Backend: request logging, error logs and client IP handling](backend/tracker-and-logs.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](deploy/docker-and-deploy.md)
- [Lambdas: overview](lambdas/README.md)
- [Map 1: libraries and modules](maps/1-libraries-and-modules.md)
- [Map 2: endpoints to data](maps/2-endpoints-to-data.md)
- [Map 3: Lambdas and cloud services](maps/3-lambdas-and-cloud-services.md)
- [Map 4: integrations](maps/4-integrations.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](mobile/requests-layer.md)
- [Collections and indexes](reference/collections-and-indexes.md)
- [Dependency inventory](reference/dependencies.md)
- [Environment variables: names and who reads them](reference/environment-variables.md)
- [Route index: all 305 HTTP routes](reference/route-index.md)

<!-- related:end -->
