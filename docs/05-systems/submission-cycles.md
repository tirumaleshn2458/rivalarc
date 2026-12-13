# Weekly submission cycles and blind matching

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Weekly submission cycles and blind matching
← [Real-time voting](voting.md)  ·  [Scheduling and the win check](scheduling-and-win-check.md) →
<!-- nav:end -->

The core mechanic after the pivot ([ADR-014](../04-decisions/014-weekly-cycles-blind-matching.md)): **weekly submission cycles, blind category matching, real-time fan voting.**

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-mongo-dark.svg">
  <img alt="Built with Instagram, MongoDB" src="../../assets/stacks/instagram-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Categories (config-driven)

| Key | Media allowed |
|---|---|
| dance | video |
| singing | video |
| art | image |
| meme | image or video |
| edits | video |

Categories, display labels, image assets and the submission mode live in a JSON config. The matching engine re-validates media type against the category at match time.

## The window

```mermaid
%%{init: {"theme":"neutral"}}%%
stateDiagram-v2
  [*] --> entries_open: rollover at deadline
  entries_open --> processing: deadline + processing delay
  processing --> entries_open: next rollover
  entries_open --> disabled: cycle disabled in config
```
- Windows are anchored to **Sunday 00:00 UTC** on a 7-day cadence.
- An admin can set a **one-shot next deadline** (minimum 3 days out). The next rollover consumes it and clears it in the same write, and every later window carries the cadence forward from that new anchor. In other words, an override re-anchors the clock once instead of persisting.
- In deadline-chain mode, the next rollover schedule is armed **before** the new deadline is published. A failure there can never leave a visible deadline with no rollover behind it.
- The window document is written to MongoDB (authoritative), then best-effort pushed as JSON to the static web frontend.

## Submission rules (enforced by unique partial indexes)

- One Instagram post can enter at most once, ever.
- One **open** entry per creator per category.
- Optionally, one entry per creator per cycle.
- Entries are `replaceable: false` and reviewed automatically by default; admins can approve, dismiss, or flag a category mismatch.

## Matching algorithm

```text
recover claims stuck in "matching" for more than 30 min → unprocessed
eligible = unprocessed entries, oldest first (limit 500)
drop invalid entries (bad media type, missing media, owner unlinked or inactive)
group by (category, media_type)
for each group:
    shuffle
    while entries remain:
        a = pop()
        b = first remaining entry from a different user   # never match yourself
        if none: leave a unprocessed (carries to the next cycle); continue
        attempt_id = "cycle:" + sort(a.id, b.id)          # deterministic
        claim a, then b: conditional unprocessed → matching
            (if b fails, release a)
        re-check both owners are still eligible            # closes unlink/delete races
        insert face-off with create_attempt_id = attempt_id
            (unique index → a retry returns the existing face-off)
        schedule win-check at end_time + 10 min
        mark a, b processed (faceoff_id set)
    a failure in one pair releases that pair only
```

**Why this design.**
- *Blind and random within a category* removes the coordination problem of direct challenges.
- *Two-phase claim plus deterministic attempt id* makes a crashed or retried run safe: the same pair can never produce two face-offs.
- *Eligibility re-checked at match time* handles a creator who unlinks Instagram or deletes their account between submitting and matching.
- *Leftovers carry over* rather than being dropped.

Each run returns a summary (`eligible, claimed, created, failed, leftovers, invalid, stale_recovered`) and schedules the leaderboard publish.

## Resulting face-off

Duo face-off, `creator_username: rivalarc`, the category as `featured_hashtag`, `stream: instagram` with per-entry media links, a 7-day voting window, and `status: live`. The entries' Instagram CDN URLs are short-lived signed URLs, so media endpoints can refresh them on demand.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Failure modes

| Failure | What happens | Why it is safe |
|---|---|---|
| A matching run crashes mid-way | Entries stuck in `matching` for more than 30 minutes are returned to `unprocessed` at the start of the next run | A claim is time-limited, so entries can't be lost |
| The same pair is matched twice (retry or overlap) | The deterministic attempt id and unique index return the existing face-off | Two-phase claim plus an idempotent create |
| Claiming the second entry fails | The first entry is released | No half-claimed pair |
| A creator unlinks Instagram or deletes their account between submitting and matching | Eligibility is re-checked at match time and the entry is dropped | The check is at the moment of use, not only at submission |
| Odd number of entries in a group, or only one creator | The leftover stays unprocessed and carries to the next cycle | Entries are never dropped silently |
| A failure in one pair | Only that pair is released | One bad pair can't stop the rest |
| Same post submitted again | Refused by a unique partial index | Enforced by the database |

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and known gaps

- A run processes **at most 500 eligible entries**, oldest first; a larger backlog drains over later runs.
- Matching is **random within a category**, so quality of pairing is not controlled; this is a deliberate choice ([ADR-014](../04-decisions/014-weekly-cycles-blind-matching.md)).
- Instagram media links used for the face-off are signed and short-lived, so media is archived ([DM intake](dm-entry-intake.md), [Meta integration](../06-integrations-security/meta-instagram-integration.md)).
- No ranking or skill-based pairing exists.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Sequence diagrams](../01-architecture/sequence-diagrams.md)
- [System design](../01-architecture/system-design.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-005: One-shot EventBridge schedules per face-off](../04-decisions/005-eventbridge-one-shot-schedules.md)
- [ADR-014: Weekly submission cycles with blind category matching](../04-decisions/014-weekly-cycles-blind-matching.md)

**Core systems**
- [Admin tooling](admin-tooling.md)
- [Instagram DM entry intake](dm-entry-intake.md)
- [Media pipeline: upload → compress → moderate → serve](media-pipeline.md)
- [Content moderation](moderation.md)
- [Scheduling and the win check](scheduling-and-win-check.md)
- [Tournaments](tournaments.md)
- [Web properties](web-and-marketing.md)

**Product**
- [Features](../09-product/features.md)
- [Product evolution](../09-product/product-evolution.md)
- [Product spec](../09-product/product-spec.md)

**Code reference**
- [Backend: cycle submission package (weekly entries)](../10-code/backend/cycle-submission-package.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../10-code/lambdas/tournament-handle.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)
- [Route logic: weekly cycle submission and review](../10-code/routes/cycle-submission-and-review.md)
- [Web: Instagram submission wizard (ig-submit)](../10-code/web/submission-wizard.md)

**Overview**
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
