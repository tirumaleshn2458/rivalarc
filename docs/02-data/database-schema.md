# Database schema (MongoDB)

<!-- nav:start -->
[Home](../../README.md) › [02 Data](README.md) › Database schema (MongoDB)
<!-- nav:end -->

One MongoDB Atlas database holds 67 collections (44 with a shared handle in the table setup, the rest opened in the Instagram pipeline, the Lambdas and single modules), in four groups: **core social app**, **competition**, **Instagram pipeline**, and **operational ledgers**. Indexes are created idempotently at API startup, by a startup hook that skips index creation if the database can't be reached, and by each Lambda for the collections it owns.

> Conventions: collection names are kebab-case in the original app (`faceoff-details`) and snake_case in the newer Instagram pipeline (`ig_entries`). Timestamps are UTC ISO-8601 strings in older collections and BSON dates in newer ones. Both forms are parsed defensively.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-lambda-mongo-eventbridge-dark.svg">
  <img alt="Built with Instagram, AWS Lambda, MongoDB, EventBridge" src="../../assets/stacks/instagram-lambda-mongo-eventbridge-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> Entity-relationship overview

```mermaid
%%{init: {"theme":"neutral"}}%%
erDiagram
  USER ||--o{ FACEOFF_REF : "participates (user-faceoff-ref)"
  FACEOFF ||--o{ FACEOFF_REF : ""
  FACEOFF ||--o{ VOTE : "votes-collection"
  USER ||--o{ VOTE : "voted_by"
  FACEOFF ||--o{ COMMENT : ""
  USER ||--o{ NOTIFICATION : ""
  USER ||--o{ CONNECTION : "follows"
  USER ||--o{ CYCLE_ENTRY : "submits"
  CYCLE_ENTRY }o--|| FACEOFF : "paired into"
  TOURNAMENT ||--o{ FACEOFF : "rounds"
  EVENT ||--o{ TOURNAMENT : ""
  USER ||--o{ WON_REF : ""
  USER ||--o{ ARCCOINS_REDEEM : ""
  IG_ACCOUNT ||--o{ IG_ENTRY : "received via DM/hashtag"
  IG_ACCOUNT ||--o{ IG_FACEOFF : "publish runs"
  IG_FACEOFF }o--|| FACEOFF : "mirrored as native face-off"
  IG_ACCOUNT ||--o{ IG_WEBHOOK_EVENT : ""
  IG_ACCOUNT ||--o{ IG_INTAKE_SESSION : "per DM sender"
```

## <img src="../../assets/icons/layers.svg" width="22" height="22" align="top"> Core collections

### `user-details`: accounts and profiles
| Field group | Fields |
|---|---|
| Identity | `user_id`, `username` (unique), `email`, password (bcrypt hash; null for Instagram-only creator accounts) |
| Linked providers | `instagram.instagram_user_id` (unique, sparse), `auth_provider_accounts.{google,apple,instagram}.provider_account_id` (each unique, sparse) |
| Profile | `bio`, `profile_picture`, `private`, `profile_picture_pending*` (moderation in flight) |
| Preferences | `email_notifications`, `push_notifications`, `faceoff-preferences`, `ex_faceoff_opt_in` |
| Lifecycle | `account_status`, `account_active`, `account_deactivated*`, `account_deleted*`, `delete_requested_at`, `scheduled_delete_at`, `deactivation_processing`, `instagram_unlinking` |
| Stats (written by win-check) | `in_decided_faceoffs`, `won_faceoffs`, `draw_faceoffs`, `total_votes` |
| Activity | `last_login`, `last_active_at`, `unread_notifications_count`, per-feed `*_last_viewed_timestamp` |

### `faceoff-details`: one document per face-off
| Field | Notes |
|---|---|
| `faceoff_id` | 60–70 char random id; unique with `timestamp` |
| `type` | `image` / `video` |
| `post_type`, `faceoff_mode` | e.g. `faceoff` + `duo`; group modes allow up to 5 entries |
| `featured_hashtag` | the category or tournament hashtag |
| `status` | `initiated → processing → request-awaiting / waiting-for-vote → live → completed`, or `failed` / `rejected` |
| `entry_details` | **map keyed by entrant username** → `{total_votes, disabled, caption, stream, stream_link, stream_thumbnail_url, stream_media_id, source_validation, safe, ...}` |
| `start_time`, `end_time`, `voting_starttime` | the voting window (default 7 days, configurable 1–7) |
| `voting_mode` | `app-voting` (default), `instagram-voting`, `both-voting`, legacy `mix` |
| `result` | `{status: win/draw, winner_entry_id, votes_by_entry, total_votes, winning_percent, losing_percent, percent_diff, voting_source, concluded_at}`, plus per-source counts for `both-voting` |
| `winners` | compatibility array (all tied entrants on a draw) |
| `create_attempt_id` | idempotency key (unique partial index) |
| `win_check_schedule_status` | whether the EventBridge schedule was written |
| `tournament_id`, `event_id` | set for tournament and event face-offs |
| `total_views`, `last_viewed_at` | engagement counters |

> **Design note:** keying `entry_details` by username made reads simple. It also made the username a *path segment* in updates, which broke for usernames containing dots. See [incident 001](../08-incidents/001-dotted-usernames.md).

### `votes-collection`: the source of truth for in-app votes
`{faceoff_id, voted_by, voted_to, device_id, timestamp}`. **Unique `(faceoff_id, voted_by)`.** Totals on the face-off are always rebuilt from this collection.

### Social and content
| Collection | Purpose | Key index |
|---|---|---|
| `social-connections` | follow graph | `(username, follows, timestamp)` |
| `comments-collection` / `reported-comments` | comments and reports | `(faceoff_id, commented_by, timestamp)` |
| `saved-faceoffs` | bookmarks | unique `(faceoff_id, username)` |
| `messages` | direct messages (24 h retention) | `(from, to, timestamp)` |
| `stories-collection` | 24 h stories | — |
| `block-details`, `report-user-details`, `report-faceoff-details`, `report-clan-collection` | safety | — |
| `hashtags-collection` | hashtag registry and trending counts | unique `hashtag` |
| `searches-collection` | recent searches | — |
| `notification-collection` | in-app inbox | `(username, createdAt)`, `(username, read, createdAt)`, **unique `(username, dedupe_key)`**, **TTL on `expiresAt`** |

## <img src="../../assets/icons/layers.svg" width="22" height="22" align="top"> Competition collections

| Collection | Purpose | Key index |
|---|---|---|
| `user-faceoff-ref-collection` | user ↔ face-off membership (fast profile queries) | unique `(faceoff_id, username)` |
| `won-faceoff-ref-collection`, `eligible-faceoffs-ref-collection` | wins and reward eligibility | unique `(faceoff_id, username)` |
| `faceoff-requests`, `accepted-…`, `declined-…` | invite/challenge flow | unique `(faceoff_id, guest)` on accepted |
| `faceoff-creation-tracker-collection` | async creation job tracker | unique `job_id`; unique `(username, create_attempt_id)`; cleanup index |
| `content-check-collection` | items held for manual moderation review | — |
| Cycle entries collection | weekly submission cycle entries | see below |
| `tournaments-collection`, `tournaments-ref-collection`, `tournaments-ref-temp-collection`, `active_tournament_users` | tournament rounds and progression | unique `(tournament_id, faceoff_id, timestamp)`; unique `(username, tournament_id)` |
| `events-collection`, `event-*`, `annoucements-collection` | events and announcements | — |
| `clans-collection`, `clan-members-collection`, `clan-requests-collection`, `clan-search-collection` | clans | unique `(clan_name, username, timestamp)` |
| `arccoins-redeem-collection` | reward ledger (30-day redemption window) | unique `redeem_id`; `(user_id, status, created_at)`; `(status, expires_at)` |
| `leaderboard-snapshots` | precomputed boards | `(board, generated_at desc)` — the API only reads the newest snapshot |
| `application-config` | runtime config docs (cycle window, publish schedule) | `_id` |

### Cycle entries: invariants expressed as indexes
| Index | Guarantees |
|---|---|
| unique `(user, provider, source_media_id, processing_status)` where `processing_status = unprocessed` | the same post can't be pending twice |
| unique `(provider, source_media_id)` for Instagram | one Instagram post enters at most once, ever |
| unique `(user, provider, current_category)` where status ∈ {unprocessed, matching} | one open entry per creator per category |
| unique `(user, provider, session_key)` for single-entry-per-session mode | one entry per creator per cycle (when that mode is on) |
| `(review_status, processing_status, current_category, media_type)` | the matching lookup |

Entry lifecycle: `unprocessed → matching (claimed with attempt id) → processed (faceoff_id set)`. A claim stuck in `matching` for more than 30 minutes is recovered to `unprocessed`.

## <img src="../../assets/icons/layers.svg" width="22" height="22" align="top"> Instagram pipeline collections

| Collection | Purpose | Notable indexes |
|---|---|---|
| `ig_accounts` | connected host accounts (encrypted tokens, config, hashtags, opt-ins) | unique `ig_user_id` |
| `ig_entries` | entries received for Instagram face-offs | unique `(ig_account_id, media.media_id)`; status/creator lookups |
| `ig_faceoffs` | publish runs (resumable state machine rows) | **unique partial `ig_account_id` where `active: true`**, so only one run per account |
| `ig_webhook_events` | durable webhook inbox | unique `event_key`; unique sparse `message_mids`; claim-ready `(status, next_attempt_at, received_at)`; TTL |
| `ig_intake_sessions` | DM conversation state per sender | unique `(ig_account_id, sender_igsid)`; TTL 7 d |
| `ig_dm_reply_ledger` | idempotent reply delivery | unique `(account, sender, state, window)`; TTL 7 d |
| `ig_dm_daily_usage`, `ig_creator_limits`, `ig_dm_sender_cache` | per-sender caps and caching | unique compound keys; TTL on cache |
| `ig_api_usage` | Graph API calls per account per lane per hour | unique `(account, lane, hour)`; TTL |
| `ig_locks` | distributed leases | unique `key`; TTL on `expires_at` |
| `ig_notification_ledger`, `ig_faceoff_dm_notification_ledger` | notify-once guarantees | unique `(ig_faceoff_id, creator)` |
| `ig_alerts` | operational alerts | **unique partial `(account, code, target_key)` where `status: open`**, so alerts dedupe until resolved |
| `ig_result_post_publications`, `ig_leaderboard_publications` | result and leaderboard posts | unique `publication_key` |
| `ig_admin_log` | admin action audit | `(ig_account_id, at desc)` |

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Operational and lifecycle collections

| Collection | Purpose |
|---|---|
| `faceoff-outbox`, `faceoff-notification-ledger` | notification outbox and delivery ledger (replayed by a Lambda) |
| `deleted-creator-identities` | unique `(provider, provider_account_id)`, which stops a deleted creator from being silently recreated by a later DM or hashtag |
| `reward-collection` | ArcCoins awards |
| `declined-faceoff-requests` | records of invitations a user declined (written when a request is declined) |
| `event-archive-collection` | archived copies of event documents (inserted when an event is archived) |
| `event-notify-collection` | per-user event reminders opted in or out, unique on `(event_id, username, timestamp)` |
| `events-consent-collection` | per-user events consent, read and updated atomically (find-and-update) |
| `instagram-profile-taps` | one document per tap on a creator's Instagram link: `tapped_by`, `target_username`, `timestamp` |
| `tournament-hashtags-collection` | the latest tournament hashtags, read newest-first with a limit of 7 |

## TTL usage summary

| Data | Expiry |
|---|---|
| Notifications | per-document `expiresAt` (default 24–48 h, minimum 60 s) |
| Webhook events | fixed TTL after receipt |
| DM sessions, reply ledger | 7 days |
| Locks, sender cache | at `expires_at` |
| API usage counters | fixed TTL on `hour` |

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> Unique constraints inventory (verified against the index declarations)

Uniqueness is the project's main concurrency tool, so every unique index is listed with what it prevents.

| Collection | Unique key | Prevents |
|---|---|---|
| `user-details` | `username` | Two accounts with one username |
| `user-details` | Instagram user id (sparse) and Instagram, Google and Apple provider account ids (each sparse) | One external identity mapped to two accounts ([ADR-008](../04-decisions/008-creator-accounts-separate.md)) |
| `deleted-creator-identities` | provider and provider account id | Duplicate deletion records |
| `faceoff-details` | face-off id with timestamp | Duplicate face-offs |
| `faceoff-details` | create attempt id (partial: non-empty only) | A retried creation producing a second face-off |
| `faceoff-creation-tracker-collection` | job id, and username with create attempt id (partial) | Duplicate job trackers |
| `votes-collection` | face-off and voter | Two votes from one voter ([incident 003](../08-incidents/003-duplicate-vote-race.md)) |
| `saved-faceoffs` | face-off and username | Duplicate bookmarks |
| `user-faceoff-ref-collection`, `won-faceoff-ref-collection`, `eligible-faceoffs-ref-collection` | face-off and username | Duplicate reference rows |
| `accepted-faceoff-requests` | face-off and guest | Accepting an invitation twice |
| `hashtags-collection` | hashtag | Duplicate hashtag records |
| `notification-collection` | username and dedupe key (partial: string keys) | Duplicate notifications ([notifications](../05-systems/notifications.md)) |
| `arccoins-redeem-collection` | redeem id | Duplicate redemptions |
| Weekly-submission pending entries | post per provider while unprocessed; open entry per user, provider and category; one per session | Entering the same post twice, two open entries in a category ([submission cycles](../05-systems/submission-cycles.md)) |
| `tournaments-collection`, tournament references, active tournament users | tournament id (with timestamp), tournament and face-off, username and tournament | Duplicate bracket rows, joining a tournament twice |
| `clans-collection`, clan members, clan requests, event notify | clan id, clan and username, event and username (each with timestamp where used) | Duplicate membership and requests |
Partial indexes apply a uniqueness rule only to documents that carry the field, which is how optional idempotency keys can coexist with older records.

## TTL indexes

| Collection | Field | Behaviour |
|---|---|---|
| `notification-collection` | `expiresAt` | Documents are removed when that time passes |
| Instagram webhook events, API usage counters, locks, sender cache, intake sessions, reply ledger | per-collection time field | Removed automatically (fixed lifetimes; 7 days for intake sessions and the reply ledger) ([privacy](../06-integrations-security/privacy-data-handling.md)) |

## Index count

74 `create_index` declarations exist in the in-scope backend: 43 in the main app's table setup, 29 in the Instagram pipeline's storage setup and 2 in its routes; 47 are unique and 7 are time-to-live. The full list is in [collections and indexes](../10-code/reference/collections-and-indexes.md). The count is by declaration, not by live index, since a declaration can be skipped if it already exists.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)
- [System design](../01-architecture/system-design.md)
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-002: MongoDB Atlas as the primary store](../04-decisions/002-mongodb-atlas.md)
- [ADR-004: Moderation state moved from DynamoDB into MongoDB](../04-decisions/004-dynamodb-to-mongodb-moderation.md)
- [ADR-006: Vote totals are derived, never incremented](../04-decisions/006-derived-vote-totals.md)
- [ADR-008: Creator accounts are permanently separate](../04-decisions/008-creator-accounts-separate.md)
- [ADR-017: Store webhooks first, process from a claimable queue](../04-decisions/017-store-then-process-webhooks.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Leaderboards](../05-systems/leaderboard.md)
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Notifications](../05-systems/notifications.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)
- [Weekly submission cycles and blind matching](../05-systems/submission-cycles.md)
- [Tournaments](../05-systems/tournaments.md)
- [Real-time voting](../05-systems/voting.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Infrastructure and operations**
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Incidents**
- [001: Dotted usernames corrupted face-off documents](../08-incidents/001-dotted-usernames.md)
- [003: Duplicate votes under concurrent requests](../08-incidents/003-duplicate-vote-race.md)

**Product**
- [Roadmap and open problems](../09-product/roadmap-and-open-problems.md)

**Code reference**
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: cycle submission package (weekly entries)](../10-code/backend/cycle-submission-package.md)
- [Backend: database layer, models and schemas](../10-code/backend/database-layer.md)
- [Backend: competition events and tournaments](../10-code/backend/events.md)
- [Map 2: endpoints to data](../10-code/maps/2-endpoints-to-data.md)
- [Collections and indexes](../10-code/reference/collections-and-indexes.md)

<!-- related:end -->
