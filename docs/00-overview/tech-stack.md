# Tech stack, and why

<!-- nav:start -->
[Home](../../README.md) › [00 Overview](README.md) › Tech stack, and why
← [Engineering by the numbers](engineering-by-the-numbers.md)
<!-- nav:end -->

| Layer | Choice | Why this, not the alternative |
|---|---|---|
| Mobile | React Native 0.77 (Hermes), React Navigation 7, TanStack Query, Zustand | One codebase for iOS and Android. Query handles server state and Zustand the small client state (no Redux boilerplate) ([mobile app](../05-systems/mobile-app.md)) |
| Web | Static marketing, submission and publish pages | Static hosting; no SSR needed |
| API | FastAPI on gunicorn + uvicorn workers, Python 3.12 | Async I/O for a chatty, integration-heavy API, plus the same language as the Lambdas and ML tooling ([ADR-001](../04-decisions/001-monolithic-fastapi.md)) |
| Database | MongoDB Atlas | Document-shaped data (face-offs with embedded entries), flexible schema during pivots, transactions where needed ([ADR-002](../04-decisions/002-mongodb-atlas.md)) |
| Cache / sessions | Redis | Device sessions, token blacklist, one-time codes, rate-limit counters |
| Async compute | AWS Lambda (container images) | Bursty, heavy work (FFmpeg, ML moderation, headless rendering) kept off the API box ([ADR-003](../04-decisions/003-lambda-for-async-work.md)) |
| Scheduling | EventBridge Scheduler, one-shot `at()` schedules | One schedule per deadline, upserted by name. No cron polling ([ADR-005](../04-decisions/005-eventbridge-one-shot-schedules.md)) |
| Storage / CDN | S3 + CloudFront | Media served from the edge; the API never proxies bytes |
| Moderation | NudeNet + OpenCV frame sampling | Runs in-house inside the media Lambda; no per-call vendor cost |
| Rendering | Headless Chromium (Playwright build) + Pillow fallback | HTML/CSS templates for Instagram carousels and leaderboards |
| Social | Instagram Graph API (Business Login, webhooks, content publishing, DMs) | The product lives where creators already are |
| Push | OneSignal | Cross-platform push with no APNs/FCM plumbing to maintain |
| Edge | Cloudflare → nginx → Docker Compose | TLS, DNS and caching at the edge; one host to operate ([ADR-012](../04-decisions/012-single-docker-host.md)) |
| Operator tooling | Static Instagram publish dashboard; TestOps (FastAPI + React/Vite) for developers | Internal tooling kept apart from the public API |

**Note on dependencies.** The API's requirements file still lists some legacy packages from earlier iterations (Flask-era JWT and Socket.IO, Celery, Firebase Admin). The production request path is FastAPI, Redis and Lambda as described here; pruning the unused packages is on the cleanup list.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/mongo-python-lambda-instagram-react-dark.svg">
  <img alt="Built with MongoDB, Python, AWS Lambda, Instagram, React Native" src="../../assets/stacks/mongo-python-lambda-instagram-react-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Stack by layer**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/00-overview/tech-stack/ataglanc-1-dark.svg">
  <img alt="Diagram: React Native (iOS, Android) → Static web pages → FastAPI on Gunicorn and Uvicorn → MongoDB" src="../../assets/pages/00-overview/tech-stack/ataglanc-1-light.svg" width="100%">
</picture>

## Languages

Python (API, Lambdas, TestOps backend), JavaScript and TypeScript (mobile, web, TestOps dashboard), HTML and CSS (web pages, render templates), Kotlin (Android native code), Swift and Objective-C (iOS native code).

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Official links

Main technologies and services named on this page. For every Python and npm package, see the [dependency inventory](../10-code/reference/dependencies.md), where each name links to its registry page and to its official site or repository, taken from the registry's own metadata.

| Area | Technology | Link |
|---|---|---|
| API | FastAPI | https://fastapi.tiangolo.com/ |
| API | Gunicorn | https://gunicorn.org/ |
| API | Uvicorn | https://uvicorn.dev/ |
| Language | Python | https://www.python.org/ |
| Database | MongoDB Atlas | https://www.mongodb.com/atlas |
| Database | PyMongo | https://pymongo.readthedocs.io/ |
| Cache | Redis | https://redis.io/ |
| Cloud | AWS Lambda | https://aws.amazon.com/lambda/ |
| Cloud | Amazon EventBridge Scheduler | https://docs.aws.amazon.com/scheduler/ |
| Cloud | Amazon S3 | https://aws.amazon.com/s3/ |
| Cloud | Amazon CloudFront | https://aws.amazon.com/cloudfront/ |
| Cloud | Boto3 | https://boto3.amazonaws.com/v1/documentation/api/latest/index.html |
| Media | FFmpeg | https://ffmpeg.org/ |
| Moderation | NudeNet | https://github.com/notAI-tech/NudeNet |
| Moderation | OpenCV | https://opencv.org/ |
| Rendering | Playwright | https://playwright.dev/ |
| Rendering | Pillow | https://python-pillow.org/ |
| Social | Instagram Platform (Meta) | https://developers.facebook.com/docs/instagram-platform |
| Push | OneSignal | https://onesignal.com/ |
| Edge | Cloudflare | https://www.cloudflare.com/ |
| Edge | nginx | https://nginx.org/ |
| Packaging | Docker and Docker Compose | https://docs.docker.com/ |
| Mobile | React Native | https://reactnative.dev/ |
| Mobile | React Navigation | https://reactnavigation.org/ |
| Mobile | TanStack Query | https://tanstack.com/query |
| Mobile | Zustand | https://zustand.docs.pmnd.rs/ |
| Mobile | React Native Vision Camera | https://react-native-vision-camera.com/ |
| Rendering | Chromium (bundled in the media Lambda image) | https://www.chromium.org/ |
| Web pages | Google Fonts (loaded by the static pages) | https://fonts.google.com/ |
| Sign-in | Google Identity | https://developers.google.com/identity |
| Sign-in | Sign in with Apple | https://developer.apple.com/sign-in-with-apple/ |
| Operator tool | React | https://react.dev/ |
| Operator tool | Vite | https://vite.dev/ |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [System architecture](../01-architecture/system-architecture.md)

**Decisions**
- [ADR-001: One FastAPI monolith](../04-decisions/001-monolithic-fastapi.md)
- [ADR-002: MongoDB Atlas as the primary store](../04-decisions/002-mongodb-atlas.md)
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-012: A single Docker host behind nginx and Cloudflare](../04-decisions/012-single-docker-host.md)

**Infrastructure and operations**
- [Infrastructure](../07-infra-ops/infrastructure.md)

**Code reference**
- [Map 1: libraries and modules](../10-code/maps/1-libraries-and-modules.md)
- [Dependency inventory](../10-code/reference/dependencies.md)

**Overview**
- [Capability map](capability-map.md)
- [Engineering by the numbers](engineering-by-the-numbers.md)

<!-- related:end -->
