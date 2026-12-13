# Tech stack, and why

<!-- nav:start -->
[Home](../../README.md) › [00 Overview](README.md) › Tech stack, and why
← [Engineering by the numbers](engineering-by-the-numbers.md)
<!-- nav:end -->

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

What RivalArc is built with, why each main layer was chosen, and where every language, framework and service sits. Each tool links to its official site. For every Python and npm package, see the [dependency inventory](../10-code/reference/dependencies.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/readme/built-with-2-dark.svg">
  <img alt="Languages and technologies used in RivalArc, grouped by area" src="../../assets/readme/built-with-2-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Stack by layer**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/00-overview/tech-stack/ataglanc-1-dark.svg">
  <img alt="Diagram: React Native (iOS, Android) → Static web pages → FastAPI on Gunicorn and Uvicorn → MongoDB" src="../../assets/pages/00-overview/tech-stack/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Why these choices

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

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Tools and platforms

Grouped by area. Tools that are declared but not on the production request path are noted under [Notes](#notes).

### <img src="../../assets/icons/book-open.svg" width="22" height="22" align="top"> Languages

| | Tool | Role in RivalArc |
|:---:|---|---|
| <img src="../../assets/stacks/tools/python.svg" width="22" height="22" alt=""> | [Python](https://www.python.org/) | API, Lambdas, TestOps backend |
| <img src="../../assets/stacks/tools/javascript.svg" width="22" height="22" alt=""> | [JavaScript](https://developer.mozilla.org/docs/Web/JavaScript) | Mobile app, web pages, TestOps dashboard |
| <img src="../../assets/stacks/tools/typescript.svg" width="22" height="22" alt=""> | [TypeScript](https://www.typescriptlang.org/) | Mobile app and TestOps dashboard |
| <img src="../../assets/stacks/tools/html.svg" width="22" height="22" alt=""> | [HTML](https://html.spec.whatwg.org/) | Static web pages and render templates |
| <img src="../../assets/stacks/tools/css.svg" width="22" height="22" alt=""> | [CSS](https://developer.mozilla.org/docs/Web/CSS) | Static web pages and render templates |
| <img src="../../assets/stacks/tools/kotlin.svg" width="22" height="22" alt=""> | [Kotlin](https://kotlinlang.org/) | Android native code |
| <img src="../../assets/stacks/tools/swift.svg" width="22" height="22" alt=""> | [Swift](https://www.swift.org/) | iOS native code |
| <img src="../../assets/stacks/tools/objective-c.svg" width="22" height="22" alt=""> | [Objective-C](https://developer.apple.com/documentation/objectivec) | iOS native code |

### <img src="../../assets/icons/smartphone.svg" width="22" height="22" align="top"> Mobile app

| | Tool | Role in RivalArc |
|:---:|---|---|
| <img src="../../assets/stacks/tools/react.svg" width="22" height="22" alt=""> | [React Native](https://reactnative.dev/) | One codebase for iOS and Android |
| <img src="../../assets/stacks/tools/hermes.svg" width="22" height="22" alt=""> | [Hermes](https://hermesengine.dev/) | JavaScript engine, enabled on both platforms |
| <img src="../../assets/stacks/tools/react-navigation.svg" width="22" height="22" alt=""> | [React Navigation](https://reactnavigation.org/) | Screens and navigation |
| <img src="../../assets/stacks/tools/tanstack-query.svg" width="22" height="22" alt=""> | [TanStack Query](https://tanstack.com/query) | Server state |
| <picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/tools/zustand-dark.svg"><img src="../../assets/stacks/tools/zustand.svg" width="22" height="22" alt=""></picture> | [Zustand](https://zustand.docs.pmnd.rs/) | Small client state |
| <img src="../../assets/stacks/tools/lottie.svg" width="22" height="22" alt=""> | [Lottie](https://airbnb.io/lottie/) | Animations in the component kit |
| <img src="../../assets/stacks/tools/axios.svg" width="22" height="22" alt=""> | [Axios](https://axios-http.com/) | HTTP client dependency |
| <img src="../../assets/stacks/tools/visioncamera.svg" width="22" height="22" alt=""> | [React Native Vision Camera](https://react-native-vision-camera.com/) | Camera capture |
| <img src="../../assets/stacks/tools/metro.svg" width="22" height="22" alt=""> | [Metro](https://metrobundler.dev/) | JavaScript bundler |

### <img src="../../assets/icons/rocket.svg" width="22" height="22" align="top"> Platforms and release

| | Tool | Role in RivalArc |
|:---:|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/tools/apple-dark.svg"><img src="../../assets/stacks/tools/apple.svg" width="22" height="22" alt=""></picture> | [iOS](https://developer.apple.com/ios/) | Native project around the React Native app |
| <img src="../../assets/stacks/tools/android.svg" width="22" height="22" alt=""> | [Android](https://developer.android.com/) | Native project around the React Native app |
| <img src="../../assets/stacks/tools/xcode.svg" width="22" height="22" alt=""> | [Xcode](https://developer.apple.com/xcode/) | iOS build and archive |
| <img src="../../assets/stacks/tools/android-studio.svg" width="22" height="22" alt=""> | [Android Studio](https://developer.android.com/studio) | Android native project |
| <picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/tools/gradle-dark.svg"><img src="../../assets/stacks/tools/gradle.svg" width="22" height="22" alt=""></picture> | [Gradle](https://gradle.org/) | Android release bundle |
| <img src="../../assets/stacks/tools/app-store-connect.svg" width="22" height="22" alt=""> | [App Store Connect](https://appstoreconnect.apple.com/) | iOS uploads and review |
| <img src="../../assets/stacks/tools/testflight.svg" width="22" height="22" alt=""> | [TestFlight](https://developer.apple.com/testflight/) | iOS beta distribution |
| <img src="../../assets/stacks/tools/google-play-console.svg" width="22" height="22" alt=""> | [Google Play Console](https://play.google.com/console) | Android release tracks |

### <img src="../../assets/icons/layers.svg" width="22" height="22" align="top"> Web and operator tools

| | Tool | Role in RivalArc |
|:---:|---|---|
| <img src="../../assets/stacks/tools/react.svg" width="22" height="22" alt=""> | [React](https://react.dev/) | TestOps dashboard |
| <img src="../../assets/stacks/tools/vite.svg" width="22" height="22" alt=""> | [Vite](https://vite.dev/) | TestOps dashboard build |
| <img src="../../assets/stacks/tools/google-fonts.svg" width="22" height="22" alt=""> | [Google Fonts](https://fonts.google.com/) | Loaded by the static pages |

### <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> API

| | Tool | Role in RivalArc |
|:---:|---|---|
| <img src="../../assets/stacks/tools/fastapi.svg" width="22" height="22" alt=""> | [FastAPI](https://fastapi.tiangolo.com/) | The API application |
| <img src="../../assets/stacks/tools/gunicorn.svg" width="22" height="22" alt=""> | [Gunicorn](https://gunicorn.org/) | Process manager |
| <img src="../../assets/stacks/tools/uvicorn.svg" width="22" height="22" alt=""> | [Uvicorn](https://uvicorn.dev/) | ASGI workers |
| <img src="../../assets/stacks/tools/pydantic.svg" width="22" height="22" alt=""> | [Pydantic](https://docs.pydantic.dev/) | Settings and data models |
| <img src="../../assets/stacks/tools/jwt.svg" width="22" height="22" alt=""> | [JWT](https://jwt.io/) | Signed session tokens |
| <img src="../../assets/stacks/tools/mongodb.svg" width="22" height="22" alt=""> | [PyMongo](https://pymongo.readthedocs.io/) | MongoDB driver |
| <picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/tools/boto3-dark.svg"><img src="../../assets/stacks/tools/boto3.svg" width="22" height="22" alt=""></picture> | [Boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) | AWS SDK for Python |

### <img src="../../assets/icons/database.svg" width="22" height="22" align="top"> Data and cloud

| | Tool | Role in RivalArc |
|:---:|---|---|
| <img src="../../assets/stacks/tools/mongodb.svg" width="22" height="22" alt=""> | [MongoDB Atlas](https://www.mongodb.com/atlas) | Primary database |
| <img src="../../assets/stacks/tools/redis.svg" width="22" height="22" alt=""> | [Redis](https://redis.io/) | Device sessions, token blacklist, one-time codes, rate-limit counters |
| <img src="../../assets/stacks/tools/aws-lambda.svg" width="22" height="22" alt=""> | [AWS Lambda](https://aws.amazon.com/lambda/) | Heavy and time-based work |
| <img src="../../assets/stacks/tools/aws-eventbridge.svg" width="22" height="22" alt=""> | [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/) | One-shot deadline schedules |
| <img src="../../assets/stacks/tools/aws-s3.svg" width="22" height="22" alt=""> | [Amazon S3](https://aws.amazon.com/s3/) | Media storage |
| <img src="../../assets/stacks/tools/aws-cloudfront.svg" width="22" height="22" alt=""> | [Amazon CloudFront](https://aws.amazon.com/cloudfront/) | Media delivery from the edge |
| <img src="../../assets/stacks/tools/aws-secrets-manager.svg" width="22" height="22" alt=""> | [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) | Lambda secrets |

### <img src="../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Media and moderation

| | Tool | Role in RivalArc |
|:---:|---|---|
| <img src="../../assets/stacks/tools/ffmpeg.svg" width="22" height="22" alt=""> | [FFmpeg](https://ffmpeg.org/) | Video processing |
| <img src="../../assets/stacks/tools/opencv.svg" width="22" height="22" alt=""> | [OpenCV](https://opencv.org/) | Frame sampling for moderation |
| <img src="../../assets/stacks/tools/nudenet.svg" width="22" height="22" alt=""> | [NudeNet](https://github.com/notAI-tech/NudeNet) | NSFW AI detection |
| <img src="../../assets/stacks/tools/numpy.svg" width="22" height="22" alt=""> | [NumPy](https://numpy.org/) | Declared by the media Lambda |
| <picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/tools/pandas-dark.svg"><img src="../../assets/stacks/tools/pandas.svg" width="22" height="22" alt=""></picture> | [pandas](https://pandas.pydata.org/) | Declared by the media Lambda |
| <img src="../../assets/stacks/tools/playwright.svg" width="22" height="22" alt=""> | [Playwright](https://playwright.dev/) | Headless rendering build |
| <img src="../../assets/stacks/tools/chromium.svg" width="22" height="22" alt=""> | [Chromium](https://www.chromium.org/) | Bundled in the media Lambda image |
| <img src="../../assets/stacks/tools/pillow.svg" width="22" height="22" alt=""> | [Pillow](https://python-pillow.org/) | Image handling and render fallback |

### <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Integrations

| | Tool | Role in RivalArc |
|:---:|---|---|
| <img src="../../assets/stacks/tools/instagram.svg" width="22" height="22" alt=""> | [Instagram API](https://developers.facebook.com/docs/instagram-platform) | Publishing, webhooks, direct messages |
| <img src="../../assets/stacks/tools/meta.svg" width="22" height="22" alt=""> | [Meta Graph API](https://developers.facebook.com/docs/graph-api/) | Graph calls through one HTTP client |
| <img src="../../assets/stacks/tools/facebook.svg" width="22" height="22" alt=""> | [Facebook Login](https://developers.facebook.com/docs/facebook-login/) | Login for the publisher and the mobile SDK |
| <img src="../../assets/stacks/tools/google.svg" width="22" height="22" alt=""> | [Sign in with Google](https://developers.google.com/identity) | Mobile sign-in |
| <picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/tools/apple-dark.svg"><img src="../../assets/stacks/tools/apple.svg" width="22" height="22" alt=""></picture> | [Sign in with Apple](https://developer.apple.com/sign-in-with-apple/) | Mobile sign-in |
| <img src="../../assets/stacks/tools/onesignal.svg" width="22" height="22" alt=""> | [OneSignal](https://onesignal.com/) | Push notifications |
| <img src="../../assets/stacks/tools/firebase.svg" width="22" height="22" alt=""> | [Firebase](https://firebase.google.com/) | Native project configuration |
| <picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/tools/github-dark.svg"><img src="../../assets/stacks/tools/github.svg" width="22" height="22" alt=""></picture> | [GitHub](https://github.com/) | Leaderboard snapshot push |

### <img src="../../assets/icons/cloud.svg" width="22" height="22" align="top"> Edge and packaging

| | Tool | Role in RivalArc |
|:---:|---|---|
| <img src="../../assets/stacks/tools/cloudflare.svg" width="22" height="22" alt=""> | [Cloudflare](https://www.cloudflare.com/) | TLS, DNS and caching at the edge |
| <img src="../../assets/stacks/tools/nginx.svg" width="22" height="22" alt=""> | [NGINX](https://nginx.org/) | Reverse proxy |
| <img src="../../assets/stacks/tools/docker.svg" width="22" height="22" alt=""> | [Docker and Docker Compose](https://docs.docker.com/) | Packaging and the single-host deployment |

### <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Design, tooling and tests

| | Tool | Role in RivalArc |
|:---:|---|---|
| <img src="../../assets/stacks/tools/figma.svg" width="22" height="22" alt=""> | [Figma](https://www.figma.com/) | UI design |
| <img src="../../assets/stacks/tools/npm.svg" width="22" height="22" alt=""> | [npm](https://www.npmjs.com/) | JavaScript packages |
| <img src="../../assets/stacks/tools/babel.svg" width="22" height="22" alt=""> | [Babel](https://babeljs.io/) | Mobile build (development dependency) |
| <img src="../../assets/stacks/tools/eslint.svg" width="22" height="22" alt=""> | [ESLint](https://eslint.org/) | Mobile linting (development dependency) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/tools/ruff-dark.svg"><img src="../../assets/stacks/tools/ruff.svg" width="22" height="22" alt=""></picture> | [Ruff](https://docs.astral.sh/ruff/) | Python linting |
| <img src="../../assets/stacks/tools/pytest.svg" width="22" height="22" alt=""> | [pytest](https://pytest.org/) | Backend and Lambda tests |
| <img src="../../assets/stacks/tools/jest.svg" width="22" height="22" alt=""> | [Jest](https://jestjs.io/) | Mobile tests |

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Notes

- **Legacy dependencies.** The API's requirements file still lists packages from earlier iterations (Flask-era JWT and Socket.IO, Celery, Firebase Admin). The production request path is FastAPI, Redis and Lambda as described here; pruning the unused packages is on the cleanup list.
- **Declared, not traced.** NumPy, pandas, Axios and Babel are listed because they are declared dependencies. Their use in code was not traced for this page.
- **Not in the list on purpose.** Fastlane, a hosted CI pipeline, CloudWatch alarms and SNS are described in the docs as proposed or optional, so they are not shown as part of the stack.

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
