# Backend: request logging, error logs and client IP handling

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: request logging, error logs and client IP handling
← [Backend: test suite (pytest)](tests.md)  ·  [Connection map](../connection-map.md) →
<!-- nav:end -->

Middleware and helpers that log every request and response, upload log files to S3, and work out a client IP that can be stored in a privacy-reduced form.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/fastapi-eventbridge-s3-jwt-dark.svg">
  <img alt="Built with FastAPI, EventBridge, Amazon S3, JWT" src="../../../assets/stacks/fastapi-eventbridge-s3-jwt-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

The `tracker` package wraps the app with `RequestLoggerMiddleware` and an error middleware, runs a small scheduler for log upload and trending hashtag refresh, and offers `log_info`, `log_warning`, `log_error` and `log_debug` helpers used by every other package.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/tracker-and-logs/fit-1-dark.svg">
  <img alt="Diagram: Request → RequestLoggerMiddleware → geo_data: real IP, masked IP → Local log files: requests, errors" src="../../../assets/pages/10-code/backend/tracker-and-logs/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/tracker-and-logs/flow-dark.svg">
  <img alt="Step by step flow of Backend: request logging, error logs and client IP handling" src="../../../assets/pages/10-code/backend/tracker-and-logs/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | `RequestLoggerMiddleware` records each request and response through `log_request` and `log_response`. |
| 2 | `get_real_ip` trusts forwarded headers only when the immediate peer is inside the trusted proxy ranges. In that case it prefers `CF-Connecting-IP`, then `X-Forwarded-For`, then `X-Real-IP`; otherwise it uses the peer address. `mask_ip_network` reduces an address to a /24 (IPv4) or /64 (IPv6) network by default. |
| 3 | When an error or request file passes its size limit, `check_and_upload_large_logs` uploads it to S3 under the configured prefix; a daily flush and an upload on shutdown also run; uploaded files are deleted locally. |
| 4 | `KillOnErrorMiddleware` handles errors raised below it, and an exception handler for HTTP exceptions shapes error responses. |
| 5 | A scheduler (`start_scheduler`, `stop_scheduler`) refreshes trending face-off hashtags. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Every request passes the middleware; every package imports the log helpers.

**Talks to**

- Internal packages imported: `config`, `connections`, `cycle`, `database`, `main`, `scheduled_tasks`, `services`, `tracker`
- Local log files, S3 (log upload), and the trending hashtag refresh in the same module's scheduler.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **APScheduler** | In-process job scheduler | [Docs](https://apscheduler.readthedocs.io/) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **FastAPI** | Web framework and routing | [Docs](https://fastapi.tiangolo.com/) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Privacy-reduced IPs.** Only masked network ranges are kept, which limits what a log can expose ([privacy](../../06-integrations-security/privacy-data-handling.md)).
- **Trusted proxy list.** Forwarded headers are believed only when the immediate peer is in the ranges in the observability config, so a client cannot spoof its address.
- **Size-triggered upload.** Local disk is bounded by the size limits, not by an operator remembering to rotate.
- **`/healthz` lives here** as a liveness route next to the logging module ([observability](../../07-infra-ops/observability.md)).

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Error log limit 256,000 bytes and request log limit 1,048,576 bytes; S3 prefix `request_logs`; upload, delete-after-upload and upload-on-shutdown all enabled; IP masks /24 and /64; trusted proxies 10.0.0.0/8, 172.31.0.0/16 and 127.0.0.1/32 ([configuration files](config-files.md)).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- S3 unreachable: files stay on disk until the next upload attempt; the size limit bounds disk use.
- Unhandled exception: logged by the error middleware.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Passwords and tokens must never be written to logs; log helpers are used with explicit fields.
- Stored request logs should be reviewed for sensitive fields and rotated; this is also on the private pre-publication checklist.
- Bucket names and prefixes come from configuration and are not recorded here.

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

2 route registrations. Auth `jwt` means the handler is wrapped in `jwt_required`; the rate-limit column is the limiter name or expression used on the handler. Collections are the collection variables the handler body touches directly.

| Method | Path | Auth | Rate limit | Collections | Defined in |
|---|---|---|---|---|---|
| GET | `/api/fetch-logs` | none | – | – | logs |
| GET | `/healthz` | none | – | – | logs |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** logs survive container replacement because they are uploaded; IP handling is explicit.

**Weaknesses:** the logging module also owns an unrelated hashtag scheduler, which couples two concerns. Request logs can contain request fields, so the log-handling rules in [privacy](../../06-integrations-security/privacy-data-handling.md) matter.

<!-- related:start -->
---
## Related documents

**Integrations and security**
- [Privacy and data handling](../../06-integrations-security/privacy-data-handling.md)
- [Rate limiting and abuse prevention](../../06-integrations-security/rate-limiting-abuse.md)

**Infrastructure and operations**
- [Infrastructure](../../07-infra-ops/infrastructure.md)
- [Observability](../../07-infra-ops/observability.md)

**Code reference**
- [Backend: configuration files and settings loader](config-files.md)
- [Backend: test suite (pytest)](tests.md)
- [Connection map](../connection-map.md)

<!-- related:end -->
