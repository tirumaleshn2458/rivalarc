# Notifications

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Notifications
← [Instagram DM entry intake](dm-entry-intake.md)  ·  [Caching and Redis](caching.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/lambda-instagram-onesignal-mongo-dark.svg">
  <img alt="Built with AWS Lambda, Instagram, OneSignal, MongoDB" src="../../assets/stacks/lambda-instagram-onesignal-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

Users need to learn about things that happen while they're away: a face-off result, a vote, a follow, a tournament round going live. Notifications are the product's way of bringing people back, and they are produced from **three different places** (the API, the win check Lambda, the tournament Lambda), so the design goal is that **every place delivers the same way, never twice, and never silently loses one**.

## Channels

| Channel | Transport | Used for |
|---|---|---|
| **In-app inbox** | A notifications collection in MongoDB with a TTL index | The durable record the app's notification screen reads |
| **Push** | OneSignal; the device is linked to the user by a **username alias** | Immediate attention |
| **Email** | Transactional mail through a pluggable provider layer | OTP, password reset, email change, tournament confirmation |
| **Instagram DM** | Sent from the host account to creators | Entry confirmations and results for Instagram creators ([DM intake](dm-entry-intake.md)) |

## What a notification contains

A stored notification carries: recipient, optional actor, a **message**, a **redirect type and id** (where tapping it goes), a **keyword**, an optional cover picture, a **type** and a **notification key** (the template identity, e.g. "tournament eliminated"), free-form **metadata**, a **priority** (normal or high), a **dedupe key**, a **source service**, `read` state, and `createdAt` / `expiresAt`.

- **Expiry.** Each notification expires through a **TTL index** on `expiresAt`. The default is 24 hours in the API (configurable) and 48 hours for Lambda-created ones, with a **minimum of 60 seconds**. The inbox cleans itself; nothing runs a purge job.
- **Deep links.** Push payloads carry an app deep link (a face-off, an event, a tournament hashtag, or the notification screen as a fallback), chosen from whichever identifiers are available.

## Producing a notification safely

The same logic exists in the API and in the Lambdas, with the same rules:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/notifications/producin-1-dark.svg">
  <img alt="Diagram: State change: result decided, round advanced, vote received → Build notification + dedupe key → Dedupe key set" src="../../assets/pages/05-systems/notifications/producin-1-light.svg" width="100%">
</picture>

1. **Dedupe by construction.** The write is an **upsert keyed on (username, dedupe key) with set-on-insert**. Running the same step twice produces one notification. Dedupe keys encode the full identity of the event, for example *tournament, round, face-off, user, state*.
2. **Unread count only when created.** The user's unread counter is incremented **only if a new notification was actually inserted**, so retries can't inflate the badge.
3. **Failure falls back to the outbox.** If persisting fails, the intent is written to an **outbox collection** with status `PENDING`, and the function carries on. The caller never fails because a notification couldn't be written.
4. **Local-testing short-circuit.** In local testing mode nothing is written.

## The outbox and the replay Lambda

The outbox is a **fallback queue of delivery intents**, not a write-ahead log of every notification. Each row holds an event type (`notification` or `push`), the payload, a status, an attempt counter and the last error.

The **notification replay Lambda** runs on a schedule:
1. Select events of type `notification` or `push` in status **PENDING or FAILED**, **oldest first**, up to a limit (100 by default).
2. For a notification event: normalise the payload (lower-case username, bounded expiry, default message), perform the same dedupe-upsert, bump the unread counter if created, mark **SENT**. A duplicate-key error is treated as already **SENT**.
3. For a push event: build the OneSignal request, targeting either a **broadcast to all users** or a **list of username aliases**.
4. Mark each event **SENT** or **FAILED**, incrementing the attempt count and recording the error text.
5. Return counts: processed, sent, failed.

### Push rules
- **Preference check.** Before sending to a user, their push preference is read; an unset preference means allowed, anything other than "yes" blocks it. The check runs **again at replay time**, so a user who opts out after the event was queued isn't pushed.
- If every recipient has opted out, the event is marked sent without calling the provider.
- Non-production environments **never call OneSignal**; they mark the event sent.
- The provider call has a **10-second timeout**, and a non-2xx response marks the event failed for retry.

### Why this design
FAILED events are picked up again on every run, so an outage at the push provider or the database heals itself once the dependency returns. The cost is that **there is no maximum attempt count** in the replay query: a permanently malformed event would be retried forever unless it is marked failed for an invalid payload, which the code does for empty recipients ([known gaps](#known-gaps)). This is the mechanism behind the fix in [incident 010](../08-incidents/010-lost-result-notifications.md), where results were committed but notifications were lost.

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> Win-check notifications

After a result commits, the win check delivers notifications and, when it finds a face-off already completed, **re-runs only the delivery step**. The idempotent dedupe keys make this safe ([scheduling and win check](scheduling-and-win-check.md)).

## Tournament notifications

Tournaments generate the widest set: eliminated, bye, face-off created, round live, final live, tournament won, tournament lost, plus a hashtag-wide announcement ([tournaments](tournaments.md)). Each uses a dedupe key containing tournament, round, face-off and user, so re-processing a round can't duplicate any of them. Priority is **high** for events that need attention now and **normal** for consolation messages.

## Vote notifications

Votes notify the face-off's creator by push and in-app, but **not on a self-vote**. Withdrawing a vote deletes the matching in-app notification, so inboxes don't fill with stale entries ([voting](voting.md)).

## Instagram and email

Instagram creators are notified by DM from the host account through the reply ledger described in [DM intake](dm-entry-intake.md). Email goes through a provider abstraction that can switch senders ([admin and ops](../07-infra-ops/observability.md) covers delivery logging).

## Data

- Notifications collection: TTL index on `expiresAt`, unique-style access on (username, dedupe key).
- Outbox collection: event type, payload, status, attempts, last error, timestamps.
- Users: unread counter and push preference.
See the [database schema](../02-data/database-schema.md).

## <img src="../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Privacy

Notification text can contain usernames and face-off context, so it is **bounded by expiry**, and push uses username aliases rather than exposing contact details to the provider ([privacy](../06-integrations-security/privacy-data-handling.md)).

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- **No attempt cap or dead-letter state** in the replay query; permanently failing events are retried every run.
- **The outbox is a fallback**, so a crash between a state change and the *first* attempted write has no queued record. The win check's recompute-and-redeliver and the scheduled sweep cover that case, but only for results, not every notification type.
- **Push delivery is not confirmed.** "Sent" means the provider accepted the request, not that a device displayed it.
- The notification logic is **duplicated** across the API and Lambdas (separate copies with the same rules), a drift risk.
- A single provider means a provider outage delays all push until it recovers.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Failure modes

| Failure | What happens | Why it is safe |
|---|---|---|
| The direct write fails | An outbox record is stored as `PENDING` | The replay function delivers it later ([incident 010](../08-incidents/010-lost-result-notifications.md)) |
| The same notification is produced twice | An upsert on username and dedupe key creates one record and increments the unread count only when it was created | Duplicates collapse at the database |
| Replay finds failed or pending records | Oldest first, up to 100 per run | A large backlog drains over several runs |
| The user turned push off after the event | The preference is checked again at replay | Preferences are honoured at delivery time |
| Not production | Push is never sent | Test environments can't message real users |
| Notification expired | A TTL index removes it | Stale items disappear without a job |
| A record keeps failing | It is retried again on later runs | There is no attempt cap or terminal state, which is a recorded gap ([roadmap](../09-product/roadmap-and-open-problems.md)) |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-005: One-shot EventBridge schedules per face-off](../04-decisions/005-eventbridge-one-shot-schedules.md)

**Core systems**
- [Admin tooling](admin-tooling.md)
- [Instagram DM entry intake](dm-entry-intake.md)
- [Mobile app (iOS + Android)](mobile-app.md)
- [Scheduling and the win check](scheduling-and-win-check.md)
- [Tournaments](tournaments.md)
- [Real-time voting](voting.md)

**Integrations and security**
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Incidents**
- [010: Results decided but never notified](../08-incidents/010-lost-result-notifications.md)

**Product**
- [Features](../09-product/features.md)

**Code reference**
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](../10-code/backend/services.md)
- [Lambda: face-off win check](../10-code/lambdas/faceoff-win-check.md)
- [Lambda: notification outbox replay](../10-code/lambdas/notification-outbox-replay.md)
- [Map 4: integrations](../10-code/maps/4-integrations.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)
- [Route logic: voting, follows, blocks and comments](../10-code/routes/voting-and-social.md)

**Overview**
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
