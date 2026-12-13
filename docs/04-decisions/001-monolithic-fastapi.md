# ADR-001: One FastAPI monolith

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-001: One FastAPI monolith
[ADR-002: MongoDB Atlas as the primary store](002-mongodb-atlas.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Backend architecture

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Shape of the decision**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/001-monolithic-fastapi/ataglanc-1-dark.svg">
  <img alt="Diagram: One FastAPI deployable → Auth module → Face-offs module → Votes module" src="../../assets/pages/04-decisions/001-monolithic-fastapi/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

One engineer was shipping a mobile app, a backend and the cloud infrastructure at the same time. The domains (auth, face-offs, voting, social graph, search, events, Instagram, admin) are tightly coupled through two core models: the **user** and the **face-off**. Almost every request touches both.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision drivers

- **Cognitive load.** One person has to be able to hold the whole system in their head.
- **Deploy speed.** A fix should reach production in minutes, with one command.
- **Shared state.** One database client, one rate limiter, one set of auth dependencies.
- **Reversibility.** Early product direction was uncertain; the architecture shouldn't punish a pivot.

## Options considered

| Option | For | Against |
|---|---|---|
| **Microservices per domain** | Independent scaling and deploys | Network hops between domains that share models; distributed transactions; N pipelines to maintain; operational overhead far exceeds the team size |
| **Modular monolith** | One deploy, direct function calls, shared models, simple local dev | Single scaling unit; discipline needed to keep modules separate |
| **Serverless-only API** (API Gateway + one Lambda per route) | Zero idle cost | Cold starts on a latency-sensitive path; connection pooling to MongoDB; harder local development and debugging |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

A **single FastAPI application** organised into domain route modules, run by **gunicorn with 2 uvicorn workers** in a non-root container.

Self-contained features expose a single `mount(app)` entry point (the Instagram publisher). That makes each one **removable by design**: delete one import and one directory and the feature is gone, with no residue in core code.

Async and bursty work (FFmpeg, ML, rendering, timed jobs) was deliberately **kept out of the monolith** and put on Lambda ([ADR-003](003-lambda-for-async-work.md)). The monolith stays a thin, fast request/response layer.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- One deploy, one log stream, one process model, one place to debug.
- Cross-domain features (a vote that updates stats, notifications and leaderboards) are function calls, not distributed workflows.
- Modules that proved wrong could be removed cleanly.

**Negative**
- The route surface grew to **305 handlers**, including legacy v1/v2 duplicates. A startup check now warns on duplicate method + path registrations.
- The API host scales **vertically** only; two workers share one machine.
- Module boundaries are conventions, not enforced by the runtime.

## <img src="../../assets/icons/clock.svg" width="22" height="22" align="top"> History

The backend began as **Flask**. Flask-era dependencies (`flask-jwt-extended`, `flask-socketio`, `eventlet`) still appear in the requirements and trace the migration to FastAPI, which was chosen for async I/O in an integration-heavy API and for typed request validation.

## Revisit when

- Sustained load saturates one host, or
- A second engineer joins and needs hard ownership boundaries, at which point the cleanest seams (media, scheduling, Instagram) are already separate.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)
- [System design](../01-architecture/system-design.md)
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](003-lambda-for-async-work.md)
- [ADR-012: A single Docker host behind nginx and Cloudflare](012-single-docker-host.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../10-code/backend/app-bootstrap.md)

**Overview**
- [Engineering by the numbers](../00-overview/engineering-by-the-numbers.md)
- [Tech stack, and why](../00-overview/tech-stack.md)

<!-- related:end -->
