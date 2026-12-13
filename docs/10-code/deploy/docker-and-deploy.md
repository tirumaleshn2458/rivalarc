# Deploy: Dockerfile, Compose, nginx templates and deploy script

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Deploy: Dockerfile, Compose, nginx templates and deploy script
← [Connection map](../connection-map.md)  ·  [Lambdas: overview](../lambdas/README.md) →
<!-- nav:end -->

How the backend is packaged and run: one Python image, a Compose file with optional Redis and nginx containers, two nginx templates, and a deploy script with `init`, `check`, `up`, `status`, `logs`, `restart`, `rollback` and `down`.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/nginx-redis-instagram-mongo-docker-dark.svg">
  <img alt="Built with nginx, Redis, Instagram, MongoDB, Docker" src="../../../assets/stacks/nginx-redis-instagram-mongo-docker-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

This is the delivery side of [ADR-012](../../04-decisions/012-single-docker-host.md): one host runs the app container, optionally Redis and nginx, behind Cloudflare. The moves between hosting options are in [ADR-013](../../04-decisions/013-oracle-cloud-migration-on-hold.md) and the overall picture in [deployment](../../07-infra-ops/deployment.md).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/deploy/docker-and-deploy/fit-1-dark.svg">
  <img alt="Diagram: Cloudflare (DNS, TLS, proxy) → Nginx: host or container, flexible or origin TLS → App container: gunicorn, 2 u" src="../../../assets/pages/10-code/deploy/docker-and-deploy/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/deploy/docker-and-deploy/flow-dark.svg">
  <img alt="Step by step flow of Deploy: Dockerfile, Compose, nginx templates and deploy script" src="../../../assets/pages/10-code/deploy/docker-and-deploy/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | `deploy init` creates the live `.env` file in the repository root (one file, read by the whole deployment). |
| 2 | `check` runs `validate_env` (instance-name format, allowed mode values, a MongoDB URI for the active mode, a Redis endpoint for `dedicated_production`, `DOMAIN` when a proxy is enabled, certificate paths for origin TLS, and AWS keys only for static AWS mode) and `render_nginx`, which fills a template with `UPSTREAM_HOST` and `UPSTREAM_PORT`. |
| 3 | `up --yes` builds the image, configures Compose profiles (`configure_profiles`: `redis-server` for `general_production`, `redis-local` for the two local modes, `container-nginx` for nginx in a container), when it pulls new code (after confirmation, if pulling is enabled) records the current revision as `previous_revision` for rollback, and starts the stack. Pulling new code is confirmed first (`confirm_pull`). |
| 4 | `status`, `logs` and `restart` operate on the named instance. |
| 5 | `rollback` reads the revision recorded before the last update (`previous_revision`), checks it out as a detached HEAD, re-renders nginx and rebuilds the stack. |
| 6 | `down` stops the instance and keeps the Redis volume. |
| 7 | The container health check calls `GET /health` every 10 minutes; it proves the process is alive and does not touch MongoDB or Redis. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- An operator running deploy on the host. Nothing else triggers a deploy; there is no hosted pipeline ([CI/CD](../../07-infra-ops/ci-cd.md)).

**Talks to**

- Internal packages imported: `authentication`, `base`, `cycle`, `content`, `faceoffs`, `instagram_publish`, `interactions`, `services`, `stories`, `events`, `info`, `main`, `services`, `tracker`
- Docker Engine with the Compose plugin; host nginx (optional); Cloudflare in front; MongoDB and Redis targets chosen by `SERVER_MODE`.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **One `.env`, one instance name.** `INSTANCE_NAME` is the Compose project name, the Redis volume name, the log directory and the default Redis key prefix, so several instances can live on one host without clashing.
- **Modes instead of branches.** `SERVER_MODE` selects storage as a unit (`dedicated_production`, `general_production`, `local_testing`, `local_production_db`); `PROXY_MODE` (`host-nginx`, `container-nginx` or `none`), `LOG_MODE` (`stdout` or `file`), `AWS_AUTH_MODE` (`role` or `static`) and `TLS_MODE` (`flexible` for Cloudflare Flexible TLS, `origin` for origin certificates) select the edge.
- **Non-root container.** The image runs as an unprivileged `app` user and owns only the log directory.
- **Loopback binding by default.** The app port is published on `127.0.0.1` unless `BIND_ADDRESS` says otherwise.
- **The deploy script never `source`s the dotenv file**, because values may contain shell metacharacters; it parses it instead.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

| Setting | Value |
|---|---|
| Base image | `python:3.12-slim` |
| Process | gunicorn, 2 workers, `uvicorn.workers.UvicornWorker`, port 5000 |
| Gunicorn timeout / keep-alive | 90 s / 5 s |
| Health check interval / timeout / retries / start period | 10 min / 5 s / 3 / 20 s |
| Redis image | `redis:7.4-alpine` with append-only persistence |
| nginx image (container mode) | `nginx:1.27-alpine` |
| nginx `client_max_body_size` | 100 MB (`CLIENT_MAX_BODY_SIZE` default `100m`) |
| Container log rotation | json-file, 10 MB × files |
| Published ports | app `127.0.0.1:5000` (default); nginx 80 and 443 |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Missing or malformed environment: `check` stops before anything starts.
- Health check fails 3 times: the container is marked unhealthy; with `restart: unless-stopped` Docker restarts a container only when it exits.
- Bad release: `rollback`.
- Redis container missing while required: the app's `depends_on` is marked `required: false`, so an external Redis works.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Secrets live only in the untracked `.env`; the image contains none and the rendered nginx file contains only a host name and proxy headers.
- The compose file passes `.env` through `env_file`; nothing is baked into layers.
- Variable names are listed in the repository's configuration guide; values are never recorded here.
- Generic secret handling, scanning and rotation: [auth and security](../../06-integrations-security/auth-security.md).

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Environment variables (names only, grouped)

- **Mode and paths:** `SERVER_MODE`, `INSTANCE_NAME`, `DOMAIN`, `APP_PORT`, `BIND_ADDRESS`, `LOG_DIR`, `LOG_MODE`, `PROXY_MODE`, `TLS_MODE`, `CLIENT_MAX_BODY_SIZE`, `TLS_CERT_PATH`, `TLS_KEY_PATH`, `NGINX_HTTP_PORT`, `NGINX_HTTPS_PORT`, `UPSTREAM_HOST`, `UPSTREAM_PORT`.
- **Data stores:** MongoDB URI and database names per mode (`MONGODB_*`), Redis endpoint and port (`REDIS_*`), `REDIS_KEY_PREFIX`.
- **Auth:** `JWT_SECRET_KEY`, `JWT_REFRESH_SECRET_KEY`, `SESSION_SECRET_KEY`, `SESSION_HTTPS_ONLY`, `GOOGLE_CLIENT_ID`, `GOOGLE_EXTRA_CLIENT_IDS`, `APPLE_EXTRA_AUDIENCES`.
- **Instagram:** `INSTAGRAM_LOGIN_ENABLED`, `INSTAGRAM_APP_ID`, `INSTAGRAM_REDIRECT_URI`, `INSTAGRAM_WEB_SUBMISSION_URL`, `INSTAGRAM_WEB_ALLOWED_ORIGINS`, `INSTAGRAM_WEB_EXTRA_RETURN_URLS`, `INSTAGRAM_WEBHOOK_VERIFY_TOKEN`, `IG_*` publishing and intake settings (see [Instagram publish](../backend/instagram-publish.md)).
- **AWS:** `AWS_REGION`, `AWS_AUTH_MODE`, storage bucket and CDN domain settings, `FACEOFF_WINNER_LAMBDA_NAME`, `TOURNAMENT_HANDLER_LAMBDA_NAME`, `MEDIA_COMPRESSOR_LAMBDA_NAME`, `ACCOUNT_OPERATIONS_LAMBDA_NAME`, `SCHEDULER_ROLE_ARN`.
- **Mail and push:** `MAIL_PROVIDER` and per-provider SMTP settings, `ONESIGNAL_APP_ID` and key.
- **CORS:** `CORS_ALLOW_ORIGINS`.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** repeatable single-host deploys with a rollback path and validation before start; no secrets in the image; several instances per host.

**Weaknesses:** a deploy is manual and unattended failures are caught only by the health check, which runs every 10 minutes and ignores dependencies. minify js is a leftover that rewrites JavaScript files in place with Terser. Rollback checks out the previous code revision and leaves the repository on a detached HEAD; it does not restore data.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-012: A single Docker host behind nginx and Cloudflare](../../04-decisions/012-single-docker-host.md)
- [ADR-013: Oracle Cloud migration started, then put on hold](../../04-decisions/013-oracle-cloud-migration-on-hold.md)

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)

**Infrastructure and operations**
- [CI/CD](../../07-infra-ops/ci-cd.md)
- [Deployment and rollback](../../07-infra-ops/deployment.md)
- [Infrastructure](../../07-infra-ops/infrastructure.md)
- [Observability](../../07-infra-ops/observability.md)

**Code reference**
- [Backend: Instagram publishing and DM entry intake](../backend/instagram-publish.md)
- [Connection map](../connection-map.md)
- [Lambdas: overview](../lambdas/README.md)
- [Environment variables: names and who reads them](../reference/environment-variables.md)

<!-- related:end -->
