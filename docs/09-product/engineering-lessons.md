# Engineering lessons

<!-- nav:start -->
[Home](../../README.md) › [09 Product](README.md) › Engineering lessons
[Post-mortem](post-mortem.md) →
<!-- nav:end -->

Technical lessons only; product lessons live in the [post-mortem](post-mortem.md). Each lesson names the evidence in this repository so it can be checked.

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Lessons to evidence**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/09-product/engineering-lessons/ataglanc-1-dark.svg">
  <img alt="Diagram: Sixteen lessons → Incidents 001 to 010 → ADRs → System docs" src="../../assets/pages/09-product/engineering-lessons/ataglanc-1-light.svg" width="100%">
</picture>

## 1. Enforce invariants in the database, not just in code

**What happened.** "Check, then insert" let a double-tap create two votes ([incident 003](../08-incidents/003-duplicate-vote-race.md)). A unique compound index made the violation impossible.
**Rule.** If a rule must never break, encode it where it cannot be raced: unique and partial indexes, guarded updates. The codebase carries **74 index declarations** (47 unique) for this reason.

## 2. Derive totals, don't accumulate them

**What happened.** `$inc` counters drifted under retries, switches and concurrent writes ([incident 002](../08-incidents/002-stale-count-overwrite.md), [ADR-006](../04-decisions/006-derived-vote-totals.md)).
**Rule.** Store the records as truth; make every counter rebuildable from them, and recount from source before a decision that matters.

## <img src="../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> 3. Never use user input as a key path; use immutable ids

**What happened.** A dot in a username rewrote the document structure ([incident 001](../08-incidents/001-dotted-usernames.md)). Usernames as references also made renames risky across the schema.
**Rule.** Reference by immutable id from day one. Treat anything a user can type as hostile to your path syntax.

## <img src="../../assets/icons/book-open.svg" width="22" height="22" align="top"> 4. Every async job needs an idempotency key and a terminal state on every path

**What happened.** An unexpected exception left a tracker in `processing` forever ([incident 007](../08-incidents/007-stuck-job-trackers.md)).
**Rule.** Wrap handlers so every exit writes a final status. Make re-invocation return the recorded outcome. Pair with a cleanup job for work that died before a tracker existed.

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> 5. Safety checks need three outcomes

**What happened.** "Couldn't evaluate" was read as "safe" ([incident 006](../08-incidents/006-moderation-fail-open.md), [ADR-011](../04-decisions/011-fail-closed-moderation.md)).
**Rule.** Return *safe*, *unsafe* and *error*. Decide what "I don't know" does before writing the happy path.

## 6. Primary write first; side effects best-effort and resumable

**What happened.** A failed GitHub push caused a retry that duplicated a snapshot ([incident 009](../08-incidents/009-duplicate-leaderboard-snapshots.md)). A crash between commit and notify lost results ([incident 010](../08-incidents/010-lost-result-notifications.md)).
**Rule.** Order work by importance, decide which failures may cancel a job, and give every owed side effect a durable record (outbox) so it can be resumed.

## 7. Treat external platforms as unreliable and irreversible

**What happened.** Instagram posts are public and permanent, and responses can be lost after success.
**Rule.** Make long workflows leased and resumable, recover state by *querying* the platform instead of retrying blindly, and store webhooks before processing ([ADR-016](../04-decisions/016-resumable-publish-state-machine.md), [ADR-017](../04-decisions/017-store-then-process-webhooks.md)).

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> 8. Validate configuration at startup, and log its *validity*

**What happened.** A wrong-length app id surfaced as an opaque failure at Meta ([incident 005](../08-incidents/005-instagram-app-id-config.md)).
**Rule.** Fail fast with an error that names the setting. Log whether each value is present and well-formed, never the value.

## <img src="../../assets/icons/book-open.svg" width="22" height="22" align="top"> 9. State machines need explicit terminal states

**What happened.** A finished DM session was still "open" and swallowed the next conversation ([incident 008](../08-incidents/008-dm-session-inheritance.md)).
**Rule.** List terminal states, and test "the second conversation after a finished one".

## 10. Measure on your slowest device

**What happened.** A ~750 ms freeze was invisible on fast hardware ([incident 004](../08-incidents/004-faceoff-viewer-freeze.md)).
**Rule.** Budget the first frame; mount heavy children after the transition.

## 11. Early-exit on "already done" is where retries die

Idempotent handlers must distinguish *the decision is made* from *everything that follows from it is done* ([incident 010](../08-incidents/010-lost-result-notifications.md)).

## 12. Choose hosting before going deep on one provider's primitives

Portability is cheapest at the start ([ADR-013](../04-decisions/013-oracle-cloud-migration-on-hold.md)).

## <img src="../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> 13. Request only the permissions you can justify

Platform approval covers what you asked for, not what you hoped to build ([ADR-009](../04-decisions/009-minimal-instagram-scopes.md)).

## 14. Automate the gates you already run by hand

No hosted CI and no repository-wide secret scanner meant a guard written for one place never protected the others. A scanner in CI is cheap, runs everywhere, and enforces the rule uniformly (see [CI/CD](../07-infra-ops/ci-cd.md)).

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> 15. Name regression tests after the bug

With **318 test functions**, the suite functions as the project's memory: each past failure stays checked ([testing strategy](../07-infra-ops/testing-strategy.md)).

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> 16. Write down the weaknesses

Usernames as keys, mobile refresh tokens in AsyncStorage, security headers not wired, no data-deletion callback found. Listing them in the [roadmap](roadmap-and-open-problems.md) is part of engineering them, and part of why the rest of this documentation can be trusted.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System design](../01-architecture/system-design.md)

**Decisions**
- [ADR-006: Vote totals are derived, never incremented](../04-decisions/006-derived-vote-totals.md)

**Core systems**
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)

**Infrastructure and operations**
- [CI/CD](../07-infra-ops/ci-cd.md)
- [Observability](../07-infra-ops/observability.md)
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Incidents**
- [001: Dotted usernames corrupted face-off documents](../08-incidents/001-dotted-usernames.md)
- [002: Vote counts overwritten from a stale copy](../08-incidents/002-stale-count-overwrite.md)
- [003: Duplicate votes under concurrent requests](../08-incidents/003-duplicate-vote-race.md)
- [004: ~750 ms UI freeze opening the face-off viewer](../08-incidents/004-faceoff-viewer-freeze.md)
- [005: Wrong-length Instagram app id broke OAuth](../08-incidents/005-instagram-app-id-config.md)
- [006: Undecodable videos passed moderation (fail-open)](../08-incidents/006-moderation-fail-open.md)
- [007: Upload jobs stuck in "processing" forever](../08-incidents/007-stuck-job-trackers.md)
- [008: A new DM inherited a finished session's category](../08-incidents/008-dm-session-inheritance.md)
- [009: A retry created duplicate leaderboard snapshots](../08-incidents/009-duplicate-leaderboard-snapshots.md)
- [010: Results decided but never notified](../08-incidents/010-lost-result-notifications.md)

**Product**
- [Post-mortem](post-mortem.md)
- [Roadmap and open problems](roadmap-and-open-problems.md)

**Overview**
- [Engineering by the numbers](../00-overview/engineering-by-the-numbers.md)
- [Skills demonstrated](../00-overview/skills-demonstrated.md)

<!-- related:end -->
