# Features

<!-- nav:start -->
[Home](../../README.md) › [09 Product](README.md) › Features
← [Engineering lessons](engineering-lessons.md)  ·  [Post-mortem](post-mortem.md) →
<!-- nav:end -->

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

One place to see everything RivalArc does, without reading every system page first. Each feature is listed once, grouped by what a person is trying to do, with a link to the page that explains how it works. Use it to find the right deep-dive, or to judge the breadth of the product at a glance.

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**The core loop and what feeds it**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/09-product/features/ataglanc-1-dark.svg">
  <img alt="Diagram: App upload, Web wizard and Instagram DM → Enter a face-off → Blind match → Vote in app or Instagram poll → Scheduled win check → Winner or draw → Notifications, Leaderboards, ArcCoins" src="../../assets/pages/09-product/features/ataglanc-1-light.svg" width="100%">
</picture>

**Ways to compete**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/09-product/features/modes-1-dark.svg">
  <img alt="Diagram: weekly cycle with blind matching, direct challenge, event and tournament rounds, and clan entry all lead into a face-off, a fan vote and a winner or draw" src="../../assets/pages/09-product/features/modes-1-light.svg" width="100%">
</picture>

Everything else either feeds this loop (ways to enter, discovery), surrounds it (social, safety, events and clans) or runs it (operator tooling).

**Evidence.** This list is drawn from the [product spec](product-spec.md), the [core systems pages](../05-systems/README.md), the [route logic pages](../10-code/routes/voting-and-social.md) and the [route index](../10-code/reference/route-index.md). Anything not found there is not listed.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> 1. Core competition

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Weekly submission cycles** | A window opens each week; a creator submits one entry per category. The same post cannot enter twice. | Creators | [Submission cycles](../05-systems/submission-cycles.md), [ADR-014](../04-decisions/014-weekly-cycles-blind-matching.md) |
| **Categories** | Dance, singing, art, meme and edits. Only categories that accept the chosen media type are enabled. | Creators | [Product spec](product-spec.md) |
| **Blind matching** | When the window closes, entries are paired inside each category and media type. Nobody chooses an opponent and nobody is matched against themselves. | System | [Submission cycles](../05-systems/submission-cycles.md) |
| **Direct challenge** | A face-off created by invitation (up to 20 invited opponents) or as an open challenge. Creation is idempotent on the attempt id. | Users | [Face-off upload and creation](../10-code/routes/faceoff-upload-and-creation.md) |
| **Face-off lifecycle** | Processing, rejected, failed, live, completed, hidden and deleted are separate states, each with its own user-facing copy. | Users | [Product spec](product-spec.md) |
| **Upload** | Pick media, validate size and duration, upload in the background straight to storage with progress, then submit. Failures are retryable and never phrased as an accusation. | Users | [User flows](user-flows-and-design.md), [Media pipeline](../05-systems/media-pipeline.md) |
| **Camera and trimming** | In-app camera capture and on-device video trimming before upload. | Users | [Mobile app](../05-systems/mobile-app.md) |
| **Media preparation** | Videos are compressed to about 8 MB at most 720 px wide; Instagram carousel video is capped at 60 seconds. | System | [Media pipeline](../05-systems/media-pipeline.md), [Rendering pipeline](../05-systems/rendering-pipeline.md) |

### Competition modes

| Mode | Variants | How a face-off starts |
|---|---|---|
| **Weekly cycle** | Entry from the app, the web wizard or an Instagram DM | Entries are paired blind when the window closes ([submission cycles](../05-systems/submission-cycles.md)) |
| **Direct challenge** | **Invite** (name up to 20 opponents) or **open challenge** (anyone can answer) | The creator makes the face-off; others accept an invite (`join`) or enter against a named opponent (`face-entry`) ([face-off creation](../10-code/routes/faceoff-upload-and-creation.md)) |
| **Event** | Host entries (up to 5 per entry) | A host creates an event and adds entries for people who consented ([events](../10-code/routes/events-and-tournament-entries.md)) |
| **Tournament** | Attached to an event, with an entry window and a media type; an entry-privacy setting exists | Rounds of face-offs advance until a final; one entry per person per tournament, odd entrants get a bye ([tournaments](../05-systems/tournaments.md)) |
| **Clan** | Clan entries and clan tournaments | A clan entry route finishes a face-off for the clan (see Clans under the social layer below) |

Voting is independent of the mode: in the app, on an Instagram poll, or both. A face-off is a duo by default; the data model also allows group formats of up to 5 entries.

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> 2. Voting

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **In-app voting** | Tap an entry to vote, tap it again to withdraw, tap the other to switch. Allowed until the deadline. | Fans | [Voting](../05-systems/voting.md) |
| **Instagram poll voting** | A face-off can instead be voted on a native poll on the @rivalarc carousel. The app then shows a "Vote on Instagram" prompt in place of vote buttons. | Fans | [Meta Instagram integration](../06-integrations-security/meta-instagram-integration.md) |
| **One vote per person** | Enforced by a unique index in the database layer. No voting after the end time, when the face-off is not live, or on a missing or disabled entry. | System | [Voting](../05-systems/voting.md) |
| **Derived totals** | Totals and percentages are recounted from the votes themselves, not from a running counter. Percentages are rounded so they always add to 100. | System | [ADR-006](../04-decisions/006-derived-vote-totals.md) |
| **Live window** | A standard face-off stays live for 7 days. | System | [Product spec](product-spec.md) |

## <img src="../../assets/icons/trophy.svg" width="22" height="22" align="top"> 3. Results, rewards and rankings

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Win check** | A scheduled job decides the result 10 minutes after the end time, so late votes settle first. The entry with strictly the most votes wins. | System | [Scheduling and win check](../05-systems/scheduling-and-win-check.md) |
| **Draws** | Equal top votes, or no votes at all, is a draw. The weekly board lists tied entrants with their shares. | System | [Scheduling and win check](../05-systems/scheduling-and-win-check.md) |
| **Stats** | Winner and loser statistics update when a result is decided. | System | [Voting](../05-systems/voting.md) |
| **ArcCoins** | Winners can earn ArcCoins (rules below). Awards create a redeem record the user claims in the app. | Winners | [Scheduling and win check](../05-systems/scheduling-and-win-check.md) |
| **Weekly leaderboard** | The last 7 days of completed face-offs. | Everyone | [Leaderboards](../05-systems/leaderboard.md) |
| **Overall leaderboard** | Ranked by lifetime votes, capped at rank 500, 20 per page (maximum 50), with up and down arrows against the previous snapshot. | Everyone | [Leaderboards](../05-systems/leaderboard.md) |
| **Category boards** | Which categories are active and who leads them. | Everyone | [Leaderboards](../05-systems/leaderboard.md) |
| **Stable snapshots** | Boards are computed offline, stored as immutable snapshots and served from memory, so everyone sees the same board until the next publish. | System | [Leaderboards](../05-systems/leaderboard.md), [Caching](../05-systems/caching.md) |
| **Public Winners page** | Public rankings and top face-offs on the web. | Public | [Web properties](../05-systems/web-and-marketing.md) |

### ArcCoins rules

Zero coins unless total votes are at least 10, the winner has votes, and there are at least 2 entries. Otherwise:

```text
coins = 10
      + floor(0.3 × total_votes)              # milestone
      + 5 × entries                           # competition
      + floor(total_votes / entries)          # density
      + floor(0.3 × winner_share)             # share
      + floor(log_1.5(total_votes + 1))       # performance
```

Each award creates a redeem record with a 30-day window, and a scheduled job expires the ones nobody claimed. The app lists a user's redeem records and lets them claim one. There is no store behind it: redeeming records the award and nothing more.

## <img src="../../assets/icons/smartphone.svg" width="22" height="22" align="top"> 4. Ways to enter

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Mobile app** | Browse, vote, upload, profiles, leaderboards and notifications on iOS and Android. | Everyone | [Mobile app](../05-systems/mobile-app.md) |
| **Web submission wizard** | Log in with Instagram, see recent posts, pick one, choose a category, confirm, then follow an entry status page. One-time handoff codes keep tokens out of URLs. | Creators | [Web properties](../05-systems/web-and-marketing.md), [Submission wizard](../10-code/web/submission-wizard.md) |
| **Instagram DM entry** | A creator sends a direct message to the host account to enter. Each selected entrant is later DMed the live face-off link, with a ledger so no reply is sent twice. | Creators | [Instagram DM entry intake](../05-systems/dm-entry-intake.md) |
| **Native upload in the weekly flow** | The Compete tab hosts the weekly cycle in two forms: web-style Instagram entries and a native gallery upload. | Creators | [Mobile screens](../10-code/mobile/screens.md) |
| **Direct challenge** | Create an invite challenge (name up to 20 opponents) or an open challenge; accept an invite to join; or enter against a named opponent. | Users | [Face-off upload and creation](../10-code/routes/faceoff-upload-and-creation.md) |
| **Tournament entry** | Enter a tournament event while its entry window is open. One entry per person, and the media type must match the tournament. | Users | [Events and tournament entries](../10-code/routes/events-and-tournament-entries.md) |
| **Event and clan entries** | Entry routes finish a face-off for an event or a clan. | Users | [Events and tournament entries](../10-code/routes/events-and-tournament-entries.md) |

## <img src="../../assets/icons/users.svg" width="22" height="22" align="top"> 5. Social layer

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Profiles** | Own and other users' profiles, with connections lists and moderation actions. | Users | [Mobile screens](../10-code/mobile/screens.md) |
| **Follow** | Follow, unfollow and remove a follower; followers and following lists for yourself and for others; a follow notification. | Users | [Voting and social routes](../10-code/routes/voting-and-social.md) |
| **Comments** | Post, read, delete and report comments on a face-off; the relevant user is notified. | Users | [Voting and social routes](../10-code/routes/voting-and-social.md) |
| **Saved face-offs** | Save a face-off and browse your saved list. | Users | [Mobile screens](../10-code/mobile/screens.md) |
| **Stories** | 24-hour stories: signed upload, finalize, stack playback, per-user stories, seen tracking, delete by owner. | Users | [Core face-offs, interactions and stories](../10-code/backend/core-faceoffs-interactions-stories.md) |
| **Direct messages** | 24-hour messages with received and sent feeds. A generic share action sends a face-off or a profile to another user. | Users | [Mobile screens](../10-code/mobile/screens.md) |
| **Clans** | A clan has a banner, members, join requests and its own tournaments; there is an overview of top clans, a "my clans" list and a public `/clan/{name}` link that opens the app. | Users | [Route index](../10-code/reference/route-index.md) |

## <img src="../../assets/icons/eye.svg" width="22" height="22" align="top"> 6. Discovery

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Home feed** | The main feed with a single face-off viewer, comments, showcase and a story stack. | Everyone | [Mobile screens](../10-code/mobile/screens.md) |
| **Hashtag feeds** | Face-offs for a hashtag, split into live and won. | Everyone | [Route index](../10-code/reference/route-index.md) |
| **Explore** | Trending face-offs, trending hashtags (including tournament hashtags), recommended profiles and recommended events. | Everyone | [Route index](../10-code/reference/route-index.md) |
| **Search** | Users, hashtags, clans, tournaments and locations (cities and countries from a built-in list). | Everyone | [Route index](../10-code/reference/route-index.md) |
| **Recent searches** | Add, list, remove one and clear all. | Users | [Route index](../10-code/reference/route-index.md) |

## <img src="../../assets/icons/layers.svg" width="22" height="22" align="top"> 7. Events and tournaments

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Events** | Create an event, create an event face-off, list events, open details (metrics synced first), delete. A user can ask to be notified. | Users | [Tournaments](../05-systems/tournaments.md), [Events](../10-code/backend/events.md) |
| **Tournaments** | A themed event with an entry window, then rounds of face-offs, then a declared winner. It reuses the normal entries, votes and win check. | Users | [Tournaments](../05-systems/tournaments.md) |
| **Automatic round advance** | Collect winners, pair them, create the next face-offs, schedule the next deadline and tell people. | System | [Tournaments](../05-systems/tournaments.md) |
| **Safe stalling** | If the engine finds inconsistent data it marks the tournament stalled with a reason and refuses to guess, then retries on reconcile. | System | [Tournaments](../05-systems/tournaments.md) |
| **Announcements** | "Moment" bubbles for an event, and a public `/tournament/{hashtag}` link that opens it in the app. | Everyone | [Mobile screens](../10-code/mobile/screens.md) |
| **Account guard** | While a user is in an ongoing tournament, the app explains why deactivating or deleting the account is not possible yet. | Users | [Privacy and data handling](../06-integrations-security/privacy-data-handling.md) |

## <img src="../../assets/icons/shield-check.svg" width="22" height="22" align="top"> 8. Accounts, safety and privacy

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Sign-up** | Email with a verification code, a 13-or-over age check and server-held progress; or Google; or Apple. Each step returns a specific, human message. | Users | [User flows](user-flows-and-design.md), [Auth and security](../06-integrations-security/auth-security.md) |
| **Username rules** | 7 to 20 characters of lowercase letters, digits, dots, hyphens and underscores; up to three suggestions if a name is taken. | Users | [Product spec](product-spec.md) |
| **Creator accounts** | Login with Instagram only, permanently separate from regular accounts. Logging in with Instagram from a regular session shows an explicit alert first. | Creators | [ADR-008](../04-decisions/008-creator-accounts-separate.md) |
| **Sessions** | Short-lived access tokens with a single-flight refresh, so concurrent requests never trigger refresh-reuse detection. Refresh failures route to login. | Users | [Auth and security](../06-integrations-security/auth-security.md) |
| **Moderation** | Nothing is public until moderation passes, and a moderation failure never counts as approval. Unsafe media is quarantined and reviewable. | System | [Moderation](../05-systems/moderation.md), [ADR-011](../04-decisions/011-fail-closed-moderation.md) |
| **Reports** | Report a user, a face-off, a comment or a clan. | Users | [Voting and social routes](../10-code/routes/voting-and-social.md) |
| **Block and unblock** | Blocking a user also deletes the face-offs between the two; a blocked-users list is available. | Users | [Voting and social routes](../10-code/routes/voting-and-social.md) |
| **Cycle submission blocks** | Cycle admins can block or unblock a creator's submissions. | Operators | [Admin tooling](../05-systems/admin-tooling.md) |
| **Rate limiting** | Per-route limits on reads, writes, reports and uploads. | System | [Rate limiting and abuse](../06-integrations-security/rate-limiting-abuse.md) |
| **Community guidelines** | The guidelines text is served to the app. | Everyone | [Route index](../10-code/reference/route-index.md) |
| **Deactivate or delete** | Deactivate is reversible. Delete has a grace period of up to 30 days, then data is removed and finished face-offs involving the person are anonymised, not erased. | Users | [Account lifecycle](../10-code/routes/account-lifecycle.md), [Privacy](../06-integrations-security/privacy-data-handling.md) |
| **Settings** | Personal information, authentication, password, account status, privacy, manage account, notifications, theme, support and about, session, Instagram and blocked users. | Users | [Mobile screens](../10-code/mobile/screens.md) |

## <img src="../../assets/icons/message-square.svg" width="22" height="22" align="top"> 9. Notifications

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **In-app notifications** | Results, votes on your entry, follows and content decisions, plus face-off requests with a countdown timer. | Users | [Notifications](../05-systems/notifications.md) |
| **Push** | Push through OneSignal. The user's push preference is checked again at delivery. | Users | [Notifications](../05-systems/notifications.md) |
| **De-duplication and expiry** | Notifications are written with dedupe keys, and expired ones disappear on their own. | System | [Notifications](../05-systems/notifications.md) |

## <img src="../../assets/icons/instagram-icon.svg" width="22" height="22" align="top"> 10. Instagram integration

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Face-off carousels** | Face-offs are published to the host account as carousels with a native poll. | System | [Instagram publish package](../10-code/backend/instagram-publish.md) |
| **Result and leaderboard posts** | Results and the weekly and overall leaderboards are posted to Instagram. | System | [Leaderboards](../05-systems/leaderboard.md) |
| **Resumable publishing** | Publish runs are a state machine that can be retried or canceled and resumed after a failure. | Operators | [ADR-016](../04-decisions/016-resumable-publish-state-machine.md) |
| **Webhook intake** | Incoming messages are stored first and processed after. | System | [ADR-017](../04-decisions/017-store-then-process-webhooks.md) |
| **Minimal scopes and two auth paths** | Instagram Login covers creator identity and host DMs; a separate Facebook Login path covers publishing carousels with native polls. Only scopes that can be justified are requested. | System | [ADR-009](../04-decisions/009-minimal-instagram-scopes.md), [ADR-010](../04-decisions/010-two-meta-auth-paths.md) |

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> 11. Web

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Marketing and legal pages** | Explains the product and carries the legal pages. | Public | [Web properties](../05-systems/web-and-marketing.md) |
| **Share pages** | Public links that open a clan or a tournament in the app. | Public | [Web properties](../05-systems/web-and-marketing.md) |
| **Rankings and top face-offs** | A public page fed by a leaderboard data feed. | Public | [Leaderboard data feed](../10-code/web/leaderboard-data-feed.md) |

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> 12. Operator tooling

| Feature | What it does | Who | How it works |
|---|---|---|---|
| **Instagram publish dashboard** | Eight tabs: entries, face-offs, results, leaderboard, account, alerts, settings and activity. List and preview entries, edit a category, set a cover, delete, pair two entries into a face-off, retry or cancel a run. | Operators | [Admin tooling](../05-systems/admin-tooling.md) |
| **Cycle admin** | Review weekly-cycle entries: approve, dismiss or flag. | Operators | [Cycle submission and review](../10-code/routes/cycle-submission-and-review.md) |
| **Stats page** | A minimal page of user and face-off counts. | Operators | [Admin tooling](../05-systems/admin-tooling.md) |
| **TestOps** | A separate service and dashboard for creating isolated test users and driving flows without touching production data. | Engineers | [Admin tooling](../05-systems/admin-tooling.md) |
| **Request logging and crash reports** | Request logs, a client crash-report route, Instagram API usage counters and an admin action log. | Engineers | [Analytics and usage data](../05-systems/analytics.md) |

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Boundaries

- **No store.** The marketplace area of the app is one screen listing ArcCoins redeem records.
- **No analytics product.** The code in scope records usage data. A funnel and retention pipeline belonged to an earlier admin application outside this documentation.
- **Not traced.** Anything in an older or experimental part of the project is not described here. See the [roadmap and open problems](roadmap-and-open-problems.md) for known gaps.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-006: Vote totals are derived, never incremented](../04-decisions/006-derived-vote-totals.md)
- [ADR-008: Creator accounts are permanently separate](../04-decisions/008-creator-accounts-separate.md)
- [ADR-011: Moderation fails closed](../04-decisions/011-fail-closed-moderation.md)
- [ADR-014: Weekly submission cycles with blind category matching](../04-decisions/014-weekly-cycles-blind-matching.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](../04-decisions/016-resumable-publish-state-machine.md)
- [ADR-017: Store webhooks first, process from a claimable queue](../04-decisions/017-store-then-process-webhooks.md)

**Core systems**
- [Admin tooling](../05-systems/admin-tooling.md)
- [Analytics and usage data](../05-systems/analytics.md)
- [Caching and Redis](../05-systems/caching.md)
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Leaderboards](../05-systems/leaderboard.md)
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)
- [Content moderation](../05-systems/moderation.md)
- [Notifications](../05-systems/notifications.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)
- [Weekly submission cycles and blind matching](../05-systems/submission-cycles.md)
- [Tournaments](../05-systems/tournaments.md)
- [Real-time voting](../05-systems/voting.md)
- [Web properties](../05-systems/web-and-marketing.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)
- [Rate limiting and abuse prevention](../06-integrations-security/rate-limiting-abuse.md)

**Product**
- [Product evolution](product-evolution.md)
- [Product spec](product-spec.md)
- [User flows and design](user-flows-and-design.md)

<!-- related:end -->
