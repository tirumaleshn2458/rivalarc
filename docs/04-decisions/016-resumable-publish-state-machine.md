# ADR-016: Instagram publishing as a leased, resumable state machine

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-016: Instagram publishing as a leased, resumable state machine
← [ADR-015: Poll for live counts instead of WebSockets](015-polling-over-websockets.md)  ·  [ADR-017: Store webhooks first, process from a claimable queue](017-store-then-process-webhooks.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Instagram publishing

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Publish steps**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/016-resumable-publish-state-machine/ataglanc-1-dark.svg">
  <img alt="Diagram: creator_accounts → Links → Download → Render" src="../../assets/pages/04-decisions/016-resumable-publish-state-machine/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Publishing one face-off carousel is a long, multi-service workflow:

1. download source media,
2. render slides (Chromium for images, FFmpeg for video),
3. upload to S3,
4. create a **child container** per slide on Instagram,
5. **wait** for Meta to process each (up to ~150 s per container),
6. create the **carousel container** (with a poll),
7. publish,
8. verify and record,
9. notify.

That can exceed a single Lambda invocation, and **an HTTP response lost after a successful publish must not cause a second post**. Instagram posts are public and effectively irreversible.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

Each `ig_faceoffs` row is a **state machine** with persisted steps:

```text
creator_accounts → links → download → render → upload
   → create_container → publish → app_record → notify
```

### Ownership and leases
- A run owns a **`run_id`** and a **10-minute lease**.
- Every save is **conditional on ownership**; losing the lease **aborts** the run.
- **One active run per account** (unique partial index).

### Time guards
- No step starts with under **45 s** left (**75 s** before publish).
- Container wait budget **150 s**.

### Uncertainty handling
- Surviving child containers are **reused** on resume.
- After an **uncertain publish** (timeout, dropped response), the run waits **120 s** and then **recovers the media id by listing recent posts** instead of publishing again.
- Add-ons like polls are **write-once**, so they're verified afterwards with a poll check.

### Budgeting
Hourly API usage per account is tracked **by lane** so bursts cannot exhaust Meta's rate limits.

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Alternatives rejected

- **Retry the whole publish:** risks double posts.
- **Single long function:** hits the time ceiling.
- **Step Functions:** viable, but adds a second orchestration surface for one workflow.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Safe under timeouts, retries, crashes and concurrent invocations.
- Every failure leaves an inspectable state, not a mystery.

**Negative**
- Considerably more code than "call publish": it is the most intricate workflow in the system.

## Options considered

| Option | For | Against |
|---|---|---|
| One long function with retries | Simple to write | Exceeds one invocation; a retry can double-post |
| Orchestration service | Built-in state handling | Extra infrastructure and cost for one workflow |
| **Persisted state machine in the database, driven by a lease** | No new infrastructure; inspectable; resumable | Must be written carefully (ownership checks on every save) |

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why each rule exists

| Rule | Failure it prevents |
|---|---|
| Lease with a run id | Two invocations working on the same post at once |
| Conditional save on ownership | A slow, superseded run overwriting a newer run's state |
| Unique partial index, one active run per account | Parallel publishing to one account blowing through quotas |
| Minimum time remaining per step | Starting a step that the function can't finish, leaving it half-done |
| Reuse surviving child containers | Re-creating media Meta has already processed |
| Wait, then look up recent posts after an uncertain publish | The one failure that is public and permanent: a duplicate post |
| Persist step, error code and timestamps | Not knowing where a stuck run stopped |
| Failure with a machine code and a retryable flag | Retrying errors that can never succeed |

## Revisit when

Several host accounts or much higher publishing volume make per-account serialisation a bottleneck; the state model would carry over to a queue-driven worker.

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Related

[rendering pipeline](../05-systems/rendering-pipeline.md) · [Meta integration](../06-integrations-security/meta-instagram-integration.md) · [incident 007](../08-incidents/007-stuck-job-trackers.md)

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](003-lambda-for-async-work.md)
- [ADR-010: A separate Facebook Login path for publishing with polls](010-two-meta-auth-paths.md)
- [ADR-017: Store webhooks first, process from a claimable queue](017-store-then-process-webhooks.md)

**Core systems**
- [Leaderboards](../05-systems/leaderboard.md)
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Carousel rendering pipeline](../05-systems/rendering-pipeline.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Incidents**
- [009: A retry created duplicate leaderboard snapshots](../08-incidents/009-duplicate-leaderboard-snapshots.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../10-code/lambdas/tournament-handle.md)

<!-- related:end -->
