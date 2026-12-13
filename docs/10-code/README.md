# Code reference

<!-- nav:start -->
[Home](../../README.md) › 10 Code reference
<!-- nav:end -->

Every in-scope part of the RivalArc code base documented as an engineering reference: what each part does, how it connects to the others, the limits it enforces, and where it is weak. Component pages follow one structure: purpose and place, files, routes where there are any, connections, flow, design, limits, quantitative and qualitative notes, failure modes, security and privacy, sources.

Start with the [connection map](connection-map.md), which shows how modules, endpoints, Lambdas, cloud services and integrations link together, then go to the part you need.

**Scope.** Backend, Lambda functions, deployment files, the mobile app, the public web site and the TestOps developer tool. Older and experimental folders, sample-data scripts and secrets files are not documented. Secrets, identifiers of cloud resources and credentials are never recorded: only environment-variable names appear.

**Counts used across these docs** come from the generated inventories below: the [route index](reference/route-index.md), [collections and indexes](reference/collections-and-indexes.md), [environment variables](reference/environment-variables.md) and [dependencies](reference/dependencies.md).

## <img src="../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Backend (FastAPI)

- [Backend: application bootstrap and connection clients](backend/app-bootstrap.md): How the FastAPI process starts, what it wires together, and the small client modules that connect it to Google, Apple, Instagram login and AWS.
- [Backend: authentication, sessions and tokens](backend/authentication.md): Everything that proves who a caller is: email and password sign-up and login, Google and Apple sign-in, Instagram Login for creators, JWT access and refresh tokens, per-device sessions, and the validators that guard user input.
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](backend/base-routes.md): The `base` package holds the everyday app routes that are not about creating a face-off: a user's own and other users' profiles, search and recommendations, settings, the notification list, the leaderboard feeds and arcCoin redemption records.
- [Backend: configuration files and settings loader](backend/config-files.md): Every tunable number in the backend lives in a JSON file under `config/`, loaded by one module.
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](backend/core-faceoffs-interactions-stories.md): The core product routes: creating and joining face-offs, retrieving feeds and single face-offs, voting, comments, follows, direct messages and stories.
- [Backend: cycle submission package (weekly entries)](backend/cycle-submission-package.md): The package behind weekly submission cycles: entry windows, category access, per-category entry creation from Instagram media or a native gallery upload, review states, and the admin review routes.
- [Backend: database layer, models and schemas](backend/database-layer.md): The data-access classes the routers call, the collection and index definitions, and the helper modules for mail bodies, signed URLs, locations and request schemas.
- [Backend: competition events and tournaments](backend/events.md): Competition events are hosted brackets built on the face-off engine.
- [Backend: Instagram publishing and DM entry intake](backend/instagram-publish.md): The largest backend feature: publishing a face-off result to a creator's Instagram account, Facebook Login for the publish path, and the Instagram DM entry intake with its webhook processing, admin control plane and Meta client.
- [Backend: scheduling helpers (EventBridge Scheduler clients)](backend/scheduled-tasks.md): Four small modules that create, update and delete one-shot EventBridge schedules, and one that refreshes Instagram creator tokens.
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](backend/services.md): Cross-cutting service modules used by many routers: the notification center and push senders, mail providers, a prefixed Redis wrapper, the leaderboard snapshot builder, id generators and the account deactivate, delete and restore flows.
- [Backend: test suite (pytest)](backend/tests.md): What the backend tests lock in, file by file.
- [Backend: request logging, error logs and client IP handling](backend/tracker-and-logs.md): Middleware and helpers that log every request and response, upload log files to S3, and work out a client IP that can be stored in a privacy-reduced form.

## Lambda functions

- [Lambdas: overview](lambdas/README.md): Seven Lambda functions do the work that must not run inside an API request: media processing, result decisions, the weekly cycle clock, deletion, replays, notification replay and attempt cleanup.
- [Lambda: account operations](lambdas/account-operations.md): Cleans up and permanently deletes accounts.
- [Lambda: compress, validate and render (media and Instagram posts)](lambdas/compress-validation.md): The biggest Lambda.
- [Lambda: face-off attempt cleanup](lambdas/faceoff-attempt-cleanup.md): Removes face-off creation attempts that were started but never finished, so abandoned uploads and half-created face-offs do not pile up.
- [Lambda: face-off win check](lambdas/faceoff-win-check.md): Decides the winner of a face-off when its voting time ends: counts unique votes, picks winners (or a draw), awards arcCoins, updates counters and notifies participants.
- [Lambda: generate content (replay face-offs)](lambdas/generate-content.md): Creates new face-offs from existing winners or losing entries so the feed has content to show.
- [Lambda: notification outbox replay](lambdas/notification-outbox-replay.md): Re-sends notifications and pushes that were queued in the outbox but not delivered.
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](lambdas/tournament-handle.md): The scheduler brain.

## Deploy

- [Deploy: Dockerfile, Compose, nginx templates and deploy script](deploy/docker-and-deploy.md): How the backend is packaged and run: one Python image, a Compose file with optional Redis and nginx containers, two nginx templates, and a deploy script with `init`, `check`, `up`, `status`, `logs`, `restart`, `rollback` and `down`.

## Mobile app (React Native)

- [Mobile: build configuration, scripts, patches and tests](mobile/build-release-tests.md): Everything that builds and checks the app: package and its scripts, Babel, Metro, Jest and ESLint configuration, two patch files applied after install, the app entry files and the Jest tests.
- [Mobile: RivalarcUI component kit and design system](mobile/component-kit.md): The app's own UI kit under `src/RivalarcUI`: base components (`RView`, `RText`, `RButton`, `RScreen`, lists, sheets), a design-system folder (colours, typography, spacing, gradients), loaders, skeletons and feature components for faceoffs, profile, search, stories, camera, share and settings.
- [Mobile project: engineering tooling and generated audit documents](mobile/engineering-tooling-and-audits.md): The app repository also carries Python tooling and generated documents from earlier engineering reviews: a Mongo schema extractor, a launch-readiness runner, a clean-up documentation generator and the markdown they produced.
- [Mobile: native Android project](mobile/native-android.md): The Android shell around the React Native app: Gradle configuration, the main activity and application classes, a small module that reads the Android app-set id, and the manifest permissions.
- [Mobile: native iOS project](mobile/native-ios.md): The Xcode project around the React Native app: app delegate, Info with permission texts and URL scheme, assets, a OneSignal notification service extension and Firebase configuration.
- [Mobile: navigation, routes and deep links](mobile/navigation.md): How the app moves between screens: one bottom-tab navigator with five tabs, a stack per tab, a shared route-name table, a tab-bar visibility policy and deep-link handling for Instagram sign-in and share links.
- [Mobile: request layer (HTTP client, endpoints and token handling)](mobile/requests-layer.md): Every network call from the app goes through `src/requests`: one core client that attaches the bearer token and refreshes it once when it expires, an endpoint table and 31 small request modules.
- [Mobile: screens by feature group](mobile/screens.md): Every screen and its hooks, grouped by feature folder: authentication, feed, create, compete (native and web cycle flows), profile, explore, leaderboard, notifications, messages, saved, settings, events, guide and Instagram.
- [Mobile: state, query cache and push setup](mobile/state-and-cache.md): Where the app keeps data: TanStack Query for server data, two small Zustand stores for upload jobs and notifications, AsyncStorage for tokens and flags, a runtime cache reset and the OneSignal initialisation.
- [Mobile: utilities, hooks, camera and styles](mobile/utils-hooks-styles.md): Shared helpers: the camera screen and its hook, QR scanner, permissions, date and deep-link helpers, onboarding, error logging, instagram auth config, and the style modules used across the app.

## Web (static site)

- [Web: leaderboard data feed (JSON files)](web/leaderboard-data-feed.md): The contract between the weekly publish step and the rankings page: three JSON files in `data/`, their shapes, who writes them and who reads them.
- [Web: Instagram publish dashboard (ig-publish)](web/publish-page.md): A dashboard for the Instagram publishing system: connected accounts, entries, face-off pairing, results, leaderboards, account health, alerts, settings and an activity log.
- [Web: marketing home, rankings, showcase and legal pages](web/static-pages.md): The public static site: a home page with store links, a rankings page, a showcase page and four legal or info pages (about, contact, privacy policy, terms and conditions, community guidelines).
- [Web: Instagram submission wizard (ig-submit)](web/submission-wizard.md): A five-step browser wizard where a creator signs in with Instagram, picks a post and enters it in the weekly cycle: category, connect, media, review and confirmation.

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> TestOps (developer tool)

- [TestOps: backend (internal admin API)](testops/backend.md): A separate FastAPI service used by the developer to create isolated test users, drive real face-off and tournament flows and inspect results, without exposing database, cloud or Lambda credentials to the browser.
- [TestOps: frontend and configuration](testops/frontend-and-config.md): The React and Vite single-page dashboard for TestOps and the configuration files that drive both halves.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Route logic (inputs, outputs, rules, flow)

- [Route logic: deactivate, delete and restore an account](routes/account-lifecycle.md): The three routes that take an account out of use and bring it back, and the Lambda work behind them.
- [Route logic: sign-up, sign-in and sessions](routes/auth-and-sessions.md): How the account and session routes behave: what each takes, what it returns, the rules it enforces and the order it does things in.
- [Route logic: weekly cycle submission and review](routes/cycle-submission-and-review.md): The routes a creator uses to enter the weekly cycle with an Instagram post, and the routes a reviewer uses to approve or redirect entries.
- [Route logic: events, tournament events and event entries](routes/events-and-tournament-entries.md): The v2 event routes: creating an event (optionally with a tournament), and the two-step upload that adds an entry to it.
- [Route logic: face-off creation and media upload](routes/faceoff-upload-and-creation.md): How an entry gets from a phone to a live face-off: the three upload routes, the record-creation route, and the rules each one enforces.
- [Route logic: Instagram face-off publishing and the message webhook](routes/instagram-publishing-and-webhook.md): How a face-off between two Instagram creators is built, queued, published and mirrored into the app, and how the webhook feeds the entries that go into it.
- [Route logic: voting, follows, blocks and comments](routes/voting-and-social.md): The write routes that make the app social: casting a vote, following, blocking and commenting.

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Reference inventories (generated from code)

- [Collections and indexes](reference/collections-and-indexes.md): The MongoDB layer as the code declares it: 67 distinct collections used by the in-scope backend and Lambdas, and 74 index declarations (47 unique, 7 time-to-live).
- [Dependency inventory](reference/dependencies.md): Every declared third-party dependency of the in-scope code: backend, Lambda images, TestOps and the mobile app, with version constraints as written.
- [Environment variables: names and who reads them](reference/environment-variables.md): Names only, never values.
- [Route index: all 305 HTTP routes](reference/route-index.md): A generated list of every HTTP route in the backend: 305 routes in 15 packages, 236 with a JWT dependency and 69 without one.

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> Connection maps

- [Map 1: libraries and modules](maps/1-libraries-and-modules.md): How the backend's own packages import each other and which third-party libraries each package uses, plus the mobile app's most-used libraries.
- [Map 2: endpoints to data](maps/2-endpoints-to-data.md): Which route packages read or write which collections, and which routes reach Redis, Lambda invocations or an external service.
- [Map 3: Lambdas and cloud services](maps/3-lambdas-and-cloud-services.md): Which AWS service or tool each Lambda and the backend uses, and how the pieces call each other.
- [Map 4: integrations](maps/4-integrations.md): Every external service or in-image tool the in-scope code talks to, in which direction, and which components do it.

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> Connection map (overview)

- [Connection map](connection-map.md): module, endpoint, Lambda and service links with an interactive viewer.
