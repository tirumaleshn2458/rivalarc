# Documentation map

[Home](README.md) › Map

How the 123 documents connect. Every document ends with a **Related documents** section listing everything it's linked to, grouped by section, and links are two-way: if A points to B, B points back to A.

## Section map
Numbers on the lines are how many document-to-document relationships exist between two sections.

```mermaid
flowchart LR
  S01["01 Architecture"]
  S02["02 Data"]
  S03["03 API"]
  S04["04 Decisions"]
  S05["05 Core systems"]
  S06["06 Integrations & security"]
  S07["07 Infra & ops"]
  S08["08 Incidents"]
  S09["09 Product"]
  S10["10 Code reference"]
  S00["00 Overview"]
  S00 ---|2| S01
  S00 ---|8| S04
  S00 ---|3| S07
  S00 ---|3| S09
  S00 ---|2| S10
  S01 ---|2| S02
  S01 ---|1| S03
  S01 ---|7| S04
  S01 ---|10| S05
  S01 ---|3| S06
  S01 ---|1| S07
  S01 ---|1| S08
  S01 ---|2| S09
  S01 ---|4| S10
  S02 ---|1| S03
  S02 ---|5| S04
  S02 ---|8| S05
  S02 ---|2| S06
  S02 ---|1| S07
  S02 ---|2| S08
  S02 ---|1| S09
  S02 ---|7| S10
  S03 ---|1| S04
  S03 ---|6| S05
  S03 ---|3| S06
  S03 ---|15| S10
  S04 ---|35| S05
  S04 ---|13| S06
  S04 ---|10| S07
  S04 ---|13| S08
  S04 ---|9| S09
  S04 ---|48| S10
  S05 ---|17| S06
  S05 ---|15| S07
  S05 ---|15| S08
  S05 ---|10| S09
  S05 ---|91| S10
  S06 ---|1| S07
  S06 ---|3| S08
  S06 ---|3| S09
  S06 ---|34| S10
  S07 ---|8| S08
  S07 ---|6| S09
  S07 ---|27| S10
  S08 ---|11| S09
  S08 ---|18| S10
  S09 ---|4| S10
```

## How the layers relate
- **Architecture (01–03)** describes *what exists*. **Decisions (04)** explain *why*. **Core systems (05)** go deep on *how each part works*.
- **Incidents (08)** are *what broke*; each links to the system it hit and the decision it changed.
- **Integrations & security (06)** and **Infra & ops (07)** cover the boundaries and the running of the system.
- **Product (09)** holds the *why it existed* and *what was learned*; [engineering lessons](docs/09-product/engineering-lessons.md) points back to the evidence in every other layer.

## Reading paths

| If you are… | Read, in order |
|---|---|
| **Short on time (10 min)** | [By the numbers](docs/00-overview/engineering-by-the-numbers.md) → [System architecture](docs/01-architecture/system-architecture.md) → [Post-mortem](docs/09-product/post-mortem.md) |
| **A backend engineer** | [System design](docs/01-architecture/system-design.md) → [Voting](docs/05-systems/voting.md) → [Submission cycles](docs/05-systems/submission-cycles.md) → [Scheduling](docs/05-systems/scheduling-and-win-check.md) → [ADR-006](docs/04-decisions/006-derived-vote-totals.md) → [ADR-016](docs/04-decisions/016-resumable-publish-state-machine.md) → [Incidents](docs/08-incidents/README.md) |
| **A security reviewer** | [Auth and security](docs/06-integrations-security/auth-security.md) → [ADR-008](docs/04-decisions/008-creator-accounts-separate.md) → [Moderation](docs/05-systems/moderation.md) → [Rate limiting](docs/06-integrations-security/rate-limiting-abuse.md) → [Privacy](docs/06-integrations-security/privacy-data-handling.md) → [Roadmap (gaps)](docs/09-product/roadmap-and-open-problems.md) |
| **Interested in the Instagram integration** | [Meta integration](docs/06-integrations-security/meta-instagram-integration.md) → [ADR-007](docs/04-decisions/007-instagram-business-login-identity.md) → [ADR-009](docs/04-decisions/009-minimal-instagram-scopes.md) → [ADR-010](docs/04-decisions/010-two-meta-auth-paths.md) → [DM intake](docs/05-systems/dm-entry-intake.md) → [ADR-017](docs/04-decisions/017-store-then-process-webhooks.md) → [ADR-016](docs/04-decisions/016-resumable-publish-state-machine.md) |
| **Interested in infra and operations** | [Infrastructure](docs/07-infra-ops/infrastructure.md) → [Deployment](docs/07-infra-ops/deployment.md) → [ADR-003](docs/04-decisions/003-lambda-for-async-work.md) → [ADR-012](docs/04-decisions/012-single-docker-host.md) → [Scaling and cost](docs/07-infra-ops/scaling-and-cost.md) → [ADR-013](docs/04-decisions/013-oracle-cloud-migration-on-hold.md) |
| **Product-minded** | [Features](docs/09-product/features.md) → [Product spec](docs/09-product/product-spec.md) → [Evolution](docs/09-product/product-evolution.md) → [ADR-014](docs/04-decisions/014-weekly-cycles-blind-matching.md) → [Post-mortem](docs/09-product/post-mortem.md) |

## Every document
| Document | Section | Linked to | Words |
|---|---|---:|---:|
| [Changelog](CHANGELOG.md) | root Root | 6 | 546 |
| [Glossary](GLOSSARY.md) | root Root | 10 | 775 |
| [Engineering by the numbers](docs/00-overview/engineering-by-the-numbers.md) | 00 Overview | 11 | 787 |
| [Skills demonstrated](docs/00-overview/skills-demonstrated.md) | 00 Overview | 4 | 590 |
| [Tech stack, and why](docs/00-overview/tech-stack.md) | 00 Overview | 10 | 886 |
| [Sequence diagrams](docs/01-architecture/sequence-diagrams.md) | 01 Architecture | 9 | 936 |
| [System architecture](docs/01-architecture/system-architecture.md) | 01 Architecture | 18 | 983 |
| [System design](docs/01-architecture/system-design.md) | 01 Architecture | 12 | 1125 |
| [Database schema (MongoDB)](docs/02-data/database-schema.md) | 02 Data | 29 | 2059 |
| [API reference](docs/03-api/api-reference.md) | 03 API | 27 | 6437 |
| [ADR-001: One FastAPI monolith](docs/04-decisions/001-monolithic-fastapi.md) | 04 Decisions | 8 | 593 |
| [ADR-002: MongoDB Atlas as the primary store](docs/04-decisions/002-mongodb-atlas.md) | 04 Decisions | 9 | 533 |
| [ADR-003: AWS Lambda for heavy and time-based work](docs/04-decisions/003-lambda-for-async-work.md) | 04 Decisions | 21 | 632 |
| [ADR-004: Moderation state moved from DynamoDB into MongoDB](docs/04-decisions/004-dynamodb-to-mongodb-moderation.md) | 04 Decisions | 8 | 488 |
| [ADR-005: One-shot EventBridge schedules per face-off](docs/04-decisions/005-eventbridge-one-shot-schedules.md) | 04 Decisions | 10 | 505 |
| [ADR-006: Vote totals are derived, never incremented](docs/04-decisions/006-derived-vote-totals.md) | 04 Decisions | 12 | 533 |
| [ADR-007: Instagram Business Login as the creator identity layer](docs/04-decisions/007-instagram-business-login-identity.md) | 04 Decisions | 11 | 484 |
| [ADR-008: Creator accounts are permanently separate](docs/04-decisions/008-creator-accounts-separate.md) | 04 Decisions | 10 | 460 |
| [ADR-009: Request only the scopes you can justify](docs/04-decisions/009-minimal-instagram-scopes.md) | 04 Decisions | 9 | 669 |
| [ADR-010: A separate Facebook Login path for publishing with polls](docs/04-decisions/010-two-meta-auth-paths.md) | 04 Decisions | 8 | 398 |
| [ADR-011: Moderation fails closed](docs/04-decisions/011-fail-closed-moderation.md) | 04 Decisions | 7 | 631 |
| [ADR-012: A single Docker host behind nginx and Cloudflare](docs/04-decisions/012-single-docker-host.md) | 04 Decisions | 13 | 450 |
| [ADR-013: Oracle Cloud migration started, then put on hold](docs/04-decisions/013-oracle-cloud-migration-on-hold.md) | 04 Decisions | 8 | 633 |
| [ADR-014: Weekly submission cycles with blind category matching](docs/04-decisions/014-weekly-cycles-blind-matching.md) | 04 Decisions | 12 | 526 |
| [ADR-015: Poll for live counts instead of WebSockets](docs/04-decisions/015-polling-over-websockets.md) | 04 Decisions | 13 | 420 |
| [ADR-016: Instagram publishing as a leased, resumable state machine](docs/04-decisions/016-resumable-publish-state-machine.md) | 04 Decisions | 11 | 780 |
| [ADR-017: Store webhooks first, process from a claimable queue](docs/04-decisions/017-store-then-process-webhooks.md) | 04 Decisions | 10 | 647 |
| [ADR-018: Publish documentation, not source code](docs/04-decisions/018-docs-not-code.md) | 04 Decisions | 8 | 395 |
| [Admin tooling](docs/05-systems/admin-tooling.md) | 05 Core systems | 10 | 809 |
| [Analytics and usage data](docs/05-systems/analytics.md) | 05 Core systems | 6 | 634 |
| [Caching and Redis](docs/05-systems/caching.md) | 05 Core systems | 16 | 1265 |
| [Instagram DM entry intake](docs/05-systems/dm-entry-intake.md) | 05 Core systems | 18 | 803 |
| [Leaderboards](docs/05-systems/leaderboard.md) | 05 Core systems | 22 | 1363 |
| [Media pipeline: upload → compress → moderate → serve](docs/05-systems/media-pipeline.md) | 05 Core systems | 26 | 1317 |
| [Mobile app (iOS + Android)](docs/05-systems/mobile-app.md) | 05 Core systems | 27 | 978 |
| [Content moderation](docs/05-systems/moderation.md) | 05 Core systems | 15 | 1166 |
| [Notifications](docs/05-systems/notifications.md) | 05 Core systems | 20 | 1526 |
| [Carousel rendering pipeline](docs/05-systems/rendering-pipeline.md) | 05 Core systems | 8 | 1227 |
| [Scheduling and the win check](docs/05-systems/scheduling-and-win-check.md) | 05 Core systems | 30 | 1082 |
| [Weekly submission cycles and blind matching](docs/05-systems/submission-cycles.md) | 05 Core systems | 21 | 979 |
| [Tournaments](docs/05-systems/tournaments.md) | 05 Core systems | 16 | 1427 |
| [Real-time voting](docs/05-systems/voting.md) | 05 Core systems | 30 | 962 |
| [Web properties](docs/05-systems/web-and-marketing.md) | 05 Core systems | 16 | 1131 |
| [Auth and security model](docs/06-integrations-security/auth-security.md) | 06 Integrations & security | 23 | 1434 |
| [Meta / Instagram integration guide](docs/06-integrations-security/meta-instagram-integration.md) | 06 Integrations & security | 29 | 1206 |
| [Privacy and data handling](docs/06-integrations-security/privacy-data-handling.md) | 06 Integrations & security | 26 | 1384 |
| [Rate limiting and abuse prevention](docs/06-integrations-security/rate-limiting-abuse.md) | 06 Integrations & security | 14 | 813 |
| [CI/CD](docs/07-infra-ops/ci-cd.md) | 07 Infra & ops | 11 | 844 |
| [Deployment and rollback](docs/07-infra-ops/deployment.md) | 07 Infra & ops | 19 | 1211 |
| [Infrastructure](docs/07-infra-ops/infrastructure.md) | 07 Infra & ops | 20 | 584 |
| [Observability](docs/07-infra-ops/observability.md) | 07 Infra & ops | 13 | 1243 |
| [Scaling and cost](docs/07-infra-ops/scaling-and-cost.md) | 07 Infra & ops | 11 | 1094 |
| [Testing strategy](docs/07-infra-ops/testing-strategy.md) | 07 Infra & ops | 18 | 902 |
| [001: Dotted usernames corrupted face-off documents](docs/08-incidents/001-dotted-usernames.md) | 08 Incidents | 7 | 668 |
| [002: Vote counts overwritten from a stale copy](docs/08-incidents/002-stale-count-overwrite.md) | 08 Incidents | 10 | 612 |
| [003: Duplicate votes under concurrent requests](docs/08-incidents/003-duplicate-vote-race.md) | 08 Incidents | 12 | 564 |
| [004: ~750 ms UI freeze opening the face-off viewer](docs/08-incidents/004-faceoff-viewer-freeze.md) | 08 Incidents | 5 | 466 |
| [005: Wrong-length Instagram app id broke OAuth](docs/08-incidents/005-instagram-app-id-config.md) | 08 Incidents | 9 | 542 |
| [006: Undecodable videos passed moderation (fail-open)](docs/08-incidents/006-moderation-fail-open.md) | 08 Incidents | 7 | 555 |
| [007: Upload jobs stuck in "processing" forever](docs/08-incidents/007-stuck-job-trackers.md) | 08 Incidents | 7 | 483 |
| [008: A new DM inherited a finished session's category](docs/08-incidents/008-dm-session-inheritance.md) | 08 Incidents | 6 | 451 |
| [009: A retry created duplicate leaderboard snapshots](docs/08-incidents/009-duplicate-leaderboard-snapshots.md) | 08 Incidents | 7 | 576 |
| [010: Results decided but never notified](docs/08-incidents/010-lost-result-notifications.md) | 08 Incidents | 5 | 452 |
| [Engineering lessons](docs/09-product/engineering-lessons.md) | 09 Product | 20 | 868 |
| [Post-mortem](docs/09-product/post-mortem.md) | 09 Product | 10 | 810 |
| [Product evolution](docs/09-product/product-evolution.md) | 09 Product | 7 | 597 |
| [Product spec](docs/09-product/product-spec.md) | 09 Product | 11 | 880 |
| [Roadmap and open problems](docs/09-product/roadmap-and-open-problems.md) | 09 Product | 11 | 973 |
| [User flows and design](docs/09-product/user-flows-and-design.md) | 09 Product | 11 | 743 |
| [Backend: application bootstrap and connection clients](docs/10-code/backend/app-bootstrap.md) | 10 Code reference | 14 | 1388 |
| [Backend: authentication, sessions and tokens](docs/10-code/backend/authentication.md) | 10 Code reference | 18 | 2279 |
| [Backend: base routes (profile, search, settings, notifications, leaderboard)](docs/10-code/backend/base-routes.md) | 10 Code reference | 12 | 1752 |
| [Backend: configuration files and settings loader](docs/10-code/backend/config-files.md) | 10 Code reference | 22 | 1377 |
| [Backend: face-offs, votes, comments, messages, stories and content retrieval](docs/10-code/backend/core-faceoffs-interactions-stories.md) | 10 Code reference | 15 | 2403 |
| [Backend: cycle submission package (weekly entries)](docs/10-code/backend/cycle-submission-package.md) | 10 Code reference | 15 | 1726 |
| [Backend: database layer, models and schemas](docs/10-code/backend/database-layer.md) | 10 Code reference | 12 | 1090 |
| [Backend: competition events and tournaments](docs/10-code/backend/events.md) | 10 Code reference | 11 | 1281 |
| [Backend: Instagram publishing and DM entry intake](docs/10-code/backend/instagram-publish.md) | 10 Code reference | 19 | 3101 |
| [Backend: scheduling helpers (EventBridge Scheduler clients)](docs/10-code/backend/scheduled-tasks.md) | 10 Code reference | 13 | 777 |
| [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](docs/10-code/backend/services.md) | 10 Code reference | 11 | 1071 |
| [Backend: test suite (pytest)](docs/10-code/backend/tests.md) | 10 Code reference | 8 | 1153 |
| [Backend: request logging, error logs and client IP handling](docs/10-code/backend/tracker-and-logs.md) | 10 Code reference | 7 | 805 |
| [Connection map](docs/10-code/connection-map.md) | 10 Code reference | 13 | 3375 |
| [Deploy: Dockerfile, Compose, nginx templates and deploy script](docs/10-code/deploy/docker-and-deploy.md) | 10 Code reference | 11 | 1219 |
| [Lambdas: overview](docs/10-code/lambdas/README.md) | 10 Code reference | 14 | 552 |
| [Lambda: account operations](docs/10-code/lambdas/account-operations.md) | 10 Code reference | 11 | 1006 |
| [Lambda: compress, validate and render (media and Instagram posts)](docs/10-code/lambdas/compress-validation.md) | 10 Code reference | 18 | 1637 |
| [Lambda: face-off attempt cleanup](docs/10-code/lambdas/faceoff-attempt-cleanup.md) | 10 Code reference | 8 | 575 |
| [Lambda: face-off win check](docs/10-code/lambdas/faceoff-win-check.md) | 10 Code reference | 15 | 995 |
| [Lambda: generate content (replay face-offs)](docs/10-code/lambdas/generate-content.md) | 10 Code reference | 7 | 489 |
| [Lambda: notification outbox replay](docs/10-code/lambdas/notification-outbox-replay.md) | 10 Code reference | 9 | 482 |
| [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](docs/10-code/lambdas/tournament-handle.md) | 10 Code reference | 15 | 1265 |
| [Map 1: libraries and modules](docs/10-code/maps/1-libraries-and-modules.md) | 10 Code reference | 8 | 1457 |
| [Map 2: endpoints to data](docs/10-code/maps/2-endpoints-to-data.md) | 10 Code reference | 7 | 621 |
| [Map 3: Lambdas and cloud services](docs/10-code/maps/3-lambdas-and-cloud-services.md) | 10 Code reference | 7 | 649 |
| [Map 4: integrations](docs/10-code/maps/4-integrations.md) | 10 Code reference | 17 | 581 |
| [Mobile: build configuration, scripts, patches and tests](docs/10-code/mobile/build-release-tests.md) | 10 Code reference | 8 | 1068 |
| [Mobile: RivalarcUI component kit and design system](docs/10-code/mobile/component-kit.md) | 10 Code reference | 5 | 1878 |
| [Mobile project: engineering tooling and generated audit documents](docs/10-code/mobile/engineering-tooling-and-audits.md) | 10 Code reference | 6 | 1066 |
| [Mobile: native Android project](docs/10-code/mobile/native-android.md) | 10 Code reference | 6 | 657 |
| [Mobile: native iOS project](docs/10-code/mobile/native-ios.md) | 10 Code reference | 5 | 615 |
| [Mobile: navigation, routes and deep links](docs/10-code/mobile/navigation.md) | 10 Code reference | 7 | 802 |
| [Mobile: request layer (HTTP client, endpoints and token handling)](docs/10-code/mobile/requests-layer.md) | 10 Code reference | 11 | 1563 |
| [Mobile: screens by feature group](docs/10-code/mobile/screens.md) | 10 Code reference | 15 | 3118 |
| [Mobile: state, query cache and push setup](docs/10-code/mobile/state-and-cache.md) | 10 Code reference | 5 | 658 |
| [Mobile: utilities, hooks, camera and styles](docs/10-code/mobile/utils-hooks-styles.md) | 10 Code reference | 6 | 856 |
| [Collections and indexes](docs/10-code/reference/collections-and-indexes.md) | 10 Code reference | 6 | 1942 |
| [Dependency inventory](docs/10-code/reference/dependencies.md) | 10 Code reference | 7 | 1670 |
| [Environment variables: names and who reads them](docs/10-code/reference/environment-variables.md) | 10 Code reference | 9 | 1275 |
| [Route index: all 305 HTTP routes](docs/10-code/reference/route-index.md) | 10 Code reference | 13 | 9814 |
| [Route logic: deactivate, delete and restore an account](docs/10-code/routes/account-lifecycle.md) | 10 Code reference | 5 | 954 |
| [Route logic: sign-up, sign-in and sessions](docs/10-code/routes/auth-and-sessions.md) | 10 Code reference | 4 | 1781 |
| [Route logic: weekly cycle submission and review](docs/10-code/routes/cycle-submission-and-review.md) | 10 Code reference | 5 | 1038 |
| [Route logic: events, tournament events and event entries](docs/10-code/routes/events-and-tournament-entries.md) | 10 Code reference | 5 | 1055 |
| [Route logic: face-off creation and media upload](docs/10-code/routes/faceoff-upload-and-creation.md) | 10 Code reference | 7 | 1117 |
| [Route logic: Instagram face-off publishing and the message webhook](docs/10-code/routes/instagram-publishing-and-webhook.md) | 10 Code reference | 3 | 1336 |
| [Route logic: voting, follows, blocks and comments](docs/10-code/routes/voting-and-social.md) | 10 Code reference | 8 | 1026 |
| [TestOps: backend (internal admin API)](docs/10-code/testops/backend.md) | 10 Code reference | 4 | 1261 |
| [TestOps: frontend and configuration](docs/10-code/testops/frontend-and-config.md) | 10 Code reference | 3 | 595 |
| [Web: leaderboard data feed (JSON files)](docs/10-code/web/leaderboard-data-feed.md) | 10 Code reference | 9 | 584 |
| [Web: Instagram publish dashboard (ig-publish)](docs/10-code/web/publish-page.md) | 10 Code reference | 6 | 690 |
| [Web: marketing home, rankings, showcase and legal pages](docs/10-code/web/static-pages.md) | 10 Code reference | 7 | 913 |
| [Web: Instagram submission wizard (ig-submit)](docs/10-code/web/submission-wizard.md) | 10 Code reference | 8 | 812 |

Conventions for adding or changing documents are in [STYLE.md](STYLE.md).
