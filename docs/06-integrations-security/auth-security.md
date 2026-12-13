# Auth and security model

<!-- nav:start -->
[Home](../../README.md) › [06 Integrations and security](README.md) › Auth and security model
[Meta / Instagram integration guide](meta-instagram-integration.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/redis-instagram-nginx-lambda-cloudflare-dark.svg">
  <img alt="Built with Redis, Instagram, nginx, AWS Lambda, Cloudflare" src="../../assets/stacks/redis-instagram-nginx-lambda-cloudflare-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

This document explains how a person proves who they are, how that proof is carried on every request, how it is revoked, and what protects the surrounding edge. The design goals: **short-lived credentials, per-device sessions, safe-by-default failure, and replay detection**.

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  participant App
  participant API
  participant Redis
  App->>API: sign in (password / Google / Apple / Instagram)
  API->>Redis: create device session (stores current refresh id)
  API-->>App: access token (15 min) + refresh token (30 d)
  App->>API: request + access token
  API->>Redis: revoked? session exists?
  App->>API: refresh (access expired)
  API->>Redis: old id revoked, new id stored
  API-->>App: new pair
  Note over API,Redis: Old refresh token replayed = device signed out
```

## Identities

| Method | Notes |
|---|---|
| Email and password | Passwords hashed with **bcrypt and a per-password random salt**; plain text is never stored. Multi-step signup with an emailed one-time code |
| Google, Apple | The provider token is verified server-side; provider account ids are **unique sparse indexes**, and a provider can be linked to an existing account |
| Instagram (creators) | Separate creator accounts, never merged with personal accounts ([ADR-008](../04-decisions/008-creator-accounts-separate.md), [Meta integration](meta-instagram-integration.md)) |
| Operator access | The cycle admin routes need a normal bearer token plus an admin flag; the Instagram publish dashboard accepts any valid session by policy and is bounded by Meta OAuth; TestOps has its own session login ([admin tooling](../05-systems/admin-tooling.md)) |

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Signup flow

Registration is a **server-side state machine**, so the client can't skip steps:
1. A **signup id** is created, backed by a Redis hash with a **15-minute** expiry (extended to 30 minutes at the username step).
2. **Date of birth** is validated and a **13+ age gate** applied.
3. **Email** is checked for uniqueness (and disposable domains rejected), a one-time code is generated and emailed, and the hash records it.
4. **Code verification** marks the session `verified`; later steps refuse to proceed without it.
5. **Username** is validated, suggestions of up to three available alternatives can be offered, and uniqueness is checked.
6. **Password** is validated and hashed; only then is the user document created.
Expired or missing signup state returns a clear "restart registration" error rather than a half-created account.

## Username rules

**7 to 20 characters**, lowercase letters, digits, dots, hyphens and underscores. A **reserved-words list** stops names colliding with app routes, and impersonation keywords such as `admin` and `support` are rejected.

## Tokens

| Token | Lifetime | Signed with | Claims |
|---|---|---|---|
| Access (mobile) | 15 minutes | Access secret | subject, username, device id, unique id (`jti`), type, issued and expiry times |
| Access (web) | 24 hours | Access secret | same |
| Refresh | 30 days | **A different secret** | same, type `refresh` |

- HS256, with a small clock-skew leeway configured.
- **Separate secrets** mean a leaked access secret can't mint refresh tokens.
- The `type` claim stops a refresh token being used as an access token and vice versa.
- All lifetimes, the algorithm and the Redis prefixes are **configuration**, not constants.

## <img src="../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> What every protected request checks

1. A bearer header is present and well formed.
2. Signature and expiry verify.
3. The payload has username, device id and `jti`.
4. The `jti` is **not on the revocation list**.
Failures return structured 401 errors with a machine-readable reason the app uses to decide whether to refresh or sign out.

## Device-bound sessions

Redis holds one session per **user and device** ([caching](../05-systems/caching.md)). It records the **current refresh token id**, plus web-session flags. Because sessions are per device, you can sign out one phone without touching another, and a stolen token is useful only for the device it was issued to.

## Refresh rotation with replay detection

```text
present refresh token
  ├─ type must be "refresh"; username and id must exist
  ├─ id on revocation list?            → reject
  ├─ no session for this device?       → reject (expired or revoked)
  ├─ id ≠ session's current id?        → REPLAY: delete device session, revoke id, sign device out
  └─ otherwise: revoke old id, issue new pair, store new refresh id
```
A refresh token is **single-use**. If an attacker and the real user both hold a copy, whoever uses it second triggers the replay branch, and the whole device session is destroyed. The user signs in again; the attacker is locked out. This is the standard refresh-token-family defence, implemented without a database table.

## Logout, deactivation and global revocation

- **Logout** revokes the refresh id (with expiry equal to its remaining lifetime), deletes the device session, and is **idempotent**: if tokens are already expired or invalid, it still succeeds and the client clears local credentials.
- **Deactivation** revokes the current access token and marks the session logged out.
- **Sensitive changes** can revoke every session for a user by scanning that user's session keys and revoking each refresh id.
- Revocation entries expire on their own, so the list is bounded ([caching](../05-systems/caching.md)).

## One-time codes and recovery

- Email-change and reset flows use **short-lived Redis state**, with an **attempt counter capped at 5**; after that the user must wait and retry. Attempts left are returned so the UI can show them.
- Codes are single-use and expire.

## Provider sign-in and handoffs

- Google and Apple tokens are verified against the provider.
- Instagram sign-in uses **a random state value consumed atomically** and, for the web, a **one-time handoff code** exchanged once ([Meta integration](meta-instagram-integration.md), [web](../05-systems/web-and-marketing.md)).

## Secrets management

- Runtime secrets come from **environment variables** (one `.env`, read by the deploy script and never committed) and **AWS Secrets Manager** for the Lambdas.
- Host Instagram DM credentials are **encrypted at rest**.
- Signed Meta media URLs are never persisted.
- A configuration test asserts the config layout carries no secrets.
- Rotation and scanning practices are tracked as an operations priority in the [roadmap](../09-product/roadmap-and-open-problems.md).

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Transport and edge

Cloudflare in front, an nginx reverse proxy, the app bound to `127.0.0.1` by default, and the container running as a **non-root** user. CORS is restricted to known origins. The real client IP is resolved only through **trusted proxy ranges** ([rate limiting](rate-limiting-abuse.md)).

## Threat model summary

| Threat | Mitigation |
|---|---|
| Stolen access token | 15-minute life; revocable by id |
| Stolen refresh token | Single use plus replay detection; per-device session |
| Password database leak | bcrypt with salt |
| Forged or replayed OAuth callback | Random state, consumed atomically |
| Account enumeration and brute force | Attempt caps, rate limits |
| Spoofed client IP | Forwarded headers trusted only from known proxies |
| Under-age signup | Age gate |
| Impersonation | Reserved words, separate creator accounts |

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps (honest)

| Gap | Risk | Fix |
|---|---|---|
| Security-headers module (CSP, HSTS, X-Frame-Options) is written but **not wired** as middleware | Weaker browser-side protection on HTML routes | Register it as middleware |
| Session cookie `https_only` defaults to false | Cookie could travel over plain HTTP if TLS is misconfigured | Default to true in production |
| Mobile refresh token stored in general app storage | Readable on a compromised device | Move to the Keychain or Keystore |
| Usernames used as foreign keys | Renames are risky | Migrate references to an immutable user id |
| Symmetric (HS256) signing | Every verifier needs the secret | Consider asymmetric signing if more services verify tokens |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Sequence diagrams](../01-architecture/sequence-diagrams.md)
- [Database schema (MongoDB)](../02-data/database-schema.md)
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](../04-decisions/007-instagram-business-login-identity.md)
- [ADR-008: Creator accounts are permanently separate](../04-decisions/008-creator-accounts-separate.md)

**Core systems**
- [Admin tooling](../05-systems/admin-tooling.md)
- [Caching and Redis](../05-systems/caching.md)
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)
- [Web properties](../05-systems/web-and-marketing.md)

**Integrations and security**
- [Meta / Instagram integration guide](meta-instagram-integration.md)
- [Privacy and data handling](privacy-data-handling.md)
- [Rate limiting and abuse prevention](rate-limiting-abuse.md)

**Product**
- [Features](../09-product/features.md)
- [Roadmap and open problems](../09-product/roadmap-and-open-problems.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../10-code/backend/app-bootstrap.md)
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../10-code/deploy/docker-and-deploy.md)
- [Lambda: account operations](../10-code/lambdas/account-operations.md)
- [Map 4: integrations](../10-code/maps/4-integrations.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](../10-code/mobile/requests-layer.md)
- [Environment variables: names and who reads them](../10-code/reference/environment-variables.md)
- [Route logic: deactivate, delete and restore an account](../10-code/routes/account-lifecycle.md)
- [Route logic: sign-up, sign-in and sessions](../10-code/routes/auth-and-sessions.md)

<!-- related:end -->
