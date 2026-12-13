# 007: Upload jobs stuck in "processing" forever

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 007: Upload jobs stuck in "processing" forever
← [006: Undecodable videos passed moderation (fail-open)](006-moderation-fail-open.md)  ·  [008: A new DM inherited a finished session's category](008-dm-session-inheritance.md) →
<!-- nav:end -->

| | |
|---|---|
| **Category** | Async reliability |
| **Severity** | Medium: broken user experience, no data loss |
| **Area** | Media Lambda, mobile polling |
| **Status** | Fixed |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Cause and fix**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/007-stuck-job-trackers/ataglanc-1-dark.svg">
  <img alt="Diagram: Media job starts, tracker says processing → Unexpected exception exits early → Tracker never updated, app spin" src="../../assets/pages/08-incidents/007-stuck-job-trackers/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

Some uploads left the app's spinner running indefinitely. The media job had died, but the tracker record the client was polling still said `processing`.

## Impact

Creators saw an upload spinner that never resolved and could not tell whether to retry.

## Symptoms

- A job tracker stuck at `processing`.
- The client polling a record that never changed.
- No terminal status for the attempt.

## Root cause

The media Lambda updated its job tracker at the **end** of successful runs and in a few explicit failure branches. An *unexpected* exception (a library error, an out-of-memory kill path, an unhandled edge case) left the function before any tracker update. Nothing was left to ever move the state forward.

The client was doing the right thing: polling a record that would never change.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

The client behaved correctly, and the successful and explicitly failed paths all updated the tracker. Only unexpected exits skipped the update, so the failure needed an unusual exception to appear.

## Fix

1. A **top-level `try/except`** wraps the handler. Every exit, success or failure, goes through `success_status` or `failed_status`, which always update the tracker.
2. Trackers are **sticky once terminal**: re-invocation (Lambda retries, duplicate events) returns the recorded outcome instead of reprocessing.
3. The **attempt cleanup Lambda** handles attempts abandoned before a tracker could be written.

## Prevention

- Rule: **any asynchronous job a client waits on must reach a terminal state on every code path**, including the ones you did not anticipate.
- Failure-path tests that raise from inside each pipeline stage and assert the tracker ends in `failed`.
- Client-side timeouts as a second line of defence.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

Success paths get tested. The bug lives in the exit you forgot you had.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)

**Infrastructure and operations**
- [Observability](../07-infra-ops/observability.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)
- [Lambda: face-off attempt cleanup](../10-code/lambdas/faceoff-attempt-cleanup.md)

<!-- related:end -->
