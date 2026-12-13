# Caching and Redis

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Caching and Redis
← [Notifications](notifications.md)  ·  [Mobile app (iOS + Android)](mobile-app.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/redis-instagram-mongo-dark.svg">
  <img alt="Built with Redis, Instagram, MongoDB" src="../../assets/stacks/redis-instagram-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

Redis does five different jobs in this system, and each has different durability and failure rules. Treating them as "a cache" would be a mistake: some entries are **security state** (revoked tokens), some are **short-lived one-time secrets** (login handoffs), some are **cheap-to-recompute speed-ups**, and some are **counters** for rate limiting. This document lists each use, its lifetime and what happens when Redis is unavailable.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/caching/purpose-1-dark.svg">
  <img alt="Diagram: API workers → Namespacing facade → Redis → Device sessions" src="../../assets/pages/05-systems/caching/purpose-1-light.svg" width="100%">
</picture>

## The namespacing facade

All application keys go through a small wrapper around the async Redis client that **prepends an instance prefix** to every key and exposes only the operations the app needs (get, getdel, set, setex, delete, exists, expire, type and a few more).
- **Why.** Several environments (production, staging, a developer's local run) can share one Redis server without ever reading each other's sessions or counters.
- **Idempotent prefixing.** A key that already carries the prefix isn't prefixed twice, so code can pass either form safely.
- **Narrow surface.** Because only application key operations are exposed, nobody can accidentally run a server-wide command from application code. Third-party libraries (the rate limiters) are configured separately with their own prefixes, derived from the same setting.

## Use 1: device sessions

- **Key shape.** One session per user per device, so signing out of one phone doesn't sign out another.
- **Value.** A serialised JSON document with the session fields, written with an expiry of **30 days** by default (configurable).
- **Legacy migration.** Older sessions were stored as Redis hashes. On first read, the loader checks the key's **type**; a hash is read, deleted and rewritten as JSON, with a log line. Unknown types are logged and treated as no session. This let the storage format change with **no forced logout and no migration job**.
- **Corrupt data.** A value that fails to parse is treated as a missing session rather than crashing the request.
- **No silent re-creation.** Expired sessions are not auto-recreated; the user must sign in again.

## Use 2: token revocation list

Access tokens live **15 minutes** (24 hours for web sessions) and refresh tokens **30 days**. Tokens are stateless, so revocation needs a list:
- On logout, **refresh and access token ids** are written to a blacklist key with an expiry equal to the refresh lifetime, so an entry disappears exactly when the token would have expired anyway. The list never grows without bound.
- On refresh, the presented token id is checked against the list **before** anything else.
- **Rotation with replay detection.** Every refresh revokes the old token id and issues a new pair, storing the new refresh id in the session. If a token arrives whose id **doesn't match** the one in the session, it's a replay of an already-rotated token, so the server **deletes the whole device session and revokes the id**. The thief and the real user are both signed out, which is the safe outcome ([auth](../06-integrations-security/auth-security.md)).
- Account deactivation revokes the current access token the same way.
- Logout is **deliberately idempotent**: if tokens are already expired or revoked, it still returns success and clears local credentials.

## <img src="../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Use 3: one-time handoffs and OAuth state

Sign-in with Instagram and the Instagram publishing connection both use short-lived Redis entries:
- A random **state** value is stored when the flow starts, for **5 minutes**, and **consumed atomically with `GETDEL`** on the callback. A second use finds nothing, so a replayed or forged callback fails.
- After a successful web login, a random **handoff code** is stored for 5 minutes and exchanged once for the real session. The exchange also uses `GETDEL`, so the code can't be used twice, even by two simultaneous requests ([Meta integration](../06-integrations-security/meta-instagram-integration.md), [web](web-and-marketing.md)).
- Atomic get-and-delete is the point: a separate read then delete would leave a race window.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Use 4: access-decision cache

Whether a user may create face-offs requires several database lookups. The answer (allowed or not, with the reason and a timestamp) is cached for **5 minutes** per user.
- **Fail open to the database.** A Redis read or write failure is logged and the code falls back to MongoDB, so a Redis outage slows creation slightly but never wrongly blocks or allows anyone.
- The response reports its **source** (cache or database), which makes cache behaviour visible when debugging.
- A short TTL is the whole invalidation strategy: a changed permission takes effect within five minutes.

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Use 5: rate-limit counters

Two libraries store counters in Redis ([rate limiting](../06-integrations-security/rate-limiting-abuse.md)). They are the only use where Redis being down changes security behaviour.

## Not in Redis: per-worker memory

Leaderboard snapshots are loaded from MongoDB into **process memory** on startup and after each scheduled refresh ([leaderboard](leaderboard.md)). Memory beats Redis here because the data is read-heavy, identical for everyone, and changes weekly. The cost is that each worker holds its own copy.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Failure matrix

| Use | If Redis is down |
|---|---|
| Sessions | Requests needing a session can't be authenticated; users see a sign-in prompt |
| Revocation list | Revoked tokens can't be checked, which is the reason Redis is treated as production-critical |
| Handoffs and state | Login via Instagram fails safely; user retries |
| Access cache | Falls back to MongoDB |
| Rate limits (main API) | Library-dependent; see rate-limiting doc |
| Leaderboard | Unaffected (memory) |

## Operational notes

- The deployment profiles include a **local Redis container** and an option to use an external one ([deployment](../07-infra-ops/deployment.md)).
- Memory is bounded because **every key has an expiry**; there are no unbounded growth keys by design.
- No stampede protection or negative caching was found in the code; short TTLs have been enough at current scale ([scaling](../07-infra-ops/scaling-and-cost.md)).

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Design principles

1. **Every key expires.** No manual cleanup jobs.
2. **Consume secrets atomically.** One-time means one-time.
3. **Cache only what can be recomputed**, and say which source answered.
4. **Namespace everything**, so shared infrastructure can't leak across environments.
5. **Security state is not a cache**: losing it must be treated as an outage, not a cold start.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- No stampede protection or negative caching was found in the code.
- The revocation list is security state in the same Redis as caches, so a Redis outage affects authentication, not only speed.
- Leaderboard memory is per worker, so workers can briefly disagree after a refresh.
- The access-decision cache is invalidated only by its five-minute expiry.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-012: A single Docker host behind nginx and Cloudflare](../04-decisions/012-single-docker-host.md)
- [ADR-015: Poll for live counts instead of WebSockets](../04-decisions/015-polling-over-websockets.md)

**Core systems**
- [Leaderboards](leaderboard.md)
- [Mobile app (iOS + Android)](mobile-app.md)
- [Real-time voting](voting.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Rate limiting and abuse prevention](../06-integrations-security/rate-limiting-abuse.md)

**Infrastructure and operations**
- [Infrastructure](../07-infra-ops/infrastructure.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../10-code/backend/app-bootstrap.md)
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Backend: configuration files and settings loader](../10-code/backend/config-files.md)
- [Backend: database layer, models and schemas](../10-code/backend/database-layer.md)
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](../10-code/backend/services.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](../10-code/mobile/requests-layer.md)
- [Mobile: state, query cache and push setup](../10-code/mobile/state-and-cache.md)

<!-- related:end -->
