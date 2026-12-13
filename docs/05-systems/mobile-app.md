# Mobile app (iOS + Android)

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Mobile app (iOS + Android)
← [Caching and Redis](caching.md)  ·  [Web properties](web-and-marketing.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/react-instagram-android-apple-s3-dark.svg">
  <img alt="Built with React Native, Instagram, Android, Apple, Amazon S3" src="../../assets/stacks/react-instagram-android-apple-s3-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**App structure**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/mobile-app/ataglanc-1-dark.svg">
  <img alt="Diagram: Navigation → Screens → Component kit → State and services" src="../../assets/pages/05-systems/mobile-app/ataglanc-1-light.svg" width="100%">
</picture>

## Stack

Verified against the app's package manifest and source (package, `src/`, and the Android and iOS project files).

| Concern | Choice |
|---|---|
| Framework | React Native 0.77.1, React 18.3.1, Hermes enabled on both platforms |
| Navigation | React Navigation 7: bottom tabs plus a stack per area (main feed, compete, leaderboard, notifications, profile, search, auth, native upload), a tab-bar visibility policy and a route registry |
| Server state | TanStack Query 5, with a shared query client created in the app bootstrap |
| Client state | Zustand 5, two stores: upload jobs and notifications |
| Lists and media | FlashList, `react-native-video`, `react-native-fast-image`, a reels list, Vision Camera 4, on-device video trimming |
| Auth SDKs | Google Sign-In, Apple Authentication, Facebook SDK; Instagram OAuth runs in an in-app browser and returns through the `rivalarc://auth/instagram/callback` deep link |
| Push | OneSignal |
| Storage | `react-native-keychain` (iOS install id) and AsyncStorage (tokens, Android install-id fallback) |
| Uploads | `react-native-blob-util` PUT of the file to a presigned S3 URL, with progress callbacks |

Dependencies present in the manifest but not imported by the app source: `react-native-app-auth`, `react-native-background-upload`, `socket.io-client`, `react-navigation` v5 and `hermes-engine`. They are leftovers from earlier iterations and a cleanup candidate.

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Source layout

The app is organised into these areas:

- **App bootstrap:** query client, OneSignal setup and global stores.
- **Navigation:** tab and stack navigators, the route registry and the tab-bar visibility policy.
- **Screens:** authentication, feed, compete, weekly cycle submission, native upload, createPost, events, explore, leaderboard, marketplace, messages, notifications, profile, saved, settings, instagram and guide.
- **Requests:** one module per domain (auth, clans, create, face-offs, feed, leaderboard, messaging, notifications, profile, search, settings, stories), plus the shared HTTP client, session handling, the endpoint list and the device id.
- **Component kit:** the in-house `RivalarcUI` components.
- **Cache:** the runtime cache and its reset.
- **Support:** hooks (including a camera hook and a smooth-refresh hook), utilities, configuration, custom styles and deep links.

## Networking core

- **One HTTP client** (core) attaches the access token and parses the standard `{status, reason}` envelope.
- **Single-flight refresh.** On a 401, one shared `refreshPromise` refreshes the token. Every concurrent request waits on it instead of refreshing in parallel, which would trigger refresh-token *reuse detection* on the server and log the user out.
- Refresh failure reasons (`refresh-expired`, `refresh-revoked`, `refresh-reused`) route the user to login.
- **Stable device id.** On iOS a random id is generated once and kept in the Keychain. On Android the app uses the Android app-set id where available, with an AsyncStorage fallback. The client sends a SHA-256 hash of the chosen source with auth and votes; the code comments say to re-hash it with a server-side pepper before storing.

## Upload UX

Media goes **directly to S3** through presigned URLs (a PUT with progress reporting). The upload-jobs store tracks each job and the app polls `upload/track` until the job is `completed`, `rejected` (moderation) or `failed` (retryable), with distinct messages for each. Video can be trimmed on-device to the 60 s limit before upload.

## <img src="../../assets/icons/link.svg" width="22" height="22" align="top"> Deep links

`rivalarc://` deep links open face-offs, profiles, events, notifications and the Instagram OAuth callback (`rivalarc://auth/instagram/callback`). Web share pages (`/faceoff/{id}`, `/join/{id}`, `/user/{name}`) redirect into the app.

## Performance work

- Heavy views mount lazily. *Fixed:* a ~750 ms UI freeze when opening the face-off viewer ([incident 004](../08-incidents/004-faceoff-viewer-freeze.md)).
- Feeds virtualise with FlashList. Prefetching was tuned per screen.
- A frontend cleanup programme mapped every feature, API call, navigation route and component, then removed duplicates in phases.

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| Access token expires | A structured 401 reason tells the app to refresh; a replayed refresh token signs the device out ([auth](../06-integrations-security/auth-security.md)) |
| Upload fails or media is rejected | Distinct states show processing, live, rejected and failed, with a retry for failures ([user flows](../09-product/user-flows-and-design.md)) |
| Slow device opening a face-off | The viewer mounts a light shell first and heavy parts after the transition ([incident 004](../08-incidents/004-faceoff-viewer-freeze.md)) |
| Voting on an Instagram-voted face-off | The app sends the voter to the post |
| Job never completes | The app polls a tracker that always reaches a terminal state ([incident 007](../08-incidents/007-stuck-job-trackers.md)) |
Known gap: tokens are kept in AsyncStorage (general app storage) rather than the platform Keychain or Keystore ([roadmap](../09-product/roadmap-and-open-problems.md)).

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-015: Poll for live counts instead of WebSockets](../04-decisions/015-polling-over-websockets.md)

**Core systems**
- [Caching and Redis](caching.md)
- [Media pipeline: upload → compress → moderate → serve](media-pipeline.md)
- [Content moderation](moderation.md)
- [Notifications](notifications.md)
- [Real-time voting](voting.md)
- [Web properties](web-and-marketing.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Privacy and data handling](../06-integrations-security/privacy-data-handling.md)

**Incidents**
- [004: ~750 ms UI freeze opening the face-off viewer](../08-incidents/004-faceoff-viewer-freeze.md)
- [007: Upload jobs stuck in "processing" forever](../08-incidents/007-stuck-job-trackers.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)
- [Features](../09-product/features.md)
- [Roadmap and open problems](../09-product/roadmap-and-open-problems.md)
- [User flows and design](../09-product/user-flows-and-design.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](../10-code/backend/base-routes.md)
- [Backend: competition events and tournaments](../10-code/backend/events.md)
- [Mobile: build configuration, scripts, patches and tests](../10-code/mobile/build-release-tests.md)
- [Mobile: RivalarcUI component kit and design system](../10-code/mobile/component-kit.md)
- [Mobile: native Android project](../10-code/mobile/native-android.md)
- [Mobile: native iOS project](../10-code/mobile/native-ios.md)
- [Mobile: navigation, routes and deep links](../10-code/mobile/navigation.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](../10-code/mobile/requests-layer.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)
- [Mobile: state, query cache and push setup](../10-code/mobile/state-and-cache.md)
- [Mobile: utilities, hooks, camera and styles](../10-code/mobile/utils-hooks-styles.md)

<!-- related:end -->
