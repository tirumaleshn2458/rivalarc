# Documentation map

[Home](README.md) › Map

How the 124 documents connect. Every document ends with a **Related documents** section listing everything it's linked to, grouped by section, and links are two-way: if A points to B, B points back to A.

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
  S03 ---|1| S09
  S03 ---|15| S10
  S04 ---|35| S05
  S04 ---|13| S06
  S04 ---|10| S07
  S04 ---|13| S08
  S04 ---|15| S09
  S04 ---|48| S10
  S05 ---|17| S06
  S05 ---|15| S07
  S05 ---|15| S08
  S05 ---|24| S09
  S05 ---|91| S10
  S06 ---|1| S07
  S06 ---|3| S08
  S06 ---|7| S09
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
| [Engineering by the numbers](docs/00-overview/engineering-by-the-numbers.md) | 00 Overview | 11 | 819 |
| [Skills demonstrated](docs/00-overview/skills-demonstrated.md) | 00 Overview | 4 | 596 |
| [Tech stack, and why](docs/00-overview/tech-stack.md) | 00 Overview | 10 | 854 |
| [Sequence diagrams](docs/01-architecture/sequence-diagrams.md) | 01 Architecture | 9 | 976 |
| [System architecture](docs/01-architecture/system-architecture.md) | 01 Architecture | 18 | 1016 |
| [System design](docs/01-architecture/system-design.md) | 01 Architecture | 12 | 1155 |
| [Database schema (MongoDB)](docs/02-data/database-schema.md) | 02 Data | 29 | 2110 |
| [API reference](docs/03-api/api-reference.md) | 03 API | 28 | 6457 |
| [ADR-001: One FastAPI monolith](docs/04-decisions/001-monolithic-fastapi.md) | 04 Decisions | 8 | 605 |
| [ADR-002: MongoDB Atlas as the primary store](docs/04-decisions/002-mongodb-atlas.md) | 04 Decisions | 9 | 551 |
| [ADR-003: AWS Lambda for heavy and time-based work](docs/04-decisions/003-lambda-for-async-work.md) | 04 Decisions | 21 | 639 |
| [ADR-004: Moderation state moved from DynamoDB into MongoDB](docs/04-decisions/004-dynamodb-to-mongodb-moderation.md) | 04 Decisions | 8 | 519 |
| [ADR-005: One-shot EventBridge schedules per face-off](docs/04-decisions/005-eventbridge-one-shot-schedules.md) | 04 Decisions | 10 | 517 |
| [ADR-006: Vote totals are derived, never incremented](docs/04-decisions/006-derived-vote-totals.md) | 04 Decisions | 13 | 556 |
| [ADR-007: Instagram Business Login as the creator identity layer](docs/04-decisions/007-instagram-business-login-identity.md) | 04 Decisions | 11 | 507 |
| [ADR-008: Creator accounts are permanently separate](docs/04-decisions/008-creator-accounts-separate.md) | 04 Decisions | 11 | 480 |
| [ADR-009: Request only the scopes you can justify](docs/04-decisions/009-minimal-instagram-scopes.md) | 04 Decisions | 9 | 708 |
| [ADR-010: A separate Facebook Login path for publishing with polls](docs/04-decisions/010-two-meta-auth-paths.md) | 04 Decisions | 8 | 420 |
| [ADR-011: Moderation fails closed](docs/04-decisions/011-fail-closed-moderation.md) | 04 Decisions | 8 | 642 |
| [ADR-012: A single Docker host behind nginx and Cloudflare](docs/04-decisions/012-single-docker-host.md) | 04 Decisions | 13 | 470 |
| [ADR-013: Oracle Cloud migration started, then put on hold](docs/04-decisions/013-oracle-cloud-migration-on-hold.md) | 04 Decisions | 8 | 666 |
| [ADR-014: Weekly submission cycles with blind category matching](docs/04-decisions/014-weekly-cycles-blind-matching.md) | 04 Decisions | 13 | 548 |
| [ADR-015: Poll for live counts instead of WebSockets](docs/04-decisions/015-polling-over-websockets.md) | 04 Decisions | 13 | 430 |
| [ADR-016: Instagram publishing as a leased, resumable state machine](docs/04-decisions/016-resumable-publish-state-machine.md) | 04 Decisions | 12 | 813 |
| [ADR-017: Store webhooks first, process from a claimable queue](docs/04-decisions/017-store-then-process-webhooks.md) | 04 Decisions | 11 | 669 |
| [ADR-018: Publish documentation, not source code](docs/04-decisions/018-docs-not-code.md) | 04 Decisions | 8 | 411 |
| [Admin tooling](docs/05-systems/admin-tooling.md) | 05 Core systems | 11 | 830 |
| [Analytics and usage data](docs/05-systems/analytics.md) | 05 Core systems | 7 | 665 |
| [Caching and Redis](docs/05-systems/caching.md) | 05 Core systems | 17 | 1298 |
| [Instagram DM entry intake](docs/05-systems/dm-entry-intake.md) | 05 Core systems | 19 | 835 |
| [Leaderboards](docs/05-systems/leaderboard.md) | 05 Core systems | 23 | 1373 |
| [Media pipeline: upload → compress → moderate → serve](docs/05-systems/media-pipeline.md) | 05 Core systems | 27 | 1362 |
| [Mobile app (iOS + Android)](docs/05-systems/mobile-app.md) | 05 Core systems | 28 | 1011 |
| [Content moderation](docs/05-systems/moderation.md) | 05 Core systems | 16 | 1188 |
| [Notifications](docs/05-systems/notifications.md) | 05 Core systems | 21 | 1528 |
| [Carousel rendering pipeline](docs/05-systems/rendering-pipeline.md) | 05 Core systems | 8 | 1245 |
| [Scheduling and the win check](docs/05-systems/scheduling-and-win-check.md) | 05 Core systems | 31 | 1105 |
| [Weekly submission cycles and blind matching](docs/05-systems/submission-cycles.md) | 05 Core systems | 22 | 1014 |
| [Tournaments](docs/05-systems/tournaments.md) | 05 Core systems | 17 | 1468 |
| [Real-time voting](docs/05-systems/voting.md) | 05 Core systems | 31 | 948 |
| [Web properties](docs/05-systems/web-and-marketing.md) | 05 Core systems | 17 | 1168 |
| [Auth and security model](docs/06-integrations-security/auth-security.md) | 06 Integrations & security | 24 | 1483 |
| [Meta / Instagram integration guide](docs/06-integrations-security/meta-instagram-integration.md) | 06 Integrations & security | 30 | 1225 |
| [Privacy and data handling](docs/06-integrations-security/privacy-data-handling.md) | 06 Integrations & security | 27 | 1418 |
| [Rate limiting and abuse prevention](docs/06-integrations-security/rate-limiting-abuse.md) | 06 Integrations & security | 15 | 840 |
| [CI/CD](docs/07-infra-ops/ci-cd.md) | 07 Infra & ops | 11 | 839 |
| [Deployment and rollback](docs/07-infra-ops/deployment.md) | 07 Infra & ops | 19 | 1243 |
| [Infrastructure](docs/07-infra-ops/infrastructure.md) | 07 Infra & ops | 20 | 559 |
| [Observability](docs/07-infra-ops/observability.md) | 07 Infra & ops | 13 | 1268 |
| [Scaling and cost](docs/07-infra-ops/scaling-and-cost.md) | 07 Infra & ops | 11 | 1119 |
| [Testing strategy](docs/07-infra-ops/testing-strategy.md) | 07 Infra & ops | 18 | 942 |
| [001: Dotted usernames corrupted face-off documents](docs/08-incidents/001-dotted-usernames.md) | 08 Incidents | 7 | 672 |
| [002: Vote counts overwritten from a stale copy](docs/08-incidents/002-stale-count-overwrite.md) | 08 Incidents | 10 | 615 |
| [003: Duplicate votes under concurrent requests](docs/08-incidents/003-duplicate-vote-race.md) | 08 Incidents | 12 | 567 |
| [004: ~750 ms UI freeze opening the face-off viewer](docs/08-incidents/004-faceoff-viewer-freeze.md) | 08 Incidents | 5 | 483 |
| [005: Wrong-length Instagram app id broke OAuth](docs/08-incidents/005-instagram-app-id-config.md) | 08 Incidents | 9 | 560 |
| [006: Undecodable videos passed moderation (fail-open)](docs/08-incidents/006-moderation-fail-open.md) | 08 Incidents | 7 | 569 |
| [007: Upload jobs stuck in "processing" forever](docs/08-incidents/007-stuck-job-trackers.md) | 08 Incidents | 7 | 488 |
| [008: A new DM inherited a finished session's category](docs/08-incidents/008-dm-session-inheritance.md) | 08 Incidents | 6 | 460 |
| [009: A retry created duplicate leaderboard snapshots](docs/08-incidents/009-duplicate-leaderboard-snapshots.md) | 08 Incidents | 7 | 587 |
| [010: Results decided but never notified](docs/08-incidents/010-lost-result-notifications.md) | 08 Incidents | 5 | 458 |
| [Engineering lessons](docs/09-product/engineering-lessons.md) | 09 Product | 20 | 917 |
| [Features](docs/09-product/features.md) | 09 Product | 28 | 2796 |
| [Post-mortem](docs/09-product/post-mortem.md) | 09 Product | 10 | 822 |
| [Product evolution](docs/09-product/product-evolution.md) | 09 Product | 8 | 763 |
| [Product spec](docs/09-product/product-spec.md) | 09 Product | 12 | 897 |
| [Roadmap and open problems](docs/09-product/roadmap-and-open-problems.md) | 09 Product | 11 | 987 |
| [User flows and design](docs/09-product/user-flows-and-design.md) | 09 Product | 12 | 695 |
| [Backend: application bootstrap and connection clients](docs/10-code/backend/app-bootstrap.md) | 10 Code reference | 14 | 1389 |
| [Backend: authentication, sessions and tokens](docs/10-code/backend/authentication.md) | 10 Code reference | 18 | 1996 |
| [Backend: base routes (profile, search, settings, notifications, leaderboard)](docs/10-code/backend/base-routes.md) | 10 Code reference | 12 | 1670 |
| [Backend: configuration files and settings loader](docs/10-code/backend/config-files.md) | 10 Code reference | 22 | 1285 |
| [Backend: face-offs, votes, comments, messages, stories and content retrieval](docs/10-code/backend/core-faceoffs-interactions-stories.md) | 10 Code reference | 15 | 2127 |
| [Backend: cycle submission package (weekly entries)](docs/10-code/backend/cycle-submission-package.md) | 10 Code reference | 15 | 1603 |
| [Backend: database layer, models and schemas](docs/10-code/backend/database-layer.md) | 10 Code reference | 12 | 863 |
| [Backend: competition events and tournaments](docs/10-code/backend/events.md) | 10 Code reference | 11 | 1212 |
| [Backend: Instagram publishing and DM entry intake](docs/10-code/backend/instagram-publish.md) | 10 Code reference | 19 | 2599 |
| [Backend: scheduling helpers (EventBridge Scheduler clients)](docs/10-code/backend/scheduled-tasks.md) | 10 Code reference | 13 | 761 |
| [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](docs/10-code/backend/services.md) | 10 Code reference | 11 | 1031 |
| [Backend: test suite (pytest)](docs/10-code/backend/tests.md) | 10 Code reference | 8 | 1013 |
| [Backend: request logging, error logs and client IP handling](docs/10-code/backend/tracker-and-logs.md) | 10 Code reference | 7 | 845 |
| [Connection map](docs/10-code/connection-map.md) | 10 Code reference | 13 | 3164 |
| [Deploy: Dockerfile, Compose, nginx templates and deploy script](docs/10-code/deploy/docker-and-deploy.md) | 10 Code reference | 11 | 1153 |
| [Lambdas: overview](docs/10-code/lambdas/README.md) | 10 Code reference | 14 | 527 |
| [Lambda: account operations](docs/10-code/lambdas/account-operations.md) | 10 Code reference | 11 | 1112 |
| [Lambda: compress, validate and render (media and Instagram posts)](docs/10-code/lambdas/compress-validation.md) | 10 Code reference | 18 | 1789 |
| [Lambda: face-off attempt cleanup](docs/10-code/lambdas/faceoff-attempt-cleanup.md) | 10 Code reference | 8 | 1214 |
| [Lambda: face-off win check](docs/10-code/lambdas/faceoff-win-check.md) | 10 Code reference | 15 | 1022 |
| [Lambda: generate content (replay face-offs)](docs/10-code/lambdas/generate-content.md) | 10 Code reference | 7 | 580 |
| [Lambda: notification outbox replay](docs/10-code/lambdas/notification-outbox-replay.md) | 10 Code reference | 9 | 584 |
| [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](docs/10-code/lambdas/tournament-handle.md) | 10 Code reference | 15 | 1269 |
| [Map 1: libraries and modules](docs/10-code/maps/1-libraries-and-modules.md) | 10 Code reference | 8 | 1469 |
| [Map 2: endpoints to data](docs/10-code/maps/2-endpoints-to-data.md) | 10 Code reference | 7 | 610 |
| [Map 3: Lambdas and cloud services](docs/10-code/maps/3-lambdas-and-cloud-services.md) | 10 Code reference | 7 | 617 |
| [Map 4: integrations](docs/10-code/maps/4-integrations.md) | 10 Code reference | 17 | 550 |
| [Mobile: build configuration, scripts, patches and tests](docs/10-code/mobile/build-release-tests.md) | 10 Code reference | 8 | 971 |
| [Mobile: RivalarcUI component kit and design system](docs/10-code/mobile/component-kit.md) | 10 Code reference | 5 | 764 |
| [Mobile project: engineering tooling and generated audit documents](docs/10-code/mobile/engineering-tooling-and-audits.md) | 10 Code reference | 6 | 656 |
| [Mobile: native Android project](docs/10-code/mobile/native-android.md) | 10 Code reference | 6 | 539 |
| [Mobile: native iOS project](docs/10-code/mobile/native-ios.md) | 10 Code reference | 5 | 483 |
| [Mobile: navigation, routes and deep links](docs/10-code/mobile/navigation.md) | 10 Code reference | 7 | 803 |
| [Mobile: request layer (HTTP client, endpoints and token handling)](docs/10-code/mobile/requests-layer.md) | 10 Code reference | 11 | 1166 |
| [Mobile: screens by feature group](docs/10-code/mobile/screens.md) | 10 Code reference | 15 | 1268 |
| [Mobile: state, query cache and push setup](docs/10-code/mobile/state-and-cache.md) | 10 Code reference | 5 | 646 |
| [Mobile: utilities, hooks, camera and styles](docs/10-code/mobile/utils-hooks-styles.md) | 10 Code reference | 6 | 785 |
| [Collections and indexes](docs/10-code/reference/collections-and-indexes.md) | 10 Code reference | 6 | 1924 |
| [Dependency inventory](docs/10-code/reference/dependencies.md) | 10 Code reference | 7 | 1698 |
| [Environment variables: names and who reads them](docs/10-code/reference/environment-variables.md) | 10 Code reference | 9 | 1299 |
| [Route index: all 305 HTTP routes](docs/10-code/reference/route-index.md) | 10 Code reference | 13 | 9814 |
| [Route logic: deactivate, delete and restore an account](docs/10-code/routes/account-lifecycle.md) | 10 Code reference | 5 | 968 |
| [Route logic: sign-up, sign-in and sessions](docs/10-code/routes/auth-and-sessions.md) | 10 Code reference | 4 | 1750 |
| [Route logic: weekly cycle submission and review](docs/10-code/routes/cycle-submission-and-review.md) | 10 Code reference | 5 | 970 |
| [Route logic: events, tournament events and event entries](docs/10-code/routes/events-and-tournament-entries.md) | 10 Code reference | 5 | 1069 |
| [Route logic: face-off creation and media upload](docs/10-code/routes/faceoff-upload-and-creation.md) | 10 Code reference | 7 | 1131 |
| [Route logic: Instagram face-off publishing and the message webhook](docs/10-code/routes/instagram-publishing-and-webhook.md) | 10 Code reference | 3 | 1345 |
| [Route logic: voting, follows, blocks and comments](docs/10-code/routes/voting-and-social.md) | 10 Code reference | 8 | 994 |
| [TestOps: backend (internal admin API)](docs/10-code/testops/backend.md) | 10 Code reference | 4 | 1011 |
| [TestOps: frontend and configuration](docs/10-code/testops/frontend-and-config.md) | 10 Code reference | 3 | 520 |
| [Web: leaderboard data feed (JSON files)](docs/10-code/web/leaderboard-data-feed.md) | 10 Code reference | 9 | 615 |
| [Web: Instagram publish dashboard (ig-publish)](docs/10-code/web/publish-page.md) | 10 Code reference | 6 | 659 |
| [Web: marketing home, rankings, showcase and legal pages](docs/10-code/web/static-pages.md) | 10 Code reference | 7 | 715 |
| [Web: Instagram submission wizard (ig-submit)](docs/10-code/web/submission-wizard.md) | 10 Code reference | 8 | 843 |

Conventions for adding or changing documents are in [STYLE.md](STYLE.md).
