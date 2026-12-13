# API reference

<!-- nav:start -->
[Home](../../README.md) › [03 API](README.md) › API reference
<!-- nav:end -->

The backend exposes 305 HTTP route handlers from one FastAPI service, served at `https://app.rivalarc.com`. This reference groups them by domain and documents the contracts that matter. It isn't a dump of every route: the complete generated list is the [route index](../10-code/reference/route-index.md).

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-s3-lambda-redis-jwt-dark.svg">
  <img alt="Built with Instagram, Amazon S3, AWS Lambda, Redis, JWT" src="../../assets/stacks/instagram-s3-lambda-redis-jwt-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Request path and route groups**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/03-api/api-reference/ataglanc-1-dark.svg">
  <img alt="Diagram: Client → Rate limiter → JWT check: signature, revocation, device session → Route group" src="../../assets/pages/03-api/api-reference/ataglanc-1-light.svg" width="100%">
</picture>

## Conventions

| Topic | Convention |
|---|---|
| Transport | JSON over HTTPS. Uploads go **directly to S3** through presigned URLs, never through the API |
| Auth | `Authorization: Bearer <access JWT>` (HS256). Mobile access tokens last 15 min, web access tokens 24 h, refresh tokens 30 days |
| Device binding | Every token carries `device_id` and a unique `jti`. Sessions are per `(username, device_id)` |
| Envelope | `{ "status": "success" | "failed", "response"?: ..., "reason"?: "<machine-code>", "message"?: "<human text>" }` |
| Error reasons | Stable, kebab/snake-case codes the app branches on, e.g. `faceoff-closed`, `invalid-entry`, `vote_on_instagram`, `refresh-reused`, `token-expired`, `invalid-payload` |
| Rate limits | slowapi with Redis storage. Default `60/minute`, with per-route overrides (see [rate limiting](../06-integrations-security/rate-limiting-abuse.md)) |
| Versioning | Path suffixes (`/v1`, `/v2`) added per endpoint as contracts evolved; old versions kept for older app builds |
| Health | `GET /health` (process only), `GET /healthz` |

## <img src="../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Authentication and accounts

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/new-account/check-email` → `verify-email` → `username` → `check-dob` → `verify-password` | Step-by-step registration with an emailed passcode, age gate (13+) and username rules |
| POST | `/api/auth/new-account/username-suggestions` | Available-username suggestions |
| POST | `/api/auth/login` | Email/username + password, returns access + refresh |
| POST | `/api/auth/reset-password/{verify-user, verify-otp, resend-otp, verify-password}` | Password reset (5 attempts, 10-min cooldown) |
| POST | `/api/auth/tp-signin` | Google / Apple sign-in |
| POST | `/api/auth/link-provider` | Link another provider to the current account |
| GET | `/api/auth/auto-login` | Resume a session from stored tokens |
| POST | `/api/auth/refresh-token`, `/auth/refresh` | Rotate tokens (mobile / web). Reuse of a rotated token revokes the session |
| POST | `/auth/logout` | Blacklist `jti`, drop the device session |
| POST | `/api/deactivate-account`, `/api/restore-account`, `/api/delete-account` | Account lifecycle (30-day deletion grace period) |

### Instagram identity
| Method | Path | Purpose |
|---|---|---|
| GET | `/auth/instagram/web/start` | Start web OAuth (state stored for 10 min) |
| GET/POST | `/auth/instagram/callback` | OAuth redirect target. Always mounted, so Meta callbacks never 404 |
| POST | `/auth/instagram/mobile-token`, `/auth/instagram/web-token` | Exchange code → RivalArc tokens (web handoff code valid 60 s) |
| POST | `/auth/instagram/link-token`, `/auth/instagram/unlink`, `/auth/instagram/complete-setup` | Link or unlink Instagram on an existing account |
| POST | `/auth/instagram/display-profile-badge` | Toggle the Instagram badge on the profile |
| GET/POST | `/auth/instagram/facebook-publish/{start,callback,web-token}` | **Separate** Facebook Login flow for publishing (required for native polls) |

## Face-offs

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/faceoff/entry/url/init` | Presigned S3 upload URL(s) for an entry |
| POST | `/api/faceoff/entry/finalize` | Hand the uploaded object to the media pipeline; returns a job id |
| POST | `/api/faceoff/upload/track` | Poll the async job status (processing / live / rejected / failed + failure_code) |
| POST | `/api/faceoff/create/new/v1` | Create (invite or open challenge) — idempotent on `create_attempt_id` |
| POST | `/api/faceoff/event/entry/finish/v1`, `/api/faceoff/clan/entry/finish/v1` | Event / clan entries |
| POST | `/api/get-faceoff-details`, `/api/get-join-faceoff-details`, `/api/faceoff/join/get-details` | Read one face-off |
| POST | `/api/delete-faceoff`, `/api/exit-faceoff` (+ image/video variants) | Withdraw |
| POST | `/api/faceoff/update-view-count`, `/api/save-faceoffs` | Engagement |
| POST | `/api/retrieve-faceoff-requests`, `/api/decline-faceoff-request` | Invite inbox |

### Voting
| Method | Path | Body | Responses |
|---|---|---|---|
| POST | `/api/post_vote/v2` | `{faceoff_id, username: <entry>, stableDeviceId}` | `{status: success, response: voted | not-voted}`; errors: `faceoff-not-found`, `faceoff-closed`, `invalid-entry`, `invalid-faceoff`, `vote-failed`; **409** `vote_on_instagram` when the face-off is Instagram-voted |

Semantics: voting for the same entry again **removes** the vote, and voting for the other entry **switches** it. Totals are rebuilt from vote records after every write.

### Feeds and retrieval (rate limit 200/min)
`/api/retrieve-all-faceoffs`, `/api/retrieve-{image,video}-faceoffs`, `/api/retrieve-showcase-*`, `/api/retrieve-live-hashtag-faceoffs/v1`, `/api/retrieve-won-hashtag-faceoffs/v1`, `/api/retrieve-all-profile-faceoffs/v1`, `/api/retrieve-active-profile-faceoffs/v1`, `/api/retrieve-all-won-faceoffs`, `/api/retrieve-all-saved-faceoffs`, `/api/retrieve-all-tournament-faceoffs`, `/api/events/retrieve-faceoffs/v1`. These are paged, filtered reads over `faceoff-details` joined through the ref collections.

## Weekly submission cycles

Cycle endpoints live under their own route prefix. The prefix is omitted here.

| Method | Purpose |
|---|---|
| GET | Categories, each with its allowed media type (dance/singing/edits = video, art = image, meme = any) |
| GET | Entry availability for the current window (open/closed, deadline) |
| GET | The creator's Instagram media to pick from (via their linked account) |
| POST / PUT / DELETE | Submit, update or withdraw an entry, subject to the per-category and per-cycle uniqueness rules |
| GET | Media for an entry (refreshes expiring Instagram CDN URLs) |
| POST | Native in-app upload path: `upload/init` → S3 → `upload/finalize` → `upload/track` |
| Admin | List sessions/entries/users; approve, reapprove, dismiss, flag category mismatch, refresh media, block/unblock a creator |

## Instagram face-off console (`/admin/ig/*`)

These 38 routes require a valid bearer session. By a policy stated in code, any signed-in user may open the console; the Instagram account it manages is the one that user connected through Meta OAuth ([Instagram publish package](../10-code/backend/instagram-publish.md)). Highlights:

| Area | Routes |
|---|---|
| Accounts | `GET /admin/ig/accounts`, `GET/PUT …/{id}/config`, `PUT …/{id}/hashtags`, `GET …/{id}/health`, `POST …/{id}/token-check`, `POST …/{id}/register-webhooks`, `POST …/{id}/dm-connect/start`, `PATCH …/{id}/opt-in`, `GET /admin/ig/connect` (+ callbacks) |
| Entries | `GET /admin/ig/entries`, `GET …/{id}/preview`, `PATCH …/{id}`, `POST …/{id}/cover`, `POST …/{id}/delete` |
| Face-offs | `POST /admin/ig/faceoffs` (pair two entries), `GET /admin/ig/faceoffs[/{id}]`, `POST …/{id}/retry`, `POST …/{id}/cancel`, `POST /admin/ig/faceoffs/clear-queued` |
| Results and boards | `GET/POST /admin/ig/result-posts`, `GET /admin/ig/results`, `GET /admin/ig/leaderboards/{weekly,overall}`, `POST …/publish`, `GET /admin/ig/leaderboards/schedule` |
| Ops | `GET /admin/ig/alerts`, `POST …/{id}/resolve`, `GET /admin/ig/log`, `GET /admin/ig/intake/sessions`, `POST /admin/ig/process-webhooks`, `POST /admin/ig/creators/{id}/block` |

Webhook endpoints: `GET /ig/webhook` (Meta verification challenge), `POST /ig/webhook` (signed deliveries). Internal service-to-service routes live under `/internal/ig/*`.

## Social, profile, search, notifications

| Domain | Representative routes |
|---|---|
| Profile | `/api/retrieve-user-profile-information`, `/api/retrieve-selected-user-profile-information`, `/api/profile/instagram-tap`, `/api/remove-profile-picture`, `/api/upload/profile-picture/{init,finalize}` |
| Settings | `/api/update-profile-bio`, `/api/update-account-privacy`, `/api/update-account-password`, `/api/update-email-request` + `/api/auth/verify-update-email-passcode`, `/api/update-{push,email}-notifications`, `/api/update-faceoff-preference` |
| Graph | `/api/follow-user`, `/api/remove-follower`, `/api/fetch-{followers,following}/v1`, `/api/block-user`, `/api/unblock-user`, `/api/retrieve-blocked-users`, `/api/report-user` |
| Comments and messages | `/api/post-comment`, `/api/get-comments`, `/api/delete-comment`, `/api/report-comment`, `/api/send-message/v1`, `/api/fetch-{received,sent}-messages/v1` |
| Search | `/api/search-{usernames,hashtags,clans,tournaments,locations}/v1`, trending hashtags (v1/v2), recent-search management |
| Notifications | `/api/fetch-notifications`, `/api/notifications/{unread-count,mark-read,mark-all-read}` |
| Leaderboards | `/api/leaderboard/{weekly,overall,categories}/v1` (reads the latest snapshot only) |
| ArcCoins | `/api/arccoins/redeem-records`, `/api/arccoins/redeem/{redeem_id}` |
| Stories | `/api/stories/{create/url/init, finalize, overview, stack, seen, delete}`, `/api/stories/user/{posted_by}` |
| Clans, events, tournaments | `/api/clan/*`, `/api/event/*`, `/api/v2/events/*` |

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Public share and deep-link routes

`/faceoff/{id}`, `/join/{id}`, `/user/{username}`, `/clan/{name}`, `/event/{id}`, `/tournament/{hashtag}`, `/public/faceoff-preview`, `/on-click/{redirect_link}`. These render share pages or redirect into the app (`rivalarc://…`).

## <img src="../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Async job contract (uploads)

```text
init → {upload_url(s), object key, create_attempt_id}
client PUT → S3
finalize → {job_id}
track(job_id) → processing | completed{faceoff_id} | rejected{failure_code: MEDIA_REJECTED} | failed{failure_code, retryable}
```
A finished job is **sticky**. Re-invoking with the same tracker returns the recorded outcome and doesn't reprocess.

<!-- complete:start -->

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Every other route

The sections above describe the main contracts. The routes below are the rest of the 305 routes in the backend (every route appears above or here), grouped by code package, with what each one does and whether it requires a bearer token. Per-route detail such as rate-limit key and collections touched is in the [route index](../10-code/reference/route-index.md); behaviour behind each handler is in the [backend package pages](../10-code/README.md). The descriptions come from reading each handler, so they state purpose and visible rules, not every internal branch.

Step-by-step logic, inputs, outputs and error codes for the routes with real behaviour are in the route logic pages: [sign-up and sessions](../10-code/routes/auth-and-sessions.md), [face-off creation and media upload](../10-code/routes/faceoff-upload-and-creation.md), [voting, follows, blocks and comments](../10-code/routes/voting-and-social.md), [weekly cycle submission and review](../10-code/routes/cycle-submission-and-review.md), [account deactivate, delete and restore](../10-code/routes/account-lifecycle.md) and [Instagram face-off publishing and webhook](../10-code/routes/instagram-publishing-and-webhook.md), [events and tournament entries](../10-code/routes/events-and-tournament-entries.md).

### Accounts and sign-in (`authentication`, 13)

| Method | Path | What it does | Auth |
|---|---|---|---|
| POST,GET | `/api/auth/logout` | Logs the user out by deleting the session in Redis. | bearer |
| POST | `/api/auth/new-account/check-dob` | Signup step: validates date of birth and requires the user to be at least 13. | none |
| POST | `/api/auth/new-account/username` | Signup step 4: sets the username after email verification, creates the account and issues tokens (also supports the Instagram creator path). | none |
| POST | `/api/auth/new-account/verify-email` | Signup step 3: verifies the emailed code. | none |
| POST | `/api/auth/new-account/verify-password` | Signup step 5: checks password strength (length, upper case and so on) and registers the account. | none |
| POST | `/api/auth/reset-password/resend-otp` | Resends the reset one-time code for an existing reset session. | none |
| POST | `/api/auth/reset-password/verify-otp` | Verifies the reset one-time code. | none |
| POST | `/api/auth/reset-password/verify-password` | Sets the new password after the code was verified, then clears the reset session. | none |
| POST | `/api/auth/reset-password/verify-user` | Password reset step 2: finds the user, generates a one-time code, stores it in a temporary reset session and emails it. | none |
| POST | `/api/user/email/remove` | Removes the optional email and password credential from an Instagram creator account. | bearer |
| POST | `/api/user/email/update/initiate` | Starts changing the account email: checks it is unused and emails a one-time code. | bearer |
| POST | `/api/user/email/update/verify` | Completes the email change after matching the code and session data. | bearer |
| GET | `/instagram/test/media` | Development helper: returns a page of the creator's own Instagram media. | bearer |

### Sessions and tokens (`auth`, 11)

| Method | Path | What it does | Auth |
|---|---|---|---|
| POST | `/api/auth/apple-signin` | Signs in with Apple: verifies the Apple token server-side and issues access and refresh tokens and a session. | none |
| POST | `/api/auth/finish-apple-signup` | Finishes Apple signup: validates username and age, creates the user and sends a welcome email. | none |
| POST | `/api/auth/finish-google-signup` | Finishes Google signup: validates username and age, creates the user and sends a welcome email. | none |
| POST | `/api/auth/google-signin_` | Signs in with Google: verifies the Google token server-side and issues access and refresh tokens and a session. | none |
| POST | `/api/auth/reset-password-mail-verify` | Starts a password reset: generates a one-time code and emails it; says "Email not found" otherwise. | none |
| POST | `/api/auth/user-login` | Signs a user in with credentials, rate-limited, checks the account is active, and issues tokens (first-login handling included). | none |
| GET | `/api/auth/user-logout` | Legacy logout: clears the session and returns a result. | none |
| POST | `/api/auth/user-signup` | First step of email signup (legacy flow): validates username, password, email and age, then generates and emails a one-time code. | none |
| POST | `/api/auth/verify-reset-new-password` | Sets a new password after a reset code check; rejects mismatching passwords and sends a confirmation email. | none |
| POST | `/api/auth/verify-reset-password-code` | Verifies the one-time code sent for a password reset. | none |
| POST | `/api/auth/verify-signup-verification-otp` | Verifies the signup one-time code and the new username, creates the account, sends a welcome email. | none |

### Profile, settings, search, notifications and recommendations (`base`, 44)

| Method | Path | What it does | Auth |
|---|---|---|---|
| GET | `/` | Redirects the site root. | none |
| GET | `/admin/dashboard` | Shows a minimal stats page: users created today and this month, and total face-off counts. | none |
| GET | `/admin/login` | Serves the sign-in page for the minimal operator stats page. | none |
| POST | `/admin/login` | Checks the submitted credentials and redirects to the stats page, or shows an invalid-credentials message. | none |
| GET | `/api/connections/fetch-followers/v1` | Connections list route (v1) for followers. | bearer |
| POST | `/api/get-clan-members` | Lists the members of a clan. | bearer |
| POST | `/api/get-clan-requests` | Lists pending join requests of a clan. | bearer |
| POST | `/api/get-clan-tournaments` | Lists the tournaments of a clan. | bearer |
| GET | `/api/get-clans-overview/v1` | Returns the clans overview (top clans with their avatars). | bearer |
| POST,GET | `/api/get-in-usernames` | Searches usernames within a given set (the "in" search). | bearer |
| POST | `/api/get-my-clans` | Lists the clans the signed-in user belongs to. | bearer |
| GET | `/api/get-recommended-events/join/v1` | Returns recommended events to join (same handler name as the route above). | bearer |
| GET | `/api/get-recommended-events/v1` | Returns recommended events. | bearer |
| GET | `/api/get-top-join-faceoffs/v1` | Returns the cached top join face-offs; falls back to reading the database when the cache is empty. | bearer |
| GET | `/api/get-trending-faceoffs/v1` | Returns trending face-offs. | bearer |
| POST,GET | `/api/get-usernames` | Searches usernames by text. | bearer |
| POST,GET | `/api/get_hashtags` | Searches hashtags. | bearer |
| GET | `/api/get_recommended_profiles/v1` | Returns recommended profiles to follow. | bearer |
| GET | `/api/get_trending_hashtags` | Returns trending face-off hashtags. | bearer |
| GET | `/api/get_trending_hashtags/v2` | Returns trending face-off hashtags (v2). | bearer |
| GET | `/api/get_trending_tournament_hashtags` | Returns trending hashtags of tournament rounds. | bearer |
| POST | `/api/leaderboard/categories/v1` | Returns the leaderboard categories. | bearer |
| POST | `/api/leaderboard/overall/v1` | Returns the overall leaderboard page. | bearer |
| POST | `/api/leaderboard/weekly/v1` | Returns the weekly leaderboard page. | bearer |
| POST | `/api/notifications/mark-all-read` | Marks all notifications as read. | bearer |
| POST | `/api/notifications/mark-read` | Marks one notification as read; needs a valid notification id. | bearer |
| GET,POST | `/api/notifications/unread-count` | Returns the unread notification count, reconciling the stored counter first. | bearer |
| POST | `/api/search-clans` | Searches clans and records the search keyword in the user's recent searches. | bearer |
| POST | `/api/search-clans/v1` | Searches clans (v1) and records the keyword. | bearer |
| POST,GET | `/api/search-hashtags/v1` | Searches hashtags (v1). | bearer |
| POST,GET | `/api/search-in-hashtags` | Searches within hashtags (the "in" search). | bearer |
| POST | `/api/search-locations/v1` | Searches cities or countries from a built-in location list; requires search input. | bearer |
| POST | `/api/search-tournaments/v1` | Searches tournaments (v1) and marks whether each event is live or completed. | bearer |
| POST | `/api/search-usernames/v1` | Searches usernames (v1). | bearer |
| POST | `/api/search/add-recent-search-keyword` | Adds a keyword to the user's recent searches. | bearer |
| POST,GET | `/api/search/clear-recent-searches` | Clears the user's recent searches. | bearer |
| GET | `/api/search/get-recent-searches` | Returns the user's recent searches. | bearer |
| POST | `/api/search/remove-clan-keyword` | Removes a clan keyword from recent searches. | bearer |
| POST | `/api/search/remove-recent-search` | Removes one recent search. | bearer |
| POST,GET | `/api/update-email-notifications` | Turns email notifications on or off. | bearer |
| POST,GET | `/api/update-push-notifications` | Turns push notifications on or off. | bearer |
| POST | `/api/upload/profile-picture/finalize` | Finalizes the profile-picture upload by creating a job and invoking the Lambda. | bearer |
| GET | `/api/upload/profile-picture/init` | Starts a profile-picture upload: returns a presigned upload URL and the validation Lambda URL. | bearer |
| POST | `/api/user/selected-username` | Returns whether a selected user's profile is available to the caller (blocked, restricted or private cases are reported as "not available"). | bearer |

### Social: follows, blocks, messages, comments, votes (`core/interactions`, 11)

| Method | Path | What it does | Auth |
|---|---|---|---|
| POST | `/api/fetch-followers/v1` | Versioned followers list (v1) with the same connections model as the older route. | bearer |
| POST | `/api/fetch-following/v1` | Versioned following list (v1) with the same connections model as the older route. | bearer |
| POST | `/api/fetch-received-messages/v1` | Lists messages the signed-in user received, newest first with a page limit. | bearer |
| POST | `/api/fetch-sent-messages/v1` | Lists messages the signed-in user sent, with a page limit. | bearer |
| GET | `/api/get-common-usernames` | Returns a suggestion list of usernames (by route name) for the signed-in user. | bearer |
| POST | `/api/get-selected-user-followers` | Returns the followers of another selected user's profile. | bearer |
| POST | `/api/get-selected-user-following` | Returns the accounts a selected user follows. | bearer |
| POST | `/api/get_followers_info` | Returns the signed-in user's followers as a connections list, paged and rate-limited. | bearer |
| POST | `/api/get_following_info` | Returns the accounts the signed-in user follows. | bearer |
| POST | `/api/post_vote` | Records a vote on a face-off entry, clears any earlier vote notification, adds a new notification and sends a vote push notification. | bearer |
| POST,GET | `/api/report-faceoff` | Files a report against a face-off after validating the face-off id. | bearer |

### Feeds (`core/content`, 11)

| Method | Path | What it does | Auth |
|---|---|---|---|
| POST | `/api/retrieve-all-profile-posts` | Returns the face-offs on one profile. | bearer |
| POST | `/api/retrieve-all-selected-user-profile-posts` | Returns another user's profile posts; answers "user not available" if their profile is restricted or unavailable to the caller. | bearer |
| POST | `/api/retrieve-all-won-tournament-faceoffs` | Returns random face-offs that won a tournament. | bearer |
| GET | `/api/retrieve-group-showcase-all-faceoffs` | Returns the grouped showcase feed. | bearer |
| POST | `/api/retrieve-hashtag-all` | Returns face-offs for a hashtag. | bearer |
| GET | `/api/retrieve-image-faceoffs` | Returns the image face-offs feed from the feed pipeline, tracking which ids were already shown. | bearer |
| GET | `/api/retrieve-showcase-all-faceoffs` | Returns the showcase feed of all face-offs. | bearer |
| GET | `/api/retrieve-showcase-image-faceoffs` | Returns the showcase image feed. | bearer |
| GET | `/api/retrieve-showcase-video-faceoffs` | Returns the showcase video feed. | bearer |
| GET | `/api/retrieve-video-faceoffs` | Returns the video face-offs feed, tracking ids already shown. | bearer |
| GET | `/api/users/common-usernames` | Returns the username suggestion list on the newer path (same purpose as the older route). | bearer |

### Face-offs: management, uploads and public links (`core/services`, 13)

| Method | Path | What it does | Auth |
|---|---|---|---|
| POST | `/api/exit-image-faceoff` | Leaves an image face-off the user entered. | bearer |
| POST | `/api/exit-video-faceoff` | Leaves a video face-off the user entered. | bearer |
| POST | `/api/get-edit-faceoff-details` | Returns the face-off details needed by the edit screen. | bearer |
| GET | `/api/get-profile-settings-info` | Returns the profile-settings payload: account details, whether an email and password are linked, and the state of any pending profile-picture job (a pending picture is cleared when its job has finished). | bearer |
| POST,GET | `/api/retrieve-faceoff-requests-count` | Returns the count of pending face-off requests for the signed-in user. | bearer |
| POST | `/api/s3/generate_signed_url` | Returns a presigned upload URL for object storage with a generated unique key. | bearer |
| POST | `/api/source/start-voting-faceoff` | Takes a face-off live for voting manually; requires the face-off id. | bearer |
| POST | `/api/source/upload-clan-banner` | Uploads a clan banner image to object storage with a one-year cache header. | bearer |
| POST | `/api/upload-profile-picture` | Uploads a new profile picture to object storage with a generated name and one-year cache header; the media check can flag it and trigger a notice email. | bearer |
| POST | `/api/v1/edit-faceoff-details` | Edits the user's own face-off details (the handler name is shared with the `fetch-lwl` route, so the code mapping is ambiguous; behaviour is by route name). | bearer |
| POST | `/api/v1/fetch-lwl` | Companion read route mapped to the same handler name as the edit route above; see its note. | bearer |
| GET | `/app/update` | Redirects to the app store for an update. | none |
| GET | `/get-highlights` | Returns the highlights feed. | bearer |

### Stories (`core/stories`, 6)

| Method | Path | What it does | Auth |
|---|---|---|---|
| GET | `/api/stories/create/url/init` | Creates a signed upload URL for a story image with a generated unique filename. | bearer |
| POST | `/api/stories/delete` | Deletes a story; only the story's owner can delete it. | bearer |
| POST | `/api/stories/finalize` | Finalizes a story after upload: requires a filename and a valid redirect type, creates the story item and returns its media URL. | bearer |
| GET | `/api/stories/overview` | Returns the stories overview for the signed-in user. | bearer |
| POST | `/api/stories/seen` | Marks stories as seen; accepts a story id, a list of ids or a poster, and rejects a non-list. | bearer |
| GET | `/api/stories/stack` | Returns the story stack (the ordered set of stories to play). | bearer |

### Weekly submission cycle (`core/cycle`, 29)

| Method | Path | What it does | Auth |
|---|---|---|---|
| GET | `/api/native-cycle/categories` | Lists the categories open to a user in native-upload mode of the weekly cycle. | bearer |
| GET | `/api/native-cycle/entries` | Lists the signed-in user's own cycle entries. | bearer |
| POST | `/api/native-cycle/entries/upload/finalize` | Finalizes a native upload: needs the completed upload and consent, checks the media is supported, and creates the pending cycle entry and a tracking job. | bearer |
| POST | `/api/native-cycle/entries/upload/init` | Starts a native upload of a cycle entry: validates access, media type and metadata, category, consent and availability, and returns upload instructions. | bearer |
| DELETE | `/api/native-cycle/entries/{entry_id}` | Deletes the user's own entry, but only while it is still deletable. | bearer |
| GET | `/api/native-cycle/entries/{entry_id}/media` | Returns a signed media link for one of the user's own entries. | bearer |
| GET | `/api/native-cycle/entry-availability` | Checks whether the user can submit an entry now in native-upload mode (access, entry window, category and session limits). | bearer |
| POST | `/api/native-cycle/upload/track` | Polls the status of a native upload by tracker id. | bearer |
| GET | `/api/‹cycle›/admin/entries` | Cycle admin: lists entries filtered by category and status. | bearer |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/approve` | Cycle admin: approves an entry that has not yet been reviewed. | bearer |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/dismiss` | Cycle admin: dismisses an entry from review. | bearer |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/flag-mismatch` | Cycle admin: flags an entry whose media does not match its category, for eligible entries only. | bearer |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/reapprove` | Cycle admin: reapproves a dismissed entry. | bearer |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/refresh-media` | Cycle admin: refreshes an expired Instagram media link for an entry. | bearer |
| GET | `/api/‹cycle›/admin/sessions` | Cycle admin: lists cycle sessions with a summary; needs admin access. | bearer |
| POST | `/api/‹cycle›/admin/users/{user_id}/block` | Cycle admin: blocks a creator's submissions. | bearer |
| GET | `/api/‹cycle›/admin/users/{user_id}/entries` | Cycle admin: lists a creator's entries. | bearer |
| GET | `/api/‹cycle›/admin/users/{user_id}/profile` | Cycle admin: returns a creator's profile. | bearer |
| POST | `/api/‹cycle›/admin/users/{user_id}/unblock` | Cycle admin: unblocks a creator's submissions. | bearer |
| GET | `/api/‹cycle›/categories` | Returns the cycle's categories with access and entry-window state; works signed out, and adds user-specific state when signed in. | none |
| POST | `/api/‹cycle›/entries` | Submits a pending cycle entry from an Instagram post: needs consent and an open entry window, validates the submission and creates the entry. | bearer |
| GET | `/api/‹cycle›/entries` | Lists the creator's own pending cycle entries. | bearer |
| PUT | `/api/‹cycle›/entries/{entry_id}` | Replaces a pending entry in place when replacement is enabled. | bearer |
| DELETE | `/api/‹cycle›/entries/{entry_id}` | Deletes the creator's own entry. | bearer |
| GET | `/api/‹cycle›/entries/{entry_id}/media` | Refreshes the expiring Instagram media link for one of the creator's entries without exposing credentials. | bearer |
| GET | `/api/‹cycle›/entry-availability` | Fails fast when the user cannot submit now (entries closed, category inactive, session limit); final submission re-validates independently. | bearer |
| POST | `/api/‹cycle›/faceoffs/{faceoff_id}/refresh-media` | Refreshes the Instagram media link of an entry in a cycle face-off without sending provider credentials to the client. | bearer |
| GET | `/api/‹cycle›/instagram/media` | Lists the signed-in creator's Instagram media so they can pick a post to enter; requires a connected Instagram account. | bearer |
| GET | `/local/cycle-admin` | Serves the internal cycle admin dashboard page, but only to a browser on localhost. | none |

### Instagram publishing and webhooks (`core/instagram_publish`, 52)

| Method | Path | What it does | Auth |
|---|---|---|---|
| GET | `/admin/ig/accounts` | Lists the connected Instagram accounts for the console, syncing the publisher account first. | bearer |
| GET | `/admin/ig/accounts/{account_id}/config` | Returns an account's effective configuration merged with defaults, plus the configuration schema and caption catalog. | bearer |
| PUT | `/admin/ig/accounts/{account_id}/config` | Updates an account's configuration after validation; rejects invalid changes and rejects the write if another administrator changed the configuration first. | bearer |
| POST | `/admin/ig/accounts/{account_id}/dm-connect/start` | Starts the DM-connection flow for a host account by returning the Dev-app authorization URL. | bearer |
| PUT | `/admin/ig/accounts/{account_id}/hashtags` | Replaces an account's hashtag list; rejects empty or malformed tag objects. | bearer |
| GET | `/admin/ig/accounts/{account_id}/health` | Returns a health summary for one connected account, including counts from its collections. | bearer |
| PATCH | `/admin/ig/accounts/{account_id}/opt-in` | Turns an account's opt-in setting on or off and records the change in the audit log. | bearer |
| POST | `/admin/ig/accounts/{account_id}/register-webhooks` | Subscribes the DM host account to Meta's message webhook field, writes an audit entry; requires the DM login to be connected first. | bearer |
| POST | `/admin/ig/accounts/{account_id}/token-check` | Inspects a host account's stored token (publisher or DM type) and reports its state without ever returning the token; errors if that token type is missing. | bearer |
| GET | `/admin/ig/alerts` | Lists alerts for the console. | bearer |
| POST | `/admin/ig/alerts/{alert_id}/resolve` | Marks one alert as resolved. | bearer |
| GET | `/admin/ig/connect` | Starts the Instagram connection for the publish console by redirecting to Meta's authorization page. | bearer |
| GET | `/admin/ig/connect/callback` | Meta's callback for the connection: consumes the single-use pending request, finds eligible Instagram business accounts and saves the connection, or redirects back with an error. | none |
| POST | `/admin/ig/connect/start` | Same as the connect redirect but returns the authorization URL as JSON for a browser client. | bearer |
| POST | `/admin/ig/creators/{creator_id}/block` | Blocks a creator from entering through the account and records the action. | bearer |
| GET | `/admin/ig/dm-connect/callback` | Callback for the DM connection: after a state check it saves only the DM credential, writes an audit entry and requeues replies that were waiting for a credential. | none |
| GET | `/admin/ig/entries` | Lists entries collected for an account, filtered by status and hashtag, paged with a cursor; each row carries a CDN media link and its position in the fair-turn order. | bearer |
| PATCH | `/admin/ig/entries/{entry_id}` | Changes an entry's status; refuses unsupported statuses, refuses approval until a category is assigned, and refuses entries that are no longer actionable. | bearer |
| POST | `/admin/ig/entries/{entry_id}/cover` | Uploads a cover image (form field `file`) for a link-only entry. | bearer |
| POST | `/admin/ig/entries/{entry_id}/delete` | Soft-deletes an entry if it is still deletable and records the action. | bearer |
| GET | `/admin/ig/entries/{entry_id}/preview` | Streams an archived direct-message media file to the signed-in dashboard only, as a private preview. | bearer |
| POST | `/admin/ig/faceoffs` | Creates a face-off from chosen entries, records the action, and reports a rejection code or a generic failure. | bearer |
| GET | `/admin/ig/faceoffs` | Lists face-offs for an account in a public-safe shape. | bearer |
| POST | `/admin/ig/faceoffs/clear-queued` | Cancels only queued face-offs nobody has claimed yet and returns their entries to the pool. | bearer |
| GET | `/admin/ig/faceoffs/{faceoff_id}` | Returns one face-off in a public-safe shape. | bearer |
| POST | `/admin/ig/faceoffs/{faceoff_id}/cancel` | Cancels a failed face-off that was never published. | bearer |
| POST | `/admin/ig/faceoffs/{faceoff_id}/retry` | Retries a failed face-off by flipping its state and invoking the worker; refuses if it cannot be retried now. | bearer |
| GET | `/admin/ig/intake/sessions` | Lists recent direct-message intake sessions for an account. | bearer |
| GET | `/admin/ig/leaderboards/overall` | Lists past overall-leaderboard publications. | bearer |
| POST | `/admin/ig/leaderboards/overall/publish` | Starts an overall-leaderboard publication by invoking the Lambda; refuses generated test data unless forced, and refuses when the account is not ready. | bearer |
| GET | `/admin/ig/leaderboards/schedule` | Returns the leaderboard publishing times written by the tournament scheduler (scheduled five minutes after weekly matching completes). | bearer |
| GET | `/admin/ig/leaderboards/weekly` | Lists past weekly-leaderboard publications. | bearer |
| POST | `/admin/ig/leaderboards/weekly/publish` | Starts a weekly-leaderboard publication by invoking the Lambda, with the same readiness and test-data rules. | bearer |
| GET | `/admin/ig/log` | Returns the recent admin action log, newest first. | bearer |
| POST | `/admin/ig/process-webhooks` | Runs the webhook processor on stored events immediately. | bearer |
| GET | `/admin/ig/result-posts` | Lists the results posts created so far. | bearer |
| POST | `/admin/ig/result-posts` | Creates a results post (single post or carousel) from the chosen results; refuses if the publishing account is not ready or the selection does not fit the format. | bearer |
| GET | `/admin/ig/results` | Lists entries that are candidates for a results post. | bearer |
| POST | `/api/instagram-faceoffs/{faceoff_id}/entries/{entry_username}/refresh-media` | Returns a freshly resolved Meta CDN link for one entry's media in an Instagram face-off, because stored links expire. | bearer |
| POST | `/api/instagram/publish` | Creates a publish job for chosen entries with a caption and optional poll, then runs it as a background task and returns the job id. | bearer |
| GET | `/api/instagram/publish/entries` | Lists the signed-in user's entries from the cycle entries collection that can be published to Instagram, newest first. | bearer |
| GET | `/api/instagram/publish/jobs/{job_id}` | Returns the status of one publish job (not found or failed are reported as errors). | bearer |
| GET | `/auth/instagram/facebook-publish/callback` | Receives Meta's redirect after Facebook login: rejects an invalid state, a denied permission or a missing code, otherwise exchanges the code on a worker thread and sends the browser back to the publisher page with a one-time handoff. | none |
| GET | `/auth/instagram/facebook-publish/start` | Starts the Facebook-login flow used by the publisher page: builds the Meta authorization URL with a random state and redirects the browser to it (refuses if the flow is disabled or the return address is not the publisher page). | none |
| POST | `/auth/instagram/facebook-publish/web-token` | Exchanges the one-time handoff for a RivalArc session: rejects missing or expired handoffs, then signs the user in through the shared third-party sign-in path and issues tokens. | none |
| GET | `/ig-publish/` | Redirects the API-domain publisher URL to the static publisher page. | none |
| GET | `/ig-publish/admin/` | Keeps the old admin publisher URL working by redirecting to the static publisher page. | none |
| GET | `/ig/webhook` | Meta's webhook verification handshake: compares the supplied token against the configured verify tokens in constant time and answers the challenge, otherwise rejects. | none |
| POST | `/ig/webhook` | Receives Meta webhook deliveries: rejects bodies over 256 KB or with an invalid signature, ignores deliveries that carry nothing to process, derives a deduplication key and stores the event for later processing. | none |
| POST | `/internal/ig/app-faceoff` | Internal callback from the worker: after the post is live, creates the in-app face-off; authenticated by a per-face-off secret compared in constant time. | none |
| POST | `/internal/ig/faceoff-dm-notify` | Internal callback that sends each selected DM entrant the live face-off link, with a ledger so a reply is not sent twice. | none |
| POST | `/internal/ig/faceoff-notify` | Internal callback that creates an in-app notification saying the user's Instagram face-off is live. | none |

### Events and tournaments (`events`, 25)

| Method | Path | What it does | Auth |
|---|---|---|---|
| POST | `/api/announcements/tournament-moments/v1` | Returns the tournament "moment" bubbles for an event; requires the event id. | bearer |
| POST | `/api/event/create/v1` | Event creation route, wired to a handler whose name is shared with the media upload route above, so the code mapping is ambiguous; behaviour is by route name (create an event). | bearer |
| POST | `/api/event/delete/v1` | Deletes an event. | bearer |
| POST | `/api/event/fetch-details/v1` | Returns an event's details, syncing its metrics first, with the related tournament status and whether the user asked to be notified. | bearer |
| POST | `/api/event/finalizeFaceoff/status/v1` | Polls the finalize status of an event face-off. | bearer |
| POST | `/api/event/finalizeFaceoff/v1` | Finalizes an event face-off: confirms it exists and is linked to an event, creates a job and invokes the media Lambda. | bearer |
| POST | `/api/event/initFaceoff/v1` | Initializes an event or tournament face-off entry: checks access, normalizes the attempt id and media metadata, and reuses an existing job for the same attempt. | bearer |
| POST | `/api/event/notify/v1` | Toggles the user's notification for an event. | bearer |
| POST | `/api/event/profile/consent/profile/verify` | Verifies a profile consent token before an event entry that uses the user's profile. | bearer |
| POST | `/api/event/tournament/host/v1` | Hosts a tournament for an event; manual round creation is disabled because the system starts rounds automatically. | bearer |
| POST | `/api/event/update/cover-picture` | Updates an event's cover picture. | bearer |
| POST | `/api/events/manage/get-all/v1` | Lists events, ten at a time, with normalized tournament status. | bearer |
| POST | `/api/media/upload/init` | Returns a presigned upload target for a media use case (face-off, profile picture or cover picture) with a generated unique key. | bearer |
| GET | `/api/profile/get-consent-token` | Generates a consent token for the signed-in user's profile. | bearer |
| POST | `/api/v2/events` | Creates an event (v2). | bearer |
| POST | `/api/v2/events/query` | Queries events (v2) with a cursor and a role filter. | bearer |
| GET | `/api/v2/events/{event_id}` | Returns one event's details (v2); not found if missing. | bearer |
| DELETE | `/api/v2/events/{event_id}` | Deletes an event (v2). | bearer |
| POST | `/api/v2/events/{event_id}/entries` | Event entry entry point (v2): routes to init or finalize depending on whether the payload carries a face-off id. | bearer |
| POST | `/api/v2/events/{event_id}/entries/` | Same as the entry point above, with a trailing slash. | bearer |
| POST | `/api/v2/events/{event_id}/entries/finalize-status` | Returns the finalize status of an event entry (v2). | bearer |
| POST | `/api/v2/events/{event_id}/entries/init` | Initializes an event entry (v2). | bearer |
| POST | `/api/v2/events/{event_id}/entries/{faceoff_id}/finalize` | Finalizes an event entry (v2) for a given face-off. | bearer |
| POST | `/api/v2/events/{event_id}/faceoffs/query` | Queries the face-offs of an event (v2). | bearer |
| DELETE | `/api/v2/events/{event_id}/faceoffs/{faceoff_id}` | Deletes one face-off from an event (v2). | bearer |

### Legal text (`info`, 3)

| Method | Path | What it does | Auth |
|---|---|---|---|
| GET | `/api/retrieve-cg` | Returns the Community Guidelines text. | none |
| GET | `/api/retrieve-pp` | Returns the Privacy Policy text. | none |
| GET | `/api/retrieve-tc` | Returns the Terms and Conditions text. | none |

### Request log and health (`tracker`, 2)

| Method | Path | What it does | Auth |
|---|---|---|---|
| GET | `/api/fetch-logs` | Returns recent request-log entries, up to a limit, read from the log file. | none |
| GET | `/healthz` | Liveness probe from the request-logging module; it does not touch the database. | none |

### Root (`main`, 1)

| Method | Path | What it does | Auth |
|---|---|---|---|
| GET | `/health` | Process health probe for the container orchestrator; no dependencies called. | none |

### Account lifecycle, device and crash reports (`services`, 4)

| Method | Path | What it does | Auth |
|---|---|---|---|
| GET | `/api/compete/checkEventHost` | Checks whether the signed-in user can host events (by handler name; the handler body only wraps the standard success and error responses). | bearer |
| POST | `/api/fetch-device-data` | Placeholder device-data route; returns a success response. | none |
| POST | `/crash/error/error/crash_report/v1` | Accepts a crash report from the app and returns an acknowledgement; the report is captured by the request log. | none |
| GET | `/session/ping` | Lightweight ping route (rate-limited, no sign-in required) that returns success. | none |
<!-- complete:end -->

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-001: One FastAPI monolith](../04-decisions/001-monolithic-fastapi.md)

**Core systems**
- [Admin tooling](../05-systems/admin-tooling.md)
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)
- [Weekly submission cycles and blind matching](../05-systems/submission-cycles.md)
- [Tournaments](../05-systems/tournaments.md)
- [Real-time voting](../05-systems/voting.md)
- [Web properties](../05-systems/web-and-marketing.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)
- [Rate limiting and abuse prevention](../06-integrations-security/rate-limiting-abuse.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: cycle submission package (weekly entries)](../10-code/backend/cycle-submission-package.md)
- [Backend: competition events and tournaments](../10-code/backend/events.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../10-code/lambdas/tournament-handle.md)
- [Map 2: endpoints to data](../10-code/maps/2-endpoints-to-data.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](../10-code/mobile/requests-layer.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)
- [Route index: all 305 HTTP routes](../10-code/reference/route-index.md)
- [Route logic: deactivate, delete and restore an account](../10-code/routes/account-lifecycle.md)
- [Route logic: weekly cycle submission and review](../10-code/routes/cycle-submission-and-review.md)
- [Route logic: events, tournament events and event entries](../10-code/routes/events-and-tournament-entries.md)
- [Route logic: face-off creation and media upload](../10-code/routes/faceoff-upload-and-creation.md)
- [Route logic: Instagram face-off publishing and the message webhook](../10-code/routes/instagram-publishing-and-webhook.md)
- [Route logic: voting, follows, blocks and comments](../10-code/routes/voting-and-social.md)

<!-- related:end -->
