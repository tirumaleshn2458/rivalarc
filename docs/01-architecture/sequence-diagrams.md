# Sequence diagrams

<!-- nav:start -->
[Home](../../README.md) › [01 Architecture](README.md) › Sequence diagrams
[System architecture](system-architecture.md) →
<!-- nav:end -->

These are the end-to-end flows, reconstructed from the code. Timings and limits come from config.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-mongo-lambda-s3-redis-dark.svg">
  <img alt="Built with Instagram, MongoDB, AWS Lambda, Amazon S3, Redis" src="../../assets/stacks/instagram-mongo-lambda-s3-redis-light.svg" width="100%">
</picture>
</a>

## 1. In-app vote

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  autonumber
  participant App
  participant API as FastAPI
  participant R as Redis
  participant DB as MongoDB
  participant OS as OneSignal
  App->>API: POST vote {faceoff_id, entry, stableDeviceId} + Bearer JWT
  API->>R: jti blacklisted? load session(user, device)
  API->>API: rate limit (per route)
  API->>DB: read face-off
  alt voting_mode == instagram-voting
    API-->>App: 409 reason=vote_on_instagram
  else status != live or end_time passed
    API-->>App: reason=faceoff-closed
  else entry missing / disabled
    API-->>App: reason=invalid-entry
  else
    API->>DB: previous vote by this voter?
    alt no previous vote
      API->>DB: insert vote
    else same entry
      API->>DB: delete vote (toggle off)
    else other entry
      API->>DB: replace vote (switch)
    end
    API->>DB: reconcile: newest vote per voter → rewrite entry totals
    API->>OS: push to creator (not on self-vote)
    API->>DB: add/remove in-app notification
    API-->>App: {status: success, response: voted | not-voted}
  end
```

## 2. Email login, refresh rotation and reuse detection

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  autonumber
  participant App
  participant API
  participant R as Redis
  App->>API: POST login {identifier, password, device_id}
  API->>API: bcrypt verify
  API->>API: mint access (15 min) + refresh (30 d), each with a jti
  API->>R: SET session:{user}:{device} {refresh_jti, ...} TTL 30 d
  API-->>App: tokens (stored in Keychain/Keystore)
  Note over App,API: later, access token expires
  App->>API: POST refresh (Bearer refresh token)
  API->>R: refresh jti blacklisted?
  API->>R: session.refresh_jti == presented jti?
  alt mismatch (an old token was replayed)
    API->>R: blacklist jti, revoke the device session
    API-->>App: reason=refresh-reused → force login
  else match
    API->>R: blacklist old jti, store new refresh_jti
    API-->>App: new access + refresh
  end
```

## 3. Instagram creator login (mobile)

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  autonumber
  participant App
  participant IG as Instagram OAuth
  participant API
  participant DB as MongoDB
  App->>IG: Business Login (instagram_business_basic)
  IG-->>App: redirect with code
  App->>API: POST /auth/instagram/mobile-token {code}
  API->>IG: exchange code → short-lived → long-lived token (~60 d)
  API->>IG: GET profile (id, username)
  API->>DB: find user by Instagram id (unique sparse index)
  alt not found and identity not in deleted-identities
    API->>DB: create creator account (Instagram-only login)
    Note right of DB: concurrent first logins: unique index + re-read
  end
  API->>DB: store token server-side with expiry
  API-->>App: RivalArc access + refresh JWTs
```

## 4. Weekly submission cycle → face-offs

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  autonumber
  participant C as Creator
  participant API
  participant DB as MongoDB
  participant EB as EventBridge
  participant T as Cycle engine (Lambda)
  participant W as Win-check (Lambda)
  C->>API: submit Instagram post to a category
  API->>DB: insert entry (unprocessed) — unique per user+category while open
  EB->>T: rollover at deadline
  T->>DB: open the next window (Sunday-anchored, 7-day cadence or admin override)
  T->>EB: schedule processing (deadline + delay)
  EB->>T: process
  T->>DB: recover stale "matching" claims (> 30 min)
  T->>T: group by (category, media type) → shuffle → pair (never same user)
  loop each pair
    T->>DB: claim A, then B (conditional unprocessed→matching)
    T->>DB: re-check both owners still eligible (linked, active)
    T->>DB: insert face-off (create_attempt_id = sorted ids) → live, 7 days
    T->>EB: schedule win-check at end_time + 10 min
    T->>DB: mark both entries processed
  end
  Note over T: an odd one out stays unprocessed for the next cycle
  EB->>W: win-check(faceoff_id)
```

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> 5. Win check (deciding the result)

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  autonumber
  participant EB as EventBridge
  participant W as Win-check Lambda
  participant DB as MongoDB
  participant META as Meta Graph API
  EB->>W: {trigger_type: win_check, faceoff_id}
  W->>DB: load face-off
  alt already completed
    W->>W: redeliver any undelivered notifications (self-heal), exit
  else live
    W->>DB: unique votes (newest per voter) → app counts
    opt instagram-voting / both-voting
      W->>META: read poll results for the published media
    end
    W->>W: resolve: highest wins, tie or zero votes → draw
    W->>DB: TRANSACTION: live→completed (guarded), result, stats, won refs, ArcCoins
    Note right of DB: retried up to 3x on TransientTransactionError
    W->>DB: notification intents (entrants + voters on each side)
    W->>W: dispatch push + in-app (outbox for retries)
  end
```

## 6. Instagram DM entry intake

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  autonumber
  participant U as Creator (Instagram DM)
  participant META as Meta
  participant API
  participant DB as MongoDB
  U->>META: DM: media + #category
  META->>API: POST /ig/webhook (X-Hub-Signature-256)
  API->>API: HMAC verify against configured app secrets
  API->>DB: store event (unique event_key / mid) → 200 fast
  API->>DB: claim ready events (status, next_attempt_at)
  API->>API: state machine: collecting ↔ needs_category (5-min window)
  API->>META: download media from the signed URL immediately → S3 (URL never persisted)
  API->>DB: entry created, reply ledger row
  API->>META: send reply (confirmation retried up to 96x, guidance 3x)
```

## 7. Publishing a face-off to Instagram

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  autonumber
  participant ADM as Admin
  participant API
  participant L as Media Lambda
  participant S3
  participant META as Graph API (Facebook Login)
  ADM->>API: pair two entries → create Instagram face-off
  API->>DB: ig_faceoffs row (one active per account)
  API->>L: invoke {mode: faceoff}
  L->>L: acquire run (run_id + 10-min lease)
  L->>L: steps: creator_accounts → links → download → render (Chromium/FFmpeg) → upload
  L->>S3: slides (1080 canvas, template v5)
  L->>META: create a child container per slide → wait FINISHED (≤150 s)
  L->>META: create carousel container (+ poll if voting uses Instagram)
  L->>META: publish (if the response is lost: wait 120 s, then recover by listing recent media)
  L->>META: verify the poll attachment exists
  L->>DB: create the native app face-off (app_record), notify creators
```

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](system-architecture.md)
- [System design](system-design.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Media pipeline: upload → compress → moderate → serve](../05-systems/media-pipeline.md)
- [Scheduling and the win check](../05-systems/scheduling-and-win-check.md)
- [Weekly submission cycles and blind matching](../05-systems/submission-cycles.md)
- [Real-time voting](../05-systems/voting.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

<!-- related:end -->
