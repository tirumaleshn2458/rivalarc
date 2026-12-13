# Deployment and rollback

<!-- nav:start -->
[Home](../../README.md) › [07 Infrastructure and operations](README.md) › Deployment and rollback
← [CI/CD](ci-cd.md)  ·  [Infrastructure](infrastructure.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/redis-nginx-lambda-docker-apple-dark.svg">
  <img alt="Built with Redis, nginx, AWS Lambda, Docker, Apple" src="../../assets/stacks/redis-nginx-lambda-docker-apple-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Deploy and rollback**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/07-infra-ops/deployment/ataglanc-1-dark.svg">
  <img alt="Diagram: Init → Check → Up: pull fast-forward only, backup env, build, start → Status and logs" src="../../assets/pages/07-infra-ops/deployment/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> Overview

Three things are deployed: the **API** (one container on one host), the **Lambdas** (container images), and the **clients** (mobile stores and static web). Each has a different release mechanism. None goes through a hosted CI pipeline ([CI/CD](ci-cd.md)). Safety comes from validation before the change and cheap rollback after it.

## 1. Backend: deploy

One script drives every environment from a single `.env` kept **outside version control**. The host is described in [infrastructure](infrastructure.md) and the reasons behind it in [ADR-012](../04-decisions/012-single-docker-host.md).

| Command | What it does |
|---|---|
| `init` | Creates `.env` from the example (never overwrites an existing one) and the per-instance directories for logs, certificates, rendered nginx config and deploy state |
| `check` | Validates configuration, renders the nginx config in check-only mode, and runs `docker compose config -q`, so a bad value fails here and not in production |
| `up [--yes] [--no-pull]` | Validates, optionally pulls, renders nginx, then `docker compose up --build --detach --remove-orphans` |
| `status` | `compose ps` |
| `logs` | Follows the app container's logs |
| `restart` | Re-renders nginx and restarts containers |
| `rollback` | Checks out the revision recorded before the last pull and rebuilds |
| `down` | Stops containers (the Redis volume is kept) |

### Configuration validation (`validate_env`)
The script refuses to proceed unless every combination makes sense:

- `INSTANCE_NAME` is letters, digits, `_` and `-` only, because it namespaces the compose project, volumes, logs and Redis key prefix.
- `PROXY_MODE` is one of `host-nginx`, `container-nginx`, `none`; `TLS_MODE` is `flexible` or `origin`; `LOG_MODE` is `stdout` or `file`; `AWS_AUTH_MODE` is `role` or `static`.
- **Database variables depend on the mode**: `local_testing` requires the *test* database URI; every production mode requires the production URI.
- `dedicated_production` also requires a Redis endpoint.
- A domain is required whenever a proxy is enabled; `origin` TLS requires a certificate and key path; `static` AWS auth requires both key variables.

### Server modes
| Accepted value(s) | Resolves to | Redis | Database |
|---|---|---|---|
| `production`, `dedicated_production`, `production_testing` | `dedicated_production` | External | Production |
| `general_production` | `general_production` | Redis container (`redis-server` profile) | Production |
| `development`, `testing`, `local_testing` | `local_testing` | Local container (`redis-local` profile) | **Test** database |
| `local_production_db`, `production_testing_local_redis` | `local_production_db` | Local container | Production |

Compose **profiles** are derived from the mode and proxy choice, so one docker compose serves every shape. The `container-nginx` profile adds the proxy container.

### The `up` sequence in detail
1. Load and validate the environment; verify Docker is available.
2. If pulling is enabled and confirmed (or `--yes`): **record the current revision** as `previous_revision`, back up `.env`, `git pull --ff-only`, and **restore `.env`** if the pull removed it. A failed pull aborts with the runtime `.env` preserved.
3. Render the nginx config for this instance.
4. Build and start containers, removing orphans.

`--ff-only` guarantees the deploy never creates a merge on the server. A configuration-layout test ([testing](testing-strategy.md)) covers the `.env`-preservation behaviour because losing the environment file on a pull was a real risk.

### Rollback
`rollback` checks out the recorded previous revision in **detached HEAD**, re-renders nginx and rebuilds. It is fast, and its limits are stated plainly:
- It does **not** reverse data changes. This was acceptable because schema changes were additive: new fields and idempotent index creation at startup.
- It leaves the checkout detached; the script says to select a branch before the next pull.
- It holds one previous revision, not a history.

### The container
- Base `python:3.12-slim`; build tools for native dependencies; a **non-root `app` user** (uid 1000) with no login shell.
- `gunicorn -w 2 -k uvicorn.workers.UvicornWorker`, `--timeout 90`, `--keep-alive 5`, access and error logs to stdout.
- Health check: a process-only request to `/health` **every 10 minutes**, deliberately infrequent so health probes don't flood request telemetry or trigger needless log uploads ([observability](observability.md)). A deployment-contract test pins this.
- Redis has its own 10-second `redis-cli ping` check.

## 2. Lambdas

Each Lambda is a **container image** (FFmpeg and headless Chromium rule out zip packages; see [ADR-003](../04-decisions/003-lambda-for-async-work.md)). The cycle is: build the image, push it to the registry, update the function to the new image. Schedules are **not** part of deployment: code creates them at runtime by upserting EventBridge one-shot schedules ([scheduling](../05-systems/scheduling-and-win-check.md)).

Operational notes:
- Configuration arrives as environment variables; production secrets belong in a secrets store, never in code or fallback defaults. A secret scan should gate every deploy ([CI/CD](ci-cd.md)).
- Handlers are idempotent and safe to re-invoke, so deploying mid-flight work is safe.
- The repository holds each Lambda's Dockerfile (base image `public.ecr.aws/lambda/python:3.12`) but no build or push script; the deploy script covers the API host only.

## 3. Mobile

- **iOS:** Xcode archive → App Store Connect → TestFlight → review.
- **Android:** Gradle release bundle → Play Console tracks.
- **Server compatibility:** the API exposes a current app version and an update endpoint that drives update prompts, and **versioned endpoints are kept alive** for older builds, so an old binary keeps working while users update.
- No over-the-air update library appears in the app's dependency manifest, so every change ships as a store release.

## 4. Web

Static sites deploy by pushing to their host. Leaderboard and cycle-window JSON are **pushed by the Lambdas into the site repository**, so content updates ship without a web deploy ([leaderboard](../05-systems/leaderboard.md), [web and marketing](../05-systems/web-and-marketing.md)).

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> Pre-deploy checklist (as practised)

1. `deploy check` passes for the target mode.
2. `pytest` passes locally, including the deployment-contract and configuration-layout suites.
3. New indexes are created idempotently at startup, so there is no manual migration.
4. Meta callback routes stay mounted and never feature-gated ([Meta integration](../06-integrations-security/meta-instagram-integration.md)).
5. After `up`: `status`, `/health`, and one authenticated smoke call.

## What would make it safer

- Automate steps 1–2 and add a secret scan in CI.
- A staging instance on the same host (the `INSTANCE_NAME` design already allows it).
- Automatic rollback on a failed health or error-rate check.
- A deploy record (who, what revision, when) instead of one saved previous revision.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-012: A single Docker host behind nginx and Cloudflare](../04-decisions/012-single-docker-host.md)
- [ADR-013: Oracle Cloud migration started, then put on hold](../04-decisions/013-oracle-cloud-migration-on-hold.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Web properties](../05-systems/web-and-marketing.md)

**Infrastructure and operations**
- [CI/CD](ci-cd.md)
- [Infrastructure](infrastructure.md)
- [Observability](observability.md)
- [Scaling and cost](scaling-and-cost.md)
- [Testing strategy](testing-strategy.md)

**Incidents**
- [005: Wrong-length Instagram app id broke OAuth](../08-incidents/005-instagram-app-id-config.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../10-code/backend/app-bootstrap.md)
- [Backend: configuration files and settings loader](../10-code/backend/config-files.md)
- [Backend: competition events and tournaments](../10-code/backend/events.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../10-code/backend/scheduled-tasks.md)
- [Backend: test suite (pytest)](../10-code/backend/tests.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../10-code/deploy/docker-and-deploy.md)
- [Mobile: build configuration, scripts, patches and tests](../10-code/mobile/build-release-tests.md)
- [Environment variables: names and who reads them](../10-code/reference/environment-variables.md)

<!-- related:end -->
