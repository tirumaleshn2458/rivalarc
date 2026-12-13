# Route logic: Instagram face-off publishing and the message webhook

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Route logic: Instagram face-off publishing and the message webhook
← [Route logic: face-off creation and media upload](faceoff-upload-and-creation.md)  ·  [Route logic: voting, follows, blocks and comments](voting-and-social.md) →
<!-- nav:end -->

How a face-off between two Instagram creators is built, queued, published and mirrored into the app, and how the webhook feeds the entries that go into it. Written from the handler and service code; the one-line summary of every route is in the [route index](../reference/route-index.md), and the integration design is in [Meta and Instagram integration](../../06-integrations-security/meta-instagram-integration.md).

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Creators send entries by direct message. The webhook stores each delivery, a processor turns it into an entry, an operator approves entries in the publishing console, and a worker Lambda posts the face-off to Instagram. When the post is live, the worker calls back and the API creates the matching in-app face-off. Every state change goes through a conditional update, so two operators or two retries cannot claim the same entry.

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  participant M as Meta
  participant API as API
  participant DB as Database
  participant O as Console
  participant W as Worker Lambda
  M->>API: POST webhook (signed)
  API->>API: size, signature, JSON checks
  API->>DB: store delivery (deduplicated)
  API-->>M: 200 immediately
  API->>DB: background: turn delivery into an entry
  O->>API: approve entry (category required)
  O->>API: create face-off (two entries)
  API->>DB: lock both entries, insert face-off, queued
  API->>W: invoke worker
  W->>M: publish post
  W->>API: callback: post is live
  API->>DB: create in-app face-off
```

## Webhook

| Route | Input | Rules | Output |
|---|---|---|---|
| `GET /ig/webhook` | Meta's verification query | Requires mode `subscribe` and a verify token matching any configured token (constant-time compare); echoes the challenge only on a match | the challenge, or 403 |
| `POST /ig/webhook` | signed JSON body | In order: body over 256 KB returns 413 `payload_too_large`; a missing or wrong `X-Hub-Signature-256` returns 403 `invalid_signature`; a non-JSON or non-object body returns 400 `invalid_payload`; deliveries with nothing to process are acknowledged and ignored; otherwise the delivery is stored under a key derived from its content | `{received: true, duplicate: bool}` |

The processing runs in a background task after the 200 is sent, so Meta is never kept waiting, and a duplicate delivery (same key) is stored once and not processed twice. The signature is checked against a list of labelled secrets (the production app, a development app, and optional extra apps), so more than one Meta app can deliver to the same endpoint; the verification handshake likewise accepts more than one configured token. The matching profile label is logged, never the secret. A manual route (`process-webhooks`) can run the processor over stored events for recovery.

## Entry review

**`PATCH /admin/ig/entries/{id}`** takes a `status` (`new`, `shortlisted`, `rejected`, `pending_review`) and/or a `category`.
- A status outside that set returns 422 `validation`; a category that the account has not enabled returns 422.
- Approving (`new` or `shortlisted`) needs a category on the entry or in the request.
- Approving a link-only or video entry that has no archived video file or thumbnail is refused with a message telling the operator to ask the creator for the video itself.
- A category on its own moves the entry to `pending_review`.
- The update is conditional on the entry still being in an actionable status (409 `not_open` otherwise), and the change is written to the audit log.

Related routes: soft-delete an entry, upload a cover image for a link-only entry, block a creator from entering through the account, and list intake sessions.

## Creating a face-off

**`POST /admin/ig/faceoffs`** takes `account_id`, `entry_a_id`, `entry_b_id`, optional `question`, `voting_mode` and a manual caption. Validation order:

1. Voting mode must be one of four values (`invalid_voting_mode`).
2. The account must be connected (`account_not_ready`).
3. Both entries must be open and belong to the account (`not_open`).
4. The two entries must come from **different creators** (`same_creator`).
5. If the account uses fair turns, an entry that is still waiting for its turn blocks the pairing (`turn_blocked`).
6. If the account is set to block on hashtag mismatch, the entries must share a hashtag (`hashtag_mismatch`).
7. **One active face-off per account** (`faceoff_in_progress`) and a **daily cap** (`daily_cap`).
8. A manual caption is limited to 2,200 characters (`caption_invalid`); otherwise a caption is rendered from the account's templates.

Then the claim: each entry is moved to `locked` with a conditional update (`entry_taken` if someone else got it first, and the first lock is released if the second fails). The face-off is inserted as `queued`; a duplicate-key error on the one-active-per-account index releases both locks. Finally the worker Lambda is invoked; if that fails the face-off is cancelled and both entries are unlocked (`lambda_unavailable`, 502). **Output:** 202 with the face-off id and status `queued`.

## Retry, cancel, clear

| Route | Rule |
|---|---|
| `POST …/faceoffs/{id}/retry` | Only a `failed` or `published` face-off that is not active can be retried (conditional update; 409 `faceoff_in_progress` otherwise). If the worker cannot be invoked the face-off goes back to `failed` |
| `POST …/faceoffs/{id}/cancel` | Only a failed face-off that was never published; its locked entries return to the pool |
| `POST …/faceoffs/clear-queued` | Cancels only queued face-offs that no worker has claimed and returns their entries to the pool |

## Worker callbacks into the app

The three `/internal/ig/...` routes are called by the worker, not by people. The in-app face-off callback authenticates with a **per-face-off random token** carried in a header and compared in constant time (401 otherwise). It then requires that the post is live (409 `not_ready`), is **idempotent** (if the in-app face-off already exists it returns `created: false`), builds entries from the two Instagram entries' media, and creates a completed in-app face-off. The two notification callbacks tell the creators their face-off is live, and send the entrants' link by direct message with a ledger so nobody is messaged twice.

## Publishing from the creator side

**`POST /api/instagram/publish`** (the creator's own publisher page) takes `entry_ids` and/or `media_urls`, a `caption` and an optional poll. It rejects bodies that are not JSON objects, more than the maximum media items, an empty selection and duplicate media URLs, then writes a job with status `queued` (a seven-day expiry and a trace id) and returns the job id; the page polls `GET /api/instagram/publish/jobs/{id}`. Sign-in for this page uses a one-time handoff: the Meta callback stores a handoff, and `web-token` exchanges it once for a session (missing or expired handoffs are rejected).

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design notes

- **Acknowledge first, process later** for the webhook: verification and storage are fast and synchronous; interpretation is not.
- **Locks are state, not code paths.** Entries are claimed by status change, and every failure path unlocks them, so a crash between steps leaves a queued face-off the clear route can recover.
- **The worker authenticates per face-off**, so a leaked token only affects one face-off.
- **The audit log** records every operator action with the account, actor, action and target.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- Release of locked entries after a worker crash relies on the operator running retry, cancel or clear; there is no automatic timeout in the routes read.
- The daily cap and one-active rule are per account, so two connected accounts publish independently.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| Meta redelivers the same event | stored once; the second call returns `duplicate: true` |
| Signature matches no configured secret | 403; nothing stored |
| Two operators pick the same entry | the second gets `entry_taken` |
| Worker unavailable | face-off cancelled or failed, entries released, 502 |
| Callback replayed | `created: false`, no second in-app face-off |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../../03-api/api-reference.md)

**Integrations and security**
- [Meta / Instagram integration guide](../../06-integrations-security/meta-instagram-integration.md)

**Code reference**
- [Route index: all 305 HTTP routes](../reference/route-index.md)

<!-- related:end -->
