# Backend: Instagram publishing and DM entry intake

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: Instagram publishing and DM entry intake
← [Backend: competition events and tournaments](events.md)  ·  [Backend: scheduling helpers (EventBridge Scheduler clients)](scheduled-tasks.md) →
<!-- nav:end -->

The largest backend feature: publishing a face-off result to a creator's Instagram account, Facebook Login for the publish path, and the Instagram DM entry intake with its webhook processing, admin control plane and Meta client.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/instagram-fastapi-jwt-lambda-mongo-dark.svg">
  <img alt="Built with Instagram, FastAPI, JWT, AWS Lambda, MongoDB" src="../../../assets/stacks/instagram-fastapi-jwt-lambda-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Two isolated sub-packages under `instagram_publish`. The top level is the user-facing publisher (router, service, validation, Facebook publish auth). The `faceoffs` sub-package is the Instagram face-off control plane: webhook receiver, DM intake state machine, ingestion, a rate-aware Meta client, storage and the admin routes. Both are designed to be removed together with their mount point ([Meta integration](../../06-integrations-security/meta-instagram-integration.md), [DM entry intake](../../05-systems/dm-entry-intake.md)).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/instagram-publish/fit-1-dark.svg">
  <img alt="Diagram: Meta: webhooks → Routes: verify signature, store → Webhook events (30-day TTL) → APScheduler sweeper" src="../../../assets/pages/10-code/backend/instagram-publish/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

### Publish

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/instagram-publish/flow-1-dark.svg">
  <img alt="Flow: Publish" src="../../../assets/pages/10-code/backend/instagram-publish/flow-1-light.svg" width="100%">
</picture>

| # | What happens |
|---|---|
| 1 | The signed-in user picks a publishable entry |
| 2 | the router validates the request (`public_media_url`, caption, poll attachment), creates a publish job and `InstagramPublisher` drives the Graph flow: create a media container, poll its `status_code` until `FINISHED` |
| 3 | call `media_publish` |
| 4 | Provider tokens stay inside the module |
| 5 | Job status is polled with `publish_job_status` |
| 6 | The resumable state machine is explained in [ADR-016](../../04-decisions/016-resumable-publish-state-machine.md) |

### Facebook Login for publishing

`facebook_publish_start`, `facebook_publish_callback` and `facebook_publish_web_token` run a separate Facebook Login so the publisher can list Pages and the linked Instagram account ([ADR-010](../../04-decisions/010-two-meta-auth-paths.md)).

### Webhook receive

`GET /ig/webhook` answers Meta's verification with one of the configured verify tokens. `POST /ig/webhook` rejects bodies over 256 KB (413), checks `x-hub-signature-256` against each configured app-secret profile (403 and nothing retained when none matches), answers 400 for non-JSON or non-object bodies, acknowledges deliveries it can ignore, stores the sanitised payload under a unique event key, and processes that one stored event in a background task after acknowledging Meta ([ADR-017](../../04-decisions/017-store-then-process-webhooks.md)).

### Process

`bootstrap.mount` starts an APScheduler with four jobs: webhook recovery (default every 120 seconds), intake-session expiry and the DM reply outbox (default every 60 seconds each) and DM token refresh (hourly). Jobs are lock-coordinated across workers and run with `coalesce` and one instance at a time.

### DM intake

dm intake is a feature-flagged state machine: classify a message, reserve a creator action, upsert the entry, reply to the creator, and expire stale sessions (default window 300 seconds). Shadow mode is the safe default when intake is enabled.

### Admin control plane

38 `/admin/ig/*` routes manage connections, account health and token checks, webhook registration, opt-in, hashtags, per-account config, alerts, entries (preview, edit, cover, delete), intake sessions, creator blocking, face-off queue (create, retry, cancel, clear queued), results posts and leaderboard publish.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Meta webhooks (`/ig/webhook`), the mobile and web publish pages, the admin dashboard pages, and internal routes the Lambdas call to create app face-offs and send notifications.

**Talks to**

- Internal packages imported: `authentication`, `config`, `connections`, `instagram_publish`, `database`, `main`, `services`, `tracker`
- Instagram Graph API and Instagram Login (through one HTTP choke point, meta client), Facebook Login for the publisher, Mongo collections prefixed `ig_`, S3 for media archive, CloudWatch metrics (optional), and the Lambda invoker for face-off creation.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **APScheduler** | In-process job scheduler | [Docs](https://apscheduler.readthedocs.io/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **cryptography** | Encryption primitives | [Docs](https://cryptography.io/) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **FastAPI** | Web framework and routing | [Docs](https://fastapi.tiangolo.com/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `cycle_entries_collection`, `ledger_collection`, `publish_jobs_collection`, `users_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`IG_DM_CLOUDWATCH_ALARM_SNS_ARN`, `IG_DM_CLOUDWATCH_METRICS_ENABLED`, `IG_DM_INTAKE_ENABLED`, `IG_DM_INTAKE_SHADOW`, `IG_GRAPH_VERSION`, `IG_PUBLISH_HOST`, `IG_PUBLISH_REQUEST_TIMEOUT_SECONDS`, `IG_REPLAY_WEBHOOK_SECRET`, `IG_WEBHOOK_ADDITIONAL_APP_SECRETS`, `IG_WEBHOOK_ADDITIONAL_VERIFY_TOKENS`, `IG_WEBHOOK_SWEEP_SECONDS`, `INSTAGRAM_DEV_APP_ID`, `INSTAGRAM_DEV_APP_SECRET`, `INSTAGRAM_DEV_REDIRECT_URI`, `INSTAGRAM_DEV_WEBHOOK_VERIFY_TOKEN`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **One outbound choke point.** meta client is the only module that makes Meta HTTP calls, so quota accounting is done in one place: calls are counted per hour in four lanes (publish, ingest, background, admin).
- **Quota numbers are assumptions, labelled as such.** limits marks the Meta call ceilings as ASSUMED until a test-account check and an official-document review are attached; only the AWS Lambda limits are marked verified.
- **Store, then process.** Webhooks are persisted first, so a crash never loses an event and replays are no-ops.
- **Encryption boundary for DM credentials.** dm credentials is the only module that encrypts and decrypts the DM credential.
- **Opt-in and flags.** The whole face-off feature mounts only when enabled (`bootstrap.mount`), and DM intake and shadow mode are separate flags.
- **Approved caption variants.** captions selects from a catalog deterministically so a result post is repeatable.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

These values are in limits and config. Values marked assumed are product ceilings, not Meta guarantees.

| Setting | Value | Status in code |
|---|---|---|
| Meta calls per hour (default / hard max) | 600 / 2,000 | assumed |
| Lane budgets per hour | publish 180, ingest 260, background 80, admin 80 | assumed (sum validated) |
| Max calls per face-off run | 84 | assumed |
| Max calls per ingest event | 3 | assumed |
| Poll calls per face-off lifetime | 116 | assumed |
| Webhook body limit | 256 KB | set |
| Webhook retention | 30 days | set |
| API usage record TTL | 3 days | set |
| Lock TTL | 10 minutes | set |
| Lambda timeout / memory / ephemeral storage | 900 s / 3,008 MB / 2,048 MB | verified against AWS ranges |
| Lambda reserved concurrency | face-off 2, poll sync 1, housekeeping 1 | set |
| Lambda async retries / event age | 0 / 120 s | set |
| Default Graph version | v26.0 (override with an environment variable) | set |
| Publish request timeout | 20 s default, bounded to 5–60 s | set |
| Webhook sweep interval | 120 s default, bounded to 30–900 s | set |
| DM intake window | 300 s default, bounded to 60–3,600 s | set |
| DM intake daily sessions / media bytes | 10 / 500 MiB default | set |
| DM intake media size | 100 MiB default | set |
| DM intake retention | 30 days default | set |
| DM sender cache | 24 h default | set |

| Constant | Value | Defined in |
|---|---|---|
| `STATE_TTL_SECONDS` | `300` | facebook publish auth |
| `HANDOFF_TTL_SECONDS` | `300` | facebook publish auth |
| `REQUEST_TIMEOUT_SECONDS` | `20` | facebook publish auth |
| `MAX_MEDIA_ITEMS` | `10` | validation |
| `REPLY_MAX_ATTEMPTS` | `3` | dm intake |
| `CONFIRMATION_REPLY_MAX_ATTEMPTS` | `96` | dm intake |
| `_LIVE_DELIVERY_OWNERSHIP_SECONDS` | `120` | services |
| `META_CALLS_PER_HOUR_DEFAULT` | `600` | limits |
| `META_CALLS_PER_HOUR_HARD_MAX` | `2000` | limits |
| `MAX_CALLS_PER_FACEOFF_RUN` | `84` | limits |
| `MAX_CALLS_PER_INGEST_EVENT` | `3` | limits |
| `POLL_CALLS_PER_FACEOFF_LIFETIME` | `116` | limits |
| `POLL_CALLS_PER_HOUR_PER_DAILY_CAP` | `4.84` | limits |
| `LAMBDA_TIMEOUT_SECONDS` | `900` | limits |
| `LAMBDA_MEMORY_MB` | `3008` | limits |
| `LAMBDA_EPHEMERAL_STORAGE_MB` | `2048` | limits |
| `LAMBDA_ASYNC_MAX_EVENT_AGE_SECONDS` | `120` | limits |
| `LAMBDA_ASYNC_MAX_RETRY_ATTEMPTS` | `0` | limits |
| `LAMBDA_MONGO_MAX_POOL_SIZE` | `2` | limits |
| `TOKEN_RECONNECT_RETRY_SECONDS` | `300` | processor |
| `RATE_LIMIT_RETRY_SECONDS` | `900` | processor |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Invalid webhook signature: 403, nothing retained.
- Oversized webhook body: 413.
- Invalid JSON or a non-object payload: 400.
- Worker crash mid-processing: the stored event is picked up by the next recovery sweep; work is lock-coordinated across workers.
- Instagram token invalid: the account is marked as needing reconnection and queued replies pause until it is reconnected.
- Meta quota lane exhausted: the client waits with backoff for a bounded time (see [Meta integration](../../06-integrations-security/meta-instagram-integration.md) for the lane design).
- Duplicate webhook delivery: the unique event key makes processing idempotent.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- App secrets, verify tokens and DM credentials are read from the environment by name only; the DM credential is encrypted at rest (Fernet) behind dm credentials.
- Webhook payloads are sanitised before storage and the observability module logs no payloads.
- The `/admin/ig/*` routes reuse RivalArc bearer authentication (`require_ig_admin`). By an explicit policy stated in a code comment, a valid session is enough to open the dashboard; the Instagram account it manages is the one that signed-in user connected through Meta OAuth, which is the authorization boundary. There is no separate admin flag on these routes.
- Webhook signature comparison is constant time.
- Provider tokens never leave the publisher service module.
- Scopes requested per flow are listed in the [Meta integration](../../06-integrations-security/meta-instagram-integration.md) doc.

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

52 route registrations. Auth `jwt` means the handler is wrapped in `jwt_required`; the rate-limit column is the limiter name or expression used on the handler. Collections are the collection variables the handler body touches directly.

| Method | Path | Auth | Rate limit | Collections | Defined in |
|---|---|---|---|---|---|
| GET | `/auth/instagram/facebook-publish/callback` | none | – | – | facebook publish auth |
| GET | `/auth/instagram/facebook-publish/start` | none | – | – | facebook publish auth |
| POST | `/auth/instagram/facebook-publish/web-token` | none | `'10/minute'` | `users_collection` | facebook publish auth |
| GET | `/admin/ig/accounts` | jwt | – | – | routes |
| GET | `/admin/ig/accounts/{account_id}/config` | jwt | – | – | routes |
| PUT | `/admin/ig/accounts/{account_id}/config` | jwt | – | – | routes |
| POST | `/admin/ig/accounts/{account_id}/dm-connect/start` | jwt | – | – | routes |
| PUT | `/admin/ig/accounts/{account_id}/hashtags` | jwt | – | – | routes |
| GET | `/admin/ig/accounts/{account_id}/health` | jwt | – | – | routes |
| PATCH | `/admin/ig/accounts/{account_id}/opt-in` | jwt | – | – | routes |
| POST | `/admin/ig/accounts/{account_id}/register-webhooks` | jwt | – | – | routes |
| POST | `/admin/ig/accounts/{account_id}/token-check` | jwt | – | `users_collection` | routes |
| GET | `/admin/ig/alerts` | jwt | – | – | routes |
| POST | `/admin/ig/alerts/{alert_id}/resolve` | jwt | – | – | routes |
| GET | `/admin/ig/connect` | jwt | – | – | routes |
| GET | `/admin/ig/connect/callback` | none | – | – | routes |
| POST | `/admin/ig/connect/start` | jwt | – | – | routes |
| POST | `/admin/ig/creators/{creator_id}/block` | jwt | – | – | routes |
| GET | `/admin/ig/dm-connect/callback` | none | – | – | routes |
| GET | `/admin/ig/entries` | jwt | – | – | routes |
| PATCH | `/admin/ig/entries/{entry_id}` | jwt | – | – | routes |
| POST | `/admin/ig/entries/{entry_id}/cover` | jwt | – | – | routes |
| POST | `/admin/ig/entries/{entry_id}/delete` | jwt | – | – | routes |
| GET | `/admin/ig/entries/{entry_id}/preview` | jwt | – | – | routes |
| POST | `/admin/ig/faceoffs` | jwt | – | – | routes |
| GET | `/admin/ig/faceoffs` | jwt | – | – | routes |
| POST | `/admin/ig/faceoffs/clear-queued` | jwt | – | – | routes |
| GET | `/admin/ig/faceoffs/{faceoff_id}` | jwt | – | – | routes |
| POST | `/admin/ig/faceoffs/{faceoff_id}/cancel` | jwt | – | – | routes |
| POST | `/admin/ig/faceoffs/{faceoff_id}/retry` | jwt | – | – | routes |
| GET | `/admin/ig/intake/sessions` | jwt | – | – | routes |
| GET | `/admin/ig/leaderboards/overall` | jwt | – | – | routes |
| POST | `/admin/ig/leaderboards/overall/publish` | jwt | – | – | routes |
| GET | `/admin/ig/leaderboards/schedule` | jwt | – | – | routes |
| GET | `/admin/ig/leaderboards/weekly` | jwt | – | – | routes |
| POST | `/admin/ig/leaderboards/weekly/publish` | jwt | – | – | routes |
| GET | `/admin/ig/log` | jwt | – | – | routes |
| POST | `/admin/ig/process-webhooks` | jwt | – | – | routes |
| GET | `/admin/ig/result-posts` | jwt | – | – | routes |
| POST | `/admin/ig/result-posts` | jwt | – | – | routes |
| GET | `/admin/ig/results` | jwt | – | – | routes |
| POST | `/api/instagram-faceoffs/{faceoff_id}/entries/{entry_username}/refresh-media` | jwt | – | – | routes |
| GET | `/ig/webhook` | none | – | – | routes |
| POST | `/ig/webhook` | none | – | – | routes |
| POST | `/internal/ig/app-faceoff` | none | – | – | routes |
| POST | `/internal/ig/faceoff-dm-notify` | none | – | `ledger_collection` | routes |
| POST | `/internal/ig/faceoff-notify` | none | – | `users_collection` | routes |
| POST | `/api/instagram/publish` | jwt | – | `publish_jobs_collection` | router |
| GET | `/api/instagram/publish/entries` | jwt | – | `cycle_entries_collection` | router |
| GET | `/api/instagram/publish/jobs/{job_id}` | jwt | – | `publish_jobs_collection` | router |
| GET | `/ig-publish/` | none | – | – | router |
| GET | `/ig-publish/admin/` | none | – | – | router |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** every Meta call goes through one client; webhooks are verified and stored before processing; flags make the feature removable; the tests (lines in the sub-package) cover webhook hardening, DM intake, captions and credentials.

**Weaknesses:** routes is 1 and dm intake 1,070, both well past comfortable size. The quota ceilings are assumptions and were never confirmed against a live account. The admin control plane is wide (about 40 routes) for a feature that ran at small scale.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-009: Request only the scopes you can justify](../../04-decisions/009-minimal-instagram-scopes.md)
- [ADR-010: A separate Facebook Login path for publishing with polls](../../04-decisions/010-two-meta-auth-paths.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](../../04-decisions/016-resumable-publish-state-machine.md)
- [ADR-017: Store webhooks first, process from a claimable queue](../../04-decisions/017-store-then-process-webhooks.md)

**Core systems**
- [Instagram DM entry intake](../../05-systems/dm-entry-intake.md)
- [Leaderboards](../../05-systems/leaderboard.md)
- [Carousel rendering pipeline](../../05-systems/rendering-pipeline.md)

**Integrations and security**
- [Meta / Instagram integration guide](../../06-integrations-security/meta-instagram-integration.md)
- [Privacy and data handling](../../06-integrations-security/privacy-data-handling.md)
- [Rate limiting and abuse prevention](../../06-integrations-security/rate-limiting-abuse.md)

**Incidents**
- [005: Wrong-length Instagram app id broke OAuth](../../08-incidents/005-instagram-app-id-config.md)
- [008: A new DM inherited a finished session's category](../../08-incidents/008-dm-session-inheritance.md)
- [009: A retry created duplicate leaderboard snapshots](../../08-incidents/009-duplicate-leaderboard-snapshots.md)

**Code reference**
- [Backend: competition events and tournaments](events.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](scheduled-tasks.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../deploy/docker-and-deploy.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../lambdas/compress-validation.md)
- [Map 4: integrations](../maps/4-integrations.md)
- [Web: Instagram publish dashboard (ig-publish)](../web/publish-page.md)

<!-- related:end -->
