# Route logic: weekly cycle submission and review

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Route logic: weekly cycle submission and review
← [Route logic: sign-up, sign-in and sessions](auth-and-sessions.md)  ·  [Route logic: events, tournament events and event entries](events-and-tournament-entries.md) →
<!-- nav:end -->

The routes a creator uses to enter the weekly cycle with an Instagram post, and the routes a reviewer uses to approve or redirect entries. Written from the handler and service code; the one-line summary of every route is in the [route index](../reference/route-index.md), and the design is in [submission cycles](../../05-systems/submission-cycles.md).

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

An entry is a pointer to a post on the creator's own Instagram account, not an upload. The API refreshes that post from Instagram, checks the week's rules, and stores a pending entry that the matching job later pairs with another creator's entry in the same category.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/routes/cycle-submission-and-review/purposea-1-dark.svg">
  <img alt="Diagram: Submit entry → Account connected and not blocked? → Not entitled / submission blocked → Entry window open?" src="../../../assets/pages/10-code/routes/cycle-submission-and-review/purposea-1-light.svg" width="100%">
</picture>

## Submit an entry

**Input:** `category` (key), `media_id` (the Instagram post), `consent` (must be exactly `true`), optional `caption`.

Checks, in code order:
1. The caller must have a connected Instagram account (`not entitled` otherwise) and must not carry the submission-blocked flag. Both return HTTP 403 with a machine-readable reason.
2. The entry window must be open. The window state is cached in the process and refreshed once the cached week has passed its close time; if no window can be loaded the call fails closed.
3. Consent must be exactly `true`; the category must exist and a media id must be present.
4. The category must be active.
5. **One entry per user per weekly session**, when the submission mode is single-entry. The session key is the ISO date of the Sunday that starts the current UTC week. An existing entry in status `unprocessed`, `matching` or `processed` for that key blocks a second one.
6. **One live entry per category**: another entry of the same user in that category that is still `unprocessed` or `matching` blocks it.
7. **Post reuse:** a post already `processed` is refused ("already used in a battle"); one `unprocessed` or `matching` is refused as already pending.
8. The post is fetched again from Instagram using the stored credential, so the stored URL, type and timestamp come from the provider and not from the client. The media type must be accepted by the category.
9. The entry is inserted with consent text and time, source account, review state and the configured submission and review modes.

**Output:** the new entry's details on success. **Errors:** a JSON body with `reason`; the codes are consent required, invalid entry, category not active (409), entries closed (409), reconnect required (409), provider error (502), and a generic submission failure (500).

A duplicate-key error on insert re-runs the same validation, so a race between two submissions returns the same friendly message as the sequential case.

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> Entry lifecycle

| State | Meaning | Set by |
|---|---|---|
| `unprocessed` | waiting for matching | submit |
| `matching` | picked up by the matching job | matching job |
| `processed` | used in a face-off | matching job |

Review state is separate from processing state: `pending`, then `approved`, or the entry is dismissed or moved.

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Review routes

Every review route first loads the caller and requires either the cycle-admin flag or the platform admin flag (403 `admin_required` otherwise).

| Action | Rule | Result |
|---|---|---|
| Approve | Updates only when the entry is still `pending`; the conditional update is the guard | `approved: true`, or 404 `entry_not_pending` if it was already reviewed |
| Dismiss | Entry must be an Instagram entry that is still `unprocessed` (409 otherwise) | marks the entry dismissed so matching skips it |
| Flag category mismatch | Entry must be `pending` or `approved`. Picks a random other category that accepts this media type and moves the entry there; if none accepts it, flags it for manual attention and excludes it from matching | new category, or `manual_attention: true` |

An entry that matching has already touched cannot be changed by any review action, which keeps a face-off from being built on an entry that is then edited.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design notes

- **The same validator serves the preview and the real submit**, so the category screen cannot say "available" and then be contradicted by the submit call.
- **Server-side provenance:** media details come from Instagram, not the request body.
- **Fail closed on the window:** if the entry window cannot be determined, submissions are refused.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- Random choice in the mismatch action means two reviewers can place the same entry in different categories on different attempts; the category-accepts-media check is the only constraint.
- The window cache is per process, so after a window change each worker refreshes on its own schedule.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| Instagram token expired | 409 with a reconnect reason; no entry created |
| Instagram unavailable | 502; no entry created |
| Two submissions race | one insert wins; the other gets the already-pending message |
| Window closes mid-request | the check happens first; a request that passed it still completes |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../../03-api/api-reference.md)

**Core systems**
- [Weekly submission cycles and blind matching](../../05-systems/submission-cycles.md)

**Code reference**
- [Route index: all 305 HTTP routes](../reference/route-index.md)
- [Route logic: sign-up, sign-in and sessions](auth-and-sessions.md)
- [Route logic: events, tournament events and event entries](events-and-tournament-entries.md)

<!-- related:end -->
