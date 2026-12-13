# Rate limiting and abuse prevention

<!-- nav:start -->
[Home](../../README.md) › [06 Integrations and security](README.md) › Rate limiting and abuse prevention
← [Privacy and data handling](privacy-data-handling.md)
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/redis-instagram-dark.svg">
  <img alt="Built with Redis, Instagram" src="../../assets/stacks/redis-instagram-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

Abuse protection is layered: a **central rate-limit policy** on the main API and **domain-specific controls** inside each feature. The common rule: limits live in **configuration, not code**, and anything that can't be counted is refused rather than waved through.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/06-integrations-security/rate-limiting-abuse/purpose-1-dark.svg">
  <img alt="Diagram: Client → Reverse proxy → Real client IP resolution → Main API limiter: decorators + policy file" src="../../assets/pages/06-integrations-security/rate-limiting-abuse/purpose-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Layer 1: the main API limiter

- **Library and storage.** A decorator-based limiter backed by **Redis**, with a key prefix per instance ([caching](../05-systems/caching.md)). A second, dependency-style limiter is also initialised at startup and its failure is logged and tolerated.
- **Scope.** About **196 route handlers** carry an explicit limit decorator; the rest inherit the default.
- **Key.** The client address. Because the app sits behind proxies, a separate resolver reads the **forwarded-for chain only when the immediate peer is in a configured list of trusted proxy ranges**, and otherwise uses the socket address. Trusting forwarded headers from anyone would let an attacker choose their own identity.
- **One policy file.** A single JSON file holds a **default (60 per minute)** and a map of **named overrides**. Legacy code imports names like `post_vote_rate_limit`; a module-level `__getattr__` resolves any `*_rate_limit` name from the file, so there is no hardcoded limit in handlers and no import has to change when a number does.
- **Most-used limits by handler count:** hashtag and category lookups (57), uploads (18), content retrieval (13), join-access updates (12), face-off listing (11), information updates (10), profile post retrieval (7), trending (7).

### Selected overrides
| Name | Limit | Reason |
|---|---|---|
| Content retrieval | 200 / minute | Feeds scroll quickly |
| Follower and following lists, follow check | 60 / minute | Scraping resistance |
| Voting | default 60 / minute | Real users vote far less often |

## <img src="../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Layer 2: abuse controls by surface

| Surface | Controls |
|---|---|
| Voting | Signed-in, device-bound session; **one vote per voter** enforced by a unique index; device id stored per vote; rejected after the end time or on disabled entries ([voting](../05-systems/voting.md)) |
| Sign-up | Passcode verification, disposable email domain blocklist, reserved and impersonation usernames, age gate |
| Uploads | Size, duration and pixel limits; **moderation before publish**; per-user creation-access check ([moderation](../05-systems/moderation.md)) |
| Weekly submissions | Uniqueness per post, category and cycle; owner eligibility **re-checked at match time**; admin block and unblock ([submission cycles](../05-systems/submission-cycles.md)) |
| Instagram messages | Per-sender daily session and byte caps; sender block list; shadow mode for safe rollout ([DM intake](../05-systems/dm-entry-intake.md)) |
| Webhooks | Signature required; invalid deliveries rejected and nothing retained; stored by unique key so replays are no-ops |
| Reports | Users, face-offs, comments and clans can be reported to admin queues ([admin tooling](../05-systems/admin-tooling.md)) |
| Tokens | Short access lifetime, rotation with replay detection, revocation list ([auth](auth-security.md)) |
| Seats and payments | Atomic conditional seat reservation with timed holds and idempotency keys |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices worth defending

1. **Policy as data.** Tuning a limit is a config change reviewed in a diff, not a code edit.
2. **Two limiters for two risk profiles.** Authenticated app traffic tolerates a simple per-IP policy; anonymous, money-handling traffic needs sliding windows, per-identity keys and fail-closed behaviour.
3. **Prefer uniqueness constraints to limits.** A rate limit slows abuse; a unique index prevents it. Voting relies on the index.
4. **Re-check at the moment of use.** Eligibility is verified when a match is made, not only at submission.
5. **Don't leak through errors.** Error bodies carry a stable machine code, not internals.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- **Multi-account vote farms.** Device ids are stored but not yet used for scoring or anomaly detection ([roadmap](../09-product/roadmap-and-open-problems.md)).
- **Per-IP keys** penalise users behind shared networks and are weak against rotating IPs.
- **The main limiter's behaviour on Redis loss** follows the library's defaults rather than an explicit fail-closed policy.
- No adaptive limits or reputation scoring.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-012: A single Docker host behind nginx and Cloudflare](../04-decisions/012-single-docker-host.md)

**Core systems**
- [Admin tooling](../05-systems/admin-tooling.md)
- [Caching and Redis](../05-systems/caching.md)
- [Real-time voting](../05-systems/voting.md)

**Integrations and security**
- [Auth and security model](auth-security.md)
- [Meta / Instagram integration guide](meta-instagram-integration.md)
- [Privacy and data handling](privacy-data-handling.md)

**Infrastructure and operations**
- [Infrastructure](../07-infra-ops/infrastructure.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../10-code/backend/app-bootstrap.md)
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Backend: configuration files and settings loader](../10-code/backend/config-files.md)
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)
- [Backend: request logging, error logs and client IP handling](../10-code/backend/tracker-and-logs.md)

<!-- related:end -->
