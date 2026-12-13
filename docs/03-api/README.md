# API

<!-- nav:start -->
[Home](../../README.md) › 03 API
<!-- nav:end -->

# API

One FastAPI application exposing **305 route handlers** across 15 packages, behind JWT bearer authentication and a configurable rate-limit policy.

| Document | What it covers |
|---|---|
| [API reference](api-reference.md) | Route groups, auth requirements, rate limits and conventions |

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/fastapi-jwt-dark.svg">
  <img alt="Built with FastAPI, JWT" src="../../assets/stacks/fastapi-jwt-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Conventions worth knowing before reading routes

- **Auth.** Protected routes require an access token that is signed, unexpired, not revoked and bound to a live device session ([auth](../06-integrations-security/auth-security.md)).
- **Errors.** Structured bodies with a message and a machine-readable reason, so clients can decide between refresh, retry and sign-out.
- **Rate limits.** Named limits resolved from one policy file; the default is 60 per minute ([rate limiting](../06-integrations-security/rate-limiting-abuse.md)).
- **Pagination.** Cursor-based where lists are large, with a clamped page size ([leaderboard](../05-systems/leaderboard.md)).
- **Async work.** Long operations return a job id the client polls, instead of holding the request open ([media pipeline](../05-systems/media-pipeline.md), [ADR-015](../04-decisions/015-polling-over-websockets.md)).
- **Why a monolith.** [ADR-001](../04-decisions/001-monolithic-fastapi.md).
