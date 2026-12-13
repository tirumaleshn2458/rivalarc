# TestOps: backend (internal admin API)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › TestOps: backend (internal admin API)
← [Route logic: voting, follows, blocks and comments](../routes/voting-and-social.md)  ·  [TestOps: frontend and configuration](frontend-and-config.md) →
<!-- nav:end -->

A separate FastAPI service used by the developer to create isolated test users, drive real face-off and tournament flows and inspect results, without exposing database, cloud or Lambda credentials to the browser.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-mongo-eventbridge-redis-python-dark.svg">
  <img alt="Built with AWS Lambda, MongoDB, EventBridge, Redis, Python" src="../../../assets/stacks/lambda-mongo-eventbridge-redis-python-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

TestOps sits beside the product, not inside it: `frontend -> TestOps backend -> RivalArc backend APIs, direct Lambda invoke, direct Mongo user seeding, storage listing`. It is a developer tool and is not deployed with the product. See [testing strategy](../../07-infra-ops/testing-strategy.md).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/testops/backend/fit-1-dark.svg">
  <img alt="Diagram: TestOps frontend (React + Vite) → TestOps backend (FastAPI) → RivalArc backend API → MongoDB: isolated test da" src="../../../assets/pages/10-code/testops/backend/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/testops/backend/flow-dark.svg">
  <img alt="Step by step flow of TestOps: backend (internal admin API)" src="../../../assets/pages/10-code/testops/backend/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | **Login.** `POST /auth/login` checks the admin credentials (plain or hashed) and sets an HTTP-only, same-site cookie; the session is stored in the state file and expires after 12 hours. |
| 2 | **Environment.** The registry holds named environments (`local_testing`, `production_testing`, and a variant with local Redis). `POST /environments/select` switches the active one; safety checks verify that production-testing uses its own database and that denylisted API, database, bucket and Redis names are never targets. |
| 3 | **Users.** `POST /users/create` seeds a test user directly in the selected database (single or bulk with a prefix and count); duplicates are refused. Device ids are derived from the username. |
| 4 | **Flows.** The `/flows` routes create a face-off, join opponents, start it, fetch details, generate votes, invoke the winner decision Lambda, add entries to a tournament, read the current round, trigger the tournament handler and decide all current-round face-offs. |
| 5 | **Assets, health and audit.** Media in storage is listed (with safe duration defaults), health probes run per dependency, and each action writes an audit entry. |
| 6 | Additional routers for notifications, ArcCoins, scenarios, scheduler, cleanup and deep links exist in the code; see the notes below. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The TestOps frontend and tools such as curl.

**Talks to**

- The RivalArc API, MongoDB, AWS Lambda and S3 through boto3, and a local JSON state file.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **bcrypt** | Password hashing | [Docs](https://pypi.org/project/bcrypt/) |
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **boto3** | AWS SDK for Python | [Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **botocore** | Low-level AWS client | [Docs](https://botocore.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **certifi** | Trusted TLS certificates | [Docs](https://pypi.org/project/certifi/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **cryptography** | Encryption primitives | [Docs](https://cryptography.io/) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **FastAPI** | Web framework and routing | [Docs](https://fastapi.tiangolo.com/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **HTTPX** | HTTP client | [Docs](https://www.python-httpx.org/) |
| <img src="../../../assets/icons/pydantic-icon.svg" width="18" height="18"> | **Pydantic** | Request validation | [Docs](https://docs.pydantic.dev/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/redis.svg" width="18" height="18"> | **redis-py** | Redis client | [Docs](https://redis-py.readthedocs.io/) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Browser never holds secrets.** All credentials stay server-side.
- **Environment safety by construction.** Cleanup refuses targets on a denylist; production-testing must use its own database name.
- **Sensitive values masked.** `safe_mask` and payload sanitising remove tokens before responses and audit logs.
- **Session in a file.** A small thread-locked JSON store keeps sessions, audit logs, scenario runs and cleanup reports; it needs no database.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

| Item | Value |
|---|---|
| Admin session lifetime | 12 hours |
| Login cookie | HTTP-only, same-site lax |
| Defaults (names only) | request timeout, Mongo timeout, Redis timeout, asset scan limit, all set by `TESTOPS_*` settings |

| Constant | Value | Defined in |
|---|---|---|
| `SESSION_COOKIE_NAME` | `testops_session` | config |
| `VIDEO_MIME_PREFIX` | `video/` | flows |
| `IMAGE_MIME_PREFIX` | `image/` | flows |
| `USER_COLLECTION_NAME` | `user-details` | test users |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Safety check fails: the environment is reported unusable and cleanup is refused.
- Missing or expired cookie: 401.
- Storage bucket unreachable: a warning is returned instead of a crash.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- All routes except login, logout and me require an admin session.
- Credentials and secrets come from a configuration file or environment (`TESTOPS_*` names) and are not recorded here.
- A separate review note covers the defaults that must be replaced before any use beyond a local machine.
- It must run only on a trusted machine and must never be exposed to the internet.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** clear safety model for working near production; every action audited; no credentials in the browser.

**Weaknesses:** six routers are never mounted; the winner and tournament Lambdas still pick their database from their own deployed configuration, so direct invokes cannot be isolated (the app shows a warning); tournament round discovery reads collections directly; video duration is a default when metadata is missing; the state file is not safe for several processes.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-018: Publish documentation, not source code](../../04-decisions/018-docs-not-code.md)

**Infrastructure and operations**
- [Testing strategy](../../07-infra-ops/testing-strategy.md)

**Code reference**
- [Route logic: voting, follows, blocks and comments](../routes/voting-and-social.md)
- [TestOps: frontend and configuration](frontend-and-config.md)

<!-- related:end -->
