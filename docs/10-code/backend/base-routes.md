# Backend: base routes (profile, search, settings, notifications, leaderboard)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: base routes (profile, search, settings, notifications, leaderboard)
← [Backend: authentication, sessions and tokens](authentication.md)  ·  [Backend: configuration files and settings loader](config-files.md) →
<!-- nav:end -->

The `base` package holds the everyday app routes that are not about creating a face-off: a user's own and other users' profiles, search and recommendations, settings, the notification list, the leaderboard feeds and arcCoin redemption records.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/jwt-fastapi-instagram-s3-redis-dark.svg">
  <img alt="Built with JWT, FastAPI, Instagram, Amazon S3, Redis" src="../../../assets/stacks/jwt-fastapi-instagram-s3-redis-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

`base` sits between the mobile app and the database layer. Handlers are thin: they authenticate with `jwt_required`, apply a limiter, read or write through the `database` classes and return the shared response envelope.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/base-routes/fit-1-dark.svg">
  <img alt="Diagram: Mobile screens → Profile / selectedProfile → Search: users, hashtags, trending, recommended → Settings: bio, p" src="../../../assets/pages/10-code/backend/base-routes/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

### Profile

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/base-routes/flow-1-dark.svg">
  <img alt="Flow: Profile" src="../../../assets/pages/10-code/backend/base-routes/flow-1-light.svg" width="100%">
</picture>

| # | What happens |
|---|---|
| 1 | `retrieve_user_profile_information` returns the caller's profile |
| 2 | `retrieve_selected_user_profile_information` returns another user's profile and short-circuits with `_user_not_available_response` when the target is not available |
| 3 | `log_instagram_profile_tap` records taps on a creator's Instagram link |

### Search

Username and hashtag lookup, trending hashtags, recommended profiles and events, and trending tournament hashtags are separate handlers in search (the largest file in the package).

### Settings

Bio, password, email-change request and verification, email and push notification toggles, account privacy and profile-picture upload initialisation.

### Notifications

List, unread count, mark one read and mark all read; type normalisation and date resolution happen before the response.

### Leaderboard

Weekly, overall and category pages are served from snapshots, with an empty page returned when no snapshot exists ([leaderboard](../../05-systems/leaderboard.md)). The snapshot is loaded on startup by `load_leaderboard_on_startup`.

### ArcCoins

`get_redeem_records` lists records and `claim_redeem_record` claims one ([database schema](../../02-data/database-schema.md)).

### Admin pages

dashboard serves a login form and a dashboard page under `/admin/`.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Mobile screens for profile, search, settings, notifications, leaderboard and rewards ([mobile app](../../05-systems/mobile-app.md)).
- The web marketing pages read leaderboard data from JSON feeds pushed by a Lambda, not from these routes.

**Talks to**

- Internal packages imported: `authentication`, `config`, `connections`, `content`, `database`, `main`, `models`, `services`, `status`, `verifications`
- MongoDB through the `database` classes, Redis for caches, the notification service, and S3 signed upload targets for profile pictures.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **APScheduler** | In-process job scheduler | [Docs](https://apscheduler.readthedocs.io/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **FastAPI** | Web framework and routing | [Docs](https://fastapi.tiangolo.com/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `events_collection`, `faceoff_collection`, `faceoffs_collection`, `instagram_profile_tap_collection`, `users_collection`

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Thin handlers, shared response envelope.** Every route returns through `success_response` or `error_response` so the mobile client can parse one shape.
- **Privacy at the read path.** Selected-profile reads check availability before building the payload.
- **Snapshots over live ranking.** Leaderboard routes never compute ranks; they page a precomputed snapshot ([ADR-006](../../04-decisions/006-derived-vote-totals.md) explains the same principle for votes).
- **Empty files kept as placeholders.** compete, rivalries, saved and messaging are empty.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Rate limits come from the central rate-limit file ([configuration files](config-files.md)): follower, following and follow-check handlers use 60/minute; content retrieval 200/minute; everything else uses the 60/minute default.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Unknown or unavailable user: a specific not-available response rather than an error.
- No leaderboard snapshot: an empty page with a no-rankings message and `has_more` false.
- Invalid or expired token: 401 from `jwt_required`.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Every route that returns personal data requires a valid access token.
- Email-change flows verify a one-time passcode before the address changes.
- Profile pictures are uploaded directly to storage through signed targets; the API never handles the file bytes.

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

57 route registrations. Auth `jwt` means the handler is wrapped in `jwt_required`; the rate-limit column is the limiter name or expression used on the handler. Collections are the collection variables the handler body touches directly.

| Method | Path | Auth | Rate limit | Collections | Defined in |
|---|---|---|---|---|---|
| GET | `/api/arccoins/redeem-records` | jwt | – | – | arccoins |
| POST | `/api/arccoins/redeem/{redeem_id}` | jwt | – | – | arccoins |
| GET | `/admin/dashboard` | none | `'10/minute'` | `faceoffs_collection`, `users_collection` | dashboard |
| GET | `/admin/login` | none | `'5/minute'` | – | dashboard |
| POST | `/admin/login` | none | `'5/minute'` | – | dashboard |
| POST | `/api/leaderboard/categories/v1` | jwt | `get_leaderboard_rate_limit` | – | leaderboard |
| POST | `/api/leaderboard/overall/v1` | jwt | `get_leaderboard_rate_limit` | – | leaderboard |
| POST | `/api/leaderboard/weekly/v1` | jwt | `get_leaderboard_rate_limit` | – | leaderboard |
| GET | `/` | none | – | – | main |
| POST,GET | `/api/fetch-notifications` | jwt | `get_notification_rate_limit` | – | notifications |
| POST | `/api/notifications/mark-all-read` | jwt | `get_notification_rate_limit` | – | notifications |
| POST | `/api/notifications/mark-read` | jwt | `get_notification_rate_limit` | – | notifications |
| GET,POST | `/api/notifications/unread-count` | jwt | `get_notification_rate_limit` | – | notifications |
| GET | `/api/connections/fetch-followers/v1` | jwt | `upload_media_rate_limit` | – | profile |
| POST | `/api/profile/instagram-tap` | jwt | `instagram_profile_tap_rate_limit` | `instagram_profile_tap_collection` | profile |
| POST,GET | `/api/remove-profile-picture` | jwt | `upload_media_rate_limit` | – | profile |
| POST | `/api/retrieve-user-profile-information` | jwt | `retrieve_selected_user_profile_information_rate_limit` | – | profile |
| POST | `/api/get-clan-members` | jwt | `get_hashtags_rate_limit` | – | search |
| POST | `/api/get-clan-requests` | jwt | `get_hashtags_rate_limit` | – | search |
| POST | `/api/get-clan-tournaments` | jwt | `get_hashtags_rate_limit` | – | search |
| GET | `/api/get-clans-overview/v1` | jwt | `get_hashtags_rate_limit` | – | search |
| POST,GET | `/api/get-in-usernames` | jwt | `get_usernames_rate_limit` | – | search |
| POST | `/api/get-my-clans` | jwt | `get_hashtags_rate_limit` | – | search |
| GET | `/api/get-recommended-events/join/v1` | jwt | `get_trending_hashtags_rate_limit` | – | search |
| GET | `/api/get-recommended-events/v1` | jwt | `get_trending_hashtags_rate_limit` | – | search |
| GET | `/api/get-top-join-faceoffs/v1` | jwt | `get_hashtags_rate_limit` | – | search |
| GET | `/api/get-trending-faceoffs/v1` | jwt | `get_hashtags_rate_limit` | – | search |
| POST,GET | `/api/get-usernames` | jwt | `get_usernames_rate_limit` | – | search |
| POST,GET | `/api/get_hashtags` | jwt | `get_hashtags_rate_limit` | – | search |
| GET | `/api/get_recommended_profiles/v1` | jwt | `get_trending_hashtags_rate_limit` | – | search |
| GET | `/api/get_trending_hashtags` | jwt | `get_trending_hashtags_rate_limit` | – | search |
| GET | `/api/get_trending_hashtags/v2` | jwt | `get_trending_hashtags_rate_limit` | – | search |
| GET | `/api/get_trending_tournament_hashtags` | jwt | `get_trending_hashtags_rate_limit` | – | search |
| POST | `/api/search-clans` | jwt | `get_hashtags_rate_limit` | – | search |
| POST | `/api/search-clans/v1` | jwt | `get_hashtags_rate_limit` | – | search |
| POST,GET | `/api/search-hashtags/v1` | jwt | `get_hashtags_rate_limit` | – | search |
| POST,GET | `/api/search-in-hashtags` | jwt | `get_hashtags_rate_limit` | – | search |
| POST | `/api/search-locations/v1` | jwt | `get_hashtags_rate_limit` | – | search |
| POST | `/api/search-tournaments/v1` | jwt | `get_hashtags_rate_limit` | `events_collection` | search |
| POST | `/api/search-usernames/v1` | jwt | `get_hashtags_rate_limit` | – | search |
| POST | `/api/search/add-recent-search-keyword` | jwt | `get_hashtags_rate_limit` | – | search |
| POST,GET | `/api/search/clear-recent-searches` | jwt | `get_hashtags_rate_limit` | – | search |
| GET | `/api/search/get-recent-searches` | jwt | `get_hashtags_rate_limit` | – | search |
| POST | `/api/search/remove-clan-keyword` | jwt | `get_hashtags_rate_limit` | – | search |
| POST | `/api/search/remove-recent-search` | jwt | `get_hashtags_rate_limit` | – | search |
| GET | `/api/retrieve-selected-user-profile-information` | jwt | `retrieve_selected_user_profile_information_rate_limit` | – | selectedProfile |
| POST | `/api/user/selected-username` | jwt | `selected_username_rate_limit` | – | selectedProfile |
| POST,GET | `/api/auth/verify-update-email-passcode` | jwt | `update_information_rate_limit` | – | settings |
| POST | `/api/update-account-password` | jwt | `update_information_rate_limit` | – | settings |
| POST,GET | `/api/update-account-privacy` | jwt | `update_information_rate_limit` | – | settings |
| POST,GET | `/api/update-email-notifications` | jwt | `update_information_rate_limit` | – | settings |
| POST,GET | `/api/update-email-request` | jwt | `update_information_rate_limit` | – | settings |
| POST | `/api/update-faceoff-preference` | jwt | `update_information_rate_limit` | – | settings |
| POST | `/api/update-profile-bio` | jwt | `update_information_rate_limit` | – | settings |
| POST,GET | `/api/update-push-notifications` | jwt | `update_information_rate_limit` | – | settings |
| POST | `/api/upload/profile-picture/finalize` | jwt | `update_information_rate_limit` | – | settings |
| GET | `/api/upload/profile-picture/init` | jwt | `update_information_rate_limit` | – | settings |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** the package is flat and easy to navigate; leaderboard and notification routes are cheap because the work is precomputed.

**Weaknesses:** search and settings bundle many unrelated handlers, and several handlers are defined twice under the same function name (for example the trending hashtag and recommended events handlers), which hides one definition from tooling. Four files are empty placeholders.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../../02-data/database-schema.md)
- [API reference](../../03-api/api-reference.md)

**Decisions**
- [ADR-006: Vote totals are derived, never incremented](../../04-decisions/006-derived-vote-totals.md)

**Core systems**
- [Caching and Redis](../../05-systems/caching.md)
- [Leaderboards](../../05-systems/leaderboard.md)
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)
- [Notifications](../../05-systems/notifications.md)
- [Real-time voting](../../05-systems/voting.md)

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)
- [Privacy and data handling](../../06-integrations-security/privacy-data-handling.md)

**Code reference**
- [Backend: authentication, sessions and tokens](authentication.md)
- [Backend: configuration files and settings loader](config-files.md)

<!-- related:end -->
