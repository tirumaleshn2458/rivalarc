# Route logic: events, tournament events and event entries

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Route logic: events, tournament events and event entries
← [Route logic: weekly cycle submission and review](cycle-submission-and-review.md)  ·  [Route logic: face-off creation and media upload](faceoff-upload-and-creation.md) →
<!-- nav:end -->

The v2 event routes: creating an event (optionally with a tournament), and the two-step upload that adds an entry to it. Written from the handler and service code; the one-line summary of every route is in the [route index](../reference/route-index.md), and the tournament design is on the [tournaments page](../../05-systems/tournaments.md).

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

An event is hosted by one user and can carry a tournament. The host can add entries for anyone who has consented; any other user can add a single entry to a tournament event while its entry window is open. Entries follow the same upload-then-finalize pattern as [face-off creation](faceoff-upload-and-creation.md), so retries are safe.

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  participant H as Host or entrant
  participant API as API
  participant DB as Database
  participant S as Scheduler
  H->>API: POST /api/v2/events (title, location, hashtag, tournament config)
  API->>DB: create event
  API->>DB: create tournament item + register on event
  API->>S: schedule first round after the entry window
  API-->>H: eventId
  H->>API: POST /api/v2/events/{id}/entries/init
  API-->>H: faceoff id + upload targets per entry
  H->>API: POST /api/v2/events/{id}/entries/{faceoff}/finalize
  API-->>H: processing, then completed
```

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

| Route | Input | Rule | Output |
|---|---|---|---|
| `POST /api/v2/events` | `title`, `location`, `featuredHashtag`; optional `note`, `sponsor {name, imageUrl}`; tournament block `{enabled, entryMediaType, entryWindowDays, roundVotingDays, privateEntry}` | Caller needs the host permission flag (403 otherwise). Title, location and hashtag are required. With tournament mode on, media type must be `image` or `video` and both day counts must be positive (`invalid-payload`). | `{event: {eventId}}` |
| `GET /api/v2/events/{id}`, `POST /api/v2/events/query` | id, or a cursor and limit | read routes, not traced beyond the handler signature | event(s) |
| `DELETE /api/v2/events/{id}` | – | not traced for this page | `{status}` |
| `POST /api/v2/events/{id}/faceoffs/query`, `DELETE …/faceoffs/{faceoff_id}` | cursor; face-off id | not traced for this page | list / `{status}` |
| `POST /api/v2/events/{id}/entries/init` | `type` (`image`, `video`, `photo` is accepted as `image`), `entry_details` list, `tournamentEntry`, `create_attempt_id`, media metadata | see below | face-off id and one upload target per entry |
| `POST /api/v2/events/{id}/entries/{faceoff_id}/finalize` | `create_attempt_id` | see below | `finalize_status`, `job_status` |
| `POST /api/v2/events/{id}/entries/finalize-status` | `faceoff_id` | read-only status | status |

### Creating an event

The event row is created first. If tournament mode is on, the route then creates the tournament item, registers it on the event, **schedules the first round for the end of the entry window**, and creates a tournament announcement. Each step has its own failure reason (`event-create-failed`, `tournament-create-failed`, `tournament-register-failed`); the failure body carries the event and tournament ids that already exist so the partial work is visible.

### Entry init

Checks, in code order:
1. Media type is `image` or `video` (`invalid-media-type`), metadata passes the same size and duration checks as normal uploads (`invalid-media-metadata`).
2. `entry_details` is a non-empty list. A tournament entry must have **exactly one** entry; a host entry may have up to 5 (`invalid-entry-count`).
3. The event exists (404 `event-not-found`).
4. **Access:** the host is always allowed. Anyone else is allowed only for a tournament entry on a tournament event that is currently accepting entries (`forbidden`, 403 otherwise).
5. For a tournament entry the media type must match the tournament's (`Tournament accepts only image entries.`).
6. **One entry per person per tournament:** an existing entry for that username returns 409 `duplicate-tournament-entry` ("delete the previous entry and re-upload").
7. A previous attempt with the same `create_attempt_id` is looked up so the same filenames are reused.
8. Per entry: a non-host entrant is forced to their own username. The host can name another user, who then needs a **consent verification token** (`missing-consent`); the host can also mark an entry **anonymous**, which assigns a random unused placeholder account from a pool of five (`anonymous-limit` when exhausted). A missing username returns `missing-username`.
9. A filename is created per entry unless the earlier attempt already has one, and an upload target is generated for it.

### Entry finalize

1. Face-off id required; the face-off must exist (404) and belong to this event (`event-faceoff-mismatch`).
2. The caller must be the event host, or the creator of that face-off when it is a tournament entry on a tournament event (`forbidden`, 403 otherwise).
3. If it is already live or completed the call returns `completed` without doing anything, so a repeated finalize is a no-op.
4. A rejected face-off returns 409 `faceoff-rejected`; any state other than initiated, processing or failed returns 409 `invalid-faceoff-state`.
5. The move to `processing` is a **conditional update** on the allowed previous statuses, so two concurrent finalize calls cannot both start the media step.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design notes

- **Role split in one function.** The same init code serves hosts and entrants; the `viewer` flag forces entrants to their own username and removes the consent path.
- **Anonymous entries use a fixed pool** so a host cannot create unbounded placeholder identities.
- **The duplicate check runs before any upload target is issued**, so a rejected entry never leaves an object behind.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- Event creation is not transactional: a failure after the event row exists leaves the event without its tournament; the error response reports which ids exist, and cleanup is manual.
- The read, delete and status routes in the table were not traced into the service layer for this page; only create, init and finalize were read in full.
- The older v1 event routes (`/api/event/...`) remain in the service and overlap with v2.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| Entry window closed | `forbidden` for non-host entrants |
| Retry after a dropped init | same attempt id reuses filenames |
| Finalize twice | second call returns `completed` |
| Media validation rejects the file | face-off is `rejected`; finalize returns `faceoff-rejected` |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../../03-api/api-reference.md)

**Core systems**
- [Tournaments](../../05-systems/tournaments.md)

**Code reference**
- [Route index: all 305 HTTP routes](../reference/route-index.md)
- [Route logic: weekly cycle submission and review](cycle-submission-and-review.md)
- [Route logic: face-off creation and media upload](faceoff-upload-and-creation.md)

<!-- related:end -->
