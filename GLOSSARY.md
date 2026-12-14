# Glossary

<!-- nav:start -->
[Home](README.md) › Glossary
← [Changelog](CHANGELOG.md)
<!-- nav:end -->

| Term | Meaning |
|---|---|
| **Face-off** | One head-to-head contest between two entries, voted on by fans |
| **Entry** | A creator's submitted piece of media (video or image) in one category |
| **Cycle** | A weekly submission window. Entries close at the deadline, then are matched |
| **Blind matching** | Pairing entries within the same category and media type, with no one choosing an opponent |
| **Category** | dance, singing, edits (video); art (image); meme (any) |
| **Creator account** | An account created via Login with Instagram, permanently separate from regular accounts |
| **Regular account** | An account created via email, Google or Apple |
| **Voting mode** | Where a face-off is voted: `app-voting`, `instagram-voting`, `both-voting` (plus legacy `mix`) |
| **Win check** | The scheduled job that decides a face-off's result from raw votes, shortly after its deadline |
| **Reconcile** | Rebuilding vote totals from the votes collection (the source of truth) |
| **ArcCoins** | Reward points earned by face-off winners with enough votes; redeemable within 30 days |
| **Leaderboard snapshot** | A stored, ranked result set (weekly, overall, per category) served from cache |
| **DM intake** | Entering a cycle by sending media and a category to the host Instagram account by DM |
| **Publish run** | One leased, resumable execution of the Instagram publishing state machine |
| **Outbox** | Durable record of notifications to deliver, replayed if delivery fails |
| **Direct challenge** | A face-off a user creates themselves, either by invitation or as an open challenge |
| **Invite** | A direct challenge that names up to 20 opponents |
| **Open challenge** | A direct challenge any user can answer |
| **Tournament / event** | Multi-round bracket built from face-offs |
| **Clan** | A group of users that competes and ranks together |

## Engineering terms
| Term | Meaning |
|---|---|
| **Idempotency key** | A value that makes a repeated request or event produce one effect, such as a create-attempt id, a webhook event key or a notification dedupe key |
| **Dedupe key** | The notification-level idempotency key; a unique index on (username, dedupe key) stops duplicates ([notifications](docs/05-systems/notifications.md)) |
| **Fail closed / fail open** | What a safety check does when it can't decide: refuse (closed) or allow (open). Moderation and the events limiter fail closed ([ADR-011](docs/04-decisions/011-fail-closed-moderation.md)) |
| **Three-outcome verdict** | Moderation result of safe, unsafe or error, where error means "could not evaluate" |
| **Store-then-process** | Persist a webhook with a unique key, return immediately, handle it later ([ADR-017](docs/04-decisions/017-store-then-process-webhooks.md)) |
| **Lease** | A time-limited claim on a job; after it lapses another worker may take over |
| **Lane** | A category of Instagram API usage (publishing, DM replies, reads) metered separately so one can't starve another |
| **Shadow mode** | Running a feature in observe-only form before letting it act |
| **Snapshot** | An immutable stored copy of a computed leaderboard ([leaderboard](docs/05-systems/leaderboard.md)) |
| **Rank cap** | The overall board stops at rank 500; everyone tied past it shares that rank |
| **Template version / slide signature** | Version of the post template and a hash of a slide's inputs, so unchanged slides can be reused ([rendering](docs/05-systems/rendering-pipeline.md)) |
| **Device session** | One signed-in session per user per device, stored in Redis ([auth](docs/06-integrations-security/auth-security.md)) |
| **Revocation list** | Redis entries naming token ids that must no longer be accepted, expiring with the token |
| **Replay detection** | Detecting a refresh token used twice; the device session is destroyed when that happens |
| **Handoff code** | A one-time, short-lived code exchanged once to move a login from one site to another |
| **Sliding window limiter** | A rate limiter that counts events in the last N seconds rather than in fixed buckets |
| **Bye** | An odd entrant advancing automatically in a tournament round ([tournaments](docs/05-systems/tournaments.md)) |
| **Round lock** | A marker preventing two runs from advancing the same tournament round, with a staleness limit |
| **Reconcile sweep** | A scheduled pass that finds stuck tournaments and repairs them |
| **Grace period** | Up to 30 days between requesting account deletion and the irreversible purge ([privacy](docs/06-integrations-security/privacy-data-handling.md)) |
| **Anonymised entry** | A finished face-off entry whose creator was deleted: shown as "Deleted User", media removed, result kept |

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-008: Creator accounts are permanently separate](docs/04-decisions/008-creator-accounts-separate.md)
- [ADR-014: Weekly submission cycles with blind category matching](docs/04-decisions/014-weekly-cycles-blind-matching.md)

**Core systems**
- [Instagram DM entry intake](docs/05-systems/dm-entry-intake.md)
- [Leaderboards](docs/05-systems/leaderboard.md)
- [Notifications](docs/05-systems/notifications.md)
- [Scheduling and the win check](docs/05-systems/scheduling-and-win-check.md)
- [Weekly submission cycles and blind matching](docs/05-systems/submission-cycles.md)
- [Real-time voting](docs/05-systems/voting.md)

**Integrations and security**
- [Meta / Instagram integration guide](docs/06-integrations-security/meta-instagram-integration.md)

**Product**
- [Product spec](docs/09-product/product-spec.md)

<!-- related:end -->
