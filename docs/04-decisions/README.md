# Architecture Decision Records

<!-- nav:start -->
[Home](../../README.md) › 04 Decisions
<!-- nav:end -->

Each ADR records one decision: the context, the options, what was chosen, and what it cost. The status reflects where the code ended up.

| # | Decision | Status |
|---|---|---|
| [001](001-monolithic-fastapi.md) | One FastAPI monolith instead of services | Accepted |
| [002](002-mongodb-atlas.md) | MongoDB Atlas as the primary store | Accepted |
| [003](003-lambda-for-async-work.md) | AWS Lambda for heavy and time-based work | Accepted |
| [004](004-dynamodb-to-mongodb-moderation.md) | Move moderation state from DynamoDB into MongoDB | Accepted (supersedes the first design) |
| [005](005-eventbridge-one-shot-schedules.md) | One-shot EventBridge schedules per face-off | Accepted |
| [006](006-derived-vote-totals.md) | Vote totals are derived, never incremented | Accepted |
| [007](007-instagram-business-login-identity.md) | Instagram Business Login as the creator identity layer | Accepted |
| [008](008-creator-accounts-separate.md) | Creator accounts kept permanently separate from email/Google/Apple accounts | Accepted |
| [009](009-minimal-instagram-scopes.md) | Request only the Instagram scopes each flow needs (`instagram_business_basic` for creator login) | Accepted |
| [010](010-two-meta-auth-paths.md) | Separate Facebook Login path for publishing with polls | Accepted |
| [011](011-fail-closed-moderation.md) | Moderation fails closed | Accepted |
| [012](012-single-docker-host.md) | Single Docker host behind nginx and Cloudflare | Accepted |
| [013](013-oracle-cloud-migration-on-hold.md) | Oracle Cloud migration started, then put on hold | On hold |
| [014](014-weekly-cycles-blind-matching.md) | Weekly submission cycles with blind category matching (pivot from direct challenges) | Accepted |
| [015](015-polling-over-websockets.md) | Poll for live counts instead of WebSockets | Accepted |
| [016](016-resumable-publish-state-machine.md) | Instagram publishing as a leased, resumable state machine | Accepted |
| [017](017-store-then-process-webhooks.md) | Store webhooks first, process from a claimable queue | Accepted |
| [018](018-docs-not-code.md) | Publish documentation, not source code | Accepted |
