# Changelog

<!-- nav:start -->
[Home](README.md) › Changelog
[Glossary](GLOSSARY.md) →
<!-- nav:end -->

High-level timeline of the project, taken from the commit history (509 commits on the main repository) and project notes.

| When | Milestone |
|---|---|
| Oct 2024 | Repository started. Core API, auth and face-off model. Most active early months: Oct–Nov 2024 |
| Late 2024 – 2025 | Backend migrated to FastAPI; moderation storage moved from DynamoDB to MongoDB ([ADR-004](docs/04-decisions/004-dynamodb-to-mongodb-moderation.md)) |
| 2025 | Mobile app on iOS and Android; clans, events, tournaments, stories, ArcCoins |
| 2025 | Serverless pipeline: media compression and moderation, win check, notifications outbox |
| May–Sep 2026 | Weekly submission cycles with blind category matching; Instagram Business Login as creator identity |
| Oct 2026 | Busiest month (148 commits): Oracle Cloud migration put on hold (13 Oct) ([ADR-013](docs/04-decisions/013-oracle-cloud-migration-on-hold.md)); Meta app setup complete (~22 Oct); DM intake, resumable Instagram publisher, rendered carousels and leaderboards |
| Nov 2026 | Final commits (latest 18 Nov). Web-first fan-wars format tested |
| Late Nov – Dec 2026 | Project parked; engineering documentation published |


## Engineering changes recorded in the code (undated)
Dates for these are not recorded in the code, so they are listed by theme, not by month. Each was found as an explanatory comment next to a fix.
| Area | Change | Why |
|---|---|---|
| Media | Video bitrate floor narrowed to short clips; constant-quality setting removed | A fixed floor made longer videos exceed the size target; two rate-control modes conflicted ([media pipeline](docs/05-systems/media-pipeline.md)) |
| Media | Compressed output written to a new key instead of over the original | Retries were recompressing and losing quality ([media pipeline](docs/05-systems/media-pipeline.md)) |
| Moderation | Three-outcome verdicts; frame interval floored; sampling doubled | Fail-open and mislabelling bugs ([incident 006](docs/08-incidents/006-moderation-fail-open.md)) |
| Leaderboard | Snapshot saved before the GitHub push; push failure no longer aborts the run | A retry could duplicate the snapshot ([incident 009](docs/08-incidents/009-duplicate-leaderboard-snapshots.md)) |
| Account deletion | Tournament check repeated at the irreversible step | The grace period could outlast tournament entry ([privacy](docs/06-integrations-security/privacy-data-handling.md)) |
| Notifications | Direct write with dedupe, outbox as fallback, preference re-checked at replay | Lost and duplicate notifications ([incident 010](docs/08-incidents/010-lost-result-notifications.md)) |
| Tournaments | Round lock with staleness; lock released only after the database is consistent | Double-advance and stuck rounds ([tournaments](docs/05-systems/tournaments.md)) |
| Auth | Refresh rotation with replay detection; legacy session format migrated on read | Token theft defence; no forced logout ([auth](docs/06-integrations-security/auth-security.md)) |
| Config | Required-schedule validation at startup; sample data refused in production | Quiet misconfiguration ([leaderboard](docs/05-systems/leaderboard.md)) |

## Documentation history
| Stage | What was added |
|---|---|
| First publication | Overview, architecture, systems, decisions, incidents, product pages |
| Deepening | Every system document rewritten against the code; decisions expanded with options and consequences; incidents rewritten with root causes and prevention |
| Linking | Shared navigation frame, two-way related-document links, a generated map ([MAP.md](MAP.md), [STYLE.md](STYLE.md)) |

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-004: Moderation state moved from DynamoDB into MongoDB](docs/04-decisions/004-dynamodb-to-mongodb-moderation.md)
- [ADR-013: Oracle Cloud migration started, then put on hold](docs/04-decisions/013-oracle-cloud-migration-on-hold.md)
- [ADR-014: Weekly submission cycles with blind category matching](docs/04-decisions/014-weekly-cycles-blind-matching.md)

**Product**
- [Post-mortem](docs/09-product/post-mortem.md)
- [Product evolution](docs/09-product/product-evolution.md)

**Overview**
- [Engineering by the numbers](docs/00-overview/engineering-by-the-numbers.md)

<!-- related:end -->
