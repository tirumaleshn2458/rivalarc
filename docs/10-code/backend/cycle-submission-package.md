# Backend: cycle submission package (weekly entries)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: cycle submission package (weekly entries)
← [Backend: face-offs, votes, comments, messages, stories and content retrieval](core-faceoffs-interactions-stories.md)  ·  [Backend: database layer, models and schemas](database-layer.md) →
<!-- nav:end -->

The package behind weekly submission cycles: entry windows, category access, per-category entry creation from Instagram media or a native gallery upload, review states, and the admin review routes.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/fastapi-jwt-instagram-lambda-python-dark.svg">
  <img alt="Built with FastAPI, JWT, Instagram, AWS Lambda, Python" src="../../../assets/stacks/fastapi-jwt-instagram-lambda-python-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

This package is the intake side of the weekly cycle. Entries are stored as pending cycle entries until the cycle closes, then the tournament Lambda matches them blind and creates face-offs ([submission cycles](../../05-systems/submission-cycles.md), [ADR-014](../../04-decisions/014-weekly-cycles-blind-matching.md)). The on-disk package and several file names use a different word for "cycle"; this page uses "cycle" throughout.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/cycle-submission-package/fit-1-dark.svg">
  <img alt="Diagram: Mobile: native gallery upload → native_upload routes → Web wizard (Instagram) → Routes: categories, availabili" src="../../../assets/pages/10-code/backend/cycle-submission-package/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/cycle-submission-package/flow-dark.svg">
  <img alt="Step by step flow of Backend: cycle submission package (weekly entries)" src="../../../assets/pages/10-code/backend/cycle-submission-package/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | **Window and access.** `refresh_entry_window` reads the window document the tournament handler owns and caches it (refresh hourly per config); `assert_entries_open` raises when entries are closed. `category_access` caches which categories a user may enter. |
| 2 | **Choose a category.** The client lists categories and availability. Each category has one allowed media type (video, image or both). |
| 3 | **Create an entry.** For Instagram entries `fetch_instagram_media` lists the creator's media and `create_pending_entry` stores the chosen item. Native uploads need native access (otherwise 403): `init` returns a signed upload target, the client uploads, `finalize` hands the object to the media Lambda, and `track` looks the entry up by tracker id and reports its `processing_status`, which the Lambda moves from `validating` to `unprocessed`. |
| 4 | **Uniqueness.** One entry per user per category per weekly session; a second attempt raises a category-entry-exists or session-entry-exists error. Entries are not replaceable after submission (`entries_replaceable` is false in the config). |
| 5 | **Review.** Review mode is a setting (`automatic` approves on creation, `manual` leaves the entry pending; the shipped config is automatic). The admin routes can dismiss, re-approve, approve, flag a mismatch, refresh media, and block or unblock a user. |
| 6 | **Delete.** `delete_entry` removes an owner's entry only while it is still `unprocessed`. A processed entry is immutable face-off history, so it is hidden from the owner's list instead, and an entry the matcher may currently own is not deletable. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The mobile cycle screens (native upload) and the web submission wizard ([submission wizard](../web/submission-wizard.md)).
- The admin review page served by this package.

**Talks to**

- Internal packages imported: `authentication`, `config`, `connections`, `cycle`, `faceoffs`, `database`, `main`, `models`, `status`, `tracker`
- Instagram Graph API (media listing and refresh), S3 signed upload targets, the media-validation Lambda, MongoDB (pending entries, application config, users) and the application config document that the tournament handler Lambda writes for the entry window.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **FastAPI** | Web framework and routing | [Docs](https://fastapi.tiangolo.com/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `application_config_collection`, `cycle_entries_collection`, `faceoff_collection`, `job_tracker_collection`, `users_collection`

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Window owned by the Lambda.** The API only reads the window the tournament handler writes, so the schedule logic has one owner and the API cannot disagree with it.
- **Server-side category grants.** Category availability is checked on the server, with a cached grant registry, not trusted from the client.
- **Pure lifecycle helpers.** lifecycle and sessions are pure functions so tests can cover session boundaries (the weekly session starts Sunday, UTC) without a database.
- **Two intake paths, one store.** Instagram and native uploads both end as pending entries, so matching does not care where an entry came from.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Per-category submission mode, a weekly session starting Sunday UTC, window cache refresh every hour, five categories with fixed media types ([configuration files](config-files.md)). Face-off media limits (25 MiB image, 250 MiB video, 60 seconds) apply to native uploads. Captions are cut to 500 characters.

| Constant | Value | Defined in |
|---|---|---|
| `PROVIDER` | `native_upload` | native upload |
| `APPLICATION_CONFIG_COLLECTION` | `application-config` | category access |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Entries closed: a clear error and the client shows the next window.
- Instagram token invalid (code 190 or HTTP 401/403): reported as a provider error and the user is asked to reconnect.
- Duplicate entry for the category or session: rejected.
- Media validation failure: the entry is not stored.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Entry routes require a token; admin routes require a user flagged as admin or as having cycle admin access (`_admin_allowed`), and the local dashboard route only answers loopback clients.
- Instagram media URLs are fetched with the creator's own token, which stays server-side.
- Signed upload URLs are short-lived.

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

29 route registrations. Auth `jwt` means the handler is wrapped in `jwt_required`; the rate-limit column is the limiter name or expression used on the handler. Collections are the collection variables the handler body touches directly.

| Method | Path | Auth | Rate limit | Collections | Defined in |
|---|---|---|---|---|---|
| GET | `/api/native-‹cycle›/categories` | jwt | – | – | native upload |
| GET | `/api/native-‹cycle›/entries` | jwt | – | `cycle_entries_collection` | native upload |
| POST | `/api/native-‹cycle›/entries/upload/finalize` | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | native upload |
| POST | `/api/native-‹cycle›/entries/upload/init` | jwt | `upload_media_rate_limit` | – | native upload |
| DELETE | `/api/native-‹cycle›/entries/{entry_id}` | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | native upload |
| GET | `/api/native-‹cycle›/entries/{entry_id}/media` | jwt | – | `cycle_entries_collection` | native upload |
| GET | `/api/native-‹cycle›/entry-availability` | jwt | `upload_media_rate_limit` | – | native upload |
| POST | `/api/native-‹cycle›/upload/track` | jwt | `upload_media_rate_limit` | `cycle_entries_collection`, `job_tracker_collection` | native upload |
| GET | `/api/‹cycle›/admin/entries` | jwt | – | `cycle_entries_collection`, `users_collection` | routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/approve` | jwt | – | `cycle_entries_collection` | routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/dismiss` | jwt | – | `cycle_entries_collection` | routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/flag-mismatch` | jwt | – | `cycle_entries_collection` | routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/reapprove` | jwt | – | `cycle_entries_collection` | routes |
| POST | `/api/‹cycle›/admin/entries/{entry_id}/refresh-media` | jwt | – | `cycle_entries_collection`, `users_collection` | routes |
| GET | `/api/‹cycle›/admin/sessions` | jwt | – | `cycle_entries_collection` | routes |
| POST | `/api/‹cycle›/admin/users/{user_id}/block` | jwt | – | – | routes |
| GET | `/api/‹cycle›/admin/users/{user_id}/entries` | jwt | – | `cycle_entries_collection` | routes |
| GET | `/api/‹cycle›/admin/users/{user_id}/profile` | jwt | – | – | routes |
| POST | `/api/‹cycle›/admin/users/{user_id}/unblock` | jwt | – | – | routes |
| GET | `/api/‹cycle›/categories` | none | – | `users_collection` | routes |
| POST | `/api/‹cycle›/entries` | jwt | `upload_media_rate_limit` | – | routes |
| GET | `/api/‹cycle›/entries` | jwt | – | `cycle_entries_collection` | routes |
| PUT | `/api/‹cycle›/entries/{entry_id}` | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | routes |
| DELETE | `/api/‹cycle›/entries/{entry_id}` | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | routes |
| GET | `/api/‹cycle›/entries/{entry_id}/media` | jwt | `upload_media_rate_limit` | `cycle_entries_collection` | routes |
| GET | `/api/‹cycle›/entry-availability` | jwt | `upload_media_rate_limit` | – | routes |
| POST | `/api/‹cycle›/faceoffs/{faceoff_id}/refresh-media` | jwt | – | `faceoff_collection`, `users_collection` | routes |
| GET | `/api/‹cycle›/instagram/media` | jwt | `upload_media_rate_limit` | – | routes |
| GET | `/local/‹cycle›-admin` | none | – | – | routes |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** the intake is idempotent per category and session, the pure helpers are well covered by tests ([backend tests](tests.md)), and the two intake paths share validation.

**Weaknesses:** routes mixes public, authenticated and admin routes in one 810-line file. The package ships static HTML pages (the submission wizard and a local admin dashboard) next to Python code, and an extra new html copy is not referenced by any Python module. With automatic review, quality control depends on moderation of the media itself.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../../02-data/database-schema.md)
- [API reference](../../03-api/api-reference.md)

**Decisions**
- [ADR-014: Weekly submission cycles with blind category matching](../../04-decisions/014-weekly-cycles-blind-matching.md)

**Core systems**
- [Instagram DM entry intake](../../05-systems/dm-entry-intake.md)
- [Media pipeline: upload → compress → moderate → serve](../../05-systems/media-pipeline.md)
- [Content moderation](../../05-systems/moderation.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)
- [Weekly submission cycles and blind matching](../../05-systems/submission-cycles.md)
- [Web properties](../../05-systems/web-and-marketing.md)

**Code reference**
- [Backend: configuration files and settings loader](config-files.md)
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](core-faceoffs-interactions-stories.md)
- [Backend: database layer, models and schemas](database-layer.md)
- [Backend: test suite (pytest)](tests.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../lambdas/tournament-handle.md)
- [Web: Instagram submission wizard (ig-submit)](../web/submission-wizard.md)

<!-- related:end -->
