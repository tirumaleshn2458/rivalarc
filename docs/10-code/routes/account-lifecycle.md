# Route logic: deactivate, delete and restore an account

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Route logic: deactivate, delete and restore an account
← [Route index: all 305 HTTP routes](../reference/route-index.md)  ·  [Route logic: sign-up, sign-in and sessions](auth-and-sessions.md) →
<!-- nav:end -->

The three routes that take an account out of use and bring it back, and the Lambda work behind them. Written from the handler code and the account-operations Lambda; the one-line summary of every route is in the [route index](../reference/route-index.md), and the Lambda itself is on the [account operations page](../lambdas/account-operations.md).

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

The API route changes account state and starts the work; the Lambda does the slow cleanup. The route never waits for it. That split keeps the request fast and lets the cleanup be retried, but it means the account passes through intermediate states that other code has to understand.

```mermaid
%%{init: {"theme":"neutral"}}%%
stateDiagram-v2
  [*] --> active
  active --> deactivation_pending: deactivate (Lambda starts)
  deactivation_pending --> deactivated: cleanup finished
  deactivated --> active: restore (password)
  active --> scheduled_delete: delete (30-day schedule created)
  scheduled_delete --> active: restore before the date
  scheduled_delete --> permanently_deleted: schedule fires
```

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

| Route | Input | Output | Auth |
|---|---|---|---|
| `POST /api/deactivate-account` | none (the account comes from the session) | `{status: "success"}` or a failure with a reason | bearer |
| `POST /api/delete-account` | none | same | bearer |
| `POST /api/restore-account` | `input` (or `username`) and `password` | same | none; the password is the credential |

### Deactivate

1. The user must exist (`user_not_found`).
2. **Blocked while in a live tournament:** an active tournament entry returns `active_tournament_entry` and nothing changes.
3. The route writes a baseline state (active, not deactivated, stage `pending`) so a stale half-finished state from an earlier attempt cannot leak into this one.
4. It invokes the account-operations Lambda **asynchronously** with `deactivate_account`.
5. If the invoke succeeds, every session of the user is invalidated, the current access token is revoked and the session is marked logged out. If the invoke fails, the baseline state is restored and the caller gets `deactivation_dispatch_failed`, so a failed dispatch never leaves a logged-out but still-active account.
6. A confirmation email is sent last; a mail failure does not undo the deactivation.

The Lambda then marks the account `deactivation_pending`, removes the user's tournament entries, face-off requests, face-offs, other activity and relations, deletes profile media, clears push tokens, and finally sets the status to `deactivated`.

### Delete

Same validation as deactivate, then:
1. A **30-day permanent-delete schedule** is created first (`delete_schedule_failed` if it cannot be, with nothing else changed).
2. Creator accounts have their unprocessed cycle entries removed; other accounts have their Instagram connection cleaned up.
3. The user document is set to `scheduled_delete` with the request time, the scheduled date and the schedule name.
4. If that write matches no document, the schedule is deleted again.
5. The Lambda is invoked with `delete_account_deactivation_cleanup`. If the invoke fails, the schedule is deleted and the user document is restored (`delete_cleanup_dispatch_failed`).
6. Sessions and the current token are revoked and a confirmation email is sent.

For a **creator** account the Lambda skips the destructive cleanup during the 30 days ("deletion is restorable"); the pending entries were already removed by the route. For other accounts the same cleanup as deactivate runs. When the schedule fires, the Lambda permanently deletes the account; a separate sweep operation also finds accounts whose scheduled date has passed. The permanent-delete step first claims the user document so two runs cannot delete the same account.

### Restore

1. The user must exist and the **password must verify** (`invalid_password`).
2. The status must be `deactivated` or `scheduled_delete`, otherwise `restore_not_available`.
3. For a scheduled delete, the schedule is cancelled first. If the cancel fails the route stops with `delete_schedule_remove_failed` and the account stays scheduled.
4. The user document is reset to active.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design notes

- **Rollback on every failed dispatch.** The two destructive routes restore their own state if the Lambda cannot be started.
- **Schedule before state.** For delete, the schedule is created before the user is marked, and removed if the mark fails, so the system never holds a marked account without a deletion date.
- **The tournament check runs twice**, in the route and in the Lambda, because a tournament entry can appear between the two.
- **Idempotent Lambda entry:** unknown operations return `unsupported_operation`; unexpected errors are logged with context and re-raised so retries and alarms see them.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- Restore resets the account flags; it does not bring back content the cleanup already deleted (face-offs, activity, relations, profile media) for non-creator accounts.
- The deactivate route first writes an "active" baseline, so for a moment between that write and the Lambda's first update the document looks active even though a deactivation was requested.
- The email is sent after sessions are revoked; if mail fails, the person gets no confirmation.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| Live tournament entry | refused with `active_tournament_entry` |
| Lambda cannot be invoked | state rolled back; request fails with a dispatch reason |
| Schedule cannot be created or removed | request fails with a schedule reason; no partial state kept |
| Restore with wrong password | `invalid_password`; nothing changes |
| Restore after permanent delete | the account no longer exists (`user_not_found`) |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../../03-api/api-reference.md)

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)

**Code reference**
- [Lambda: account operations](../lambdas/account-operations.md)
- [Route index: all 305 HTTP routes](../reference/route-index.md)
- [Route logic: sign-up, sign-in and sessions](auth-and-sessions.md)

<!-- related:end -->
