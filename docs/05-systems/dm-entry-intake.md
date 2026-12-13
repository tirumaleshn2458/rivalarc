# Instagram DM entry intake

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Instagram DM entry intake
← [Carousel rendering pipeline](rendering-pipeline.md)  ·  [Notifications](notifications.md) →
<!-- nav:end -->

Creators enter by **DMing the host account** with media (image, MP4, or a shared Reel/post) plus a `#category`, in either order.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/s3-mongo-instagram-dark.svg">
  <img alt="Built with Amazon S3, MongoDB, Instagram" src="../../assets/stacks/s3-mongo-instagram-light.svg" width="100%">
</picture>
</a>

## Rollout controls

| Flag | Effect |
|---|---|
| intake enabled | off by default ("dark") |
| **shadow mode** | sessions and entries are recorded as `shadow`, **no replies are sent**, and entries are hidden from the admin picker. Used to validate on real traffic before going live |
| caps | per-sender daily session cap, per-sender daily media-bytes cap, max media size, retention days |

## Conversation state machine

```mermaid
%%{init: {"theme":"neutral"}}%%
stateDiagram-v2
  [*] --> collecting: first DM (session reserved)
  collecting --> needs_category: media received, no category
  collecting --> collecting: category received, no media
  needs_category --> completed: valid #category
  collecting --> completed: media + category
  needs_category --> expired: 5-min window passes
  collecting --> expired
  completed --> [*]
```
- **One open session per sender per account** (unique index). A completed session is terminal. *Bug fixed:* keeping it open made a creator's next DM silently inherit the old category.
- Unknown category → a reply listing the valid ones. Unsupported attachment → guidance.
- Every confirmation carries a consent line: entering means RivalArc may feature the entry.

## Media handling

Meta delivers attachments as **signed CDN URLs**. They are consumed **immediately** (downloaded and archived to S3) and **never written to MongoDB**. Only sanitised metadata is stored. Byte usage is reserved against the daily cap *before* download.

## Replies: delivered exactly once, retried sensibly

- A **reply ledger** keyed by `(account, sender, state, window)` makes each reply idempotent.
- Guidance replies retry up to **3** times. **Confirmations** retry up to **96** times across Instagram's messaging window, because a creator must learn their entry landed.
- A credential failure pauses replies until the host account reconnects. Reconnecting explicitly **re-queues** the paused replies.

## Webhook layer

Deliveries are signature-verified, stored, and processed from a claimable queue ([ADR-017](../04-decisions/017-store-then-process-webhooks.md)). A sender cache avoids repeated profile lookups, and a block list lets admins silence abusive senders. Unselected media is cleaned up on a schedule.

## Observability

Each event is traced step by step (`awaiting_media`, `awaiting_category`, `awaiting_media_delivery`, terminal outcomes). Optional CloudWatch metrics and an SNS alarm can be enabled.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Failure modes

| Failure | What happens | Why it is safe |
|---|---|---|
| Duplicate webhook delivery | Collapsed by the unique event key and message id | [ADR-017](../04-decisions/017-store-then-process-webhooks.md) |
| A creator sends a second entry after finishing one | A new session starts, because a completed session is terminal | [incident 008](../08-incidents/008-dm-session-inheritance.md) |
| The conversation stalls | The session expires after the 5-minute window | Open sessions can't linger |
| Unknown category or unsupported attachment | A reply lists valid categories or gives guidance | The creator is told what to do |
| A reply fails to send | Guidance replies retry up to 3 times, confirmations up to 96 times across the messaging window | A creator learns their entry landed |
| The host account's credentials fail | Replies pause until reconnection, then are re-queued | Nothing is lost or sent out of order |
| Signed media links expire | Media is archived immediately and never stored as a link in the database | Entries remain usable |
| Daily size or session limits are reached | Further entries from that sender are refused once a cap is reached | Abuse and cost are capped |

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and known gaps

- Rollout is controlled by **shadow mode and switches**, so behaviour differs between environments until fully enabled.
- Only **one open session per sender per account** is allowed.
- The flow depends on Meta's **messaging window**, which limits how long confirmations can retry.
- Detection of malicious senders relies on caps and a block list, not on content analysis.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Sequence diagrams](../01-architecture/sequence-diagrams.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](../04-decisions/007-instagram-business-login-identity.md)
- [ADR-008: Creator accounts are permanently separate](../04-decisions/008-creator-accounts-separate.md)
- [ADR-009: Request only the scopes you can justify](../04-decisions/009-minimal-instagram-scopes.md)
- [ADR-010: A separate Facebook Login path for publishing with polls](../04-decisions/010-two-meta-auth-paths.md)
- [ADR-014: Weekly submission cycles with blind category matching](../04-decisions/014-weekly-cycles-blind-matching.md)
- [ADR-017: Store webhooks first, process from a claimable queue](../04-decisions/017-store-then-process-webhooks.md)

**Core systems**
- [Notifications](notifications.md)
- [Weekly submission cycles and blind matching](submission-cycles.md)
- [Web properties](web-and-marketing.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Incidents**
- [008: A new DM inherited a finished session's category](../08-incidents/008-dm-session-inheritance.md)

**Product**
- [Features](../09-product/features.md)
- [User flows and design](../09-product/user-flows-and-design.md)

**Code reference**
- [Backend: cycle submission package (weekly entries)](../10-code/backend/cycle-submission-package.md)
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)

**Overview**
- [Glossary](../../GLOSSARY.md)

<!-- related:end -->
