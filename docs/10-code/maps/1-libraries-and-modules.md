# Map 1: libraries and modules

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Map 1: libraries and modules
← [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../lambdas/tournament-handle.md)  ·  [Map 2: endpoints to data](2-endpoints-to-data.md) →
<!-- nav:end -->

How the backend's own packages import each other and which third-party libraries each package uses, plus the mobile app's most-used libraries.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Read this to see layering (which packages depend on which) and what each area of the code depends on externally. The package pages in [backend](../backend/app-bootstrap.md) explain each package; [dependencies](../reference/dependencies.md) lists every declared library.

## Package-to-package imports

```mermaid
%%{init: {"theme":"neutral"}}%%
flowchart LR
  auth["auth"]
  authentication["authentication"]
  base["base"]
  connections["connections"]
  core_cycle["core/cycle"]
  core_content["core/content"]
  core_faceoffs["core/faceoffs"]
  core_instagram_publish["core/instagram_publish"]
  core_interactions["core/interactions"]
  core_services["core/services"]
  core_stories["core/stories"]
  database["database"]
  events["events"]
  info["info"]
  main["main"]
  models["models"]
  scheduled_tasks["scheduled_tasks"]
  schemas["schemas"]
  security["security"]
  services["services"]
  sessions_tokens["sessions_tokens"]
  status["status"]
  tracker["tracker"]
  verifications["verifications"]
  auth --> config
  auth --> connections
  auth --> database
  auth --> main
  auth --> models
  auth --> services
  auth --> sessions_tokens
  auth --> verifications
  authentication --> config
  authentication --> connections
  authentication --> database
  authentication --> main
  authentication --> models
  authentication --> services
  authentication --> sessions_tokens
  authentication --> status
  authentication --> tracker
  base --> authentication
  base --> config
  base --> connections
  base --> core_content
  base --> database
  base --> main
  base --> models
  base --> services
  base --> status
  base --> verifications
  connections --> config
  core_cycle --> authentication
  core_cycle --> config
  core_cycle --> connections
  core_cycle --> core_faceoffs
  core_cycle --> database
  core_cycle --> main
  core_cycle --> models
  core_cycle --> status
  core_cycle --> tracker
  core_content --> config
  core_content --> core_interactions
  core_content --> database
  core_content --> main
  core_content --> models
  core_content --> status
  core_faceoffs --> config
  core_faceoffs --> connections
  core_faceoffs --> database
  core_faceoffs --> main
  core_faceoffs --> models
  core_faceoffs --> services
  core_faceoffs --> status
  core_instagram_publish --> authentication
  core_instagram_publish --> config
  core_instagram_publish --> connections
  core_instagram_publish --> database
  core_instagram_publish --> main
  core_instagram_publish --> services
  core_instagram_publish --> tracker
  core_interactions --> config
  core_interactions --> core_content
  core_interactions --> database
  core_interactions --> main
  core_interactions --> models
  core_interactions --> services
  core_interactions --> status
  core_interactions --> verifications
  core_services --> authentication
  core_services --> config
  core_services --> connections
  core_services --> core_content
  core_services --> database
  core_services --> main
  core_services --> models
  core_services --> scheduled_tasks
  core_services --> services
  core_services --> status
  core_stories --> config
  core_stories --> database
  core_stories --> main
  core_stories --> models
  core_stories --> status
  database --> config
  database --> main
  database --> models
  database --> services
  database --> tracker
  events --> config
  events --> connections
  events --> core_content
  events --> core_faceoffs
  events --> database
  events --> main
  events --> models
  events --> scheduled_tasks
  events --> status
  info --> main
  main --> authentication
  main --> config
  main --> connections
  main --> services
  main --> sessions_tokens
  main --> tracker
  models --> config
  models --> connections
  models --> main
  scheduled_tasks --> config
  scheduled_tasks --> connections
  scheduled_tasks --> database
  scheduled_tasks --> tracker
  schemas --> main
  security --> main
  services --> authentication
  services --> config
  services --> connections
  services --> database
  services --> main
  services --> models
  services --> scheduled_tasks
  services --> sessions_tokens
  services --> status
  services --> tracker
  sessions_tokens --> authentication
  sessions_tokens --> config
  sessions_tokens --> main
  sessions_tokens --> status
  sessions_tokens --> tracker
  status --> main
  tracker --> config
  tracker --> connections
  tracker --> core_cycle
  tracker --> database
  tracker --> main
  tracker --> scheduled_tasks
  tracker --> services
  verifications --> config
  verifications --> database
  verifications --> main
  verifications --> sessions_tokens
```

| Package | Imports from (internal packages) |
|---|---|
| `auth` | `config`, `connections`, `database`, `main`, `models`, `services`, `sessions_tokens`, `verifications` |
| `authentication` | `config`, `connections`, `database`, `main`, `models`, `services`, `sessions_tokens`, `status`, `tracker` |
| `base` | `authentication`, `config`, `connections`, `content`, `database`, `main`, `models`, `services`, `status`, `verifications` |
| `connections` | `config` |
| `cycle` | `authentication`, `config`, `connections`, `faceoffs`, `database`, `main`, `models`, `status`, `tracker` |
| `content` | `config`, `interactions`, `database`, `main`, `models`, `status` |
| `faceoffs` | `config`, `connections`, `database`, `main`, `models`, `services`, `status` |
| `instagram_publish` | `authentication`, `config`, `connections`, `database`, `main`, `services`, `tracker` |
| `interactions` | `config`, `content`, `database`, `main`, `models`, `services`, `status`, `verifications` |
| `services` | `authentication`, `config`, `connections`, `content`, `database`, `main`, `models`, `scheduled_tasks`, `services`, `status` |
| `stories` | `config`, `database`, `main`, `models`, `status` |
| `database` | `config`, `main`, `models`, `services`, `tracker` |
| `events` | `config`, `connections`, `content`, `faceoffs`, `database`, `main`, `models`, `scheduled_tasks`, `status` |
| `info` | `main` |
| `main` | `authentication`, `config`, `connections`, `services`, `sessions_tokens`, `tracker` |
| `models` | `config`, `connections`, `main` |
| `scheduled_tasks` | `config`, `connections`, `database`, `tracker` |
| `schemas` | `main` |
| `security` | `main` |
| `services` | `authentication`, `config`, `connections`, `database`, `main`, `models`, `scheduled_tasks`, `sessions_tokens`, `status`, `tracker` |
| `sessions_tokens` | `authentication`, `config`, `main`, `status`, `tracker` |
| `status` | `main` |
| `tracker` | `config`, `connections`, `cycle`, `database`, `main`, `scheduled_tasks`, `services` |
| `verifications` | `config`, `database`, `main`, `sessions_tokens` |

## Third-party libraries per backend package

| Package | Libraries (number of files importing) |
|---|---|
| `authentication` | `fastapi` (6), `pymongo` (4), `auth_utils` (1), `bcrypt` (1), `jose` (1), `requests` (1), `session_manager` (1) |
| `base` | `apscheduler` (1), `bson` (1), `fastapi` (1) |
| `config` | `dotenv` (1) |
| `connections` | `boto3` (1), `botocore` (1), `google` (1), `jwt` (1), `requests` (1) |
| `cycle` | `pymongo` (3), `bson` (2), `fastapi` (1), `requests` (1) |
| `instagram_publish` | `pymongo` (9), `requests` (7), `bson` (5), `fastapi` (5), `apscheduler` (1), `cryptography` (1) |
| `interactions` | `bson` (1) |
| `services` | `starlette` (1) |
| `database` | `bson` (4), `pymongo` (4) |
| `main` | `bson` (1), `celery` (1), `certifi` (1), `fastapi` (1), `fastapi_limiter` (1), `pydantic` (1), `pymongo` (1), `redis` (1), `slowapi` (1), `starlette` (1) |
| `models` | `bcrypt` (1), `botocore` (1) |
| `services` | `cryptography` (1), `pymongo` (1), `redis` (1), `requests` (1), `starlette` (1) |
| `sessions_tokens` | `fastapi` (1) |
| `status` | `bson` (1), `fastapi` (1) |
| `tracker` | `apscheduler` (1), `fastapi` (1) |

## Third-party libraries per Lambda

| Lambda | Libraries (import statements) |
|---|---|
| `account_operations` | `pymongo` (2), `boto3` (1), `bson` (1), `certifi` (1) |
| `compress-validation` | `PIL` (6), `pymongo` (5), `bson` (2), `bcrypt` (1), `boto3` (1), `botocore` (1), `certifi` (1), `cv2` (1), `ffmpeg` (1), `lambda_function` (1), `nudenet` (1), `numpy` (1), `pandas` (1), `pillow_heif` (1), `requests` (1) |
| `faceoff_attempt_cleanup` | `pymongo` (2), `boto3` (1), `certifi` (1) |
| `faceoff_win_check` | `pymongo` (3), `boto3` (2), `bson` (1), `certifi` (1), `lambda_function` (1), `requests` (1) |
| `generate_content` | `pymongo` (2), `boto3` (1), `certifi` (1), `requests` (1) |
| `notification_outbox_replay` | `pymongo` (3), `certifi` (1), `requests` (1) |
| `tournament_handle` | `pymongo` (13), `certifi` (6), `boto3` (2), `bson` (2), `lambda_function` (1), `requests` (1) |

## Mobile app: most-imported libraries (files importing)

| Library | Files | Status |
|---|---|---|
| `react` | 244 | declared |
| `react-native` | 124 | declared |
| `@react-navigation/native` | 45 | declared |
| `react-native-safe-area-context` | 21 | declared |
| `@react-native-async-storage/async-storage` | 17 | declared |
| `react-native-reanimated` | 16 | declared |
| `react-native-svg` | 9 | declared |
| `@react-navigation/stack` | 8 | declared |
| `@gorhom/bottom-sheet` | 7 | declared |
| `react-native-fs` | 6 | declared |
| `@react-native-camera-roll/camera-roll` | 5 | declared |
| `react-native-view-shot` | 5 | declared |
| `react-native-gesture-handler` | 5 | declared |
| `react-native-progress` | 5 | declared |
| `react-native-permissions` | 5 | declared |
| `react-native-image-picker` | 5 | declared |
| `react-native-vision-camera` | 5 | declared |
| `react-native-linear-gradient` | 4 | declared |
| `react-native-video` | 4 | declared |
| `@react-native-documents/picker` | 3 | declared |
| `react-native-video-trim` | 3 | declared |
| `react-native-sound-player` | 3 | declared |
| `@tanstack/react-query` | 2 | declared |
| `react-native-onesignal` | 2 | declared |
| `zustand` | 2 | declared |
| `@swan-io/react-native-browser` | 2 | declared |
| `@react-navigation/native-stack` | 2 | declared |
| `react-native-device-info` | 2 | declared |
| `react-native-trimmer` | 2 | declared |
| `lodash` | 2 | not in dependencies |

## How this page was produced

Backend imports come from `ast`: internal imports build the package graph; non-standard-library imports build the library table. Lambda and mobile tables are the same kind of scan over their sources. Packages in the old and experimental folders are excluded; the weekly-cycle package is shown as `cycle`.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits of this page

Dynamic imports and imports inside `try` blocks are counted like any other. A library used only in tests is counted only if the test code is in the scanned tree (backend tests are not).

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../../01-architecture/system-architecture.md)
- [System design](../../01-architecture/system-design.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../backend/app-bootstrap.md)
- [Connection map](../connection-map.md)
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../lambdas/tournament-handle.md)
- [Map 2: endpoints to data](2-endpoints-to-data.md)
- [Dependency inventory](../reference/dependencies.md)

**Overview**
- [Tech stack, and why](../../00-overview/tech-stack.md)

<!-- related:end -->
