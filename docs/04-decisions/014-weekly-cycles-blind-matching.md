# ADR-014: Weekly submission cycles with blind category matching

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-014: Weekly submission cycles with blind category matching
← [ADR-013: Oracle Cloud migration started, then put on hold](013-oracle-cloud-migration-on-hold.md)  ·  [ADR-015: Poll for live counts instead of WebSockets](015-polling-over-websockets.md) →
<!-- nav:end -->

**Status:** Accepted (pivot from direct challenges) · **Area:** Product mechanic, matching engine

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Weekly cycle**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/014-weekly-cycles-blind-matching/ataglanc-1-dark.svg">
  <img alt="Diagram: Open window: submit one entry per category → Window closes → Blind match within category and media type → Face" src="../../assets/pages/04-decisions/014-weekly-cycles-blind-matching/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

The original mechanic was **direct challenges**: a creator picks an opponent or invites one. It needed two motivated creators to coordinate with each other, which rarely happened. Most challenges never found an opponent.

## Options

| Option | For | Against |
|---|---|---|
| **Keep direct challenges** | Rivalry is personal | Coordination cost; empty feeds |
| **Matchmaking queue** (match on arrival) | Fast | Needs constant supply; unpredictable timing; no shared moment |
| **Weekly cycles + blind matching** | One action for the creator; predictable rhythm; shared deadline creates a moment | Needs enough supply per category per week |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

**Weekly submission cycles.** Creators submit one entry per category during an open window. When it closes, the engine pairs entries **blind**, randomly within `(category, media_type)` and **never against yourself**. Fans then vote in real time for 7 days.

Categories: **dance, singing, edits** (video), **art** (image), **meme** (any media).

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Implementation highlights

- **Anchoring**: windows are anchored to Sunday UTC on a 7-day cadence. An admin can set a **one-shot next deadline** (minimum 3 days ahead) that re-anchors the cadence.
- **Grouping and shuffle** within category and media type; a user is never paired with themselves.
- **Two-phase claims**: pairs are claimed atomically, then finalised, so concurrent runs can't pair the same entry twice.
- **Deterministic attempt ids**: re-running produces the same ids, making retries idempotent.
- **Stale-claim recovery**: claims older than **30 minutes** are released.
- **Odd entries carry over** to the next cycle instead of being dropped.
- A processing delay after the deadline lets in-flight submissions finish.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- Removes the coordination problem on the creator side.
- Creates a weekly rhythm that content (carousels, leaderboards) can hang from.

**Negative**
- Still depends on enough supply per category per week; sparse categories produce carry-overs and long waits.
- Blind matching can pair mismatched skill levels.

## Revisit when

Demand justifies choosing opponents (skill or audience-based pairing), or cycles need to be shorter than a week. Matching is isolated enough ([submission cycles](../05-systems/submission-cycles.md)) that the pairing rule can change without touching voting or results.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-005: One-shot EventBridge schedules per face-off](005-eventbridge-one-shot-schedules.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Weekly submission cycles and blind matching](../05-systems/submission-cycles.md)
- [Tournaments](../05-systems/tournaments.md)

**Product**
- [Features](../09-product/features.md)
- [Post-mortem](../09-product/post-mortem.md)
- [Product evolution](../09-product/product-evolution.md)
- [Product spec](../09-product/product-spec.md)

**Code reference**
- [Backend: cycle submission package (weekly entries)](../10-code/backend/cycle-submission-package.md)
- [Backend: competition events and tournaments](../10-code/backend/events.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../10-code/lambdas/tournament-handle.md)

**Overview**
- [Changelog](../../CHANGELOG.md)
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
