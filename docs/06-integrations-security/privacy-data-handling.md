# Privacy and data handling

<!-- nav:start -->
[Home](../../README.md) › [06 Integrations and security](README.md) › Privacy and data handling
← [Meta / Instagram integration guide](meta-instagram-integration.md)  ·  [Rate limiting and abuse prevention](rate-limiting-abuse.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-s3-lambda-redis-dark.svg">
  <img alt="Built with Instagram, Amazon S3, AWS Lambda, Redis" src="../../assets/stacks/instagram-s3-lambda-redis-light.svg" width="100%">
</picture>
</a>

## Data held

| Category | Where | Notes |
|---|---|---|
| Account | user-details | email, bcrypt hash, bio, avatar, preferences |
| Linked identities | user-details | provider account ids; Instagram username |
| Instagram tokens | server-side only | encrypted for host credentials; never in clients or browsers |
| Content | S3 + face-off docs | entries, stories (24 h), messages (24 h retention) |
| Votes | votes collection | voter, choice, device id, time |
| Logs | S3 | request/error logs with **masked IPs** (/24, /64) |

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Account lifecycle

```mermaid
%%{init: {"theme":"neutral"}}%%
stateDiagram-v2
  active --> deactivated: user deactivates
  deactivated --> active: restore
  active --> pending_delete: delete request
  pending_delete --> active: restore within 30 days
  pending_delete --> deleted: grace period ends (scheduled)
```
**Deletion (account-ops Lambda):**
- Claims the user atomically, so permanent deletion runs exactly once.
- Removes or cleans up: face-offs they created, membership in others' face-offs, requests, tournament entries, relations (follows, blocks), activity, and profile media in S3.
- **Finalised Instagram face-offs are anonymised** ("Deleted User", media removed) rather than deleted, so the other entrant's history and results stay intact.
- Users in an **active tournament** are blocked from the destructive steps until it ends.
- Records a **deleted creator identity**, so a deleted Instagram creator isn't silently re-created by a later DM or hashtag.

## Retention

TTL indexes expire notifications, webhook events (fixed TTL), DM sessions and reply ledgers (7 d), locks and caches. Unselected DM media is cleaned up on a schedule. Stories and messages expire after 24 h.

## Consent

DM entries carry an explicit consent line ("By sending your entry you agree RivalArc may feature it"). Cycle submissions are an explicit opt-in per post.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Gap

The backend has **no Meta data-deletion callback route**. Deletion runs through the in-app account deletion flow described above, with its grace period and anonymisation rules.

## Account operations in detail

### Why a dedicated function
Deactivation and deletion touch **dozens of collections and several storage buckets**. Doing that inside a request handler would be slow and fragile, so the API validates, marks state, and **invokes a dedicated account-operations function asynchronously** ([ADR-003](../04-decisions/003-lambda-for-async-work.md)). If the invocation can't be made, the API **reverts the state it just set** and tells the user it failed, rather than leaving the account half-deactivated.

### Status model
An account moves through explicit statuses rather than a boolean:
`active` → `deactivation_pending` → `deactivated`, and for deletion `scheduled_delete` → `delete_processing` → `deleted`. Separate start and end stage markers record how far cleanup got, so an interrupted run can be understood and resumed.

### Deactivation
1. Check the user isn't in an **ongoing tournament** (refuse, with a clear message, if so).
2. Set pending state; invoke the function; on success **invalidate all of the user's sessions and revoke the current access token**, so the device is signed out immediately ([auth](auth-security.md)).
3. The function hides the user's content and finalises state markers. Deactivation is **reversible**: signing back in restores the account.

### Permanent deletion
Deletion is **scheduled, not immediate**: the account sits in `scheduled_delete` with a date up to **30 days** ahead, giving a window to change one's mind. A scheduled sweep then finds due accounts and processes each one:
1. **Eligibility re-checks.** Status must still be `scheduled_delete`, the delete flag set, and the date reached.
2. **Atomic claim.** A conditional update moves the account to `delete_processing`; a concurrent invocation fails to claim it and **skips**, so deletion runs exactly once.
3. **Tournament re-check.** The user could have joined a tournament during the grace window, so the check runs again at delete time and, if active, the account returns to `scheduled_delete` instead of being destroyed mid-event. (This was found in code review and fixed; the deactivation path had the check but the irreversible path did not.)
4. **Cleanup**, in this order: tournament entries, face-off requests, face-offs, activity, relations, profile media.

### What deletion removes
| Data | Handling |
|---|---|
| Face-offs the user created | Deleted, with their media |
| The user's entry in someone else's face-off | Entry removed, along with the user's votes, comments and references on it; winner lists updated |
| A face-off left with fewer than two entries | **Completed** ones become hidden (history preserved for the remaining entrant); others are deleted entirely |
| Votes cast by or for the user | Deleted |
| Comments, saved items, stories | Deleted |
| Searches, notifications, outbox events, notification ledger | Deleted |
| Follows, blocks, reports, messages | Deleted |
| Rewards and redemptions, consent records | Deleted |
| Profile picture (current and pending) | Deleted from storage |
| The user record | Deleted last |
Each deletion is a **counted, logged operation** and a summary (media deleted, entries removed, face-offs hidden, and so on) is returned, so a run can be audited without storing personal data.

### Creator accounts get special handling
- Finalised face-offs that involved a creator are **kept but anonymised**: display name becomes "Deleted User", media links and caption are cleared, so the **other creator's result and history remain valid** while the deleted person's content is gone.
- **Live** face-offs are left alone until the winner process decides them, which then performs the same conversion atomically, so a running contest isn't broken. Votes on those live face-offs are preserved until then.
- A **deleted-identity record** (provider and provider account id, former username, time, count) is stored, so a creator who deleted their account is not silently recreated by a later message or hashtag. It holds identifiers needed to honour the deletion, not content.

### Principles
1. **Delete means delete**, with explicit lists of what is removed.
2. **Preserve other people's data.** One user's deletion must not corrupt another user's history.
3. **Make it idempotent and claimable**, because it runs on a schedule and can be retried.
4. **Re-check preconditions at execution time**, not only at request time.
5. **Prefer reversible steps first** (deactivate, grace period) before irreversible ones.

### Retention windows (summary)
| Data | Lifetime |
|---|---|
| Notifications | Per-record expiry (24 h default for API-created, 48 h from the scheduled functions) |
| Direct-message intake sessions and reply ledger | 7 days |
| Webhook event records | Fixed expiry |
| Locks, API usage counters, sender cache | Expire automatically |
| Redis state | Every key expires ([caching](../05-systems/caching.md)) |
| Request logs | Retained with masked addresses ([observability](../07-infra-ops/observability.md)) |

### Data minimisation choices
- **Only the minimum Instagram scopes** are requested ([ADR-009](../04-decisions/009-minimal-instagram-scopes.md)).
- IP addresses are **masked in logs** and **hashed** where stored for abuse checks.
- Host DM credentials are **encrypted at rest**; signed media URLs aren't persisted.
- Votes keep a **device id** for integrity, which is why the privacy notice must say so.

### Open items
- Confirm and document the Meta **data-deletion callback** (see the gap above).
- Add a **user-facing data export**; none was found in the code.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-008: Creator accounts are permanently separate](../04-decisions/008-creator-accounts-separate.md)
- [ADR-009: Request only the scopes you can justify](../04-decisions/009-minimal-instagram-scopes.md)
- [ADR-011: Moderation fails closed](../04-decisions/011-fail-closed-moderation.md)
- [ADR-017: Store webhooks first, process from a claimable queue](../04-decisions/017-store-then-process-webhooks.md)
- [ADR-018: Publish documentation, not source code](../04-decisions/018-docs-not-code.md)

**Core systems**
- [Analytics and usage data](../05-systems/analytics.md)
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)
- [Content moderation](../05-systems/moderation.md)
- [Notifications](../05-systems/notifications.md)

**Integrations and security**
- [Auth and security model](auth-security.md)
- [Meta / Instagram integration guide](meta-instagram-integration.md)
- [Rate limiting and abuse prevention](rate-limiting-abuse.md)

**Product**
- [Features](../09-product/features.md)
- [Roadmap and open problems](../09-product/roadmap-and-open-problems.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Backend: database layer, models and schemas](../10-code/backend/database-layer.md)
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](../10-code/backend/services.md)
- [Backend: request logging, error logs and client IP handling](../10-code/backend/tracker-and-logs.md)
- [Lambda: account operations](../10-code/lambdas/account-operations.md)
- [Mobile: native Android project](../10-code/mobile/native-android.md)
- [Mobile: native iOS project](../10-code/mobile/native-ios.md)
- [Web: marketing home, rankings, showcase and legal pages](../10-code/web/static-pages.md)

<!-- related:end -->
