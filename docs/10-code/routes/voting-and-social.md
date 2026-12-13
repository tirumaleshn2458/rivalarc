# Route logic: voting, follows, blocks and comments

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Route logic: voting, follows, blocks and comments
← [Route logic: Instagram face-off publishing and the message webhook](instagram-publishing-and-webhook.md)  ·  [TestOps: backend (internal admin API)](../testops/backend.md) →
<!-- nav:end -->

The write routes that make the app social: casting a vote, following, blocking and commenting. Written from the handler and database code; the one-line summary of every route is in the [route index](../reference/route-index.md), and the design reasoning for votes is in [voting](../../05-systems/voting.md).

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Each route here is small, and the engineering is in what they refuse to do. Votes are one document per voter per face-off and totals are recomputed from them; a follow is one document per pair; a block removes the follow relationship in both directions and deletes the shared face-offs. Side effects (a notification, a push) are sent after the main write and never decide its result.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/routes/voting-and-social/purposea-1-dark.svg">
  <img alt="Diagram: post_vote → face-off found, live, not past end time, entry exists and enabled? → Reason code: faceoff-not-foun" src="../../../assets/pages/10-code/routes/voting-and-social/purposea-1-light.svg" width="100%">
</picture>

## Voting

**`POST /api/post_vote` and `/api/post_vote/v2`** (same handler). Input: `faceoff_id` and `username` (the entrant being voted for). The voter is the signed-in user.

Rules, in code order:
1. A face-off whose voting mode is Instagram returns `vote-on-instagram`; it cannot be voted on in the app.
2. `canVote`: the face-off must exist (`faceoff-not-found`), be in status `live` and not past its `end_time` (`faceoff-closed`), have entries (`invalid-faceoff`), and the chosen entrant must be one of them and not disabled (`invalid-entry`).
3. If the voter has no vote, one is inserted. If they already voted for the **same** entrant, the vote is **removed** (a toggle) and the result is `not-voted`. If they voted for the **other** entrant, the vote is changed in place, because the vote document is upserted on `(faceoff_id, voted_by)`.
4. After every change the entrants' totals are **recounted from the vote documents** (newest vote per voter wins) and written back to the face-off, instead of being incremented. A crashed or repeated request cannot make a total drift.

Output: `{"response": "voted" | "not-voted" | <reason code>}`, or `{"status": "failed"}` on an unexpected error.

Side effects: when the result is `voted` and the voter is not the entrant, a push notification is sent and an in-app notification is added for the entrant. For any other result the handler removes the matching notification. That branch also runs for rejected votes, such as a closed face-off.

## Follows and blocks

| Route | Input | Flow | Output |
|---|---|---|---|
| `POST /api/follow-user` | `username` | Refuses to follow oneself. Checks the target exists. If a follow document exists it **removes it** (toggle) and returns `follow: false`; otherwise inserts one and returns `follow: true`. A new follow creates a `follow` notification with a dedupe key built from both usernames, so following, unfollowing and following again does not stack notifications. | `{status, follow}` |
| `POST /api/remove-follower` | `username` | Removes the other user's follow of the caller. | `{status}` |
| `POST /api/block-user` | `username` | Inserts a block document, **then removes both follow directions** between the two users, then deletes every face-off between them. | `{status}` |
| `POST /api/unblock-user` | `username` | Removes the block. Follows and deleted face-offs are not restored. | `{status}` |
| `/api/retrieve-blocked-users` | – | Lists the caller's blocked users. | list |
| `/api/report-user`, `/report-faceoff`, `/report-comment` | the item's id | Files a report document for review. | `{status}` |

## Comments

**`POST /api/post-comment`** inserts a comment document with the text, the face-off, whom it replies to, the author and a timestamp, then adds a notification. `get-comments` returns a face-off's comments with their details parsed for display; `delete-comment` removes one; `report-comment` files a report.

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Notifications created by these routes

The shared helper `create_notification` applies the same four rules for every kind: no receiver means `invalid-receiver`; an actor equal to the receiver is skipped as `self-notification`; kinds that require metadata fields return `missing-metadata` when one is absent; and the dedupe key makes a repeated event a `duplicate` instead of a second row. An insert failure returns `insert-failed`. Delivery, expiry and push are covered in [notifications](../../05-systems/notifications.md).

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design notes

- **Totals are derived, never accumulated.** The recount reads the vote documents, not the previous total, so a lost or repeated write heals itself on the next vote. See [incident 002](../../08-incidents/002-stale-count-overwrite.md) and [incident 003](../../08-incidents/003-duplicate-vote-race.md) for the bugs this replaced.
- **Toggle semantics** (same vote twice removes it) keep the route stateless: the client sends the same request either way.
- **Blocks cascade in the write path** so no later read has to filter blocked users out of shared content.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- The vote handler removes the entrant's notification for every non-`voted` result, including rejected votes.
- Follow and unfollow are one route, so a client that retries after a timeout can flip the state back. The response's `follow` flag lets the app reconcile.
- Unblocking does not restore deleted face-offs.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| Vote on a closed or missing face-off | reason code in `response`, no write |
| Two simultaneous votes from one user | one document per `(face-off, voter)`; the unique upsert key leaves one |
| Notification service fails | the vote or follow still succeeds |
| Self-follow or self-notification | refused or skipped |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../../03-api/api-reference.md)

**Core systems**
- [Notifications](../../05-systems/notifications.md)
- [Real-time voting](../../05-systems/voting.md)

**Incidents**
- [002: Vote counts overwritten from a stale copy](../../08-incidents/002-stale-count-overwrite.md)
- [003: Duplicate votes under concurrent requests](../../08-incidents/003-duplicate-vote-race.md)

**Code reference**
- [Route index: all 305 HTTP routes](../reference/route-index.md)
- [Route logic: face-off creation and media upload](faceoff-upload-and-creation.md)
- [TestOps: backend (internal admin API)](../testops/backend.md)

<!-- related:end -->
