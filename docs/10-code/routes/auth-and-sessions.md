# Route logic: sign-up, sign-in and sessions

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Route logic: sign-up, sign-in and sessions
← [Route logic: deactivate, delete and restore an account](account-lifecycle.md)  ·  [Route logic: weekly cycle submission and review](cycle-submission-and-review.md) →
<!-- nav:end -->

How the account and session routes behave: what each takes, what it returns, the rules it enforces and the order it does things in. Written from the handler code; the one-line summary of every route is in the [route index](../reference/route-index.md).

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

These routes turn a person into an authenticated device session. They share one idea: a short-lived access token, a rotating refresh token, and a per-device session record in Redis that both must agree with. Sign-up state lives in Redis too, in a temporary hash that expires after 15 minutes, so a half-finished sign-up never writes a user row.

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  participant A as App
  participant API as API
  participant R as Redis
  participant M as MongoDB
  A->>API: check-dob (day, month, year)
  API->>R: signup:{id} = date of birth
  A->>API: check-email (email)
  API->>M: email already used?
  API->>R: store email + one-time code (15 min)
  API-->>A: code emailed
  A->>API: verify-email (code)
  API->>R: mark verified
  A->>API: username
  API->>M: username free?
  A->>API: verify-password (password)
  API->>R: hold password for the final step
  API->>M: create user
  API->>R: create device session
  API-->>A: access + refresh token
```

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> Sign-up (five steps, one Redis hash)

All five steps are `POST` routes under `/api/auth/new-account/`, signed out, keyed by a `signup_id`.

| Step | Route | Input | Rules and effects | Output |
|---|---|---|---|---|
| 1 | `check-dob` | `day`, `month`, `year`, optional `registerType` | Rejects an impossible date; requires the person to be at least 13. For Google, Apple or Instagram sign-up the `signup_id` must already exist; otherwise a new UUID is created. Stores the date in the signup hash. | `signup_id` |
| 2 | `check-email` | `signup_id`, `email` | Lower-cases the email, rejects one already in use, rejects an expired signup session. Generates a one-time code, stores it with the email and resets the hash to 15 minutes, then emails the code. | `signup_id`, or an error if mail fails |
| 3 | `verify-email` | `signup_id`, `otp` | Compares the code as text; marks the hash `verified`. | `signup_id` |
| 4 | `username` | `signup_id`, `username`, optional `registerType` | Requires the email step to be verified. Username must be 7 to 20 characters of lower-case letters, digits, dots, hyphens or underscores, and unused. For Google, Apple and Instagram sign-up this step creates the account and the session (create-face-off and native access start switched off). For email sign-up it stores the username in the signup hash and extends the session to 30 minutes. | tokens for third-party sign-up; `signup_id` and `username` for email sign-up |
| 5 | `verify-password` | `signup_id`, `password`, optional `device_id` | Requires length of at least 8 plus upper case, lower case, a digit and one of `@ $ ! % * ? &`; lists every missing rule in one message. It then runs the final step in the same request: checks that email, username, date of birth, verified flag and password are all present, checks neither email nor username exists, creates the user (the password is hashed there), adds `email` to the user's sign-in methods, deletes the signup hash, and creates the session and tokens. | tokens, as for login |
| – | `username-suggestions` | `signup_id` | Suggests free usernames; fails if the signup session expired. | list of names |

Instagram sign-up differs in one way: after creating the user, the handler stores the Instagram identity on it and switches on cycle-mode access. If another account already holds that Instagram identity, the new user row is deleted again and the person gets an "already linked to another account" error. That makes the unique index on the Instagram id the final arbiter, not a pre-check.

## Sign-in

| Route | Input | Flow | Output and errors |
|---|---|---|---|
| `POST /api/auth/login` | `input` (email or username), `password`, header `X-Device-ID` | Lower-cases `input`; looks the user up by email or username; **checks account state before the password**; verifies the password hash; creates access and refresh tokens; reads the refresh token's id and expiry; computes the feature access flags (create-face-off access, native and cycle mode); stores the device session. | `token`, `refresh_token`, `username`, `app_version` and the access flags. A missing user and a wrong password return the **same** message ("Account not found or Invalid credentials"), so the route does not reveal which accounts exist. |
| `POST /api/auth/tp-signin` | `authType` (Google or Apple), `token`, `email` | Rejects an unknown `authType` or a missing token, verifies the provider token server-side, then goes through one shared function for all providers. | `newAccount: false` plus tokens for a known user; otherwise a fresh `signup_id` already marked verified, for the sign-up steps above. |
| `POST /api/auth/google-signin_`, `apple-signin`, `finish-google-signup`, `finish-apple-signup` | provider token, then username and age | The earlier provider-specific versions of the same flow. | Same shape as above. |

**The shared third-party path** looks the user up by the provider's own account id first and by email second, which is what lets a person whose email changed still get in. It then enforces account kind: an Instagram sign-in is only allowed for **creator** accounts, and Google or Apple is refused for creator accounts. Accounts that are deactivated or scheduled for deletion get a specific message instead of a session:

| Account state | Reason code | Meaning |
|---|---|---|
| Deactivation still processing | `deactivation_processing` | try again once the notice arrives |
| Deletion still processing | `delete_processing` | wait, then restore |
| Deactivated | `reactivation_required` | offers reactivation |
| Scheduled for deletion | `restore_account` | offers restore |
| Deleted or being deleted | `account_unavailable` | contact support |

## Keeping a session alive

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/routes/auth-and-sessions/keepinga-1-dark.svg">
  <img alt="Diagram: Refresh token → Valid refresh type, has username and jti? → refresh-expired → Jti on blacklist?" src="../../../assets/pages/10-code/routes/auth-and-sessions/keepinga-1-light.svg" width="100%">
</picture>

- **`POST /api/auth/refresh-token`** (bearer = refresh token). The order of the checks above is the order in the code. Reuse detection is the `refresh-reused` branch: a refresh token that was already rotated no longer matches the id stored on the session. On success the old refresh id goes on a Redis blacklist for the remaining life of a refresh token, a new access and refresh pair is issued and the session's stored id and `last_refresh` time are replaced. Errors carry stable `reason` codes the app branches on: `missing-token`, `refresh-expired`, `refresh-revoked`, `session-missing`, `refresh-reused`, `refresh-error`.
- **`POST /auth/refresh`** is the browser version for the web pages: the same rotation for the web pages' same-origin contract.
- **`GET /api/auth/auto-login`** (bearer = access token, which may be expired). Decodes the token while allowing expiry, rejects a wrong token type or a blacklisted id, loads the device session **without recreating it**, re-checks account state, requires the session to be flagged logged in, refreshes the access flags, and updates `last_seen`. It issues a new access token only when fewer than 600 seconds remain or the token has expired. Reasons: `missing-token`, `invalid-token`, `token-blacklisted`, `session_expired`, `user_not_found`, `not_logged_in`.
- **`POST|GET /api/auth/logout`** deletes only the **current device's** session, blacklists that session's refresh id and the access token's id, and leaves other devices signed in. If the session is already gone it still succeeds ("already inactive"), so logout is safe to retry. `POST /auth/logout` is the best-effort browser version that accepts a refresh token without a bearer header.

## Password reset and email change

| Route | Input | Flow |
|---|---|---|
| `reset-password/verify-user` | `input` (email or username) | Finds the user, creates a `reset_password_id`, stores the email and a one-time code in Redis for 15 minutes and emails the code. "Account not found" if absent. |
| `reset-password/resend-otp` | `reset_password_id` | Issues a fresh code for the same reset session. |
| `reset-password/verify-otp` | `reset_password_id`, `otp` | Marks the reset session verified. |
| `reset-password/verify-password` | `reset_password_id`, `password` | Requires the verified flag, the stored email and the same password strength rule as sign-up, updates the password, deletes the reset session. |
| `user/email/update/initiate` and `verify` | new email, then a temporary id and the code | Same code-in-Redis pattern for the signed-in user; rejects an email that already exists. |
| `auth/link-provider` | provider token | Refuses creator accounts (email only) and refuses a provider identity already linked to another account. |
| `user/email/remove` | – | For Instagram creators only: removes the optional email and password credential. |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design notes

- **Redis for unfinished state, MongoDB for finished state.** A user row exists only after the last step succeeds, so abandoned sign-ups leave nothing behind and need no cleanup job.
- **Account state is checked before the password**, so a deactivated person gets an actionable message, not a generic failure. The trade-off is that it reveals that an account exists once the correct identifier is given.
- **One session per device**, keyed by username and device id. This is what makes per-device logout and refresh-reuse detection possible.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- The password passes through the Redis signup hash, in clear text, for the length of the final request, until the account is created and the hash is deleted. Hashing before it is stored there would remove that window.
- The older provider-specific sign-in routes and the newer shared one both exist, so behaviour has to be kept in step in two places.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| Signup session older than 15 minutes | "Signup session expired", the person restarts at step 1 |
| Wrong one-time code | error; the code stays valid until the session expires |
| Mail provider fails | error on step 2; nothing was created |
| Same refresh token used twice | `refresh-reused`; the second caller is signed out of that device |
| Redis unavailable | sign-up and refresh fail; reads that do not need a session are unaffected |

<!-- related:start -->
---
## Related documents

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)

**Code reference**
- [Route index: all 305 HTTP routes](../reference/route-index.md)
- [Route logic: deactivate, delete and restore an account](account-lifecycle.md)
- [Route logic: weekly cycle submission and review](cycle-submission-and-review.md)

<!-- related:end -->
