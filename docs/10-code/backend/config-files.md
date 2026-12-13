# Backend: configuration files and settings loader

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: configuration files and settings loader
← [Backend: base routes (profile, search, settings, notifications, leaderboard)](base-routes.md)  ·  [Backend: face-offs, votes, comments, messages, stories and content retrieval](core-faceoffs-interactions-stories.md) →
<!-- nav:end -->

Every tunable number in the backend lives in a JSON file under `config/`, loaded by one module. This page lists what each file controls.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/instagram-redis-mongo-jwt-dark.svg">
  <img alt="Built with Instagram, Redis, MongoDB, JWT" src="../../../assets/stacks/instagram-redis-mongo-jwt-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Configuration is split into small JSON files by concern. config loads them into a dictionary, exposes `config_value(file, *path, default=...)`, and reads deployment values (modes, paths, flags) from the environment. A compatibility module turns legacy `*_rate_limit` names into lookups in the rate-limit file.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/config-files/fit-1-dark.svg">
  <img alt="Diagram: Config → Config: config_value() → Process environment → Authentication constants" src="../../../assets/pages/10-code/backend/config-files/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/config-files/flow-dark.svg">
  <img alt="Step by step flow of Backend: configuration files and settings loader" src="../../../assets/pages/10-code/backend/config-files/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | At import time config loads each JSON file into `CONFIGS`; a missing or invalid file is detected by `_load_json_config`. |
| 2 | `config_value("auth", "tokens", "access_token_expiry_minutes", default=15)` walks the nested keys and returns the default when any key is absent. |
| 3 | `rateLimiters.get_rate_limit(name)` returns the override for a limiter name or the global default (`60/minute`). A module-level `__getattr__` makes any imported name ending in `_rate_limit` resolve this way. |
| 4 | Environment-driven values (server mode, log directory, AWS auth mode, Redis URL, bucket names) are read by helper functions in config; startup diagnostics log whether each is present, never the value. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Nearly every backend package calls `config_value`; the rate-limit accessor is imported wherever a handler declares a limit.

**Talks to**

- Internal packages imported: `config`
- Reads the JSON files from the package directory and the environment; no network calls.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **python-dotenv** | Environment loading | [Docs](https://pypi.org/project/python-dotenv/) |

<details>
<summary><b>Environment variables</b> (names only)</summary>

`INSTAGRAM_CYCLE_MODE_ENABLED`, `INSTAGRAM_LOGIN_ENABLED`, `LEADERBOARD_SAMPLE_DATA`, `NATIVE_CYCLE_MODE_ENABLED`, `NATIVE_MODE_ENABLED`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **One file per concern** keeps changes reviewable and lets tests assert layout (test configuration layout).
- **Defaults live next to use.** Callers pass a default, so the system still starts if a key is removed, and the config file can stay small.
- **Values, not secrets.** The JSON files hold numbers, names and lists. Credentials come only from the environment.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

The values below are the in-scope settings, taken from the configuration:

| Area | Setting | Value |
|---|---|---|
| auth | access token lifetime | 15 minutes |
| auth | web access token lifetime | 24 hours |
| auth | refresh token lifetime | 30 days |
| auth | session cache TTL / store TTL | 86,400 s / 2,592,000 s |
| auth | JWT algorithm and clock leeway | HS256, 60 s |
| auth | Instagram web handoff TTL / state TTL | 60 s / 600 s |
| auth | Instagram creator-token refresh window and max failures | 10 days, 3 |
| auth | account deletion grace period | 30 days |
| auth | web session max age | 3,600 s |
| faceoffs | max image / video size | 25 MiB (26,214,400 B) / 250 MiB (262,144,000 B) |
| faceoffs | max video duration | 60 s |
| faceoffs | max group size | 5 |
| faceoffs | attempt retry window, entry claim lease | 12 h, 30 min |
| faceoffs | default duration; min/max voting days; min/max entry days | 7 days; 1 to 7; 1 to 7 |
| faceoffs | default entry / voting duration | 24 h / 168 h |
| rewards | coins for a win; minimum votes; exclusive battle win | 20; 20; 50 |
| rewards | redemption window; recently claimed list | 30 days; 10 |
| content | story expiry; message retention | 24 h; 24 h |
| content | notification default expiry; notification-center default / minimum | 86,400 s; 172,800 s / 60 s |
| content | current client version reported | 3.3 |
| content | tracked session ids; activity window | 2,000; 24 h |
| observability | max error log / request log size | 256,000 B / 1,048,576 B |
| observability | trusted proxy ranges | 10.0.0.0/8, 172.31.0.0/16, 127.0.0.1/32 |
| observability | default IP masks (v4 / v6) | /24, /64 |
| infrastructure | limiter init timeout; Mongo server selection timeout | 5 s; 5,000 ms |
| rate-limits | global default | 60/minute |
| rate-limits | content retrieval | 200/minute |
| rate-limits | followers, following and follow-check | 60/minute |

The cycle submission file defines per-category submission mode, a weekly session that starts on Sunday (UTC), and five categories: dance, singing, art, meme and edits. The public display labels are Music, Dance, Art, Comedy and Editing. Allowed media: dance, singing and edits are video; art is image; meme accepts both.

The validation file holds the reserved route words that usernames may not take (see [authentication](authentication.md)).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- A malformed JSON file raises at import and stops startup; the layout test is the guard.
- A removed key silently falls back to the caller's default, which can hide a typo.
- A name that does not end in `_rate_limit` raises `AttributeError` from the accessor.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Config files contain no credentials. Anything secret is read from the environment and appears here by name only.
- Startup diagnostics log presence and shape of environment values, never the values.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** every number in these docs can be traced to a file; the loader fails soft with defaults; the rate-limit accessor means limits change without touching handlers.

**Weaknesses:** the rate-limit file still carries override keys for modules that are out of scope, which is noise. A JSON edit has no schema validation beyond the layout tests. Some values (for example the reserved words list) are long and awkward to review in JSON.

<!-- related:start -->
---
## Related documents

**Core systems**
- [Caching and Redis](../../05-systems/caching.md)
- [Real-time voting](../../05-systems/voting.md)

**Integrations and security**
- [Rate limiting and abuse prevention](../../06-integrations-security/rate-limiting-abuse.md)

**Infrastructure and operations**
- [Deployment and rollback](../../07-infra-ops/deployment.md)

**Code reference**
- [Backend: application bootstrap and connection clients](app-bootstrap.md)
- [Backend: authentication, sessions and tokens](authentication.md)
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](base-routes.md)
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](core-faceoffs-interactions-stories.md)
- [Backend: cycle submission package (weekly entries)](cycle-submission-package.md)
- [Backend: database layer, models and schemas](database-layer.md)
- [Backend: competition events and tournaments](events.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](scheduled-tasks.md)
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](services.md)
- [Backend: test suite (pytest)](tests.md)
- [Backend: request logging, error logs and client IP handling](tracker-and-logs.md)
- [Lambda: account operations](../lambdas/account-operations.md)
- [Lambda: face-off attempt cleanup](../lambdas/faceoff-attempt-cleanup.md)
- [Lambda: face-off win check](../lambdas/faceoff-win-check.md)
- [Lambda: generate content (replay face-offs)](../lambdas/generate-content.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](../mobile/requests-layer.md)
- [Mobile: utilities, hooks, camera and styles](../mobile/utils-hooks-styles.md)
- [Environment variables: names and who reads them](../reference/environment-variables.md)

<!-- related:end -->
