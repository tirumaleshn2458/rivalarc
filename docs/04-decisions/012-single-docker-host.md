# ADR-012: A single Docker host behind nginx and Cloudflare

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-012: A single Docker host behind nginx and Cloudflare
← [ADR-011: Moderation fails closed](011-fail-closed-moderation.md)  ·  [ADR-013: Oracle Cloud migration started, then put on hold](013-oracle-cloud-migration-on-hold.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Hosting

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Single-host layout**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/012-single-docker-host/ataglanc-1-dark.svg">
  <img alt="Diagram: Internet → Nginx reverse proxy → API container: Gunicorn, 2 workers → Redis container or external" src="../../assets/pages/04-decisions/012-single-docker-host/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Low, spiky traffic. Kubernetes or ECS would have been mostly overhead for a small team and one service.

## Options

| Option | For | Against |
|---|---|---|
| **Kubernetes / EKS** | Scaling, self-healing | Cluster cost and operations far exceed the workload |
| **ECS/Fargate** | Managed containers | Higher steady cost; more moving parts |
| **One VM + Docker Compose** | Cheap, understandable, deploys in a minute | Single point of failure; vertical scaling only |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

One VM runs **Docker Compose**:
- the **app container**: gunicorn, **2 uvicorn workers**, Python 3.12-slim, **non-root** user;
- **Redis** and **nginx** as optional containers through **compose profiles** (`redis-server`, `redis-local`, `container-nginx`), or host nginx instead;
- **Cloudflare** for DNS, proxying and TLS (flexible or origin certificates).

A single **deploy** provides `init | check | up | status | logs | restart | rollback | down`.

### Server modes
`SERVER_MODE` selects `dedicated_production`, `general_production`, `local_production_db` or `local_testing`, so the same image runs in each environment with different safety rails.

### Multiple instances on one host
`INSTANCE_NAME` namespaces the compose project, Redis volume, log directory and Redis **key prefix**, so isolated instances (for example a test instance) can share a machine without touching each other.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Cheap, understandable, fast to deploy and to roll back.
- Staging-style isolation without a second server.

**Negative**
- **Single point of failure**; recovery is a redeploy.
- Scales **vertically** only.
- No automated CI/CD gate ([CI/CD](../07-infra-ops/ci-cd.md)).

## Revisit when

Uptime requirements justify a second host behind a load balancer. The container image is already stateless, so that move is mostly infrastructure.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)

**Decisions**
- [ADR-001: One FastAPI monolith](001-monolithic-fastapi.md)
- [ADR-013: Oracle Cloud migration started, then put on hold](013-oracle-cloud-migration-on-hold.md)
- [ADR-015: Poll for live counts instead of WebSockets](015-polling-over-websockets.md)

**Core systems**
- [Caching and Redis](../05-systems/caching.md)

**Integrations and security**
- [Rate limiting and abuse prevention](../06-integrations-security/rate-limiting-abuse.md)

**Infrastructure and operations**
- [CI/CD](../07-infra-ops/ci-cd.md)
- [Deployment and rollback](../07-infra-ops/deployment.md)
- [Infrastructure](../07-infra-ops/infrastructure.md)
- [Scaling and cost](../07-infra-ops/scaling-and-cost.md)

**Code reference**
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](../10-code/backend/services.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../10-code/deploy/docker-and-deploy.md)

**Overview**
- [Tech stack, and why](../00-overview/tech-stack.md)

<!-- related:end -->
