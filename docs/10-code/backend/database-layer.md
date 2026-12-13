# Backend: database layer, models and schemas

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: database layer, models and schemas
← [Backend: cycle submission package (weekly entries)](cycle-submission-package.md)  ·  [Backend: competition events and tournaments](events.md) →
<!-- nav:end -->

The data-access classes the routers call, the collection and index definitions, and the helper modules for mail bodies, signed URLs, locations and request schemas.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/mongo-s3-lambda-python-instagram-dark.svg">
  <img alt="Built with MongoDB, Amazon S3, AWS Lambda, Python, Instagram" src="../../../assets/stacks/mongo-s3-lambda-python-instagram-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

`database` wraps each domain (users, face-offs, votes, comments, messages, stories, clans, tournaments, events, announcements, search, arcCoin redemption, connections) in a class, and AllTables declares every collection variable and creates the indexes at startup. `models` holds non-persistent helpers and `schemas` holds request models for sign-in flows ([database schema](../../02-data/database-schema.md)).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/database-layer/fit-1-dark.svg">
  <img alt="Diagram: Routers → Domain classes: User, Faceoffdb, Votes, Comments, ... → AllTables: collection variables → MongoDB At" src="../../../assets/pages/10-code/backend/database-layer/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/database-layer/flow-dark.svg">
  <img alt="Step by step flow of Backend: database layer, models and schemas" src="../../../assets/pages/10-code/backend/database-layer/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | AllTables opens the database and binds every collection to a module-level variable. |
| 2 | `create_db_indexes` runs at startup and calls `_safe_create_index` for each index, so an index that already exists or conflicts is logged instead of stopping startup. |
| 3 | Domain classes expose methods such as vote insert, face-off retrieval and follow checks; `insertVote` is an upsert on the unique `(faceoff_id, voted_by)` key ([incident 3](../../08-incidents/003-duplicate-vote-race.md)). |
| 4 | urls builds signed upload and view URLs for videos, images, cover pictures and profile pictures, and the Lambda validation URL. |
| 5 | mailbody holds the mail templates, including moderation notices. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Almost every router and service imports a domain class or a collection variable from `AllTables`.

**Talks to**

- Internal packages imported: `config`, `connections`, `database`, `main`, `models`, `services`, `tracker`
- MongoDB through one client, S3 signing for upload and view URLs (urls).

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **bcrypt** | Password hashing | [Docs](https://pypi.org/project/bcrypt/) |
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **botocore** | Low-level AWS client | [Docs](https://botocore.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `accepted_faceoff_requests_collection`, `active_tournament_users_collection`, `annoucements_collection`, `application_config_collection`, `arccoins_redeem_collection`, `cycle_entries_collection`, `block_collection`, `check_content_collection`, `clan_member_collection`, `clan_requests_collection`, `clan_search_collection`, `clans_collection`, `comments_collection`, `connection_collection`, `declined_faceoff_requests_collection`, `deleted_creator_identities_collection`, `event_notify_collection`, `events_archive_collection`, `events_collection`, `events_consent_collection`, `faceoff_collection`, `faceoff_requests_collection`, `hashtags_collection`, `instagram_profile_tap_collection`, `job_tracker_collection`, `leaderboard_snapshots_collection`, `messages_collection`, `notifications_collection`, `report_clan_collection`, `report_faceoff_collection`, `report_user_collection`, `reported_comments_collection`, `saved_faceoffs_collection`, `searches_collection`, `selected_faceoffs_ref_collection`, `stories_collection`, `tournament_hashtag_collection`, `tournament_ref_collection`, `tournament_ref_temp_collection`, `tournaments_collection`, `user_faceoff_ref_collection`, `users_collection`, `votes_collection`, `won_faceoff_ref_collection`

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **MongoDB with explicit indexes** ([ADR-002](../../04-decisions/002-mongodb-atlas.md)); uniqueness is enforced by the database, not only by code.
- **Derived counts.** Totals are computed from source documents, not incremented in place ([ADR-006](../../04-decisions/006-derived-vote-totals.md)).
- **Domain classes.** Queries sit with the domain, so routers do not build Mongo filters.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Mongo server selection timeout 5,000 ms ([configuration files](config-files.md)).

| Constant | Value | Defined in |
|---|---|---|
| `READY_TO_REDEEM` | `ready_to_redeem` | ArcCoinsRedeem |
| `REDEEMED` | `redeemed` | ArcCoinsRedeem |
| `EXPIRED` | `expired` | ArcCoinsRedeem |
| `ROUND_ANNOUNCEMENT_TYPE` | `NEXT_ROUND_FACEOFFS_ANNOUNCEMENT` | Announcements |
| `ROUND_LIVE_TYPE` | `ROUND_LIVE` | Announcements |
| `ROUND_RESULTS_TYPE` | `ROUND_RESULTS` | Announcements |
| `FINAL_RESULT_TYPE` | `FINAL_RESULT` | Announcements |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Index creation conflict: logged and skipped, startup continues.
- Duplicate vote: upsert, no second document.
- Unreachable database: handlers fail with a logged error; `/health` is unaffected.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Connection strings come from the environment and are never recorded here.
- Signed URLs are generated per request with short lifetimes and are not stored.
- Personal data fields and their retention are described in [privacy](../../06-integrations-security/privacy-data-handling.md).

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** unique indexes close known races; the class-per-domain layout is easy to find.

**Weaknesses:** Faceoffs is 1 and Utils bundles five unrelated classes (`Manage`, `Notifications`, `HandleEntities`, `Settings`, `RetrieveInfo`). The cycle entries collection keeps an older name in the database; [database schema](../../02-data/database-schema.md) lists the real names.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../../02-data/database-schema.md)

**Decisions**
- [ADR-002: MongoDB Atlas as the primary store](../../04-decisions/002-mongodb-atlas.md)
- [ADR-006: Vote totals are derived, never incremented](../../04-decisions/006-derived-vote-totals.md)

**Core systems**
- [Caching and Redis](../../05-systems/caching.md)
- [Real-time voting](../../05-systems/voting.md)

**Integrations and security**
- [Privacy and data handling](../../06-integrations-security/privacy-data-handling.md)

**Incidents**
- [002: Vote counts overwritten from a stale copy](../../08-incidents/002-stale-count-overwrite.md)
- [003: Duplicate votes under concurrent requests](../../08-incidents/003-duplicate-vote-race.md)

**Code reference**
- [Backend: configuration files and settings loader](config-files.md)
- [Backend: cycle submission package (weekly entries)](cycle-submission-package.md)
- [Backend: competition events and tournaments](events.md)
- [Collections and indexes](../reference/collections-and-indexes.md)

<!-- related:end -->
