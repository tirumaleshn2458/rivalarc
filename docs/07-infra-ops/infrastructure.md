# Infrastructure

<!-- nav:start -->
[Home](../../README.md) › [07 Infrastructure and operations](README.md) › Infrastructure
← [Deployment and rollback](deployment.md)  ·  [Observability](observability.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/redis-s3-mongo-python-nginx-dark.svg">
  <img alt="Built with Redis, Amazon S3, MongoDB, Python, nginx" src="../../assets/stacks/redis-s3-mongo-python-nginx-light.svg" width="100%">
</picture>
</a>

## Topology

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/07-infra-ops/infrastructure/topology-1-dark.svg">
  <img alt="Diagram: Clients → Cloudflare DNS + proxy TLS flexible or origin → VM → Nginx host or container profile" src="../../assets/pages/07-infra-ops/infrastructure/topology-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> API container

- `python:3.12-slim`, build deps only as needed, **non-root user** (uid 1000), `PYTHONUNBUFFERED`.
- `gunicorn -w 2 -k uvicorn.workers.UvicornWorker --timeout 90 --keep-alive 5`, with access and error logs to stdout.
- Bound to `127.0.0.1` by default. Only nginx is exposed.
- Docker log rotation (10 MB × 3). Application logs go to a mounted directory and are shipped to S3 by the app.
- Health check: `GET /health` every **10 minutes**. That's deliberately low frequency, so the probe doesn't create noisy request telemetry or trigger needless S3 log rotations.

## Compose profiles

| Profile | Adds |
|---|---|
| `redis-server` / `redis-local` | a Redis container with AOF persistence |
| `container-nginx` | nginx in a container with rendered config and certs |

## Server modes (one switch for the storage topology)

| `SERVER_MODE` | MongoDB | Redis |
|---|---|---|
| `dedicated_production` | dedicated cluster | dedicated |
| `general_production` | dedicated cluster | private server Redis |
| `local_production_db` | dedicated cluster | local |
| `local_testing` | local | local |

`INSTANCE_NAME` namespaces the compose project, Redis volume, log directory and Redis key prefix. Several isolated instances (e.g. prod and staging) can share one host.

## nginx

Proxies to the app with `Host`, `X-Real-IP`, `X-Forwarded-For` and `X-Forwarded-Proto` headers and WebSocket upgrade headers, with `client_max_body_size 100m`. The config is **rendered from a template** per instance at deploy time.

## Serverless

| Function | Packaging | Notable contents |
|---|---|---|
| Media pipeline | container (AL2023 Lambda base) | static FFmpeg/ffprobe, NudeNet + OpenCV, headless Chromium (copied from a build stage), Pillow + HEIF |
| Win-check, tournament/cycle engine, account ops | container | PyMongo, boto3 |
| Attempt cleanup, notification replay, content generation | zip/container | lightweight |

Lambdas read the same `SERVER_MODE` and validate configuration at start, raising `ConfigurationError` early instead of failing midway.

## DNS and domains

`rivalarc.com` (marketing), `welcome.` (landing), `app.` (API and share pages). DNS and proxying are on Cloudflare.

## Region

Lambdas and schedules default to `us-east-1`.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-012: A single Docker host behind nginx and Cloudflare](../04-decisions/012-single-docker-host.md)
- [ADR-013: Oracle Cloud migration started, then put on hold](../04-decisions/013-oracle-cloud-migration-on-hold.md)

**Core systems**
- [Analytics and usage data](../05-systems/analytics.md)
- [Caching and Redis](../05-systems/caching.md)
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Carousel rendering pipeline](../05-systems/rendering-pipeline.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)

**Integrations and security**
- [Rate limiting and abuse prevention](../06-integrations-security/rate-limiting-abuse.md)

**Infrastructure and operations**
- [CI/CD](ci-cd.md)
- [Deployment and rollback](deployment.md)
- [Observability](observability.md)
- [Scaling and cost](scaling-and-cost.md)

**Code reference**
- [Backend: request logging, error logs and client IP handling](../10-code/backend/tracker-and-logs.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../10-code/deploy/docker-and-deploy.md)
- [Lambdas: overview](../10-code/lambdas/README.md)
- [Map 3: Lambdas and cloud services](../10-code/maps/3-lambdas-and-cloud-services.md)
- [Environment variables: names and who reads them](../10-code/reference/environment-variables.md)

**Overview**
- [Tech stack, and why](../00-overview/tech-stack.md)

<!-- related:end -->
