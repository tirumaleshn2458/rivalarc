# System architecture

<!-- nav:start -->
[Home](../../README.md) › [01 Architecture](README.md) › System architecture
← [Sequence diagrams](sequence-diagrams.md)  ·  [System design](system-design.md) →
<!-- nav:end -->

RivalArc is a creator face-off platform. Two creators' entries go head to head in a category, fans vote, and a scheduled job decides the result when the voting window closes. Entries come from three places:

- **The mobile app.** Creators upload directly.
- **Weekly submission cycles.** Creators submit an Instagram post. At the end of the cycle the system matches entries blind, by category.
- **Instagram DMs.** Creators message the @rivalarc account with media and a #category.

A face-off can be voted on in the app, as a native Instagram poll on the @rivalarc carousel post, or both.

This doc is the one-page map. Every component listed here has its own doc under `05-systems/`.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-s3-lambda-redis-mongo-dark.svg">
  <img alt="Built with Instagram, Amazon S3, AWS Lambda, Redis, MongoDB" src="../../assets/stacks/instagram-s3-lambda-redis-mongo-light.svg" width="100%">
</picture>
</a>

## Component diagram

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
  subgraph Clients
    RN[React Native app<br/>iOS + Android]
    WEB[Web: static pages,<br/>submission wizard, publish page]
    TO[TestOps<br/>developer tool]
    IGU[Instagram users<br/>DMs + poll votes]
  end

  subgraph Edge
    CF[Cloudflare<br/>DNS + proxy + TLS]
    NGX[nginx reverse proxy]
  end

  subgraph Core["Core API (one Docker host)"]
    API[FastAPI app<br/>gunicorn + 2 uvicorn workers]
    RDS[(Redis<br/>sessions, token blacklist,<br/>rate limits, caches)]
  end

  subgraph Data
    MDB[(MongoDB Atlas<br/>67 collections)]
    S3[(S3 buckets<br/>raw, compressed, quarantine,<br/>rendered slides, logs)]
    CDN[CloudFront CDN]
  end

  subgraph Async["Serverless workers (AWS Lambda)"]
    EBS["EventBridge Scheduler<br/>one-shot at() + cron"]
    L1[Win-check]
    L2[Tournament + cycle engine]
    L3[Media pipeline:<br/>compress, moderate, render, publish]
    L4[Account operations]
    L5[Attempt cleanup]
    L6[Notification outbox replay]
  end

  subgraph External
    META[Meta Graph APIs<br/>graph.instagram.com / graph.facebook.com]
    OS[OneSignal push]
    MAIL[Email provider]
    GH[GitHub JSON publish<br/>to static frontend]
  end

  RN --> CF --> NGX --> API
  WEB --> CF
  API <--> RDS
  API <--> MDB
  API -- presigned URLs --> S3
  S3 --> CDN --> RN
  API -- invoke --> L3
  API -- create schedules --> EBS
  EBS --> L1 & L2 & L4 & L5 & L6
  L1 & L2 & L3 & L4 & L5 & L6 <--> MDB
  L3 <--> S3
  L3 <--> META
  IGU -- webhooks --> API
  API <--> META
  L1 -- poll results --> META
  API & L1 & L6 --> OS
  API --> MAIL
  L2 --> GH
```

## Runtime responsibilities

| Layer | What runs there | Why there |
|---|---|---|
| Core API | Auth, sessions, feeds, voting, profiles, search, social graph, uploads (presign + finalize), webhook intake, admin console APIs | Low-latency request/response work |
| Redis | Device sessions, refresh-token rotation state, JWT blacklist, rate-limit counters, short-lived caches, OAuth handoff state | Fast, TTL-native ephemeral state |
| MongoDB | All durable state: users, face-offs, votes, notifications, tournaments, Instagram pipeline ledgers | Flexible schema for a fast-moving product; Atlas managed ops |
| Lambdas | Anything time-based or heavy: deciding winners, matching cycle entries, running tournament rounds, video compression + NSFW scanning, carousel rendering + Instagram publishing, account deletion, retries | Heavy CPU/FFmpeg/Chromium work is kept off the API host, and it costs nothing when idle |
| EventBridge Scheduler | One-shot `at()` schedules per face-off/round, plus recurring cadences | Exact-time triggers without a polling loop |
| S3 + CloudFront | Every media object and rendered slide; rotated request/error logs | Cheap durable blobs; CDN for playback |

## <img src="../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Request path (typical authenticated call)

1. The app sends `Authorization: Bearer <access JWT>` through Cloudflare to nginx and on to gunicorn/uvicorn.
2. `jwt_required` decodes the HS256 token. It checks that `jti` isn't on the Redis blacklist and that `username`, `device_id` and `jti` are present.
3. `with_session` loads the Redis session stored under the user and device.
4. The rate limiter (slowapi, Redis-backed) applies a per-route quota.
5. The handler reads and writes MongoDB, and may enqueue async work through a Lambda invoke or an EventBridge schedule.
6. The response follows a consistent `{status, response | reason, message}` envelope, so the app can branch on `reason`.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Process boundaries that matter

- **Media never streams through the API.** The app requests a presigned S3 URL (`init`), uploads straight to S3, then calls `finalize`. Finalize hands the object to the media Lambda.
- **Decisions are made by schedules, not by the client.** The client never ends a face-off. The win-check Lambda does it, from a schedule written when the face-off went live.
- **Instagram is treated as an unreliable external system.** Inbound webhooks are stored first and processed later, from a claimable queue. Outbound publishing is a resumable state machine with leases, so a Lambda timeout never double-posts.

## Codebase layout (described, not published)

| Area | Contents |
|---|---|
| Backend | One FastAPI service. Route modules for auth, base (profile/search/settings/notifications/leaderboard), core (content, interactions, services, face-offs, stories, submission cycles, Instagram publish), and events v1/v2 |
| Lambdas | Seven functions packaged as container images (Python 3.12). The media function bundles FFmpeg, a NudeNet detector and a headless Chromium binary |
| Mobile | React Native 0.77 (Hermes), React Navigation 7, TanStack Query, Zustand |
| Web | Static pages: rankings, showcase, legal, submission wizard and Instagram publish page |
| Operator tooling | Instagram publish dashboard, cycle admin routes and the separate TestOps developer tool ([admin tooling](../05-systems/admin-tooling.md)) |

See [system-design.md](system-design.md) for the reasoning behind each boundary and [sequence-diagrams.md](sequence-diagrams.md) for the end-to-end flows.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Sequence diagrams](sequence-diagrams.md)
- [System design](system-design.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-001: One FastAPI monolith](../04-decisions/001-monolithic-fastapi.md)
- [ADR-002: MongoDB Atlas as the primary store](../04-decisions/002-mongodb-atlas.md)
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-012: A single Docker host behind nginx and Cloudflare](../04-decisions/012-single-docker-host.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Infrastructure and operations**
- [Infrastructure](../07-infra-ops/infrastructure.md)

**Product**
- [Product spec](../09-product/product-spec.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../10-code/backend/app-bootstrap.md)
- [Map 1: libraries and modules](../10-code/maps/1-libraries-and-modules.md)
- [Route index: all 305 HTTP routes](../10-code/reference/route-index.md)

**Overview**
- [Engineering by the numbers](../00-overview/engineering-by-the-numbers.md)
- [Tech stack, and why](../00-overview/tech-stack.md)

<!-- related:end -->
