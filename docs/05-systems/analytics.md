# Analytics and usage data

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Analytics and usage data
← [Admin tooling](admin-tooling.md)
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-s3-dark.svg">
  <img alt="Built with Instagram, Amazon S3" src="../../assets/stacks/instagram-s3-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**What the code records**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/analytics/ataglanc-1-dark.svg">
  <img alt="Diagram: API request → RequestLoggerMiddleware → Request log file (JSON lines) → Object storage" src="../../assets/pages/05-systems/analytics/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

This page covers the **data the in-scope code records about usage**, not an analytics product. The code documented here contains request logging, a client crash-report route, Instagram API usage counters and an admin action log. A separate pipeline that turned request logs into funnels and retention reports belongs to an earlier admin application that is outside this documentation's scope, so no funnel, retention or geography reporting is described here.

## What is recorded

| Signal | Recorded by | Contents |
|---|---|---|
| **Request log** | `RequestLoggerMiddleware` in the tracker package | One JSON line per request: request id, session id, username (or a logged-out marker), device id, verified flag, method, path, query and scalar body parameters as text, masked client address, user agent, timestamps, status code, latency in ms, the response's status, message and reason, and the names of the keys in the response body |
| **Crash reports** | one client crash-report route in `services` | Client-side error text posted by the app without authentication |
| **Instagram API usage** | the publish package | Calls counted per hour and lane in `ig_api_usage` (time-to-live collection) |
| **Admin actions** | the publish package | `ig_admin_log` rows per account |
| **Webhook events** | the publish package | Stored deliveries, expiring by time-to-live |

## <img src="../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Request log pipeline

1. The middleware builds the request half before the handler and the response half after it, then writes one line (file mode) or logs it to stdout (the debug override).
2. Client addresses are resolved through a trusted-proxy list and masked: last IPv4 octet zeroed, IPv6 reduced to /64.
3. After each write, a size check starts a background rotation and upload when the file passes the threshold (1 MiB for requests); rotation also runs daily at midnight and at shutdown. Uploaded files are optionally deleted locally.
4. Upload only happens in the two production server modes with upload enabled and a bucket and prefix configured.

Settings come from the observability configuration file ([configuration files](../10-code/backend/config-files.md)); the full detail is in [observability](../07-infra-ops/observability.md).

## What cannot be answered from this data

- Funnels, retention and geography need a consumer of the logs; none is in the code documented here.
- Request parameters are stored as sent, so analysis must treat the log as sensitive ([observability](../07-infra-ops/observability.md) lists the gap).
- The mobile app has no analytics SDK in its dependency list ([dependencies](../10-code/reference/dependencies.md)); push and sign-in SDKs are the only third-party client services.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- No aggregation step in this code base: usage questions mean reading JSON lines.
- Request log lines carry no explicit event names, so "feature use" must be inferred from paths.
- A local log-read route exists in the tracker package; it has no authentication in the code and is on the fix list.

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| Log directory unavailable | logging falls back to stdout; the request is unaffected |
| Upload fails | the rotated file is kept locally and the failure is logged |
| Two uploads at once | prevented by a flag and lock |
| Non-production mode | no upload |

<!-- related:start -->
---
## Related documents

**Core systems**
- [Admin tooling](admin-tooling.md)
- [Leaderboards](leaderboard.md)

**Integrations and security**
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Infrastructure and operations**
- [Infrastructure](../07-infra-ops/infrastructure.md)
- [Observability](../07-infra-ops/observability.md)
- [Scaling and cost](../07-infra-ops/scaling-and-cost.md)

**Product**
- [Features](../09-product/features.md)

<!-- related:end -->
