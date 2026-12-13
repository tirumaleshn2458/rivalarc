# 008: A new DM inherited a finished session's category

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 008: A new DM inherited a finished session's category
← [007: Upload jobs stuck in "processing" forever](007-stuck-job-trackers.md)  ·  [009: A retry created duplicate leaderboard snapshots](009-duplicate-leaderboard-snapshots.md) →
<!-- nav:end -->

| | |
|---|---|
| **Category** | State machines · Instagram DM intake |
| **Severity** | Medium: entries filed in the wrong category |
| **Area** | DM entry intake |
| **Status** | Fixed |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Session states**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/008-dm-session-inheritance/ataglanc-1-dark.svg">
  <img alt="Diagram: Collecting → needs_category → Completed → New message inherits old category" src="../../assets/pages/08-incidents/008-dm-session-inheritance/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

A creator who had already completed one submission by DM sent a second message later. The system attached it to their **previous session**, silently filing the new media under the old category and never asking "which category?".

## Impact

A creator's second entry could be filed under the first entry's category without being asked, putting it in the wrong matching pool.

## Symptoms

- No category prompt on a second message.
- A confirmation that looked normal.
- An entry in an unexpected category.

## Root cause

DM intake is a conversation state machine: `collecting` → `needs_category` → `completed`. The lookup for "the creator's current session" returned the most recent session **regardless of state**. Completed sessions were still being treated as open, so new messages inherited their context.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was subtle

Everything *worked*. The entry was accepted and the creator got a confirmation. The only symptom was an entry in the wrong category, which the creator might not notice until matching.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

The entry was accepted and the creator was confirmed, so nothing errored. The wrong category might not be noticed until matching.

## Fix

- A completed submission is **terminal**. Only `collecting` and `needs_category` count as open sessions.
- A new message with no open session starts a **fresh** session, which then prompts for media and category as designed.

## Prevention

- Every state machine in the project lists its terminal states explicitly.
- Tests for **"second conversation after a finished one"** and for sessions that expire mid-conversation.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

Define when a conversation is *over*, or it will never be.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-017: Store webhooks first, process from a claimable queue](../04-decisions/017-store-then-process-webhooks.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Infrastructure and operations**
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)

<!-- related:end -->
