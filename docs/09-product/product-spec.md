# Product spec

<!-- nav:start -->
[Home](../../README.md) › [09 Product](README.md) › Product spec
← [Product evolution](product-evolution.md)  ·  [Roadmap and open problems](roadmap-and-open-problems.md) →
<!-- nav:end -->

## One line

Creators go head to head in categories. Fans decide who wins.

## Core mechanic

The weekly cycle is the main loop. Other [modes](#modes) start a face-off in a different way but share the voting and result steps.

**Weekly submission cycles, blind category matching, real-time fan voting.**
1. **Submit.** During the open window, a creator submits one entry per category (dance, singing, art, meme, edits), from the app, the web wizard (pick an Instagram post), or by DMing the host account.
2. **Match.** When the window closes, entries are paired blind within each category and media type. Nobody chooses their opponent, and nobody is matched against themselves.
3. **Vote.** Each face-off stays live for 7 days. Fans vote in the app, on a native Instagram poll on the @rivalarc carousel, or both. Votes can be switched or withdrawn until the deadline.
4. **Result.** Shortly after the deadline the result is decided from the raw votes. Entrants and voters are notified, stats update, winners can earn ArcCoins, and leaderboards update.

## Modes

| Mode | How it works |
|---|---|
| **Weekly cycle** | One entry per category per cycle, from the app, the web wizard or an Instagram DM. Paired blind when the window closes. |
| **Direct challenge** | A user creates a face-off: **invite** (name up to 20 opponents) or **open challenge** (anyone can answer). Others accept an invite or enter against a named opponent. |
| **Event** | A host creates an event and can add entries (up to 5 each) for people who consented. |
| **Tournament** | Attached to an event: an entry window, then rounds of face-offs until a final. One entry per person; odd entrants get a bye. |
| **Clan** | A group of users with its own banner, members, entries and tournaments. |

Voting works the same in every mode: in the app, on an Instagram poll, or both. See [Features](features.md) for each variant.

## Surfaces

| Surface | For |
|---|---|
| iOS / Android app | browsing face-offs, voting, uploading, profiles, leaderboards, notifications |
| Instagram (@rivalarc) | face-off carousels with polls, results, weekly/overall leaderboard posts, DM entry |
| Web | submission wizard, share pages, marketing |

## Supporting features

The full list is on the [Features](features.md) page.

Profiles and follows, comments, saved face-offs, search (users, hashtags, clans, tournaments, locations), stories (24 h), direct messages (24 h), clans, events and tournaments (multi-round brackets), ArcCoins rewards, reporting and blocking.

## Accounts

Regular accounts (email, Google, Apple) and **creator accounts** (Login with Instagram only, permanently separate; [ADR-008](../04-decisions/008-creator-accounts-separate.md)).

## Rules worth stating

- One entry per creator per category per cycle. The same post can't enter twice.
- Zero votes or a tie is a draw.
- Media is moderated before anything goes public.
- Instagram-voted face-offs can't be voted in the app (the app redirects to the post).

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Lifecycle and numbers (as implemented)

### Face-off lifecycle
```mermaid
%%{init: {"theme":"neutral"}}%%
stateDiagram-v2
  [*] --> processing: upload accepted
  processing --> rejected: moderation says unsafe
  processing --> failed: could not process (retryable)
  processing --> live: safe, face-off created or joined
  live --> completed: win check decides (shortly after end time)
  completed --> hidden: an entrant's account deleted, fewer than two entries remain
  live --> deleted: removed by its owner
```
- **Processing, rejected and failed are separate states** with separate user-facing copy ([user flows](user-flows-and-design.md)).
- **Live to completed** is driven by a scheduled win check at the end time plus a **10-minute delay**, so late votes have settled ([scheduling](../05-systems/scheduling-and-win-check.md)).
- Operator actions in the code documented here: approve, dismiss or flag cycle entries, pair entries into face-offs, retry or cancel publish runs ([admin tooling](../05-systems/admin-tooling.md)).

### Numbers that define the experience
| Rule | Value |
|---|---|
| Standard voting window | 7 days |
| Win-check delay after the end time | 10 minutes |
| Invited opponents on a direct challenge | Up to 20 |
| Weekly board window | Last 7 days of completed face-offs |
| Overall board | Ranked by lifetime votes, capped at rank 500, page size 20 (max 50) |
| Stories and direct messages | 24 hours |
| Minimum age | 13 |
| Username | 7 to 20 characters, lowercase letters, digits, dots, hyphens, underscores |
| Video upload after compression | About 8 MB, at most 720 px wide |
| Instagram carousel video | At most 60 seconds |

### How a winner is decided
1. Votes are counted from the **votes collection**, the source of truth, not from a running counter ([ADR-006](../04-decisions/006-derived-vote-totals.md)).
2. The entry with strictly the most votes wins.
3. **Equal top votes, or no votes at all, is a draw**, and the weekly board lists tied entrants with their shares.
4. Winner and loser statistics are updated, notifications are written with dedupe keys, and leaderboards pick the result up at the next publish ([leaderboard](../05-systems/leaderboard.md), [notifications](../05-systems/notifications.md)).

### Voting rules
- **One vote per voter per face-off**, enforced by a unique index; a vote can be **switched or withdrawn** until the deadline.
- No voting after the end time, when the face-off is not live, or on a missing or disabled entry (the gate runs in the database layer).
- On an Instagram-voted face-off, the app shows a call to action to vote on the post instead of vote buttons.

### Safety rules in the product
- **Nothing is public until moderation passes**, and moderation failure never means approval ([moderation](../05-systems/moderation.md)).
- Reports can be filed on users, face-offs, comments and clans.
- Users can block other users; cycle admins can block or unblock a creator's submissions ([admin tooling](../05-systems/admin-tooling.md)).

### Account lifecycle (user view)
Deactivate (reversible), or delete with a grace period of up to 30 days, after which data is removed and finished face-offs involving the person are anonymised, not erased ([privacy](../06-integrations-security/privacy-data-handling.md)).

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)

**Decisions**
- [ADR-014: Weekly submission cycles with blind category matching](../04-decisions/014-weekly-cycles-blind-matching.md)

**Core systems**
- [Content moderation](../05-systems/moderation.md)
- [Weekly submission cycles and blind matching](../05-systems/submission-cycles.md)
- [Real-time voting](../05-systems/voting.md)
- [Web properties](../05-systems/web-and-marketing.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Product**
- [Features](features.md)
- [Post-mortem](post-mortem.md)
- [Product evolution](product-evolution.md)
- [User flows and design](user-flows-and-design.md)

**Overview**
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
