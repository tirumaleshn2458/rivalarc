# Collections and indexes

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Collections and indexes
← [Mobile: utilities, hooks, camera and styles](../mobile/utils-hooks-styles.md)  ·  [Dependency inventory](dependencies.md) →
<!-- nav:end -->

The MongoDB layer as the code declares it: 67 distinct collections used by the in-scope backend and Lambdas, and 74 index declarations (47 unique, 7 time-to-live). 44 of the collections have a shared handle in AllTables; the rest are opened in the Instagram publish package, the Lambdas or single modules.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

This is the inventory view of the [database layer](../backend/database-layer.md) and the [database schema](../../02-data/database-schema.md). It lists what exists; the schema page explains why.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/reference/collections-and-indexes/purposea-1-dark.svg">
  <img alt="Diagram: Backend packages → MongoDB: collections → Lambda functions → Index declarations" src="../../../assets/pages/10-code/reference/collections-and-indexes/purposea-1-light.svg" width="100%">
</picture>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> Collections

| Collection | Index declarations | Used by (routes and Lambdas, from the scan) |
|---|---|---|
| `accepted-faceoff-requests` | 1 | Lambda account_operations, Lambda compress-validation, Lambda tournament_handle |
| `active_tournament_users` | 2 | Lambda account_operations, Lambda tournament_handle |
| `annoucements-collection` | 0 | Lambda tournament_handle |
| `application-config` | 0 | Lambda tournament_handle |
| `arccoins-redeem-collection` | 3 | Lambda account_operations, Lambda faceoff_win_check |
| `pending cycle entries` | 5 | Lambda account_operations, Lambda tournament_handle, core/cycle, core/instagram_publish |
| `block-details` | 0 | Lambda account_operations |
| `clan-members-collection` | 1 | – |
| `clan-requests-collection` | 1 | – |
| `clan-search-collection` | 0 | – |
| `clans-collection` | 1 | – |
| `comments-collection` | 1 | Lambda account_operations |
| `content-check-collection` | 0 | Lambda compress-validation, Lambda tournament_handle |
| `declined-faceoff-requests` | 0 | Lambda account_operations |
| `deleted-creator-identities` | 1 | Lambda account_operations, Lambda faceoff_win_check |
| `eligible-faceoffs-ref-collection` | 1 | Lambda account_operations, Lambda faceoff_win_check |
| `event-archive-collection` | 0 | – |
| `event-notify-collection` | 1 | – |
| `events-collection` | 0 | Lambda account_operations, Lambda compress-validation, Lambda tournament_handle, base |
| `events-consent-collection` | 0 | Lambda account_operations |
| `faceoff-creation-tracker-collection` | 3 | Lambda compress-validation, Lambda faceoff_attempt_cleanup, Lambda tournament_handle, core/cycle |
| `faceoff-details` | 2 | Lambda account_operations, Lambda compress-validation, Lambda faceoff_attempt_cleanup, Lambda faceoff_win_check, Lambda  |
| `faceoff-notification-ledger` | 0 | Lambda account_operations, Lambda faceoff_win_check |
| `faceoff-outbox` | 0 | Lambda account_operations, Lambda compress-validation, Lambda faceoff_win_check, Lambda notification_outbox_replay, Lamb |
| `faceoff-requests` | 1 | Lambda account_operations, Lambda compress-validation, Lambda faceoff_attempt_cleanup, Lambda faceoff_win_check, Lambda  |
| `faceoffs-content-collection` | 0 | Lambda generate_content |
| `hashtags-collection` | 1 | Lambda compress-validation, Lambda faceoff_win_check, Lambda generate_content, Lambda tournament_handle |
| `ig_accounts` | 1 | Lambda compress-validation, Lambda faceoff_win_check |
| `ig_admin_log` | 1 | – |
| `ig_alerts` | 1 | – |
| `ig_api_usage` | 2 | – |
| `ig_creator_limits` | 1 | – |
| `ig_dm_daily_usage` | 1 | – |
| `ig_dm_reply_ledger` | 2 | – |
| `ig_dm_sender_cache` | 2 | – |
| `ig_entries` | 4 | Lambda compress-validation |
| `ig_faceoff_dm_notification_ledger` | 2 | – |
| `ig_faceoffs` | 2 | Lambda compress-validation |
| `ig_intake_sessions` | 3 | – |
| `ig_leaderboard_publications` | 0 | Lambda compress-validation |
| `ig_locks` | 2 | – |
| `ig_notification_ledger` | 1 | Lambda compress-validation |
| `ig_result_post_publications` | 0 | Lambda compress-validation |
| `ig_webhook_events` | 4 | – |
| `instagram-profile-taps` | 0 | base |
| `instagram-publish-jobs` | 0 | – |
| `leaderboard-snapshots` | 1 | Lambda compress-validation, Lambda tournament_handle |
| `messages` | 1 | Lambda account_operations |
| `notification-collection` | 4 | Lambda account_operations, Lambda compress-validation, Lambda faceoff_win_check, Lambda notification_outbox_replay, Lamb |
| `report-clan-collection` | 0 | – |
| `report-faceoff-details` | 0 | Lambda account_operations |
| `report-user-details` | 0 | Lambda account_operations |
| `reported-comments` | 0 | – |
| `reward-collection` | 0 | Lambda account_operations, Lambda faceoff_win_check |
| `saved-faceoffs` | 1 | Lambda account_operations |
| `searches-collection` | 0 | Lambda account_operations |
| `social-connections` | 1 | Lambda account_operations |
| `source-collection` | 0 | Lambda generate_content |
| `stories-collection` | 0 | Lambda account_operations |
| `tournament-hashtags-collection` | 0 | Lambda generate_content, Lambda tournament_handle |
| `tournaments-collection` | 1 | Lambda account_operations, Lambda compress-validation, Lambda generate_content, Lambda tournament_handle |
| `tournaments-ref-collection` | 1 | Lambda account_operations, Lambda generate_content, Lambda tournament_handle |
| `tournaments-ref-temp-collection` | 0 | Lambda account_operations, Lambda compress-validation, Lambda faceoff_attempt_cleanup, Lambda generate_content, Lambda t |
| `user-details` | 5 | Lambda account_operations, Lambda compress-validation, Lambda faceoff_win_check, Lambda generate_content, Lambda notific |
| `user-faceoff-ref-collection` | 1 | Lambda account_operations, Lambda compress-validation, Lambda faceoff_attempt_cleanup, Lambda generate_content, Lambda t |
| `votes-collection` | 1 | Lambda account_operations, Lambda faceoff_win_check |
| `won-faceoff-ref-collection` | 1 | Lambda account_operations, Lambda faceoff_win_check |

## Index declarations

| Collection | Keys | Options | File |
|---|---|---|---|
| `accepted-faceoff-requests` | `[('faceoff_id', 1), ('guest', 1)]` | unique=True, name='accepted_faceoff_request_unique_idx' | AllTables |
| `active_tournament_users` | `[('username', 1), ('active', 1)]` | name='active_tournament_user_lookup_idx' | AllTables |
| `active_tournament_users` | `[('username', 1), ('tournament_id', 1)]` | unique=True, name='active_tournament_user_unique_idx' | AllTables |
| `arccoins-redeem-collection` | `[('redeem_id', 1)]` | unique=True | AllTables |
| `arccoins-redeem-collection` | `[('status', 1), ('expires_at', 1)]` | – | AllTables |
| `arccoins-redeem-collection` | `[('user_id', 1), ('status', 1), ('created_at', -1)]` | – | AllTables |
| `pending cycle entries` | `[('provider', 1), ('source_media_id', 1)]` | unique=True, partialFilterExpression={'provider': 'instagram', 'source_media_id': {'$gt': ''}}, name='cycle_source_media_unique_idx' | AllTables |
| `pending cycle entries` | `[('review_status', 1), ('processing_status', 1), ('current_category', 1), ('media_type', 1)]` | name='cycle_matching_lookup_idx' | AllTables |
| `pending cycle entries` | `[('user', 1), ('provider', 1), ('current_category', 1)]` | unique=True, partialFilterExpression={'provider': 'instagram', 'processing_status': {'$in': ['unprocessed', 'matching']}}, name='cycle_active_category_unique_idx' | AllTables |
| `pending cycle entries` | `[('user', 1), ('provider', 1), ('session_key', 1)]` | unique=True, partialFilterExpression={'provider': 'instagram', 'submission_mode': 'single_entry_per_session', 'session_key': {'$gt': ''}}, name='cycle_strict_session_entry_unique_idx' | AllTables |
| `pending cycle entries` | `[('user', 1), ('provider', 1), ('source_media_id', 1), ('processing_status', 1)]` | unique=True, partialFilterExpression={'processing_status': 'unprocessed'}, name='cycle_pending_media_unique_idx' | AllTables |
| `clan-members-collection` | `[('clan_name', 1), ('username', 1), ('timestamp', 1)]` | unique=True | AllTables |
| `clan-requests-collection` | `[('clan_name', 1), ('username', 1), ('timestamp', 1)]` | unique=True | AllTables |
| `clans-collection` | `[('clan_id', 1), ('timestamp', 1)]` | unique=True | AllTables |
| `collection` | `'publication_key'` | unique=True, name='ig_result_post_publication_key' | routes |
| `collection` | `[('ig_account_id', 1), ('created_at', -1)]` | name='ig_result_post_account_created' | routes |
| `comments-collection` | `[('faceoff_id', 1), ('commented_by', 1), ('timestamp', -1)]` | – | AllTables |
| `deleted-creator-identities` | `[('provider', 1), ('provider_account_id', 1)]` | unique=True, name='deleted_creator_identity_unique_idx' | AllTables |
| `eligible-faceoffs-ref-collection` | `[('faceoff_id', 1), ('username', 1)]` | unique=True | AllTables |
| `event-notify-collection` | `[('event_id', 1), ('username', 1), ('timestamp', 1)]` | unique=True | AllTables |
| `faceoff-creation-tracker-collection` | `[('cleanup_required', 1), ('cleanup_after', 1)]` | name='job_tracker_cleanup_idx' | AllTables |
| `faceoff-creation-tracker-collection` | `[('job_id', 1)]` | unique=True | AllTables |
| `faceoff-creation-tracker-collection` | `[('username', 1), ('create_attempt_id', 1)]` | unique=True, partialFilterExpression={'create_attempt_id': {'$type': 'string', '$ne': ''}} | AllTables |
| `faceoff-details` | `[('create_attempt_id', 1)]` | unique=True, partialFilterExpression={'create_attempt_id': {'$gt': ''}}, name='faceoff_create_attempt_idx' | AllTables |
| `faceoff-details` | `[('faceoff_id', 1), ('timestamp', -1)]` | unique=True | AllTables |
| `faceoff-requests` | `[('faceoff_id', 1), ('guest', 1), ('timestamp', -1)]` | – | AllTables |
| `hashtags-collection` | `[('hashtag', 1)]` | unique=True | AllTables |
| `ig_accounts` | `[('ig_user_id', ASCENDING)]` | unique=True | storage |
| `ig_admin_log` | `[('ig_account_id', ASCENDING), ('at', DESCENDING)]` | – | storage |
| `ig_alerts` | `[('ig_account_id', ASCENDING), ('code', ASCENDING), ('target_key', ASCENDING)]` | unique=True, partialFilterExpression={'status': 'open'}, name='ig_open_alert' | storage |
| `ig_api_usage` | `[('hour', ASCENDING)]` | expireAfterSeconds=API_USAGE_TTL_SECONDS | storage |
| `ig_api_usage` | `[('ig_account_id', ASCENDING), ('lane', ASCENDING), ('hour', ASCENDING)]` | unique=True | storage |
| `ig_creator_limits` | `[('ig_account_id', ASCENDING), ('creator_ig_user_id', ASCENDING)]` | unique=True | storage |
| `ig_dm_daily_usage` | `[('ig_account_id', ASCENDING), ('sender_igsid', ASCENDING), ('day', ASCENDING)]` | unique=True | storage |
| `ig_dm_reply_ledger` | `[('created_at', ASCENDING)]` | expireAfterSeconds=7 * 24 * 60 * 60 | storage |
| `ig_dm_reply_ledger` | `[('ig_account_id', ASCENDING), ('sender_igsid', ASCENDING), ('state', ASCENDING), ('window', ASCENDING)]` | unique=True | storage |
| `ig_dm_sender_cache` | `[('expires_at', ASCENDING)]` | expireAfterSeconds=0 | storage |
| `ig_dm_sender_cache` | `[('ig_account_id', ASCENDING), ('sender_igsid', ASCENDING)]` | unique=True | storage |
| `ig_entries` | `[('ig_account_id', ASCENDING), ('creator.ig_user_id', ASCENDING), ('status', ASCENDING), ('created_at', ASCENDING)]` | – | storage |
| `ig_entries` | `[('ig_account_id', ASCENDING), ('media.media_id', ASCENDING)]` | unique=True | storage |
| `ig_entries` | `[('ig_account_id', ASCENDING), ('media.sha256', ASCENDING)]` | unique=True, partialFilterExpression={'media.sha256': {'$exists': True}}, name='ig_entry_media_sha_unique' | storage |
| `ig_entries` | `[('ig_account_id', ASCENDING), ('status', ASCENDING), ('created_at', DESCENDING)]` | – | storage |
| `ig_faceoff_dm_notification_ledger` | `[('ig_faceoff_id', ASCENDING), ('creator_ig_user_id', ASCENDING)]` | unique=True | storage |
| `ig_faceoff_dm_notification_ledger` | `[('status', ASCENDING), ('next_attempt_at', ASCENDING)]` | – | storage |
| `ig_faceoffs` | `[('ig_account_id', ASCENDING), ('status', ASCENDING), ('created_at', DESCENDING)]` | – | storage |
| `ig_faceoffs` | `[('ig_account_id', ASCENDING)]` | unique=True, partialFilterExpression={'active': True}, name='ig_one_active_account' | storage |
| `ig_intake_sessions` | `[('expires_at', ASCENDING)]` | expireAfterSeconds=7 * 24 * 60 * 60 | storage |
| `ig_intake_sessions` | `[('ig_account_id', ASCENDING), ('sender_igsid', ASCENDING)]` | unique=True | storage |
| `ig_intake_sessions` | `[('status', ASCENDING), ('expires_at', ASCENDING)]` | – | storage |
| `ig_locks` | `[('expires_at', ASCENDING)]` | expireAfterSeconds=0 | storage |
| `ig_locks` | `[('key', ASCENDING)]` | unique=True | storage |
| `ig_notification_ledger` | `[('ig_faceoff_id', ASCENDING), ('creator_ig_user_id', ASCENDING)]` | unique=True | storage |
| `ig_webhook_events` | `[('event_key', ASCENDING)]` | unique=True | storage |
| `ig_webhook_events` | `[('message_mids', ASCENDING)]` | unique=True, sparse=True, name='ig_webhook_message_mid_unique' | storage |
| `ig_webhook_events` | `[('received_at', ASCENDING)]` | expireAfterSeconds=WEBHOOK_TTL_SECONDS | storage |
| `ig_webhook_events` | `[('status', ASCENDING), ('next_attempt_at', ASCENDING), ('received_at', ASCENDING)]` | name='ig_webhook_claim_ready' | storage |
| `leaderboard-snapshots` | `[('board', 1), ('generated_at', -1)]` | name='leaderboard_board_latest_idx' | AllTables |
| `messages` | `[('from', 1), ('to', 1), ('timestamp', 1)]` | – | AllTables |
| `notification-collection` | `'expiresAt'` | expireAfterSeconds=0 | AllTables |
| `notification-collection` | `[('username', 1), ('createdAt', -1)]` | name='notification_user_created_idx' | AllTables |
| `notification-collection` | `[('username', 1), ('dedupe_key', 1)]` | unique=True, partialFilterExpression={'dedupe_key': {'$type': 'string', '$ne': ''}}, name='notification_user_dedupe_idx' | AllTables |
| `notification-collection` | `[('username', 1), ('read', 1), ('createdAt', -1)]` | name='notification_user_read_created_idx' | AllTables |
| `saved-faceoffs` | `[('faceoff_id', 1), ('username', 1)]` | unique=True | AllTables |
| `social-connections` | `[('username', 1), ('follows', 1), ('timestamp', -1)]` | – | AllTables |
| `tournaments-collection` | `[('tournament_id', 1), ('timestamp', 1)]` | unique=True | AllTables |
| `tournaments-ref-collection` | `[('tournament_id', 1), ('faceoff_id', 1), ('timestamp', 1)]` | unique=True | AllTables |
| `user-details` | `[('auth_provider_accounts.apple.provider_account_id', 1)]` | unique=True, sparse=True, name='apple_identity_unique_idx' | AllTables |
| `user-details` | `[('auth_provider_accounts.google.provider_account_id', 1)]` | unique=True, sparse=True, name='google_identity_unique_idx' | AllTables |
| `user-details` | `[('auth_provider_accounts.instagram.provider_account_id', 1)]` | unique=True, sparse=True, name='instagram_provider_identity_unique_idx' | AllTables |
| `user-details` | `[('instagram.instagram_user_id', 1)]` | unique=True, sparse=True, name='instagram_identity_unique_idx' | AllTables |
| `user-details` | `[('username', 1)]` | unique=True | AllTables |
| `user-faceoff-ref-collection` | `[('faceoff_id', 1), ('username', 1)]` | unique=True | AllTables |
| `votes-collection` | `[('faceoff_id', 1), ('voted_by', 1)]` | unique=True | AllTables |
| `won-faceoff-ref-collection` | `[('faceoff_id', 1), ('username', 1)]` | unique=True | AllTables |

## How this page was produced

Parsed with Python's `ast`: each `_safe_create_index(...)` and `.create_index(...)` call in the in-scope backend is one declaration; collection names come from the handle file, subscripts and the Lambda scan. The weekly-cycle entries collection appears under a reworded name.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits of this page

Indexes created by the Lambdas or by hand in the database are not listed, and an index call inside a loop counts once. A collection that appears with 0 declarations may still be indexed in the database. The "used by" column only knows collections the scan attributed to a route or Lambda.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../../02-data/database-schema.md)

**Code reference**
- [Backend: database layer, models and schemas](../backend/database-layer.md)
- [Connection map](../connection-map.md)
- [Map 2: endpoints to data](../maps/2-endpoints-to-data.md)
- [Mobile: utilities, hooks, camera and styles](../mobile/utils-hooks-styles.md)
- [Dependency inventory](dependencies.md)

<!-- related:end -->
