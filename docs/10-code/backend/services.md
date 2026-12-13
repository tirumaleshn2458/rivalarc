# Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)
← [Backend: scheduling helpers (EventBridge Scheduler clients)](scheduled-tasks.md)  ·  [Backend: test suite (pytest)](tests.md) →
<!-- nav:end -->

Cross-cutting service modules used by many routers: the notification center and push senders, mail providers, a prefixed Redis wrapper, the leaderboard snapshot builder, id generators and the account deactivate, delete and restore flows.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/fastapi-redis-lambda-onesignal-jwt-dark.svg">
  <img alt="Built with FastAPI, Redis, AWS Lambda, OneSignal, JWT" src="../../../assets/stacks/fastapi-redis-lambda-onesignal-jwt-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

`services` sits below the routers and above the database package. It holds logic that is shared rather than tied to one screen.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/services/fit-1-dark.svg">
  <img alt="Diagram: Routers → notification_center: create_notification, dedupe, unread count → Notifications: push senders → OneSi" src="../../../assets/pages/10-code/backend/services/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

### Notifications

`create_notification` builds a record using `get_notification_type_config`, derives a dedupe key (`build_dedupe_key`) so the same event cannot notify twice, stores it, reconciles the unread count and, if the user allows push (`_push_allowed_for_user`), sends it through the push sender with a redirect URL. A replay Lambda re-sends outbox rows that did not go out ([notification outbox replay](../lambdas/notification-outbox-replay.md), [notifications](../../05-systems/notifications.md)).

### Mail

`mail_service.send_mail` asks `mail_providers.load_profile` for the SMTP profile chosen by the `MAIL_PROVIDER` setting (legacy, or a named provider). Port 465 uses implicit SSL and other ports use STARTTLS.

### Cache

`PrefixedRedis` namespaces every key with the instance prefix so two deployments can share one Redis.

### Leaderboard

`refresh_leaderboard_snapshots` builds weekly, overall and category snapshots, `get_leaderboard` serves pages, and `load_refresh_schedule` reads the refresh time ([leaderboard](../../05-systems/leaderboard.md)).

### Account lifecycle

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/services/flow-5-dark.svg">
  <img alt="Flow: Account lifecycle" src="../../../assets/pages/10-code/backend/services/flow-5-light.svg" width="100%">
</picture>

| # | What happens |
|---|---|
| 1 | `deactivate_account`, `delete_account` (30-day grace period, deletion scheduled), `restore_account` and the activation helpers |
| 2 | OTP mail for email updates |
| 3 | a crash report and device data intake |

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Vote, follow, face-off and tournament handlers (notifications); the leaderboard and settings routes; the account routes; every module that needs a Redis key.

**Talks to**

- Internal packages imported: `authentication`, `config`, `connections`, `database`, `main`, `models`, `scheduled_tasks`, `services`, `sessions_tokens`, `status`, `tracker`
- OneSignal (push), SMTP servers (mail), Redis, MongoDB and the Lambda that handles account deletion.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **cryptography** | Encryption primitives | [Docs](https://cryptography.io/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/redis.svg" width="18" height="18"> | **redis-py** | Redis client | [Docs](https://redis-py.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **Starlette** | ASGI toolkit under FastAPI | [Docs](https://www.starlette.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `active_tournament_users_collection`, `leaderboard_snapshots_collection`, `notifications_collection`, `users_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`ONESIGNAL_API_KEY`, `ONESIGNAL_APP_ID`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Dedupe keys make notifications idempotent**, which is what lets the outbox replay safely.
- **Providers by configuration.** Adding a mail provider needs environment variables only, no code change.
- **Namespaced Redis.** A prefix on every key avoids collisions between instances.
- **A scratch file is present.** encryption is an example script with a placeholder public key and is not used by the app.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Notification expiry defaults: 86,400 seconds; notification center default 172,800 seconds and minimum 60 seconds. Account deletion grace: 30 days ([configuration files](config-files.md)).

| Constant | Value | Defined in |
|---|---|---|
| `NO_RANKINGS_MESSAGE` | `No rankings available` | leaderboard |
| `WEEKLY` | `weekly` | leaderboard |
| `OVERALL` | `overall` | leaderboard |
| `CATEGORIES` | `categories` | leaderboard |
| `DEFAULT_PAGE_SIZE` | `20` | leaderboard |
| `MAX_PAGE_SIZE` | `50` | leaderboard |
| `SMTP_TIMEOUT_SECONDS` | `20` | mail service |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Push provider failure: the outbox row stays unsent and the replay Lambda retries.
- Duplicate event: the dedupe key prevents a second notification.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- SMTP credentials and push keys come from the environment by name only.
- Mail bodies for moderation notices live in mailbody and contain no secrets.
- Account deletion honours the grace period before data is removed ([privacy](../../06-integrations-security/privacy-data-handling.md)).

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

7 route registrations. Auth `jwt` means the handler is wrapped in `jwt_required`; the rate-limit column is the limiter name or expression used on the handler. Collections are the collection variables the handler body touches directly.

| Method | Path | Auth | Rate limit | Collections | Defined in |
|---|---|---|---|---|---|
| GET | `/api/compete/checkEventHost` | jwt | `deactivate_delete_rate_account_rate_limit` | – | accountHandle |
| POST,GET | `/api/deactivate-account` | jwt | `deactivate_delete_rate_account_rate_limit` | `users_collection` | accountHandle |
| POST,GET | `/api/delete-account` | jwt | `deactivate_delete_rate_account_rate_limit` | `users_collection` | accountHandle |
| POST | `/api/fetch-device-data` | none | – | – | accountHandle |
| POST | `/api/restore-account` | none | `deactivate_delete_rate_account_rate_limit` | – | accountHandle |
| POST | `/crash/error/error/crash_report/v1` | none | – | – | accountHandle |
| GET | `/session/ping` | none | `session_ping_rate_limit` | – | accountHandle |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** notification dedupe and outbox replay are well isolated.

**Weaknesses:** notifications and notification center overlap in purpose (older push senders next to the newer center), and faceoffs and encryption are near-empty or scratch files.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-012: A single Docker host behind nginx and Cloudflare](../../04-decisions/012-single-docker-host.md)

**Core systems**
- [Caching and Redis](../../05-systems/caching.md)
- [Leaderboards](../../05-systems/leaderboard.md)
- [Notifications](../../05-systems/notifications.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)

**Integrations and security**
- [Privacy and data handling](../../06-integrations-security/privacy-data-handling.md)

**Code reference**
- [Backend: configuration files and settings loader](config-files.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](scheduled-tasks.md)
- [Backend: test suite (pytest)](tests.md)
- [Lambda: account operations](../lambdas/account-operations.md)
- [Lambda: notification outbox replay](../lambdas/notification-outbox-replay.md)

<!-- related:end -->
