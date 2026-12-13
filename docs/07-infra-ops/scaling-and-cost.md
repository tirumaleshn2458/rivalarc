# Scaling and cost

<!-- nav:start -->
[Home](../../README.md) › [07 Infrastructure and operations](README.md) › Scaling and cost
← [Observability](observability.md)  ·  [Testing strategy](testing-strategy.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/redis-instagram-lambda-s3-mongo-dark.svg">
  <img alt="Built with Redis, Instagram, AWS Lambda, Amazon S3, MongoDB" src="../../assets/stacks/redis-instagram-lambda-s3-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Scaling path**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/07-infra-ops/scaling-and-cost/ataglanc-1-dark.svg">
  <img alt="Diagram: Today: one host, 2 workers → 10x: measure, add indexes, scale vertically then horizontally → 100x: containers " src="../../assets/pages/07-infra-ops/scaling-and-cost/ataglanc-1-light.svg" width="100%">
</picture>

## Cost at rest

Roughly **$100–130/month** on AWS with no active users (the September 2026 console view). The bulk was the always-on pieces: the API VM (about $33), ElastiCache (about $23), the load balancer (about $15), WAF (about $15) and VPC/NAT (about $10). Lambdas and schedules cost close to nothing at this volume.

**Lesson:** idle infrastructure still costs money. Size to real traffic, and prefer scale-to-zero for anything not on the request path.

## Where it breaks at 10×

| Component | Pressure | Mitigation |
|---|---|---|
| Single API VM (2 workers) | CPU on feed queries; worker saturation | more gunicorn workers / bigger VM; then a second VM behind a load balancer (the app is stateless, so sessions already live in Redis) |
| Vote reconcile (O(votes) per vote) | hot face-offs | aggregate from an indexed query, or move to an async counter rebuild |
| In-memory leaderboard per worker | none (tiny) | — |
| Feed queries | unindexed filter combinations | profile with explain(); add compound indexes |

## Where it breaks at 100×

| Component | Pressure | Mitigation |
|---|---|---|
| API | horizontal scaling required | containers on ECS/Kubernetes, autoscaling |
| MongoDB | write contention on votes; large collections | shard votes by `faceoff_id`; archive completed face-offs |
| Media Lambda | concurrency and cold starts on a large image | reserved concurrency; split compress vs moderate vs render into separate functions |
| Instagram APIs | per-account rate limits | already lane-metered; would need multiple host accounts or queue smoothing |
| Notifications | fan-out to voters | the outbox already decouples it; move dispatch to a queue (SQS) |
| Real-time counts | polling load | cache face-off summaries in Redis, or add a push channel |

## Already scale-friendly

Presigned direct-to-S3 uploads, CDN delivery, stateless API workers, idempotent async jobs, schedule-driven decisions (no scanning), precomputed leaderboards.

## Scaling levers that already exist in the code

Each of these was a deliberate decision to keep load bounded before it became a problem.

| Lever | What it does | Where |
|---|---|---|
| **Fixed worker model** | Gunicorn with 2 async workers, 90-second request timeout, one container | [deployment](deployment.md) |
| **Page-size clamps** | Leaderboard pages default to 20 and are capped at 50, whatever the client asks for | [leaderboard](../05-systems/leaderboard.md) |
| **Rank cap** | The overall board stops at rank 500, bounding payload and publish time | [leaderboard](../05-systems/leaderboard.md) |
| **Snapshots, not live ranking** | Expensive aggregation runs once a cycle, offline | [leaderboard](../05-systems/leaderboard.md) |
| **Per-worker memory for hot, shared data** | No network hop for leaderboards | [caching](../05-systems/caching.md) |
| **Five-minute access-decision cache** | Avoids repeated multi-lookup permission checks | [caching](../05-systems/caching.md) |
| **74 declared indexes** | Query shapes are indexed, and TTL indexes bound collection growth | [database schema](../02-data/database-schema.md) |
| **Presigned direct uploads** | The API never carries media bytes | [media pipeline](../05-systems/media-pipeline.md) |
| **Compression target of ~8 MB, ≤ 720 px video** | Bounds storage and delivery cost per upload | [media pipeline](../05-systems/media-pipeline.md) |
| **Event-driven decisions** | A scheduled win check per face-off, not a scan of everything | [scheduling](../05-systems/scheduling-and-win-check.md) |
| **Reconcile sweeps with a per-run limit** | Tournaments: 25 per run every 10 minutes, so a backlog can't become one giant run | [tournaments](../05-systems/tournaments.md) |
| **Replay with a per-run limit** | Notification outbox: oldest 100 per run | [notifications](../05-systems/notifications.md) |
| **Rate limits as configuration** | Overload from one client can't take down the rest | [rate limiting](../06-integrations-security/rate-limiting-abuse.md) |
| **Lane-metered Instagram quota** | Publishing, DMs and reads can't starve each other | [Meta integration](../06-integrations-security/meta-instagram-integration.md) |
| **Expiry on every cache key** | Memory growth is bounded by design | [caching](../05-systems/caching.md) |

## Cost drivers, by component

Numbers are intentionally not invented here; the structure is what matters.
| Component | Cost behaviour | Why it's cheap or expensive |
|---|---|---|
| API host | Fixed, always on | Paid whether or not anyone is using the app |
| Managed database | Fixed tier plus storage | Dominant fixed cost; grows with data and index size |
| Object storage and CDN | Per GB stored and delivered | Compression and a long cache lifetime keep it low |
| Lambdas | Per invocation and per GB-second | Near zero when idle. Media processing is the expensive function (video encode plus detection) |
| Scheduler | Per schedule and invocation | One-time schedules per face-off are cheap, but they accumulate if not cleaned up |
| Redis | Fixed small instance | Every key expires |
| Push notifications | Vendor plan | Preference check before sending avoids waste ([notifications](../05-systems/notifications.md)) |
| Instagram APIs | Free, quota-limited | The constraint is rate quota, not money |

## What would be done first at 10× (ordered)

1. **Measure.** Add latency percentiles and error-rate alerting ([observability](observability.md)); none of the scaling decisions below should be made blind.
2. **Add indexes from real slow queries.** Cheapest win, no new infrastructure.
3. **Vertical, then horizontal API scaling.** The API is stateless (sessions and counters live in Redis), so adding a second host behind a load balancer needs no application change. Per-worker leaderboard memory is the only per-process state, and it's refreshed on a schedule.
4. **Rework the vote total path** so a vote doesn't recount votes for a hot face-off ([voting](../05-systems/voting.md)).
5. **Split the media function** so compression, moderation and rendering can scale and fail independently.

## What would not change

The data model, the idempotent job design, the outbox pattern and the snapshot approach were chosen so scale means **more of the same components**, not a redesign ([system design](../01-architecture/system-design.md)).

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-012: A single Docker host behind nginx and Cloudflare](../04-decisions/012-single-docker-host.md)
- [ADR-013: Oracle Cloud migration started, then put on hold](../04-decisions/013-oracle-cloud-migration-on-hold.md)

**Core systems**
- [Analytics and usage data](../05-systems/analytics.md)
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)

**Infrastructure and operations**
- [Deployment and rollback](deployment.md)
- [Infrastructure](infrastructure.md)
- [Observability](observability.md)

**Product**
- [Post-mortem](../09-product/post-mortem.md)
- [Roadmap and open problems](../09-product/roadmap-and-open-problems.md)

**Code reference**
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../10-code/backend/scheduled-tasks.md)

**Overview**
- [Engineering by the numbers](../00-overview/engineering-by-the-numbers.md)

<!-- related:end -->
