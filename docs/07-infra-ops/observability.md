# Observability

<!-- nav:start -->
[Home](../../README.md) › [07 Infrastructure and operations](README.md) › Observability
← [Infrastructure](infrastructure.md)  ·  [Scaling and cost](scaling-and-cost.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/s3-lambda-instagram-mongo-docker-dark.svg">
  <img alt="Built with Amazon S3, AWS Lambda, Instagram, MongoDB, Docker" src="../../assets/stacks/s3-lambda-instagram-mongo-docker-light.svg" width="100%">
</picture>
</a>

## Logging

| Source | Format | Destination |
|---|---|---|
| API requests | structured request log (method, path, status, latency, masked IP, UA) | local file → rotated → **S3** |
| API errors | sanitised messages + tracebacks | local file → rotated → **S3** |
| gunicorn and the app's own log output | stdout and stderr (the start command sets no access-log flag) | Docker json-file (10 MB × 3) |
| Lambdas | the account-operations and win-check functions write `log_struct(level, action=..., ...)` JSON lines with idempotency labels (`processed`, `already_completed`, `transition_guard`); the other functions log with plain messages | CloudWatch |

**Rotation triggers:** size threshold (1 MB requests / 256 KB errors), daily, and **on shutdown**, so no tail is lost on redeploy. Uploads run off the request thread.

**Privacy in logs:** IPs are masked to /24 (IPv4) and /64 (IPv6). In the Instagram package, request diagnostics show token-, secret-, authorization- and proof-named fields as `[redacted]`, and a Meta error message that contains a credential marker is replaced by a fixed placeholder. Payloads from invalid-signature webhooks are not retained. **Gap:** the request log records path, query and body fields as text without filtering by field name, so a sensitive field would be stored as sent; a field-name denylist is the first fix.

## Health

| Endpoint | Meaning |
|---|---|
| `/health` | process alive; no dependency calls (MongoDB connects lazily, so this works during a DNS/database outage) |
| Startup diagnostics | environment and Instagram config checks logged at boot (presence and shape, never values) |

## Instagram pipeline ops

- **Alerts collection** with one open alert per `(account, code, target)`. Alerts dedupe until resolved from the console.
- **Per-account health and token checks**, an **admin action log**, and **API usage per lane per hour**.
- Optional CloudWatch metrics and an SNS alarm for DM intake.
- Every publish run persists its current step, artifacts and error, so a stuck run can be inspected and retried.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Debugging in production (how it was actually done)

1. Find the request in the S3 request logs (by path and time) and the matching error entry.
2. For async work, look up the job tracker / `ig_faceoffs` row: its `step`, `error` and `steps.*` timestamps show where it stopped.
3. Lambda: CloudWatch structured lines filtered by `action=` and `faceoff_id=`.
4. Re-run safely, since operations are idempotent (win check, cycle processing, publish retry, webhook replay).

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Gaps

No centralised metrics/APM (latency percentiles, error-rate dashboards), and no uptime alerting on the API host. The request log has no field-name redaction (see above). These would be the first additions. Operators read the logs from the files in object storage; the analytics pipeline that once summarised them is outside this documentation's scope ([analytics](../05-systems/analytics.md)).

## <img src="../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Request logging in detail

### What one log entry contains
Each request produces **one structured JSON line**, built from two halves joined by a request id:
- **Request half:** a unique id (timestamp, random bytes and a UUID, so ids sort by time and never collide), session id, username (or a logged-out marker), device id, verified flag, method, path, query and scalar parameters, **masked client address**, user agent, timestamp, and whether a bearer token was present. **The token itself is never logged**, only its presence.
- **Response half:** timestamp, status code, **latency in milliseconds** (measured with a monotonic clock), the response's status, message and reason fields, and the **names of the keys** in the response body.
Because the request id ties the halves together, "which user hit which endpoint, how long it took, and what the API said" is answerable from one line.

### Address masking
The client address is resolved through the **trusted proxy list** ([rate limiting](../06-integrations-security/rate-limiting-abuse.md)), then masked before logging: IPv4 has its **last octet zeroed**, IPv6 is reduced to a **/64** network. Addresses that can't be parsed become "unknown". Raw addresses never reach the log file.

### Write path
- Lines are appended by a **worker thread** (`asyncio.to_thread`) so file I/O never blocks the event loop.
- A size check runs after writes; if the file passes the threshold, a **background thread** rotates it and uploads it to object storage, guarded by a lock and a flag so only **one upload runs at a time**.
- Rotation also runs **daily** and **on shutdown**. Uploaded files are optionally deleted locally, and there is an optional **minimum interval** between uploads.
- If the log directory or storage isn't available, logging **falls back to standard output** instead of failing the request.

### Error handling at the edge
- A top-level middleware catches **any unhandled exception**, logs it with its traceback, and returns a **generic 500 JSON body**. Internals never reach clients.
- HTTP exceptions pass through a handler that preserves status codes and logs them consistently.

### Configuration, not constants
Log sizes, upload prefix, upload on or off, delete-after-upload, upload-on-shutdown, minimum upload interval, trusted proxy ranges and the address-mask prefixes all come from one observability config file, so behaviour differs per environment without code changes.

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Health endpoints

| Path | Where | Meaning |
|---|---|---|
| `/health` | Main app | Process is alive. No dependency calls |
| `/healthz` | Request-logging module | Liveness |
The periodic health probe is process-only, and liveness deliberately doesn't touch MongoDB ([deployment](deployment.md)). A contract test asserts that the health route exists, so a refactor can't silently remove what the deploy relies on ([testing](testing-strategy.md)).

## Where signals live (summary)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/07-infra-ops/observability/wheresig-1-dark.svg">
  <img alt="Diagram: API requests → Request log file → Object storage → Log readers: manual and offline analysis" src="../../assets/pages/07-infra-ops/observability/wheresig-1-light.svg" width="100%">
</picture>
- The request logs in object storage are the raw material for any usage analysis, so observability and product analytics share one source ([analytics](../05-systems/analytics.md)).
- The account-operations and win-check Lambdas emit **single-line JSON** with an action name, identifiers and an **idempotency outcome label** such as processed, already completed or blocked by a transition guard, so a repeated invocation is visibly a no-op.
- Publishing runs and webhook handling persist **step, error and timestamps in the database**, so state is inspectable without log access ([ADR-016](../04-decisions/016-resumable-publish-state-machine.md)).

## What this setup is good and bad at

| Good | Not yet good |
|---|---|
| Reconstructing exactly what one user did, in order | Real-time alerting on error-rate or latency |
| Auditing async work by its persisted step | Percentile latency dashboards |
| Safe retries, because outcomes are labelled | Distributed tracing across the API and Lambdas |
| Cheap: logs are files and object storage | Uptime paging for the API host |
Closing those gaps is listed in the [roadmap](../09-product/roadmap-and-open-problems.md).

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-017: Store webhooks first, process from a claimable queue](../04-decisions/017-store-then-process-webhooks.md)

**Core systems**
- [Admin tooling](../05-systems/admin-tooling.md)
- [Analytics and usage data](../05-systems/analytics.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)

**Infrastructure and operations**
- [Deployment and rollback](deployment.md)
- [Infrastructure](infrastructure.md)
- [Scaling and cost](scaling-and-cost.md)

**Incidents**
- [007: Upload jobs stuck in "processing" forever](../08-incidents/007-stuck-job-trackers.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../10-code/backend/app-bootstrap.md)
- [Backend: request logging, error logs and client IP handling](../10-code/backend/tracker-and-logs.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../10-code/deploy/docker-and-deploy.md)
- [Mobile project: engineering tooling and generated audit documents](../10-code/mobile/engineering-tooling-and-audits.md)

<!-- related:end -->
