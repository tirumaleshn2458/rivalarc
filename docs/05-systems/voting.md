# Real-time voting

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Real-time voting
[Weekly submission cycles and blind matching](submission-cycles.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-redis-jwt-dark.svg">
  <img alt="Built with Instagram, Redis, JWT" src="../../assets/stacks/instagram-redis-jwt-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Goals

1. One voter, one vote per face-off, enforced even under concurrent requests.
2. Voters can change or withdraw their vote while voting is open.
3. Totals shown in the app never drift from the actual votes.
4. Results are reproducible: running the decision again gives the same answer.
5. Instagram poll votes can replace or add to app votes.

## <img src="../../assets/icons/layers.svg" width="22" height="22" align="top"> Data model

`votes-collection: {faceoff_id, voted_by, voted_to, device_id, timestamp}` with **unique `(faceoff_id, voted_by)`**. The face-off's `entry_details.<entry>.total_votes` is a *derived cache*.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Write path

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/voting/writepat-1-dark.svg">
  <img alt="Diagram: POST vote → voting_mode → 409 vote_on_instagram → canVote?" src="../../assets/pages/05-systems/voting/writepat-1-light.svg" width="100%">
</picture>

**Gate placement.** The authoritative gate (`canVote`: status `live`, `end_time` not passed, the entry exists and isn't disabled) runs inside the database layer, not the HTTP handler, so every caller gets the same rule.

**Reconcile.** Read the face-off's votes sorted `timestamp desc, _id desc`, take the first vote per `voted_by`, count per `voted_to`, and rewrite every entry's `total_votes` in one update. Entries are addressed by name, not by a dotted path (see [incident 001](../08-incidents/001-dotted-usernames.md)).

**Percentages.** Vote share uses the largest-remainder method: floor every percentage, then hand the leftover points to the entries with the biggest fractional parts. Displayed percentages always sum to exactly 100.

## Voting modes

| Mode | App votes | Instagram poll | Final count |
|---|---|---|---|
| `app-voting` (default) | ✓ | — | app |
| `instagram-voting` | rejected with 409 | ✓ | poll |
| `both-voting` | ✓ | ✓ | app + poll, per-source counts kept for audit |
| `mix` (legacy) | ✓ | — | app |

For Instagram-voted face-offs, the app shows an alert or in-app browser that sends voters to the post.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Decision (win check)

- Recount unique votes from raw records (never trust the cached totals).
- Highest count wins. A **tie at the top, or zero votes, is a draw.**
- Stored result: winner/loser, `votes_by_entry`, `total_votes`, `winning_percent`, `losing_percent`, `percent_diff` (1 decimal place), `voting_source`.
- On a draw, the compatibility `winners` array lists every tied entrant. On a zero-vote face-off it lists every active entrant, deliberately: nobody voted, so nobody is eliminated. That matters for tournament advancement.

## <img src="../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Abuse controls

- Per-route rate limit (Redis-backed).
- JWT plus a device-bound session on every vote. `stableDeviceId` is stored with each vote for after-the-fact analysis.
- Self-votes count, but don't notify.
- See [rate-limiting-abuse.md](../06-integrations-security/rate-limiting-abuse.md) for what isn't covered (for example, multi-account farms).

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Failure modes

| Failure | What happens | Why it is safe |
|---|---|---|
| Double tap or two devices at once | The second insert is refused by the unique index on face-off and voter; the code treats that as "vote exists" and applies toggle or switch | The database, not application code, enforces one vote ([incident 003](../08-incidents/003-duplicate-vote-race.md)) |
| Concurrent votes on one face-off | Totals are rebuilt from the votes collection after each write | There is no read-modify-write of counts ([incident 002](../08-incidents/002-stale-count-overwrite.md)) |
| A total is wrong for any reason | The next reconcile rewrites it; the win check ignores totals anyway | Totals are a cache |
| Vote after the end time, on a non-live face-off, or on a missing or disabled entry | Rejected with a specific error | The gate runs in the database layer, so every caller is covered |
| Vote on an Instagram-voted face-off | Rejected with a 409 that tells the app to send the voter to the post | The voting mode decides the source |
| Username with a dot | Entry totals are addressed by key name, not by path | [incident 001](../08-incidents/001-dotted-usernames.md) |

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and known gaps

- **Reconcile reads all votes for the face-off on every vote**, so cost grows with votes on a hot face-off ([scaling](../07-infra-ops/scaling-and-cost.md)).
- **Device ids are stored but not used** for fraud detection, so multi-account vote farms are not caught ([rate limiting](../06-integrations-security/rate-limiting-abuse.md)).
- Counters on user documents (total votes, wins) are denormalised and feed the overall leaderboard, so they need to stay correct ([leaderboard](leaderboard.md)).

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Sequence diagrams](../01-architecture/sequence-diagrams.md)
- [System design](../01-architecture/system-design.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-002: MongoDB Atlas as the primary store](../04-decisions/002-mongodb-atlas.md)
- [ADR-006: Vote totals are derived, never incremented](../04-decisions/006-derived-vote-totals.md)
- [ADR-015: Poll for live counts instead of WebSockets](../04-decisions/015-polling-over-websockets.md)

**Core systems**
- [Caching and Redis](caching.md)
- [Leaderboards](leaderboard.md)
- [Mobile app (iOS + Android)](mobile-app.md)
- [Notifications](notifications.md)
- [Scheduling and the win check](scheduling-and-win-check.md)
- [Tournaments](tournaments.md)

**Integrations and security**
- [Rate limiting and abuse prevention](../06-integrations-security/rate-limiting-abuse.md)

**Infrastructure and operations**
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Incidents**
- [001: Dotted usernames corrupted face-off documents](../08-incidents/001-dotted-usernames.md)
- [002: Vote counts overwritten from a stale copy](../08-incidents/002-stale-count-overwrite.md)
- [003: Duplicate votes under concurrent requests](../08-incidents/003-duplicate-vote-race.md)
- [010: Results decided but never notified](../08-incidents/010-lost-result-notifications.md)

**Product**
- [Features](../09-product/features.md)
- [Product spec](../09-product/product-spec.md)

**Code reference**
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Backend: configuration files and settings loader](../10-code/backend/config-files.md)
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: database layer, models and schemas](../10-code/backend/database-layer.md)
- [Backend: competition events and tournaments](../10-code/backend/events.md)
- [Lambda: face-off win check](../10-code/lambdas/faceoff-win-check.md)
- [Lambda: generate content (replay face-offs)](../10-code/lambdas/generate-content.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)
- [Route logic: voting, follows, blocks and comments](../10-code/routes/voting-and-social.md)

**Overview**
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
