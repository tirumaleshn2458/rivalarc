# Backend: competition events and tournaments

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: competition events and tournaments
← [Backend: database layer, models and schemas](database-layer.md)  ·  [Backend: Instagram publishing and DM entry intake](instagram-publish.md) →
<!-- nav:end -->

Competition events are hosted brackets built on the face-off engine. This package has two generations of API: the original `/api/event/*` handlers and a v2 API under `/api/v2/events`, plus a backfill script that migrates old event documents.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/jwt-lambda-s3-mongo-dark.svg">
  <img alt="Built with JWT, AWS Lambda, Amazon S3, MongoDB" src="../../../assets/stacks/jwt-lambda-s3-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Events let a host run a multi-round tournament where entries are face-offs. The package creates events, accepts entries (upload init, finalise, status), lists an event's face-offs, and feeds tournament announcements. Round advancement is done by the tournament handler Lambda ([tournaments](../../05-systems/tournaments.md)).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/events/fit-1-dark.svg">
  <img alt="Diagram: Mobile event screens → eventsMain: /api/event/* → eventsV2Main: /api/v2/events/* → EventsV2Service" src="../../../assets/pages/10-code/backend/events/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/events/flow-dark.svg">
  <img alt="Step by step flow of Backend: competition events and tournaments" src="../../../assets/pages/10-code/backend/events/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | **Create.** `create_event_v2` (or the v1 `/api/event/create/v1`) stores an event with its categories, schedule and rules. |
| 2 | **Browse.** `query_events_v2` and `get_event_details_v2` return event cards and details built by `build_event_card` and `build_event_details`, including round snapshots and a permissions block built by `build_permissions`. |
| 3 | **Enter.** `init_event_entry_v2` returns a signed upload target, the client uploads, `finalize_event_entry_v2` hands the object to the media Lambda and `finalize-status` reports the result. The v1 equivalents are `eventInitFaceoff`, `finalizeFaceoff` and `finalizeFaceoff/status`. |
| 4 | **Host actions.** Hosts can delete an event, delete an event face-off and start tournament hosting (`/api/event/tournament/host/v1`). |
| 5 | **Announcements and notify.** Tournament-moment announcements and event notify routes feed the app. |
| 6 | **Backfill.** backfillEventsV2 builds v2 documents from v1 (`build_v2_event_update`) so both APIs can read the same events. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Mobile event screens (create, browse, details, entry upload) and the mobile tournament timeline.

**Talks to**

- Internal packages imported: `config`, `connections`, `content`, `faceoffs`, `database`, `events`, `main`, `models`, `scheduled_tasks`, `status`
- MongoDB (events, faceoffs, tournaments, consent records), the media-validation Lambda, S3 signed upload targets and the notification service.

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `events_collection`, `faceoff_collection`, `tournaments_collection`

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Versioned API kept alive.** v1 stays for older app builds while v2 uses REST-style paths ([deployment](../../07-infra-ops/deployment.md) explains why old endpoints stay).
- **Service and repo split in v2.** `EventsV2Service` holds rules, `EventsV2Repo` holds data access, and `eventsV2Models` shapes responses, which makes v2 easier to test than the v1 handlers.
- **Events reuse face-offs.** An event entry is a normal face-off with an event reference, so voting, moderation and win checks need no special case.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Event entry and voting durations follow the face-off lifecycle limits (1 to 7 days) in [configuration files](config-files.md). Media limits are the face-off limits (25 MiB image, 250 MiB video, 60 seconds).

| Constant | Value | Defined in |
|---|---|---|
| `FACEOFF_STATUS_INITIATED` | `initiated` | eventsV2Service |
| `FACEOFF_STATUS_PROCESSING` | `processing` | eventsV2Service |
| `FACEOFF_STATUS_LIVE` | `live` | eventsV2Service |
| `FACEOFF_STATUS_COMPLETED` | `completed` | eventsV2Service |
| `FACEOFF_STATUS_FAILED` | `failed` | eventsV2Service |
| `FACEOFF_STATUS_REJECTED` | `rejected` | eventsV2Service |
| `FACEOFF_STATUS_INITIATED` | `initiated` | eventsMain |
| `FACEOFF_STATUS_PROCESSING` | `processing` | eventsMain |
| `FACEOFF_STATUS_LIVE` | `live` | eventsMain |
| `FACEOFF_STATUS_COMPLETED` | `completed` | eventsMain |
| `FACEOFF_STATUS_FAILED` | `failed` | eventsMain |
| `FACEOFF_STATUS_REJECTED` | `rejected` | eventsMain |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- The backfill writes the computed v2 fields to each event with `$set`, so re-running it overwrites rather than duplicates.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Event routes require a token.
- Two routes issue and verify a profile consent token (`/api/profile/get-consent-token`, `/api/event/profile/consent/profile/verify`).
- Signed upload targets are short-lived.

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

25 route registrations. Auth `jwt` means the handler is wrapped in `jwt_required`; the rate-limit column is the limiter name or expression used on the handler. Collections are the collection variables the handler body touches directly.

| Method | Path | Auth | Rate limit | Collections | Defined in |
|---|---|---|---|---|---|
| POST | `/api/announcements/tournament-moments/v1` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/event/create/v1` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/event/delete/v1` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/event/fetch-details/v1` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/event/finalizeFaceoff/status/v1` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/event/finalizeFaceoff/v1` | jwt | `get_hashtags_rate_limit` | `faceoff_collection` | eventsMain |
| POST | `/api/event/initFaceoff/v1` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/event/notify/v1` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/event/profile/consent/profile/verify` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/event/tournament/host/v1` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/event/update/cover-picture` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/events/manage/get-all/v1` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/media/upload/init` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| GET | `/api/profile/get-consent-token` | jwt | `get_hashtags_rate_limit` | – | eventsMain |
| POST | `/api/v2/events` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| POST | `/api/v2/events/query` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| GET | `/api/v2/events/{event_id}` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| DELETE | `/api/v2/events/{event_id}` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries/` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries/finalize-status` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries/init` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| POST | `/api/v2/events/{event_id}/entries/{faceoff_id}/finalize` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| POST | `/api/v2/events/{event_id}/faceoffs/query` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |
| DELETE | `/api/v2/events/{event_id}/faceoffs/{faceoff_id}` | jwt | `get_hashtags_rate_limit` | – | eventsV2Main |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** v2 is layered; entries reuse the face-off pipeline.

**Weaknesses:** eventsMain is large; two API generations plus a backfill mean two shapes of event data to reason about. Three small service files (`eventStatsService`, `eventTournamentService`, `annoucements`) are almost empty stubs.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../../02-data/database-schema.md)
- [API reference](../../03-api/api-reference.md)

**Decisions**
- [ADR-014: Weekly submission cycles with blind category matching](../../04-decisions/014-weekly-cycles-blind-matching.md)

**Core systems**
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)
- [Tournaments](../../05-systems/tournaments.md)
- [Real-time voting](../../05-systems/voting.md)

**Infrastructure and operations**
- [Deployment and rollback](../../07-infra-ops/deployment.md)

**Code reference**
- [Backend: configuration files and settings loader](config-files.md)
- [Backend: database layer, models and schemas](database-layer.md)
- [Backend: Instagram publishing and DM entry intake](instagram-publish.md)

<!-- related:end -->
