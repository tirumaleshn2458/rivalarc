# Admin tooling

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Admin tooling
← [Web properties](web-and-marketing.md)  ·  [Analytics and usage data](analytics.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-jwt-fastapi-dark.svg">
  <img alt="Built with Instagram, JWT, FastAPI" src="../../assets/stacks/instagram-jwt-fastapi-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Operator surfaces in the code**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/admin-tooling/ataglanc-1-dark.svg">
  <img alt="Diagram: Operator or creator → Instagram publish dashboard (static page) → Cycle admin API (JWT + flag) → Local cycle d" src="../../assets/pages/05-systems/admin-tooling/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

Operators of RivalArc need to pair entries into face-offs, publish results and leaderboards to Instagram, review submitted entries, and test the system without touching production data. This page lists the tooling that exists **in the code documented here**. An earlier separate admin application (role-based, with analytics screens) is outside this documentation's scope and is not described.

| Surface | What it is | Where it is documented |
|---|---|---|
| **Instagram publish dashboard** | One static HTML page served by the web site; calls 38 `/admin/ig/*` routes | [publish page](../10-code/web/publish-page.md), [Instagram publish package](../10-code/backend/instagram-publish.md) |
| **Cycle admin routes** | 11 JWT-protected `/api/‹cycle›/admin/*` routes to review weekly-cycle entries | [cycle submission package](../10-code/backend/cycle-submission-package.md) |
| **Local cycle dashboard** | One HTML route that answers loopback clients only | same page |
| **Stats page** | A minimal page of user and face-off counts under `/admin/` in the `base` package | [base routes](../10-code/backend/base-routes.md) |
| **TestOps** | Separate FastAPI service and React dashboard for creating isolated test users and driving flows | [TestOps backend](../10-code/testops/backend.md), [frontend](../10-code/testops/frontend-and-config.md) |

## Instagram publish dashboard

- Eight tabs: entries, face-offs, results, leaderboard, account, alerts, settings and activity.
- **Entries.** List, preview (private media fetched with the bearer token), edit category, set a cover, delete.
- **Face-offs.** Pair two entries into a face-off (slots A and B), retry or cancel a run, clear queued runs.
- **Results and leaderboards.** Create a result post; publish the weekly or overall leaderboard; read or change the leaderboard schedule.
- **Account.** Connect an Instagram account, check its token and health, register webhooks, connect DM login, set opt-in and hashtags, per-account configuration.
- **Alerts and activity.** Open alerts (one per account, code and target) and the admin action log (`ig_admin_log`).
- **Access model.** The routes require a valid bearer session. A code comment states the policy: a valid RivalArc session is enough to open the dashboard, and the Instagram account it manages is the one that user connected through Meta OAuth. There is no separate admin flag on these routes.

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Cycle admin routes

Eleven routes (JWT plus `is_admin` or the cycle-admin flag) let an admin list sessions and entries, approve, reapprove, dismiss or flag a category mismatch on an entry, refresh its media, open a creator's profile and entries, and block or unblock a creator's submissions. Details and limits are on the [cycle submission page](../10-code/backend/cycle-submission-package.md); the process is in [submission cycles](submission-cycles.md).

## Audit trail

Instagram admin actions are written to `ig_admin_log` with the account, actor, action, target and time (index on account and time). The cycle admin routes update entry status fields; a separate action log for them was not found in the code.

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> TestOps

A developer-only tool: admin login with a session cookie, an environment registry with safety checks, direct test-user seeding, face-off and tournament flow drivers, and an audit of its own actions. See [TestOps backend](../10-code/testops/backend.md) for what is mounted and what is not.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- Two different access models: Instagram routes accept any valid session by policy, cycle admin routes need a flag. A reader must know which applies.
- No two-factor authentication or per-object scoping on either surface.
- The cycle admin routes have no audit log of their own.
- The minimal stats page under `/admin/` is not a hardened operator tool and should not be treated as one.
- Most operator work (moderation review, reports, rewards) has no dashboard in the code documented here.

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| Missing or expired session on `/admin/ig/*` | 401 and the page returns to sign-in |
| Signed-in user without cycle admin access calls a cycle admin route | refused by `_admin_allowed` |
| Same alert raised twice | one open alert per account, code and target until resolved |
| Face-off run fails midway | step and error persist on the run; operator retries from the dashboard ([ADR-016](../04-decisions/016-resumable-publish-state-machine.md)) |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-011: Moderation fails closed](../04-decisions/011-fail-closed-moderation.md)

**Core systems**
- [Analytics and usage data](analytics.md)
- [Content moderation](moderation.md)
- [Notifications](notifications.md)
- [Weekly submission cycles and blind matching](submission-cycles.md)
- [Tournaments](tournaments.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Rate limiting and abuse prevention](../06-integrations-security/rate-limiting-abuse.md)

**Infrastructure and operations**
- [Observability](../07-infra-ops/observability.md)

**Product**
- [Features](../09-product/features.md)

<!-- related:end -->
