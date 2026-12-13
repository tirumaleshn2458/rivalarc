# 009: A retry created duplicate leaderboard snapshots

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 009: A retry created duplicate leaderboard snapshots
← [008: A new DM inherited a finished session's category](008-dm-session-inheritance.md)  ·  [010: Results decided but never notified](010-lost-result-notifications.md) →
<!-- nav:end -->

| | |
|---|---|
| **Category** | Idempotency · side effects |
| **Severity** | Medium: latent; would have produced duplicate snapshots |
| **Area** | Leaderboard publishing |
| **Status** | Partly fixed (see "What the fix does not do") |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Publish order**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/009-duplicate-leaderboard-snapshots/ataglanc-1-dark.svg">
  <img alt="Diagram: Build boards → Save snapshots to MongoDB → Push JSON to GitHub, best-effort → Queue Instagram posts, best-effo" src="../../assets/pages/08-incidents/009-duplicate-leaderboard-snapshots/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

Publishing a leaderboard did two things: write a snapshot to MongoDB, then push JSON to GitHub (and post to Instagram). Found in code review: when the GitHub push partially failed, the exception propagated out of the whole publish, and any retry would then **write the snapshot again**, because the snapshot had no idempotency key.

## Impact

Had it occurred, two snapshots for one cycle would make the "previous snapshot" used for rank-change arrows the duplicate of the current one, so trends would show no movement or the wrong movement. Rank-change arrows are computed from the previous snapshot, which is why duplicates matter.

## Symptoms

No production symptom was recorded. If it occurred, there would be two snapshots for one cycle and rank-change arrows computed against the duplicate.

## Root cause

Primary and secondary side effects were chained as one unit of failure. A failure in a nice-to-have output (GitHub) caused retry of a must-have output (the snapshot) that had already succeeded, and the snapshot write wasn't idempotent.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

It needs a partial failure in the secondary publish step followed by a retry, a sequence that normal runs never take.

## Fix

1. **Secondary outputs became best-effort.** A GitHub push failure is caught, logged and **reported in the run summary**; it no longer raises out of the publish, so the run is not retried because of it.
2. **The primary write stays first.** The snapshot goes to MongoDB before anything else, because the app reads it and it must not depend on the GitHub push.
3. Instagram publishing is queued **asynchronously** after the snapshot exists, so a failure there can't roll back or duplicate the main publication either.

### What the fix does not do
The snapshot insert itself still has **no idempotency key**. The fix removes the main reason a run would be retried; it doesn't make a deliberate second invocation harmless. Adding a unique key per cycle is listed as follow-up work ([roadmap](../09-product/roadmap-and-open-problems.md)).

## Prevention

- Order work as **primary write → best-effort side effects**.
- Anything that can be retried should have an idempotency key or a natural unique constraint. This one still doesn't, which is why the gap is recorded.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

Decide which failures are allowed to cancel the job, and which should only be reported.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-016: Instagram publishing as a leased, resumable state machine](../04-decisions/016-resumable-publish-state-machine.md)

**Core systems**
- [Leaderboards](../05-systems/leaderboard.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)

<!-- related:end -->
