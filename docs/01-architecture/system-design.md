# System design

<!-- nav:start -->
[Home](../../README.md) › [01 Architecture](README.md) › System design
← [System architecture](system-architecture.md)
<!-- nav:end -->

This doc covers *why* the system is shaped the way it is: the constraints, the design principles that showed up again and again in the code, and the trade-offs they bought. The specific decisions are recorded one per file in [../04-decisions](../04-decisions/README.md).

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-lambda-mongo-redis-s3-dark.svg">
  <img alt="Built with Instagram, AWS Lambda, MongoDB, Redis, Amazon S3" src="../../assets/stacks/instagram-lambda-mongo-redis-s3-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Layered design**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/01-architecture/system-design/ataglanc-1-dark.svg">
  <img alt="Diagram: Clients → Edge: CDN, proxy → API: modules, auth, rate limits → Data: MongoDB, Redis" src="../../assets/pages/01-architecture/system-design/ataglanc-1-light.svg" width="100%">
</picture>

## Constraints that shaped everything

| Constraint | Consequence |
|---|---|
| One engineer building everything, mobile through cloud | Monolithic API, managed database, no Kubernetes, scripts over platforms |
| Very spiky, mostly idle traffic | Heavy and time-based work went to Lambda, which costs nothing when idle |
| User-generated video | Uploads go direct to S3, compression and moderation are async, and nothing is visible before moderation passes |
| Instagram as both identity and distribution | Two separate Meta auth paths, webhooks, quotas, signed URLs that expire, and write-once poll attachments |
| Results must be trusted | Votes are the source of truth, totals are always derived, and transitions are guarded and transactional |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Design principles visible in the code

### 1. Derive, don't accumulate
Per-entry vote totals on a face-off are a *cache*. Every vote write is followed by a reconcile step. It reads the votes collection newest-first, keeps one vote per voter, and rewrites each entry's `total_votes`. The final result is computed again from the raw votes by the win-check Lambda. A lost update or a retried request can't make the totals drift.

### 2. Enforce invariants in the database
Rules that must never break are expressed as unique and partial indexes, not as application checks:

- one vote per voter per face-off: unique `(faceoff_id, voted_by)`
- one account per Instagram identity: unique sparse index on the Instagram user id
- one open cycle entry per user per category: unique *partial* index filtered to active processing states
- one active Instagram publish run per host account: unique partial index on `active: true`
- idempotent creation: a unique partial index on `create_attempt_id`, so a retried create resolves to the same face-off

### 3. Idempotency keys everywhere async work can repeat
Lambdas get retried, users double-tap, and Meta re-delivers webhooks. Every async entry point carries a stable key:

| Operation | Key |
|---|---|
| Face-off creation | `create_attempt_id` (client-generated) plus a job tracker |
| Cycle matching | `"cycle:" + sorted(entry_id_a, entry_id_b)` |
| Webhook storage | `event_key` and message ids (`mid`), both unique |
| Notifications | `dedupe_key`, unique per user |
| Result and leaderboard posts | `publication_key`, unique |
| Instagram DM replies | ledger keyed by sender, state and window |

### 4. Guarded state transitions
A state change is written as a conditional update: `update_one({id, status: "live"}, {$set: {status: "completed"}})`. When `modified_count == 0`, another worker already did it, and the current one exits quietly. Combined with MongoDB transactions (retried on `TransientTransactionError`), this makes the win check safe to run any number of times.

### 5. Fail closed on safety, fail soft on extras
- **Moderation:** if the detector can't produce a verdict (model not loaded, undecodable video, zero frame rate), the result is `error`. It's never "safe", and it's never "unsafe", which would falsely accuse the creator.
- **Secondary outputs** (GitHub JSON publish, Instagram leaderboard posts, push notifications): failures are logged and reported in summaries, and they never roll back the primary MongoDB write.

### 6. Write first, side effects later (outbox)
Notifications are written as outbox intents in the same unit of work as the state change, then dispatched. A replay Lambda re-sends anything stuck. If the win check crashes after commit but before notifying, the next run sees `completed` and re-runs only the notification step (self-healing).

### 7. Leases for long external workflows
Instagram publishing takes minutes: render, upload, create containers, poll for FINISHED, publish, verify the poll. It runs as a resumable state machine. Each run owns a `run_id` and a lease (`lease_expires_at`, 10 min). Every save is conditional on still owning the run. A run that lost its lease raises and stops. A Lambda never starts a step without enough remaining time (45 s per step, 75 s for publish).

### 8. Configuration as data
Tunables live in versioned JSON config files: token lifetimes, rate limits, categories and media types, face-off durations, rewards, logging thresholds, trusted proxy CIDRs. Secrets live only in environment variables and AWS Secrets Manager. A test suite asserts the configuration layout.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Key trade-offs

| Chosen | Over | Because | Cost |
|---|---|---|---|
| Monolithic FastAPI | Microservices | One person, one deploy, shared models | Big route surface; legacy endpoints accumulated |
| MongoDB | Postgres | Evolving document shapes (face-off `entry_details` keyed by username) | Had to hand-roll constraints with indexes; dotted keys caused a real bug |
| Lambda for async | Celery workers on the host | Zero idle cost; isolates FFmpeg/Chromium memory | Cold starts; container images; 15-minute ceiling drove the lease design |
| EventBridge one-shot schedules | A polling cron | Exact-time execution per face-off | One schedule object per face-off to manage |
| Polling for live counts | WebSockets | Simpler infrastructure; counts are not latency-critical | Counts refresh on fetch, not instantly |
| Single Docker host | Container orchestration | Cost and simplicity at this scale | Vertical scaling only; host is a single point of failure |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Where the design is weakest (honest list)

- **Username as foreign key.** Most collections reference users by `username` rather than an immutable id. Renames and dotted usernames are therefore fragile. See [incident 001](../08-incidents/001-dotted-usernames.md).
- **Legacy surface.** Several generations of endpoints (v1/v2, events v1/v2) still coexist.
- **Single API host.** It has no redundancy. A host failure means downtime until a redeploy.
- **Health vs readiness.** `/health` only proves the process is alive and doesn't check MongoDB or Redis. That was deliberate, so a database outage doesn't restart-loop the container, but it means orchestration can't detect dependency failures.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Sequence diagrams](sequence-diagrams.md)
- [System architecture](system-architecture.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-001: One FastAPI monolith](../04-decisions/001-monolithic-fastapi.md)
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-006: Vote totals are derived, never incremented](../04-decisions/006-derived-vote-totals.md)

**Core systems**
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)
- [Weekly submission cycles and blind matching](../05-systems/submission-cycles.md)
- [Real-time voting](../05-systems/voting.md)

**Incidents**
- [003: Duplicate votes under concurrent requests](../08-incidents/003-duplicate-vote-race.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Map 1: libraries and modules](../10-code/maps/1-libraries-and-modules.md)

<!-- related:end -->
