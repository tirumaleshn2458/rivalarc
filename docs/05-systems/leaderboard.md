# Leaderboards

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Leaderboards
← [Tournaments](tournaments.md)  ·  [Media pipeline: upload → compress → moderate → serve](media-pipeline.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-mongo-lambda-github-dark.svg">
  <img alt="Built with Instagram, MongoDB, AWS Lambda, GitHub" src="../../assets/stacks/instagram-mongo-lambda-github-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

Leaderboards turn thousands of individual face-offs into a few lists people care about: **who won this week**, **who is ranked overall**, and **which categories are active**. They appear in the app, on the public Winners page, and as posts on the host Instagram account. They are **computed offline, stored as immutable snapshots, and served from memory**, so reads are cheap and a bad run never corrupts what users see.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/leaderboard/purpose-1-dark.svg">
  <img alt="Diagram: Completed face-offs → Build weekly board → Users: votes, wins → Build overall rankings" src="../../assets/pages/05-systems/leaderboard/purpose-1-light.svg" width="100%">
</picture>

## Where it runs

The computation lives in the **tournament Lambda** (`publish-leaderboard` action), triggered by a schedule that is itself stored in configuration, so the publish time can be changed without a deploy ([scheduling](scheduling-and-win-check.md)). The API only **reads** snapshots.

## The weekly board

**Input:** face-offs that **completed** within the last 7 days (`win_check_completed_at`) and carry a **featured hashtag**, which is the category.

For each face-off the builder applies strict validity rules and **logs the reason for every skip** instead of guessing:

| Skip reason | Meaning |
|---|---|
| Not categorised | No category hashtag, or fewer than two entries |
| Malformed votes | A vote count is missing, negative or not a number: the face-off is excluded entirely |
| Zero total votes | Nothing to rank |
| No single winner or tie | The recorded winners don't match the vote leaders |

### Deciding the outcome
The winner is read from the face-off's recorded result, then **cross-checked against the votes**:
- **Single winner:** exactly one valid winner. The runner-up is the entry with the most votes among the others.
- **Tie:** two or more recorded winners **and** they are exactly the entries sharing the highest vote count. Everyone tied is listed with votes and share.
- Anything inconsistent is skipped, so a corrupted result can't produce a wrong headline.

### Entry fields
Category, face-off id, hashtag, winner, winner votes and **share percentage**, opponent and their votes and share, total votes, the winner's Instagram link, a cover picture, and tie details. Shares are rounded to one decimal.

### Order
Sorted by **total votes, then winner share**, highest first, so the most contested, most-watched wins lead.

## The overall rankings

**Input:** users who have been in at least one decided face-off, ordered by lifetime **total votes**.

- Malformed rows (missing username, votes, face-off count or win count) are **skipped and logged**, not guessed at.
- **Ranking with ties.** People with equal votes **share a rank**, and the next rank skips accordingly (standard competition ranking).
- **Rank cap of 500.** Once the cap is reached, everyone tied at or beyond it shares rank 500, and the list stops. This bounds the payload and avoids ranking a long tail of one-vote users.
- **Trend arrows.** Each user's rank is compared with their rank in the **previous overall snapshot**: up, down, same, or none for a new entry. That is why a duplicated snapshot would corrupt the arrows ([incident 009](../08-incidents/009-duplicate-leaderboard-snapshots.md)).

## Categories

The category list is **derived from the weekly entries**, one per distinct category, with its hashtag, so the app's filter never shows an empty category.

## Snapshots

Each publish inserts one document per non-empty board (`weekly`, `overall`, `categories`) with a **snapshot id, generated time and entry count**. A compound index on (board, generated time descending) makes "latest snapshot of a board" a single indexed lookup. Empty boards are skipped. Snapshots are **never edited**, only superseded, which gives a history and makes rollback trivial.

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Serving in the API

On startup and after each scheduled refresh, each worker loads the **latest snapshot of each board** into **process memory** ([caching](caching.md)):
- Entries pass through mappers that shape them for the app; **malformed entries are skipped**, and duplicates are removed by key.
- A **refresh lock** ensures the startup warm-up and the scheduled job never overlap, and a call during a refresh does nothing.
- If a board's read **fails, the previously loaded data stays**, so a database blip doesn't blank the leaderboard.
- Having **no snapshot yet is normal** and shows an empty state.
- The refresh schedule comes from **required configuration with no defaults**: day, hour, minute and an IANA timezone. If anything is missing or invalid, **the server refuses to start** and lists every problem, rather than quietly scheduling the job at a time nobody chose.
- **Sample data mode** exists for demos and design work, but a **startup guard refuses to run it in production**, so fake rankings can never reach real users.
- **Pagination** uses opaque, base64-encoded cursors with a clamped page size; a malformed cursor is rejected.

Each API worker keeps its own copy, so freshness is bounded by the refresh schedule, not by cross-worker invalidation. This fits a board that changes weekly.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Publishing order and failure handling

```text
build weekly + overall + categories
   → save snapshots to MongoDB        (primary, the app's source of truth)
   → push JSON files to the site repo (best-effort)
   → queue Instagram posts            (asynchronous, best-effort)
```
1. **MongoDB first.** The app reads it, so it never depends on anything downstream.
2. **GitHub push is best-effort.** A failure is captured in the run summary and doesn't abort the run. Weekly, overall and per-category JSON files are committed to the public site repository, which powers the [Winners page](web-and-marketing.md) with no web deploy.
3. **Instagram posts are queued by invoking the media Lambda asynchronously**, passing only a snapshot id (**no rankings or tokens in the event**), with separate switches for weekly and overall boards. A queueing failure is reported as `failed` with an error type and code and **never rolls back** the main publication. The post itself is rendered and published by the media pipeline ([rendering](rendering-pipeline.md), [ADR-016](../04-decisions/016-resumable-publish-state-machine.md)).
4. The schedule document records `running` while a publish is in progress, so the operator page can show status ([admin tooling](admin-tooling.md)).

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why snapshots instead of live queries

- **Cost.** Ranking all users and scanning a week of face-offs on every request would be expensive.
- **Consistency.** Everyone sees the same board until the next publish, and Instagram posts match the app.
- **Auditability.** A snapshot is a record of exactly what was published.
- **Safety.** A bad computation affects one snapshot, which can be superseded.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- **No idempotency key on the snapshot insert** ([incident 009](../08-incidents/009-duplicate-leaderboard-snapshots.md)): a deliberate re-run creates a second snapshot.
- **Votes are lifetime totals** for the overall board, so older winners can dominate; no time decay.
- The overall board relies on **denormalised counters on user documents**, which must be kept correct elsewhere ([voting](voting.md)).
- **Per-worker memory** means workers can briefly disagree after a refresh.
- The public JSON includes usernames and Instagram links, which depends on creators' consent for public display ([privacy](../06-integrations-security/privacy-data-handling.md)).

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-010: A separate Facebook Login path for publishing with polls](../04-decisions/010-two-meta-auth-paths.md)
- [ADR-015: Poll for live counts instead of WebSockets](../04-decisions/015-polling-over-websockets.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](../04-decisions/016-resumable-publish-state-machine.md)

**Core systems**
- [Analytics and usage data](analytics.md)
- [Caching and Redis](caching.md)
- [Carousel rendering pipeline](rendering-pipeline.md)
- [Scheduling and the win check](scheduling-and-win-check.md)
- [Tournaments](tournaments.md)
- [Real-time voting](voting.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Incidents**
- [009: A retry created duplicate leaderboard snapshots](../08-incidents/009-duplicate-leaderboard-snapshots.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../10-code/backend/scheduled-tasks.md)
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](../10-code/backend/services.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)
- [Lambda: face-off win check](../10-code/lambdas/faceoff-win-check.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../10-code/lambdas/tournament-handle.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)
- [Web: leaderboard data feed (JSON files)](../10-code/web/leaderboard-data-feed.md)

**Overview**
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
