# Backend: application bootstrap and connection clients

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: application bootstrap and connection clients
[Backend: authentication, sessions and tokens](authentication.md) →
<!-- nav:end -->

How the FastAPI process starts, what it wires together, and the small client modules that connect it to Google, Apple, Instagram login and AWS. Read this first when you need to know what exists before the first request arrives.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/fastapi-redis-instagram-mongo-lambda-dark.svg">
  <img alt="Built with FastAPI, Redis, Instagram, MongoDB, AWS Lambda" src="../../../assets/stacks/fastapi-redis-instagram-mongo-lambda-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

The backend is a single FastAPI application ([ADR-001](../../04-decisions/001-monolithic-fastapi.md)). The `main` package builds the app object, the entry-point file app at the repository root includes every router, and the `connections` package holds the outbound identity-provider clients and the AWS client set.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/app-bootstrap/fit-1-dark.svg">
  <img alt="Diagram: App (entry point) → Basic: FastAPI app, middleware, lifespan → Redis: limiter, sessions, blocklist → MongoDB c" src="../../../assets/pages/10-code/backend/app-bootstrap/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/app-bootstrap/flow-dark.svg">
  <img alt="Step by step flow of Backend: application bootstrap and connection clients" src="../../../assets/pages/10-code/backend/app-bootstrap/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | app imports the `main.basic` module, which creates the `FastAPI` app with an `application_lifespan` context manager. |
| 2 | Middleware is added in two layers: a signed session middleware (secret from the environment; max age and `SameSite` from the auth config file) and CORS (explicit origins plus a development-origin regex limited to the configured local ports). |
| 3 | Startup callbacks registered with `register_startup` run when the lifespan begins; shutdown callbacks registered with `register_shutdown` run when it ends. Failures inside a handler are caught by `_run_lifecycle_handler` so one failing callback does not stop the rest. |
| 4 | The rate-limiter is initialised against Redis with a timeout from the infrastructure config file ([rate limiting](../../06-integrations-security/rate-limiting-abuse.md)). |
| 5 | app includes the routers: Instagram publish and Facebook publish, the Instagram DM-entry router (mounted through its own `mount` function), face-off creation, the authentication routers, the cycle submission router, then the base, interaction, content, service, event and tracker modules. |
| 6 | `GET /health` answers `{"status": "ok"}` with no dependency calls, so it is safe for container probes ([observability](../../07-infra-ops/observability.md)). |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The container runs the entry-point file; every router in the other backend docs is included from there.
- Every package imports `main.basic` for the shared `app`, Redis and Mongo clients, and `status.main` for response helpers.

**Talks to**

- Internal packages imported: `authentication`, `config`, `connections`, `main`, `services`, `sessions_tokens`, `tracker`
- Google (ID-token verification), Apple (public-key fetch and token validation), Instagram Login (authorization URL, code exchange, long-lived token refresh) and AWS (Lambda, S3, EventBridge Scheduler and DynamoDB clients).

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **boto3** | AWS SDK for Python | [Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **botocore** | Low-level AWS client | [Docs](https://botocore.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Celery** | Task queue | [Docs](https://docs.celeryq.dev/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **certifi** | Trusted TLS certificates | [Docs](https://pypi.org/project/certifi/) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **FastAPI** | Web framework and routing | [Docs](https://fastapi.tiangolo.com/) |
| <img src="../../../assets/icons/redis.svg" width="18" height="18"> | **fastapi-limiter** | Redis-backed rate limits | [Docs](https://pypi.org/project/fastapi-limiter/) |
| <img src="../../../assets/icons/jwt-icon.svg" width="18" height="18"> | **PyJWT** | JSON Web Tokens | [Docs](https://pyjwt.readthedocs.io/) |
| <img src="../../../assets/icons/pydantic-icon.svg" width="18" height="18"> | **Pydantic** | Request validation | [Docs](https://docs.pydantic.dev/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/redis.svg" width="18" height="18"> | **redis-py** | Redis client | [Docs](https://redis-py.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **SlowAPI** | Rate limiting | [Docs](https://slowapi.readthedocs.io/) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **Starlette** | ASGI toolkit under FastAPI | [Docs](https://www.starlette.io/) |

<details>
<summary><b>Environment variables</b> (names only)</summary>

`APPLE_EXTRA_AUDIENCES`, `CORS_ALLOW_ORIGINS`, `COVER_PICTURES_BUCKET`, `GOOGLE_CLIENT_ID`, `GOOGLE_EXTRA_CLIENT_IDS`, `IMAGE_STORAGE_BUCKET`, `PROFILE_PICTURES_BUCKET`, `SESSION_HTTPS_ONLY`, `SESSION_SECRET_KEY`, `TEMPLATE_DIR`, `VIDEO_STORAGE_BUCKET`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **One process, one app object.** Routers register on `APIRouter` instances and are included centrally, so the whole API surface is visible in one file ([ADR-001](../../04-decisions/001-monolithic-fastapi.md)).
- **Lazy, tolerant startup.** The infrastructure config sets `warm_caches_in_background` to true, so cache warm-up does not block the server from listening.
- **Secrets by environment only.** Secret values are read from the process environment; a missing session secret logs a warning at startup rather than silently using a default.
- **Provider clients are thin.** Google and Apple modules only verify tokens; Instagram Login code builds the authorization URL, exchanges the code and refreshes the long-lived token.
- **Celery is present but idle.** A Celery object is configured against the Redis URL with JSON serialisation and the Redis key prefix, but the in-scope code defines no Celery task, so asynchronous work runs in Lambdas ([ADR-003](../../04-decisions/003-lambda-for-async-work.md)).
- **WebSockets are dead code.** socket main is entirely commented out; live updates use polling ([ADR-015](../../04-decisions/015-polling-over-websockets.md)).

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Values are read from the infrastructure, auth and observability config files ([configuration files](config-files.md)):

- Limiter initialisation timeout: 5 seconds.
- MongoDB server selection timeout: 5,000 ms.
- Web session cookie: max age 3,600 seconds, `SameSite` lax.
- The Instagram OAuth request timeout is 15 seconds.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Redis down at startup: limiter initialisation times out after 5 seconds and is reported; routes that depend on Redis then fail per their own handling ([caching](../../05-systems/caching.md)).
- MongoDB unreachable: server selection fails after 5,000 ms; `/health` stays green because it does not touch the database.
- Missing session secret: a warning is logged and sessions are not safely signed. This is a deployment error, not a code path.
- A failing startup or shutdown callback is logged and skipped.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Secret and key values are read from the environment and are never written here; only variable names appear.
- The Firebase service key file in `connections/` is key material and is deliberately not documented.
- CORS allows credentials only for the listed origins and the development regex.
- Secrets handling and rotation are described generically in [auth and security](../../06-integrations-security/auth-security.md).

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

4 route registrations. Auth `jwt` means the handler is wrapped in `jwt_required`; the rate-limit column is the limiter name or expression used on the handler. Collections are the collection variables the handler body touches directly.

| Method | Path | Auth | Rate limit | Collections | Defined in |
|---|---|---|---|---|---|
| GET | `/api/retrieve-cg` | none | – | – | base |
| GET | `/api/retrieve-pp` | none | – | – | base |
| GET | `/api/retrieve-tc` | none | – | – | base |
| GET | `/health` | none | – | – | basic |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** the whole wiring is in two files and reads top to bottom; health is dependency-free; CORS in development is restricted to named local ports.

**Weaknesses:** the app object, Redis, Mongo, Celery and session middleware all live in one module, so importing anything pulls in everything. The idle Celery object and the commented-out socket module are clutter. The AWS client module reads bucket names from the environment with in-code defaults, which couples code to deployment naming.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../../01-architecture/system-architecture.md)

**Decisions**
- [ADR-001: One FastAPI monolith](../../04-decisions/001-monolithic-fastapi.md)
- [ADR-003: AWS Lambda for heavy and time-based work](../../04-decisions/003-lambda-for-async-work.md)
- [ADR-015: Poll for live counts instead of WebSockets](../../04-decisions/015-polling-over-websockets.md)

**Core systems**
- [Caching and Redis](../../05-systems/caching.md)

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)
- [Rate limiting and abuse prevention](../../06-integrations-security/rate-limiting-abuse.md)

**Infrastructure and operations**
- [Deployment and rollback](../../07-infra-ops/deployment.md)
- [Observability](../../07-infra-ops/observability.md)

**Code reference**
- [Backend: authentication, sessions and tokens](authentication.md)
- [Backend: configuration files and settings loader](config-files.md)
- [Connection map](../connection-map.md)
- [Map 1: libraries and modules](../maps/1-libraries-and-modules.md)
- [Route index: all 305 HTTP routes](../reference/route-index.md)

<!-- related:end -->
