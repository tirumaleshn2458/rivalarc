# Route index: all 305 HTTP routes

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Route index: all 305 HTTP routes
← [Environment variables: names and who reads them](environment-variables.md)  ·  [Route logic: deactivate, delete and restore an account](../routes/account-lifecycle.md) →
<!-- nav:end -->

A generated list of every HTTP route in the backend: 305 routes in 15 packages, 236 with a JWT dependency and 69 without one. Counts here are the source of the route totals used across these docs.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Use this page to find a route fast, see what it does in plain words and see what it touches. For behaviour, follow the package pages in [backend](../backend/app-bootstrap.md); for contracts and examples see the [API reference](../../03-api/api-reference.md).

Step-by-step logic, inputs, outputs and error codes for the routes with real behaviour are in the route logic pages: [sign-up and sessions](../routes/auth-and-sessions.md), [face-off creation and media upload](../routes/faceoff-upload-and-creation.md), [voting, follows, blocks and comments](../routes/voting-and-social.md), [weekly cycle submission and review](../routes/cycle-submission-and-review.md), [account deactivate, delete and restore](../routes/account-lifecycle.md) and [Instagram face-off publishing and webhook](../routes/instagram-publishing-and-webhook.md), [events and tournament entries](../routes/events-and-tournament-entries.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/reference/route-index/purposea-1-dark.svg">
  <img alt="Diagram: Clients → FastAPI app: routes → Base → Instagram publish" src="../../../assets/pages/10-code/reference/route-index/purposea-1-light.svg" width="100%">
</picture>

## Summary by package

| Package | Routes | With JWT | Without JWT | Invoke a Lambda | Use Redis |
|---|---|---|---|---|---|
| `base` | 57 | 53 | 4 | 1 | 0 |
| `core/instagram_publish` | 52 | 40 | 12 | 5 | 3 |
| `authentication` | 31 | 10 | 21 | 0 | 17 |
| `core/services` | 30 | 21 | 9 | 0 | 0 |
| `core/cycle` | 29 | 27 | 2 | 1 | 0 |
| `events` | 25 | 25 | 0 | 1 | 0 |
| `core/interactions` | 23 | 23 | 0 | 0 | 0 |
| `core/content` | 20 | 20 | 0 | 0 | 0 |
| `auth` | 12 | 1 | 11 | 0 | 0 |
| `core/stories` | 7 | 7 | 0 | 0 | 0 |
| `services` | 7 | 3 | 4 | 2 | 0 |
| `core/faceoffs` | 6 | 6 | 0 | 1 | 0 |
| `info` | 3 | 0 | 3 | 0 | 0 |
| `tracker` | 2 | 0 | 2 | 0 | 0 |
| `main` | 1 | 0 | 1 | 0 | 0 |

**How to read "without JWT":** no JWT dependency was detected on the route. These are sign-in and sign-up routes, the Meta webhook and OAuth callbacks, public feeds, health, static pages and similar routes. A route can still check another credential inside its handler, and a reader must check the route's own file before treating it as public.

## `core/interactions` (23)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| POST | `/api/block-user` | Blocks a user and deletes all face-offs between the two users. | jwt | `report_user_rate_limit` | – | `block_user` in users |
| POST | `/api/delete-comment` | Deletes a comment. | jwt | `get_comments_rate_limit` | – | `delete_comment` in comments |
| POST | `/api/fetch-followers/v1` | Versioned followers list (v1) with the same connections model as the older route. | jwt | `get_followers_rate_limit` | – | `get_followers_info_v1` in users |
| POST | `/api/fetch-following/v1` | Versioned following list (v1) with the same connections model as the older route. | jwt | `get_followers_rate_limit` | – | `get_following_info_v1` in users |
| POST | `/api/fetch-received-messages/v1` | Lists messages the signed-in user received, newest first with a page limit. | jwt | – | – | `fetch_received_messages_v1` in messages |
| POST | `/api/fetch-sent-messages/v1` | Lists messages the signed-in user sent, with a page limit. | jwt | – | – | `fetch_sent_messages_v1` in messages |
| POST | `/api/follow-user` | Follows a user and creates a follow notification for them. | jwt | `follow_user_rate_limit` | – | `follow_user` in users |
| POST | `/api/get-comments` | Returns a face-off's comments with parsed details, paged. | jwt | `get_comments_rate_limit` | – | `get_comments` in comments |
| GET | `/api/get-common-usernames` | Returns a suggestion list of usernames (by route name) for the signed-in user. | jwt | – | – | `get_common_usernames` in users |
| POST | `/api/get-selected-user-followers` | Returns the followers of another selected user's profile. | jwt | `get_followers_rate_limit` | – | `get_selected_user_followers` in users |
| POST | `/api/get-selected-user-following` | Returns the accounts a selected user follows. | jwt | `user_follow_check_rate_limit` | – | `get_selected_user_following` in users |
| POST | `/api/get_followers_info` | Returns the signed-in user's followers as a connections list, paged and rate-limited. | jwt | `get_followers_rate_limit` | – | `get_followers_info` in users |
| POST | `/api/get_following_info` | Returns the accounts the signed-in user follows. | jwt | `get_following_rate_limit` | – | `get_following_info` in users |
| POST | `/api/post-comment` | Posts a comment on a face-off and notifies the relevant user. | jwt | `post_comments_rate_limit` | – | `post_comments` in comments |
| POST | `/api/post_vote` | Records a vote on a face-off entry, clears any earlier vote notification, adds a new notification and sends a vote push notification. | jwt | `post_vote_rate_limit` | – | `post_vote` in votes |
| POST | `/api/post_vote/v2` | Version 2 of the vote route; same handler as the original, so identical behaviour. | jwt | `post_vote_rate_limit` | – | `post_vote` in votes |
| POST | `/api/remove-follower` | Removes a follower from the signed-in user's followers. | jwt | `follow_user_rate_limit` | – | `remove_follower` in users |
| POST | `/api/report-comment` | Files a report against a comment. | jwt | `get_comments_rate_limit` | – | `report_comment` in comments |
| POST,GET | `/api/report-faceoff` | Files a report against a face-off after validating the face-off id. | jwt | `report_faceoff_rate_limit` | – | `report_faceoff` in report |
| POST | `/api/report-user` | Files a report against a user. | jwt | `report_user_rate_limit` | – | `report_user` in users |
| POST,GET | `/api/retrieve-blocked-users` | Lists the users the signed-in user has blocked. | jwt | `report_user_rate_limit` | – | `retrieve_blocked_users` in users |
| POST | `/api/send-message/v1` | Generic share route: sends a message that shares an item (such as a face-off or profile) to another user, building the shared item payload server-side. | jwt | – | – | `send_message_v1` in messages |
| POST | `/api/unblock-user` | Unblocks a previously blocked user. | jwt | `report_user_rate_limit` | – | `unblock_user` in users |

## `core/instagram_publish` (52)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| GET | `/admin/ig/accounts` | Lists the connected Instagram accounts for the console, syncing the publisher account first. | jwt | – | – | `accounts` in routes |
| GET | `/admin/ig/accounts/{account_id}/config` | Returns an account's effective configuration merged with defaults, plus the configuration schema and caption catalog. | jwt | – | – | `get_config` in routes |
| PUT | `/admin/ig/accounts/{account_id}/config` | Updates an account's configuration after validation; rejects invalid changes and rejects the write if another administrator changed the configuration first. | jwt | – | – | `put_config` in routes |
| POST | `/admin/ig/accounts/{account_id}/dm-connect/start` | Starts the DM-connection flow for a host account by returning the Dev-app authorization URL. | jwt | – | – | `dm_connect_start` in routes |
| PUT | `/admin/ig/accounts/{account_id}/hashtags` | Replaces an account's hashtag list; rejects empty or malformed tag objects. | jwt | – | – | `hashtags` in routes |
| GET | `/admin/ig/accounts/{account_id}/health` | Returns a health summary for one connected account, including counts from its collections. | jwt | – | – | `account_health` in routes |
| PATCH | `/admin/ig/accounts/{account_id}/opt-in` | Turns an account's opt-in setting on or off and records the change in the audit log. | jwt | – | – | `opt_in` in routes |
| POST | `/admin/ig/accounts/{account_id}/register-webhooks` | Subscribes the DM host account to Meta's message webhook field, writes an audit entry; requires the DM login to be connected first. | jwt | – | – | `register_webhooks` in routes |
| POST | `/admin/ig/accounts/{account_id}/token-check` | Inspects a host account's stored token (publisher or DM type) and reports its state without ever returning the token; errors if that token type is missing. | jwt | – | `users_collection` | `token_check` in routes |
| GET | `/admin/ig/alerts` | Lists alerts for the console. | jwt | – | – | `alerts` in routes |
| POST | `/admin/ig/alerts/{alert_id}/resolve` | Marks one alert as resolved. | jwt | – | – | `resolve` in routes |
| GET | `/admin/ig/connect` | Starts the Instagram connection for the publish console by redirecting to Meta's authorization page. | jwt | – | – | `connect` in routes |
| GET | `/admin/ig/connect/callback` | Meta's callback for the connection: consumes the single-use pending request, finds eligible Instagram business accounts and saves the connection, or redirects back with an error. | none | – | – | `connect_callback` in routes |
| POST | `/admin/ig/connect/start` | Same as the connect redirect but returns the authorization URL as JSON for a browser client. | jwt | – | – | `connect_start` in routes |
| POST | `/admin/ig/creators/{creator_id}/block` | Blocks a creator from entering through the account and records the action. | jwt | – | – | `block_creator` in routes |
| GET | `/admin/ig/dm-connect/callback` | Callback for the DM connection: after a state check it saves only the DM credential, writes an audit entry and requeues replies that were waiting for a credential. | none | – | – | `dm_connect_callback` in routes |
| GET | `/admin/ig/entries` | Lists entries collected for an account, filtered by status and hashtag, paged with a cursor; each row carries a CDN media link and its position in the fair-turn order. | jwt | – | – | `entries` in routes |
| PATCH | `/admin/ig/entries/{entry_id}` | Changes an entry's status; refuses unsupported statuses, refuses approval until a category is assigned, and refuses entries that are no longer actionable. | jwt | – | – | `patch_entry` in routes |
| POST | `/admin/ig/entries/{entry_id}/cover` | Uploads a cover image (form field `file`) for a link-only entry. | jwt | – | – | `upload_entry_cover` in routes |
| POST | `/admin/ig/entries/{entry_id}/delete` | Soft-deletes an entry if it is still deletable and records the action. | jwt | – | – | `delete_entry_admin` in routes |
| GET | `/admin/ig/entries/{entry_id}/preview` | Streams an archived direct-message media file to the signed-in dashboard only, as a private preview. | jwt | – | – | `preview_entry_media` in routes |
| GET | `/admin/ig/faceoffs` | Lists face-offs for an account in a public-safe shape. | jwt | – | – | `list_faceoffs` in routes |
| POST | `/admin/ig/faceoffs` | Creates a face-off from chosen entries, records the action, and reports a rejection code or a generic failure. | jwt | – | – | `create_faceoff_route` in routes |
| POST | `/admin/ig/faceoffs/clear-queued` | Cancels only queued face-offs nobody has claimed yet and returns their entries to the pool. | jwt | – | – | `clear_queued_faceoffs` in routes |
| GET | `/admin/ig/faceoffs/{faceoff_id}` | Returns one face-off in a public-safe shape. | jwt | – | – | `get_faceoff` in routes |
| POST | `/admin/ig/faceoffs/{faceoff_id}/cancel` | Cancels a failed face-off that was never published. | jwt | – | – | `cancel_faceoff` in routes |
| POST | `/admin/ig/faceoffs/{faceoff_id}/retry` | Retries a failed face-off by flipping its state and invoking the worker; refuses if it cannot be retried now. | jwt | – | – | `retry_faceoff` in routes |
| GET | `/admin/ig/intake/sessions` | Lists recent direct-message intake sessions for an account. | jwt | – | – | `intake_sessions` in routes |
| GET | `/admin/ig/leaderboards/overall` | Lists past overall-leaderboard publications. | jwt | – | – | `list_overall_leaderboard_publications` in routes |
| POST | `/admin/ig/leaderboards/overall/publish` | Starts an overall-leaderboard publication by invoking the Lambda; refuses generated test data unless forced, and refuses when the account is not ready. | jwt | – | – | `publish_overall_leaderboard` in routes |
| GET | `/admin/ig/leaderboards/schedule` | Returns the leaderboard publishing times written by the tournament scheduler (scheduled five minutes after weekly matching completes). | jwt | – | – | `leaderboard_publish_schedule` in routes |
| GET | `/admin/ig/leaderboards/weekly` | Lists past weekly-leaderboard publications. | jwt | – | – | `list_weekly_leaderboard_publications` in routes |
| POST | `/admin/ig/leaderboards/weekly/publish` | Starts a weekly-leaderboard publication by invoking the Lambda, with the same readiness and test-data rules. | jwt | – | – | `publish_weekly_leaderboard` in routes |
| GET | `/admin/ig/log` | Returns the recent admin action log, newest first. | jwt | – | – | `log` in routes |
| POST | `/admin/ig/process-webhooks` | Runs the webhook processor on stored events immediately. | jwt | – | – | `process_webhooks` in routes |
| GET | `/admin/ig/result-posts` | Lists the results posts created so far. | jwt | – | – | `list_result_posts` in routes |
| POST | `/admin/ig/result-posts` | Creates a results post (single post or carousel) from the chosen results; refuses if the publishing account is not ready or the selection does not fit the format. | jwt | – | – | `create_result_post` in routes |
| GET | `/admin/ig/results` | Lists entries that are candidates for a results post. | jwt | – | – | `list_result_post_candidates` in routes |
| POST | `/api/instagram-faceoffs/{faceoff_id}/entries/{entry_username}/refresh-media` | Returns a freshly resolved Meta CDN link for one entry's media in an Instagram face-off, because stored links expire. | jwt | – | – | `refresh_faceoff_media` in routes |
| POST | `/api/instagram/publish` | Creates a publish job for chosen entries with a caption and optional poll, then runs it as a background task and returns the job id. | jwt | – | `publish_jobs_collection` | `publish` in router |
| GET | `/api/instagram/publish/entries` | Lists the signed-in user's entries from the cycle entries collection that can be published to Instagram, newest first. | jwt | – | `cycle_entries_collection` | `publishable_entries` in router |
| GET | `/api/instagram/publish/jobs/{job_id}` | Returns the status of one publish job (not found or failed are reported as errors). | jwt | – | `publish_jobs_collection` | `publish_job_status` in router |
| GET | `/auth/instagram/facebook-publish/callback` | Receives Meta's redirect after Facebook login: rejects an invalid state, a denied permission or a missing code, otherwise exchanges the code on a worker thread and sends the browser back to the publisher page with a one-time handoff. | none | – | – | `facebook_publish_callback` in facebook publish auth |
| GET | `/auth/instagram/facebook-publish/start` | Starts the Facebook-login flow used by the publisher page: builds the Meta authorization URL with a random state and redirects the browser to it (refuses if the flow is disabled or the return address is not the publisher page). | none | – | – | `facebook_publish_start` in facebook publish auth |
| POST | `/auth/instagram/facebook-publish/web-token` | Exchanges the one-time handoff for a RivalArc session: rejects missing or expired handoffs, then signs the user in through the shared third-party sign-in path and issues tokens. | none | `'10/minute'` | `users_collection` | `facebook_publish_web_token` in facebook publish auth |
| GET | `/ig-publish/` | Redirects the API-domain publisher URL to the static publisher page. | none | – | – | `instagram_publisher_page` in router |
| GET | `/ig-publish/admin/` | Keeps the old admin publisher URL working by redirecting to the static publisher page. | none | – | – | `instagram_faceoff_admin_page` in router |
| GET | `/ig/webhook` | Meta's webhook verification handshake: compares the supplied token against the configured verify tokens in constant time and answers the challenge, otherwise rejects. | none | – | – | `webhook_verify` in routes |
| POST | `/ig/webhook` | Receives Meta webhook deliveries: rejects bodies over 256 KB or with an invalid signature, ignores deliveries that carry nothing to process, derives a deduplication key and stores the event for later processing. | none | – | – | `webhook_receive` in routes |
| POST | `/internal/ig/app-faceoff` | Internal callback from the worker: after the post is live, creates the in-app face-off; authenticated by a per-face-off secret compared in constant time. | none | – | – | `app_faceoff` in routes |
| POST | `/internal/ig/faceoff-dm-notify` | Internal callback that sends each selected DM entrant the live face-off link, with a ledger so a reply is not sent twice. | none | – | `ledger_collection` | `faceoff_dm_notify` in routes |
| POST | `/internal/ig/faceoff-notify` | Internal callback that creates an in-app notification saying the user's Instagram face-off is live. | none | – | `users_collection` | `faceoff_notify` in routes |

## `core/content` (20)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| POST | `/api/events/retrieve-faceoffs/v1` | Returns face-offs for one event; requires `event_id`. | jwt | `retrieve_all_profile_posts_rate_limit` | – | `retrieve_event_faceoffs` in contentRetrieval |
| POST | `/api/retrieve-active-profile-faceoffs/v1` | Returns a profile's active face-offs (v1). | jwt | `retrieve_all_profile_posts_rate_limit` | – | `retrieve_active_profile_faceoffs` in contentRetrieval |
| GET | `/api/retrieve-all-faceoffs` | Returns the main random face-off feed, with a flag for whether more remain. | jwt | `content_retrieval_rate_limit` | – | `retrieve_all_faceoffs` in contentRetrieval |
| POST | `/api/retrieve-all-profile-faceoffs/v1` | Returns a profile's face-offs (v1); refuses restricted or unavailable profiles. | jwt | `retrieve_all_profile_posts_rate_limit` | – | `retrieve_all_profile_faceoffs` in contentRetrieval |
| POST | `/api/retrieve-all-profile-posts` | Returns the face-offs on one profile. | jwt | `retrieve_all_profile_posts_rate_limit` | – | `retrieve_all_profile_posts` in contentRetrieval |
| POST | `/api/retrieve-all-saved-faceoffs` | Returns the face-offs the signed-in user saved, from their saved list. | jwt | `retrieve_all_profile_posts_rate_limit` | – | `retrieve_all_saved_faceoffs` in contentRetrieval |
| POST | `/api/retrieve-all-selected-user-profile-posts` | Returns another user's profile posts; answers "user not available" if their profile is restricted or unavailable to the caller. | jwt | `retrieve_all_profile_posts_rate_limit` | – | `retrieve_all_selected_user_profile_posts` in contentRetrieval |
| POST | `/api/retrieve-all-tournament-faceoffs` | Returns random tournament face-offs. | jwt | `content_retrieval_rate_limit` | – | `retrieve_all_tournament_faceoffs` in contentRetrieval |
| GET | `/api/retrieve-all-won-faceoffs` | Returns random face-offs that have a winner. | jwt | `content_retrieval_rate_limit` | – | `retrieve_all_won_faceoffs` in contentRetrieval |
| POST | `/api/retrieve-all-won-tournament-faceoffs` | Returns random face-offs that won a tournament. | jwt | `content_retrieval_rate_limit` | – | `retrieve_all_won_tournament_faceoffs` in contentRetrieval |
| GET | `/api/retrieve-group-showcase-all-faceoffs` | Returns the grouped showcase feed. | jwt | `content_retrieval_rate_limit` | – | `retrieve_group_showcase_all` in contentRetrieval |
| POST | `/api/retrieve-hashtag-all` | Returns face-offs for a hashtag. | jwt | `content_retrieval_rate_limit` | – | `retrieve_hashtag_all` in contentRetrieval |
| GET | `/api/retrieve-image-faceoffs` | Returns the image face-offs feed from the feed pipeline, tracking which ids were already shown. | jwt | `content_retrieval_rate_limit` | – | `retrieve_photographs` in contentRetrieval |
| POST | `/api/retrieve-live-hashtag-faceoffs/v1` | Returns live face-offs for a hashtag (v1). | jwt | `content_retrieval_rate_limit` | – | `retrieve_live_hashtag_faceoffs` in contentRetrieval |
| GET | `/api/retrieve-showcase-all-faceoffs` | Returns the showcase feed of all face-offs. | jwt | `content_retrieval_rate_limit` | – | `retrieve_showcase_all` in contentRetrieval |
| GET | `/api/retrieve-showcase-image-faceoffs` | Returns the showcase image feed. | jwt | `content_retrieval_rate_limit` | – | `retrieve_showcase_photographs` in contentRetrieval |
| GET | `/api/retrieve-showcase-video-faceoffs` | Returns the showcase video feed. | jwt | `content_retrieval_rate_limit` | – | `retrieve_showcase_videos` in contentRetrieval |
| GET | `/api/retrieve-video-faceoffs` | Returns the video face-offs feed, tracking ids already shown. | jwt | `content_retrieval_rate_limit` | – | `retrieve_videos` in contentRetrieval |
| POST | `/api/retrieve-won-hashtag-faceoffs/v1` | Returns won face-offs for a hashtag (v1). | jwt | `content_retrieval_rate_limit` | – | `retrieve_won_hashtag_faceoffs` in contentRetrieval |
| GET | `/api/users/common-usernames` | Returns the username suggestion list on the newer path (same purpose as the older route). | jwt | `retrieve_all_profile_posts_rate_limit` | – | `retrive_common_usernames` in contentRetrieval |

## `core/stories` (7)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| GET | `/api/stories/create/url/init` | Creates a signed upload URL for a story image with a generated unique filename. | jwt | `get_hashtags_rate_limit` | – | `create_story_url` in upload |
| POST | `/api/stories/delete` | Deletes a story; only the story's owner can delete it. | jwt | `get_hashtags_rate_limit` | – | `delete_story` in upload |
| POST | `/api/stories/finalize` | Finalizes a story after upload: requires a filename and a valid redirect type, creates the story item and returns its media URL. | jwt | `get_hashtags_rate_limit` | – | `finalize_story` in upload |
| GET | `/api/stories/overview` | Returns the stories overview for the signed-in user. | jwt | `get_hashtags_rate_limit` | – | `get_stories_overview` in upload |
| POST | `/api/stories/seen` | Marks stories as seen; accepts a story id, a list of ids or a poster, and rejects a non-list. | jwt | `get_hashtags_rate_limit` | – | `mark_story_seen` in upload |
| GET | `/api/stories/stack` | Returns the story stack (the ordered set of stories to play). | jwt | `get_hashtags_rate_limit` | – | `get_story_stack` in upload |
| GET | `/api/stories/user/{posted_by}` | Returns one user's stories; requires the username. | jwt | `get_hashtags_rate_limit` | – | `get_user_stories` in upload |

## `core/cycle` (29)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| GET | `/api/‹cycle›/admin/entries` | Cycle admin: lists entries filtered by category and status. | jwt | – | `cycle_entries_collection`, `users_collection` | `admin_cycle_entries` in routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/approve` | Cycle admin: approves an entry that has not yet been reviewed. | jwt | – | `cycle_entries_collection` | `approve_cycle_entry` in routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/dismiss` | Cycle admin: dismisses an entry from review. | jwt | – | `cycle_entries_collection` | `dismiss_cycle_entry` in routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/flag-mismatch` | Cycle admin: flags an entry whose media does not match its category, for eligible entries only. | jwt | – | `cycle_entries_collection` | `flag_cycle_mismatch` in routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/reapprove` | Cycle admin: reapproves a dismissed entry. | jwt | – | `cycle_entries_collection` | `reapprove_cycle_entry` in routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/refresh-media` | Cycle admin: refreshes an expired Instagram media link for an entry. | jwt | – | `cycle_entries_collection`, `users_collection` | `refresh_admin_cycle_entry_media` in routes |
| GET | `/api/‹cycle›/admin/sessions` | Cycle admin: lists cycle sessions with a summary; needs admin access. | jwt | – | `cycle_entries_collection` | `admin_cycle_sessions` in routes |
| POST | `/api/‹cycle›/admin/users/{user_id}/block` | Cycle admin: blocks a creator's submissions. | jwt | – | – | `block_cycle_submissions` in routes |
| GET | `/api/‹cycle›/admin/users/{user_id}/entries` | Cycle admin: lists a creator's entries. | jwt | – | `cycle_entries_collection` | `admin_cycle_user_entries` in routes |
| GET | `/api/‹cycle›/admin/users/{user_id}/profile` | Cycle admin: returns a creator's profile. | jwt | – | – | `admin_cycle_user_profile` in routes |
| POST | `/api/‹cycle›/admin/users/{user_id}/unblock` | Cycle admin: unblocks a creator's submissions. | jwt | – | – | `unblock_cycle_submissions` in routes |
| GET | `/api/‹cycle›/categories` | Returns the cycle's categories with access and entry-window state; works signed out, and adds user-specific state when signed in. | none | – | `users_collection` | `cycle_categories` in routes |
| GET | `/api/‹cycle›/entries` | Lists the creator's own pending cycle entries. | jwt | – | `cycle_entries_collection` | `my_cycle_entries` in routes |
| POST | `/api/‹cycle›/entries` | Submits a pending cycle entry from an Instagram post: needs consent and an open entry window, validates the submission and creates the entry. | jwt | `upload_media_rate_limit` | – | `submit_cycle_entry` in routes |
| DELETE | `/api/‹cycle›/entries/{entry_id}` | Deletes the creator's own entry. | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | `delete_my_cycle_entry` in routes |
| PUT | `/api/‹cycle›/entries/{entry_id}` | Replaces a pending entry in place when replacement is enabled. | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | `replace_cycle_entry` in routes |
| GET | `/api/‹cycle›/entries/{entry_id}/media` | Refreshes the expiring Instagram media link for one of the creator's entries without exposing credentials. | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | `refresh_my_cycle_entry_media` in routes |
| GET | `/api/‹cycle›/entry-availability` | Fails fast when the user cannot submit now (entries closed, category inactive, session limit); final submission re-validates independently. | jwt | `upload_media_rate_limit` | – | `cycle_entry_availability` in routes |
| POST | `/api/‹cycle›/faceoffs/{faceoff_id}/refresh-media` | Refreshes the Instagram media link of an entry in a cycle face-off without sending provider credentials to the client. | jwt | – | `faceoff_collection`, `users_collection` | `refresh_cycle_faceoff_media` in routes |
| GET | `/api/‹cycle›/instagram/media` | Lists the signed-in creator's Instagram media so they can pick a post to enter; requires a connected Instagram account. | jwt | `upload_media_rate_limit` | – | `cycle_media` in routes |
| GET | `/api/native-‹cycle›/categories` | Lists the categories open to a user in native-upload mode of the weekly cycle. | jwt | – | – | `native_cycle_categories` in native upload |
| GET | `/api/native-‹cycle›/entries` | Lists the signed-in user's own cycle entries. | jwt | – | `cycle_entries_collection` | `my_native_cycle_entries` in native upload |
| POST | `/api/native-‹cycle›/entries/upload/finalize` | Finalizes a native upload: needs the completed upload and consent, checks the media is supported, and creates the pending cycle entry and a tracking job. | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | `finalize_native_cycle_upload` in native upload |
| POST | `/api/native-‹cycle›/entries/upload/init` | Starts a native upload of a cycle entry: validates access, media type and metadata, category, consent and availability, and returns upload instructions. | jwt | `upload_media_rate_limit` | – | `init_native_cycle_upload` in native upload |
| DELETE | `/api/native-‹cycle›/entries/{entry_id}` | Deletes the user's own entry, but only while it is still deletable. | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | `delete_native_cycle_entry` in native upload |
| GET | `/api/native-‹cycle›/entries/{entry_id}/media` | Returns a signed media link for one of the user's own entries. | jwt | – | `cycle_entries_collection` | `native_cycle_entry_media` in native upload |
| GET | `/api/native-‹cycle›/entry-availability` | Checks whether the user can submit an entry now in native-upload mode (access, entry window, category and session limits). | jwt | `upload_media_rate_limit` | – | `native_cycle_availability` in native upload |
| POST | `/api/native-‹cycle›/upload/track` | Polls the status of a native upload by tracker id. | jwt | `upload_media_rate_limit` | `cycle_entries_collection`, `job_tracker_collection` | `track_native_cycle_upload` in native upload |
| GET | `/local/‹cycle›-admin` | Serves the internal cycle admin dashboard page, but only to a browser on localhost. | none | – | – | `local_cycle_admin_dashboard` in routes |

## `core/services` (30)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| POST | `/api/decline-faceoff-request` | Declines an incoming face-off request. | jwt | `join_faceoff_page_rate_limit` | – | `decline_faceoff_request` in createJoin |
| POST | `/api/delete-faceoff` | Deletes a face-off. | jwt | `delete_faceoff_rate_limit` | – | `delete_faceoff` in deleteExit |
| POST | `/api/exit-faceoff` | Leaves a face-off, deleting the user's individual face-off if that is what it was. | jwt | `delete_faceoff_rate_limit` | – | `exit_faceoff` in deleteExit |
| POST | `/api/exit-image-faceoff` | Leaves an image face-off the user entered. | jwt | `delete_faceoff_rate_limit` | – | `exit_image_competition` in deleteExit |
| POST | `/api/exit-video-faceoff` | Leaves a video face-off the user entered. | jwt | `delete_faceoff_rate_limit` | – | `exit_competition` in deleteExit |
| POST | `/api/faceoff/join/get-details` | Returns the details a user needs to join a face-off. | jwt | `get_faceoffs_rate_limit` | – | `get_faceoff_join_get_details` in retrieve |
| POST | `/api/faceoff/update-view-count` | Increments a face-off's view count for media viewed. | jwt | `update_faceoff_join_access_rate_limit` | – | `update_view_media_count` in update |
| POST | `/api/get-edit-faceoff-details` | Returns the face-off details needed by the edit screen. | jwt | `get_faceoffs_rate_limit` | – | `get_edit_faceoff_details` in retrieve |
| POST | `/api/get-faceoff-details` | Returns one face-off's details; requires the id and answers "not found" otherwise. | jwt | `get_faceoffs_rate_limit` | – | `retrieve_faceoff_details` in retrieve |
| POST | `/api/get-join-faceoff-details` | Returns the details needed to join a face-off. | jwt | `get_faceoffs_rate_limit` | – | `get_join_faceoff_details` in retrieve |
| GET | `/api/get-profile-settings-info` | Returns the profile-settings payload: account details, whether an email and password are linked, and the state of any pending profile-picture job (a pending picture is cleared when its job has finished). | jwt | `saved_faceoffs_rate_limit` | – | `get_profile_info` in check |
| POST,GET | `/api/retrieve-faceoff-requests` | Lists pending face-off requests for the signed-in user. | jwt | `get_faceoffs_rate_limit` | – | `retrieve_faceoff_requests` in retrieve |
| POST,GET | `/api/retrieve-faceoff-requests-count` | Returns the count of pending face-off requests for the signed-in user. | jwt | `get_faceoffs_rate_limit` | – | `retrieve_faceoff_requests_count` in retrieve |
| POST | `/api/s3/generate_signed_url` | Returns a presigned upload URL for object storage with a generated unique key. | jwt | `upload_media_rate_limit` | – | `generate_signed_url` in upload |
| POST | `/api/save-faceoffs` | Saves a face-off to the signed-in user's saved list. | jwt | `save_faceoffs_rate_limit` | – | `save_faceoffs` in update |
| POST | `/api/source/start-voting-faceoff` | Takes a face-off live for voting manually; requires the face-off id. | jwt | `upload_media_rate_limit` | – | `start_voting_faceoff` in upload |
| POST | `/api/source/upload-clan-banner` | Uploads a clan banner image to object storage with a one-year cache header. | jwt | `upload_media_rate_limit` | – | `upload_clan_banner` in upload |
| POST | `/api/upload-profile-picture` | Uploads a new profile picture to object storage with a generated name and one-year cache header; the media check can flag it and trigger a notice email. | jwt | `upload_media_rate_limit` | – | `upload_profile_picture` in upload |
| POST | `/api/v1/edit-faceoff-details` | Edits the user's own face-off details (the handler name is shared with the `fetch-lwl` route, so the code mapping is ambiguous; behaviour is by route name). | jwt | `update_faceoff_join_access_rate_limit` | – | `edit_user_faceoff_details` in update |
| POST | `/api/v1/fetch-lwl` | Companion read route mapped to the same handler name as the edit route above; see its note. | jwt | `update_faceoff_join_access_rate_limit` | – | `edit_user_faceoff_details` in update |
| GET | `/app/update` | Redirects to the app store for an update. | none | – | – | `redirect_to_app_stores` in retrieve |
| GET | `/clan/{clan_name}` | Public link `/clan/{name}`: redirects to the clan deep link. | none | – | – | `redirect_to_clan` in retrieve |
| GET | `/event/{event_id}` | Public link `/event/{id}`: opens an event in the app. | none | – | – | `open_event` in retrieve |
| GET | `/faceoff/{faceoff_id}` | Public link `/faceoff/{id}`: redirects to the app deep link, or to a fallback if the app is not installed. | none | – | – | `open_faceoff_via_link` in retrieve |
| GET | `/get-highlights` | Returns the highlights feed. | jwt | `get_faceoffs_rate_limit` | – | `get_highlights` in retrieve |
| GET | `/join/{faceoff_id}` | Public link `/join/{id}`: redirects to the join deep link. | none | – | – | `open_join_via_link` in retrieve |
| GET | `/on-click/{redirect_link}` | Redirects a sponsored link click to its target. | none | – | – | `redirect_to_sponsor_link` in retrieve |
| POST | `/public/faceoff-preview` | Public (signed-out) face-off preview used by shared links. | none | `get_faceoffs_rate_limit` | – | `public_faceoff_preview` in retrieve |
| GET | `/tournament/{featured_hashtag}` | Public link `/tournament/{hashtag}`: opens a tournament in the app. | none | – | – | `open_tournament` in retrieve |
| GET | `/user/{username}` | Public link `/user/{username}`: redirects to the profile deep link. | none | – | – | `open_profile_via_link` in retrieve |

## `core/faceoffs` (6)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| POST | `/api/faceoff/clan/entry/finish/v1` | Finishes a clan entry (same creation handler as the route above). | jwt | `get_hashtags_rate_limit` | – | `create_new_faceoff` in create |
| POST | `/api/faceoff/create/new/v1` | Creates a face-off (invite or open challenge); idempotent on the attempt id. | jwt | `get_hashtags_rate_limit` | – | `create_new_faceoff` in create |
| POST | `/api/faceoff/entry/finalize` | Finalizes an upload: validates the request, creates a job record and invokes the media Lambda. | jwt | `get_hashtags_rate_limit` | – | `finalize_new_faceoff` in create |
| POST | `/api/faceoff/entry/url/init` | Creates the presigned upload target for a new face-off entry after validating media type and metadata, reusing an earlier target when the same attempt id is retried. | jwt | `get_hashtags_rate_limit` | – | `get_hashtags` in create |
| POST | `/api/faceoff/event/entry/finish/v1` | Finishes an event entry (same creation handler as the route above). | jwt | `get_hashtags_rate_limit` | – | `create_new_faceoff` in create |
| POST | `/api/faceoff/upload/track` | Polls the status of an upload job by attempt id (processing, live, rejected or failed). | jwt | `'12/minute'` | – | `get_hashtags` in create |

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> `auth` (12)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| POST | `/api/auth/apple-signin` | Signs in with Apple: verifies the Apple token server-side and issues access and refresh tokens and a session. | none | – | – | `apple_authorized` in appleAuth |
| POST | `/api/auth/finish-apple-signup` | Finishes Apple signup: validates username and age, creates the user and sends a welcome email. | none | – | – | `finish_apple_signup` in appleAuth |
| POST | `/api/auth/finish-google-signup` | Finishes Google signup: validates username and age, creates the user and sends a welcome email. | none | – | – | `finish_google_signup` in googleAuth |
| POST | `/api/auth/google-signin_` | Signs in with Google: verifies the Google token server-side and issues access and refresh tokens and a session. | none | – | – | `google_authorized` in googleAuth |
| POST | `/api/auth/reset-password-mail-verify` | Starts a password reset: generates a one-time code and emails it; says "Email not found" otherwise. | none | `reset_password_mail_verify_rate_limit` | – | `reset_password_mail_verify` in verifications |
| POST | `/api/auth/user-login` | Signs a user in with credentials, rate-limited, checks the account is active, and issues tokens (first-login handling included). | none | `login_page_rate_limit` | – | `user_login` in userLogin |
| GET | `/api/auth/user-logout` | Legacy logout: clears the session and returns a result. | none | `logout_rate_limit` | – | `user_logout` in userLogout |
| POST | `/api/auth/user-signup` | First step of email signup (legacy flow): validates username, password, email and age, then generates and emails a one-time code. | none | – | – | `signup_details` in registerUser |
| POST | `/api/auth/verify-reset-new-password` | Sets a new password after a reset code check; rejects mismatching passwords and sends a confirmation email. | none | `verify_reset_new_password_rate_limit` | – | `verify_reset_new_password` in verifications |
| POST | `/api/auth/verify-reset-password-code` | Verifies the one-time code sent for a password reset. | none | `verify_reset_password_code_rate_limit` | – | `verify_reset_password_code` in verifications |
| POST | `/api/auth/verify-signup-verification-otp` | Verifies the signup one-time code and the new username, creates the account, sends a welcome email. | none | `verify_signup_verification_otp_rate_limit` | – | `verify_signup_verification_otp` in verifications |
| POST,GET | `/api/auth/verify-update-email-passcode` | Verifies the one-time code for changing the signed-in user's email. | jwt | – | – | `verify_update_email_passcode` in verifications |

## `tracker` (2)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| GET | `/api/fetch-logs` | Returns recent request-log entries, up to a limit, read from the log file. | none | – | – | `fetch_logs` in logs |
| GET | `/healthz` | Liveness probe from the request-logging module; it does not touch the database. | none | – | – | `health_check` in logs |

## `info` (3)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| GET | `/api/retrieve-cg` | Returns the Community Guidelines text. | none | – | – | `retrieve_cg` in base |
| GET | `/api/retrieve-pp` | Returns the Privacy Policy text. | none | – | – | `retrieve_pp` in base |
| GET | `/api/retrieve-tc` | Returns the Terms and Conditions text. | none | – | – | `retrieve_tc` in base |

## `events` (25)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| POST | `/api/announcements/tournament-moments/v1` | Returns the tournament "moment" bubbles for an event; requires the event id. | jwt | `get_hashtags_rate_limit` | – | `getTournamentMomentBubbles` in eventsMain |
| POST | `/api/event/create/v1` | Event creation route, wired to a handler whose name is shared with the media upload route above, so the code mapping is ambiguous; behaviour is by route name (create an event). | jwt | `get_hashtags_rate_limit` | – | `search_locations` in eventsMain |
| POST | `/api/event/delete/v1` | Deletes an event. | jwt | `get_hashtags_rate_limit` | – | `delete_event` in eventsMain |
| POST | `/api/event/fetch-details/v1` | Returns an event's details, syncing its metrics first, with the related tournament status and whether the user asked to be notified. | jwt | `get_hashtags_rate_limit` | – | `fetch_event_details` in eventsMain |
| POST | `/api/event/finalizeFaceoff/status/v1` | Polls the finalize status of an event face-off. | jwt | `get_hashtags_rate_limit` | – | `eventFinalizeFaceoffStatus` in eventsMain |
| POST | `/api/event/finalizeFaceoff/v1` | Finalizes an event face-off: confirms it exists and is linked to an event, creates a job and invokes the media Lambda. | jwt | `get_hashtags_rate_limit` | `faceoff_collection` | `eventFinalizeFaceoff` in eventsMain |
| POST | `/api/event/initFaceoff/v1` | Initializes an event or tournament face-off entry: checks access, normalizes the attempt id and media metadata, and reuses an existing job for the same attempt. | jwt | `get_hashtags_rate_limit` | – | `eventInitFaceoff` in eventsMain |
| POST | `/api/event/notify/v1` | Toggles the user's notification for an event. | jwt | `get_hashtags_rate_limit` | – | `notifiedEvent` in eventsMain |
| POST | `/api/event/profile/consent/profile/verify` | Verifies a profile consent token before an event entry that uses the user's profile. | jwt | `get_hashtags_rate_limit` | – | `profile_consent_verify` in eventsMain |
| POST | `/api/event/tournament/host/v1` | Hosts a tournament for an event; manual round creation is disabled because the system starts rounds automatically. | jwt | `get_hashtags_rate_limit` | – | `event_tournament_host` in eventsMain |
| POST | `/api/event/update/cover-picture` | Updates an event's cover picture. | jwt | `get_hashtags_rate_limit` | – | `update_cover_picture` in eventsMain |
| POST | `/api/events/manage/get-all/v1` | Lists events, ten at a time, with normalized tournament status. | jwt | `get_hashtags_rate_limit` | – | `getAllEvents` in eventsMain |
| POST | `/api/media/upload/init` | Returns a presigned upload target for a media use case (face-off, profile picture or cover picture) with a generated unique key. | jwt | `get_hashtags_rate_limit` | – | `search_locations` in eventsMain |
| GET | `/api/profile/get-consent-token` | Generates a consent token for the signed-in user's profile. | jwt | `get_hashtags_rate_limit` | – | `get_consent_token` in eventsMain |
| POST | `/api/v2/events` | Creates an event (v2). | jwt | `get_hashtags_rate_limit` | – | `create_event_v2` in eventsV2Main |
| POST | `/api/v2/events/query` | Queries events (v2) with a cursor and a role filter. | jwt | `get_hashtags_rate_limit` | – | `query_events_v2` in eventsV2Main |
| DELETE | `/api/v2/events/{event_id}` | Deletes an event (v2). | jwt | `get_hashtags_rate_limit` | – | `delete_event_v2` in eventsV2Main |
| GET | `/api/v2/events/{event_id}` | Returns one event's details (v2); not found if missing. | jwt | `get_hashtags_rate_limit` | – | `get_event_details_v2` in eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries` | Event entry entry point (v2): routes to init or finalize depending on whether the payload carries a face-off id. | jwt | `get_hashtags_rate_limit` | – | `event_entry_root_v2` in eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries/` | Same as the entry point above, with a trailing slash. | jwt | `get_hashtags_rate_limit` | – | `event_entry_root_v2` in eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries/finalize-status` | Returns the finalize status of an event entry (v2). | jwt | `get_hashtags_rate_limit` | – | `event_entry_finalize_status_v2` in eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries/init` | Initializes an event entry (v2). | jwt | `get_hashtags_rate_limit` | – | `init_event_entry_v2` in eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries/{faceoff_id}/finalize` | Finalizes an event entry (v2) for a given face-off. | jwt | `get_hashtags_rate_limit` | – | `finalize_event_entry_v2` in eventsV2Main |
| POST | `/api/v2/events/{event_id}/faceoffs/query` | Queries the face-offs of an event (v2). | jwt | `get_hashtags_rate_limit` | – | `query_event_faceoffs_v2` in eventsV2Main |
| DELETE | `/api/v2/events/{event_id}/faceoffs/{faceoff_id}` | Deletes one face-off from an event (v2). | jwt | `get_hashtags_rate_limit` | – | `delete_event_faceoff_v2` in eventsV2Main |

## `main` (1)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| GET | `/health` | Process health probe for the container orchestrator; no dependencies called. | none | – | – | `health` in basic |

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> `authentication` (31)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| GET | `/api/auth/auto-login` | Restores a session from a stored token even when the access token has expired, unless the account is blocked or the token is blacklisted. | none | – | – | `auto_login` in auto login |
| POST | `/api/auth/link-provider` | Links a sign-in provider to an existing account; refuses creators (email only) and providers already linked elsewhere. | jwt | – | `users_collection` | `link_provider` in provider link |
| POST | `/api/auth/login` | Email or username and password login: verifies the password hash, checks the account state, issues tokens and creates the session. | none | – | `users_collection` | `login` in login |
| POST,GET | `/api/auth/logout` | Logs the user out by deleting the session in Redis. | jwt | – | – | `delete_session` in logout |
| POST | `/api/auth/new-account/check-dob` | Signup step: validates date of birth and requires the user to be at least 13. | none | – | – | `check_birthday` in register |
| POST | `/api/auth/new-account/check-email` | Signup step 2: checks the email is unused, stores it in the signup session and emails a one-time code. | none | – | `users_collection` | `set_signup_email` in register |
| POST | `/api/auth/new-account/username` | Signup step 4: sets the username after email verification, creates the account and issues tokens (also supports the Instagram creator path). | none | – | `users_collection` | `register_account_username` in register |
| POST | `/api/auth/new-account/username-suggestions` | Suggests usernames during signup; fails if the signup session expired. | none | – | – | `username_suggestions` in register |
| POST | `/api/auth/new-account/verify-email` | Signup step 3: verifies the emailed code. | none | – | – | `registerAccountVerifyEmail` in register |
| POST | `/api/auth/new-account/verify-password` | Signup step 5: checks password strength (length, upper case and so on) and registers the account. | none | – | – | `registerAccountVerifyPassword` in register |
| POST | `/api/auth/refresh-token` | Token refresh with rotation: decodes the refresh token, loads the session and issues a new access and refresh token; rejects a missing token. | none | – | – | `refresh_token` in routes refresh |
| POST | `/api/auth/reset-password/resend-otp` | Resends the reset one-time code for an existing reset session. | none | – | – | `resend_reset_otp` in login |
| POST | `/api/auth/reset-password/verify-otp` | Verifies the reset one-time code. | none | – | – | `verify_reset_password_otp` in login |
| POST | `/api/auth/reset-password/verify-password` | Sets the new password after the code was verified, then clears the reset session. | none | – | – | `reset_password_verify` in login |
| POST | `/api/auth/reset-password/verify-user` | Password reset step 2: finds the user, generates a one-time code, stores it in a temporary reset session and emails it. | none | – | `users_collection` | `reset_password_verify_user` in login |
| POST | `/api/auth/tp-signin` | Third-party sign-in (Google or Apple) in one route; rejects an unknown auth type or a missing token. | none | – | – | `tp_signin` in tp signin |
| POST | `/api/user/email/remove` | Removes the optional email and password credential from an Instagram creator account. | jwt | – | `users_collection` | `remove_creator_email` in updateInfo |
| POST | `/api/user/email/update/initiate` | Starts changing the account email: checks it is unused and emails a one-time code. | jwt | – | `users_collection` | `initiate_email_update` in updateInfo |
| POST | `/api/user/email/update/verify` | Completes the email change after matching the code and session data. | jwt | – | `users_collection` | `verify_email_update` in updateInfo |
| GET | `/auth/instagram/callback` | Meta's OAuth redirect: checks the state in constant time, then returns the browser to the submit page with a one-time handoff; the same path also answers Meta's webhook verification challenge. | none | – | – | `instagram_callback` in instagram auth |
| POST | `/auth/instagram/callback` | Acknowledges Meta event deliveries sent to the OAuth callback path (the app does not process them there). | none | – | – | `instagram_webhook_event` in instagram auth |
| POST | `/auth/instagram/complete-setup` | Finishes profile setup for an Instagram creator already signed in: checks date of birth and age, then saves the profile. | jwt | – | `users_collection` | `complete_instagram_setup` in instagram link |
| POST | `/auth/instagram/display-profile-badge` | Saves the owner-only preference for showing the Instagram badge on the profile; requires a connected Instagram account. | jwt | – | `users_collection` | `update_instagram_badge_display` in instagram link |
| POST | `/auth/instagram/link-token` | Retired: the Instagram login only creates or signs in creator accounts, so linking to an existing account is refused with that explanation. | jwt | – | – | `link_instagram_account` in instagram link |
| POST | `/auth/instagram/mobile-token` | Exchanges the one-time handoff from the app flow for a RivalArc session; creates or finds the creator account. | none | – | `users_collection` | `instagram_mobile_token` in instagram auth |
| POST | `/auth/instagram/unlink` | Retired: creator Instagram identities are removed only by deleting the account. | jwt | – | – | `unlink_instagram_account` in instagram link |
| POST | `/auth/instagram/web-token` | Same exchange for the web flow, returning the standard token response. | none | `'10/minute'` | – | `instagram_web_token` in instagram auth |
| GET | `/auth/instagram/web/start` | Starts the browser Instagram login: creates a random state and redirects to Meta, returning only to the configured web submit page. | none | – | – | `instagram_web_start` in instagram auth |
| POST | `/auth/logout` | Browser logout: best-effort, same-origin; accepts a refresh token and clears the web session cookies. | none | – | – | `browser_logout` in logout |
| POST | `/auth/refresh` | Browser token refresh (same-origin cookie contract used by the web pages): rotates the refresh token and returns new tokens. | none | `'10/minute'` | – | `refresh_web_token` in routes refresh |
| GET | `/instagram/test/media` | Development helper: returns a page of the creator's own Instagram media. | jwt | – | `users_collection` | `get_instagram_test_media` in instagram media test |

## `base` (57)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| GET | `/` | Redirects the site root. | none | – | – | `home` in main |
| GET | `/admin/dashboard` | Shows a minimal stats page: users created today and this month, and total face-off counts. | none | `'10/minute'` | `faceoffs_collection`, `users_collection` | `dashboard_page` in dashboard |
| GET | `/admin/login` | Serves the sign-in page for the minimal operator stats page. | none | `'5/minute'` | – | `login_page` in dashboard |
| POST | `/admin/login` | Checks the submitted credentials and redirects to the stats page, or shows an invalid-credentials message. | none | `'5/minute'` | – | `login_submit` in dashboard |
| GET | `/api/arccoins/redeem-records` | Lists the signed-in user's ArcCoins redeem records. | jwt | – | – | `get_redeem_records` in arccoins |
| POST | `/api/arccoins/redeem/{redeem_id}` | Claims one redeem record, giving ArcCoins; fails with a generic message if it cannot be claimed. | jwt | – | – | `claim_redeem_record` in arccoins |
| POST,GET | `/api/auth/verify-update-email-passcode` | Verifies the one-time code for an email change (alias of the auth route of the same name). | jwt | `update_information_rate_limit` | – | `verify_update_email_passcode` in settings |
| GET | `/api/connections/fetch-followers/v1` | Connections list route (v1) for followers. | jwt | `upload_media_rate_limit` | – | `fetch_followers_v1` in profile |
| POST,GET | `/api/fetch-notifications` | Returns a page of the user's notifications with normalized types and dates. | jwt | `get_notification_rate_limit` | – | `fetch_notifications` in notifications |
| POST | `/api/get-clan-members` | Lists the members of a clan. | jwt | `get_hashtags_rate_limit` | – | `get_clan_members` in search |
| POST | `/api/get-clan-requests` | Lists pending join requests of a clan. | jwt | `get_hashtags_rate_limit` | – | `get_clan_requests` in search |
| POST | `/api/get-clan-tournaments` | Lists the tournaments of a clan. | jwt | `get_hashtags_rate_limit` | – | `get_clan_tournaments` in search |
| GET | `/api/get-clans-overview/v1` | Returns the clans overview (top clans with their avatars). | jwt | `get_hashtags_rate_limit` | – | `get_top_clans` in search |
| POST,GET | `/api/get-in-usernames` | Searches usernames within a given set (the "in" search). | jwt | `get_usernames_rate_limit` | – | `get_in_usernames` in search |
| POST | `/api/get-my-clans` | Lists the clans the signed-in user belongs to. | jwt | `get_hashtags_rate_limit` | – | `get_user_clans` in search |
| GET | `/api/get-recommended-events/join/v1` | Returns recommended events to join (same handler name as the route above). | jwt | `get_trending_hashtags_rate_limit` | – | `get_recommended_events` in search |
| GET | `/api/get-recommended-events/v1` | Returns recommended events. | jwt | `get_trending_hashtags_rate_limit` | – | `get_recommended_events` in search |
| GET | `/api/get-top-join-faceoffs/v1` | Returns the cached top join face-offs; falls back to reading the database when the cache is empty. | jwt | `get_hashtags_rate_limit` | – | `get_top_join_faceoffs` in search |
| GET | `/api/get-trending-faceoffs/v1` | Returns trending face-offs. | jwt | `get_hashtags_rate_limit` | – | `get_trending_faceoffs` in search |
| POST,GET | `/api/get-usernames` | Searches usernames by text. | jwt | `get_usernames_rate_limit` | – | `get_usernames` in search |
| POST,GET | `/api/get_hashtags` | Searches hashtags. | jwt | `get_hashtags_rate_limit` | – | `get_hashtags` in search |
| GET | `/api/get_recommended_profiles/v1` | Returns recommended profiles to follow. | jwt | `get_trending_hashtags_rate_limit` | – | `get_recommended_profiles` in search |
| GET | `/api/get_trending_hashtags` | Returns trending face-off hashtags. | jwt | `get_trending_hashtags_rate_limit` | – | `get_trending_hashtags` in search |
| GET | `/api/get_trending_hashtags/v2` | Returns trending face-off hashtags (v2). | jwt | `get_trending_hashtags_rate_limit` | – | `get_trending_hashtags` in search |
| GET | `/api/get_trending_tournament_hashtags` | Returns trending hashtags of tournament rounds. | jwt | `get_trending_hashtags_rate_limit` | – | `get_trending_tournament_hashtags` in search |
| POST | `/api/leaderboard/categories/v1` | Returns the leaderboard categories. | jwt | `get_leaderboard_rate_limit` | – | `leaderboard_categories` in leaderboard |
| POST | `/api/leaderboard/overall/v1` | Returns the overall leaderboard page. | jwt | `get_leaderboard_rate_limit` | – | `overall_leaderboard` in leaderboard |
| POST | `/api/leaderboard/weekly/v1` | Returns the weekly leaderboard page. | jwt | `get_leaderboard_rate_limit` | – | `weekly_leaderboard` in leaderboard |
| POST | `/api/notifications/mark-all-read` | Marks all notifications as read. | jwt | `get_notification_rate_limit` | – | `mark_all_notifications_read` in notifications |
| POST | `/api/notifications/mark-read` | Marks one notification as read; needs a valid notification id. | jwt | `get_notification_rate_limit` | – | `mark_notification_read` in notifications |
| GET,POST | `/api/notifications/unread-count` | Returns the unread notification count, reconciling the stored counter first. | jwt | `get_notification_rate_limit` | – | `fetch_unread_notifications_count` in notifications |
| POST | `/api/profile/instagram-tap` | Records that a user tapped another user's Instagram link on a profile; requires `target_username`. | jwt | `instagram_profile_tap_rate_limit` | `instagram_profile_tap_collection` | `log_instagram_profile_tap` in profile |
| POST,GET | `/api/remove-profile-picture` | Removes the user's profile picture. | jwt | `upload_media_rate_limit` | – | `remove_profile_picture` in profile |
| GET | `/api/retrieve-selected-user-profile-information` | Returns another user's profile information with follow state, counts and votes. | jwt | `retrieve_selected_user_profile_information_rate_limit` | – | `retrieve_selected_user_profile_information` in selectedProfile |
| POST | `/api/retrieve-user-profile-information` | Returns the signed-in user's own profile: follow state, follower and following counts (human-readable) and total votes. | jwt | `retrieve_selected_user_profile_information_rate_limit` | – | `retrieve_user_profile_information` in profile |
| POST | `/api/search-clans` | Searches clans and records the search keyword in the user's recent searches. | jwt | `get_hashtags_rate_limit` | – | `search_clans` in search |
| POST | `/api/search-clans/v1` | Searches clans (v1) and records the keyword. | jwt | `get_hashtags_rate_limit` | – | `search_clans_v1` in search |
| POST,GET | `/api/search-hashtags/v1` | Searches hashtags (v1). | jwt | `get_hashtags_rate_limit` | – | `search_hashtags_new` in search |
| POST,GET | `/api/search-in-hashtags` | Searches within hashtags (the "in" search). | jwt | `get_hashtags_rate_limit` | – | `get_in_hashtags` in search |
| POST | `/api/search-locations/v1` | Searches cities or countries from a built-in location list; requires search input. | jwt | `get_hashtags_rate_limit` | – | `search_locations` in search |
| POST | `/api/search-tournaments/v1` | Searches tournaments (v1) and marks whether each event is live or completed. | jwt | `get_hashtags_rate_limit` | `events_collection` | `search_tournaments_new` in search |
| POST | `/api/search-usernames/v1` | Searches usernames (v1). | jwt | `get_hashtags_rate_limit` | – | `search_usernames` in search |
| POST | `/api/search/add-recent-search-keyword` | Adds a keyword to the user's recent searches. | jwt | `get_hashtags_rate_limit` | – | `add_recent_search_keyword` in search |
| POST,GET | `/api/search/clear-recent-searches` | Clears the user's recent searches. | jwt | `get_hashtags_rate_limit` | – | `clear_recent_searches` in search |
| GET | `/api/search/get-recent-searches` | Returns the user's recent searches. | jwt | `get_hashtags_rate_limit` | – | `get_recent_searches` in search |
| POST | `/api/search/remove-clan-keyword` | Removes a clan keyword from recent searches. | jwt | `get_hashtags_rate_limit` | – | `remove_clan_keyword` in search |
| POST | `/api/search/remove-recent-search` | Removes one recent search. | jwt | `get_hashtags_rate_limit` | – | `remove_recent_search` in search |
| POST | `/api/update-account-password` | Changes the account password: requires a linked email, validates strength and checks the current password. | jwt | `update_information_rate_limit` | – | `update_account_password` in settings |
| POST,GET | `/api/update-account-privacy` | Sets whether the account is private. | jwt | `update_information_rate_limit` | – | `update_account_privacy` in settings |
| POST,GET | `/api/update-email-notifications` | Turns email notifications on or off. | jwt | `update_information_rate_limit` | – | `update_email_notifications` in settings |
| POST,GET | `/api/update-email-request` | Starts an email change from settings: validates the email and sends a one-time code. | jwt | `update_information_rate_limit` | – | `update_email_request` in settings |
| POST | `/api/update-faceoff-preference` | Face-off preference update route (wired to the same handler name as the email request route, so the mapping is ambiguous; behaviour is by route name). | jwt | `update_information_rate_limit` | – | `update_email_request` in settings |
| POST | `/api/update-profile-bio` | Updates the profile bio. | jwt | `update_information_rate_limit` | – | `update_profile_bio` in settings |
| POST,GET | `/api/update-push-notifications` | Turns push notifications on or off. | jwt | `update_information_rate_limit` | – | `update_push_notifications` in settings |
| POST | `/api/upload/profile-picture/finalize` | Finalizes the profile-picture upload by creating a job and invoking the Lambda. | jwt | `update_information_rate_limit` | – | `finalize_new_faceoff` in settings |
| GET | `/api/upload/profile-picture/init` | Starts a profile-picture upload: returns a presigned upload URL and the validation Lambda URL. | jwt | `update_information_rate_limit` | – | `init_upload_profile_picture` in settings |
| POST | `/api/user/selected-username` | Returns whether a selected user's profile is available to the caller (blocked, restricted or private cases are reported as "not available"). | jwt | `selected_username_rate_limit` | – | `selected_username` in selectedProfile |

## `services` (7)

| Method | Path | What it does | Auth | Rate-limit key | Collections touched | Function |
|---|---|---|---|---|---|---|
| GET | `/api/compete/checkEventHost` | Checks whether the signed-in user can host events (by handler name; the handler body only wraps the standard success and error responses). | jwt | `deactivate_delete_rate_account_rate_limit` | – | `checkEventHost` in accountHandle |
| POST,GET | `/api/deactivate-account` | Deactivates the account: refused while the user is active in a tournament; invokes the account-operations Lambda, records the time and sends a notice email. | jwt | `deactivate_delete_rate_account_rate_limit` | `users_collection` | `deactivate_account` in accountHandle |
| POST,GET | `/api/delete-account` | Schedules account deletion (refused while the user is in an active tournament), invokes the account-operations Lambda and sends a notice email. | jwt | `deactivate_delete_rate_account_rate_limit` | `users_collection` | `delete_account` in accountHandle |
| POST | `/api/fetch-device-data` | Placeholder device-data route; returns a success response. | none | – | – | `fetch_device_data` in accountHandle |
| POST | `/api/restore-account` | Restores a deactivated or scheduled-for-deletion account after a password check, and cancels the delete schedule. | none | `deactivate_delete_rate_account_rate_limit` | – | `restore_account` in accountHandle |
| POST | `/crash/error/error/crash_report/v1` | Accepts a crash report from the app and returns an acknowledgement; the report is captured by the request log. | none | – | – | `crash_report` in accountHandle |
| GET | `/session/ping` | Lightweight ping route (rate-limited, no sign-in required) that returns success. | none | `session_ping_rate_limit` | – | `session_ping` in accountHandle |

## How this page was produced

A static scan of the backend source (route decorators on `app` and routers, dependency parameters, rate-limit helper names and the collection variables a handler references). The "What it does" column was written by reading each handler: its name, the functions it calls, the checks and error messages it contains and the collections it touches. It states the purpose and the visible rules, not every branch of the logic behind the called functions, which the package pages cover. Nothing was run. Routes in the older and experimental folders are excluded. The on-wire path segment for the weekly submission cycle is shown as `‹cycle›`.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits of this page

"Collections touched" lists collections referenced directly in the handler file region that the scan could attribute to the route, not every collection reached through helper calls. Routes added by dynamic registration (none were found) would not appear.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../../01-architecture/system-architecture.md)
- [API reference](../../03-api/api-reference.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../backend/app-bootstrap.md)
- [Connection map](../connection-map.md)
- [Map 2: endpoints to data](../maps/2-endpoints-to-data.md)
- [Environment variables: names and who reads them](environment-variables.md)
- [Route logic: deactivate, delete and restore an account](../routes/account-lifecycle.md)
- [Route logic: sign-up, sign-in and sessions](../routes/auth-and-sessions.md)
- [Route logic: weekly cycle submission and review](../routes/cycle-submission-and-review.md)
- [Route logic: events, tournament events and event entries](../routes/events-and-tournament-entries.md)
- [Route logic: face-off creation and media upload](../routes/faceoff-upload-and-creation.md)
- [Route logic: Instagram face-off publishing and the message webhook](../routes/instagram-publishing-and-webhook.md)
- [Route logic: voting, follows, blocks and comments](../routes/voting-and-social.md)

<!-- related:end -->
