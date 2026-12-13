# Map 2: endpoints to data

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Map 2: endpoints to data
← [Map 1: libraries and modules](1-libraries-and-modules.md)  ·  [Map 3: Lambdas and cloud services](3-lambdas-and-cloud-services.md) →
<!-- nav:end -->

Which route packages read or write which collections, and which routes reach Redis, Lambda invocations or an external service.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Read this to find the data behind an endpoint, or the endpoints behind a collection. The [route index](../reference/route-index.md) lists every route and the [collections page](../reference/collections-and-indexes.md) every collection.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/maps/2-endpoints-to-data/purposea-1-dark.svg">
  <img alt="Diagram: Authentication → user-details → Base → instagram-profile-taps" src="../../../assets/pages/10-code/maps/2-endpoints-to-data/purposea-1-light.svg" width="100%">
</picture>

The diagram shows each package's four most-referenced collections; the tables list all.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> Package to collections

| Package | Collections referenced by route handlers (route count) |
|---|---|
| `authentication` | `user-details` (12) |
| `base` | `events-collection` (1), `faceoffs_collection` (1), `instagram-profile-taps` (1), `user-details` (1) |
| `cycle` | `pending cycle entries` (17), `user-details` (4), `faceoff-creation-tracker-collection` (1), `faceoff-details` (1) |
| `instagram_publish` | `user-details` (3), `publish_jobs_collection` (2), `ledger_collection` (1), `pending cycle entries` (1) |
| `events` | `faceoff-details` (1) |
| `services` | `user-details` (2) |

## Collection to packages

| Collection | Route packages |
|---|---|
| `events-collection` | `base` |
| `faceoff-creation-tracker-collection` | `cycle` |
| `faceoff-details` | `cycle`, `events` |
| `faceoffs_collection` | `base` |
| `instagram-profile-taps` | `base` |
| `ledger_collection` | `instagram_publish` |
| `pending cycle entries` | `cycle`, `instagram_publish` |
| `publish_jobs_collection` | `instagram_publish` |
| `user-details` | `authentication`, `base`, `cycle`, `instagram_publish`, `services` |

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes that invoke a Lambda

| Method | Path | Function |
|---|---|---|
| POST | `/admin/ig/result-posts` | `create_result_post` in routes |
| POST | `/admin/ig/leaderboards/overall/publish` | `publish_overall_leaderboard` in routes |
| POST | `/admin/ig/leaderboards/weekly/publish` | `publish_weekly_leaderboard` in routes |
| POST | `/admin/ig/faceoffs/{faceoff_id}/retry` | `retry_faceoff` in routes |
| POST | `/internal/ig/faceoff-dm-notify` | `faceoff_dm_notify` in routes |
| POST | `/api/native-‹cycle›/entries/upload/finalize` | `finalize_native_cycle_upload` in native upload |
| POST | `/api/faceoff/entry/finalize` | `finalize_new_faceoff` in create |
| POST | `/api/event/finalizeFaceoff/v1` | `eventFinalizeFaceoff` in eventsMain |
| POST | `/api/upload/profile-picture/finalize` | `finalize_new_faceoff` in settings |
| POST,GET | `/api/deactivate-account` | `deactivate_account` in accountHandle |
| POST,GET | `/api/delete-account` | `delete_account` in accountHandle |

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes that use Redis directly

| Package | Routes |
|---|---|
| `authentication` | 17 |
| `instagram_publish` | 3 |

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes that reach an external service

| Service tag | Package | Routes |
|---|---|---|
| `mail` | `auth` | 5 |
| `mail` | `services` | 2 |
| `meta` | `instagram_publish` | 4 |
| `s3` | `instagram_publish` | 1 |
| `s3` | `services` | 3 |

## How this page was produced

Built from the route scan used for the [route index](../reference/route-index.md): a route is linked to a collection when its handler file region references the collection's handle. Lambda, Redis and external flags come from the same scan.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits of this page

Only 44 of the 305 routes show a direct collection reference; most handlers reach data through service and database helper classes, which this scan does not follow. Treat the map as a lower bound, and use the package pages for full data paths.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../../02-data/database-schema.md)
- [API reference](../../03-api/api-reference.md)

**Code reference**
- [Connection map](../connection-map.md)
- [Map 1: libraries and modules](1-libraries-and-modules.md)
- [Map 3: Lambdas and cloud services](3-lambdas-and-cloud-services.md)
- [Collections and indexes](../reference/collections-and-indexes.md)
- [Route index: all 305 HTTP routes](../reference/route-index.md)

<!-- related:end -->
