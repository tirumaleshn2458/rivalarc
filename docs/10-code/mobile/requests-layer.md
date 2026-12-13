# Mobile: request layer (HTTP client, endpoints and token handling)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile: request layer (HTTP client, endpoints and token handling)
← [Mobile: navigation, routes and deep links](navigation.md)  ·  [Mobile: screens by feature group](screens.md) →
<!-- nav:end -->

Every network call from the app goes through `src/requests`: one core client that attaches the bearer token and refreshes it once when it expires, an endpoint table and 31 small request modules.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/react-instagram-s3-apple-android-dark.svg">
  <img alt="Built with React Native, Instagram, Amazon S3, Apple, Android" src="../../../assets/stacks/react-instagram-s3-apple-android-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

This layer is the mobile side of the [API reference](../../03-api/api-reference.md). Screens call request modules; request modules call the core; the core talks to the backend.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/requests-layer/fit-1-dark.svg">
  <img alt="Diagram: Screens and hooks → Request modules → Core: axios client → FastAPI backend" src="../../../assets/pages/10-code/mobile/requests-layer/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/requests-layer/flow-dark.svg">
  <img alt="Step by step flow of Mobile: request layer (HTTP client, endpoints and token handling)" src="../../../assets/pages/10-code/mobile/requests-layer/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | A request module calls `getApi` or `postApi` from core with a path from the endpoint table. |
| 2 | `buildHeaders` adds the bearer token and an `X-Device-ID` header; `getValidAccessToken` decodes the token (`jwt-decode`) and refreshes it when its `exp` has passed (a failed decode counts as expired). |
| 3 | Refresh is **single-flight**: concurrent requests wait on one shared `refreshPromise` instead of each refreshing, so a rotating refresh token is never presented twice ([authentication](../backend/authentication.md)). |
| 4 | A refresh failure returns a reason taken from the response (or `network-error`, `missing-token`). It is **permanent** when the reason is in a fixed list of permanent reasons or the status is 401 or 403; a permanent failure removes both stored tokens, which sends the user back to sign-in. A network failure is not permanent. |
| 5 | Uploads: the client asks the API for a presigned target, then PUTs the file to S3 with `react-native-blob-util` (`uploadToS3`), and finally calls the finalise route. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Screens and hooks across the app.

**Talks to**

- The FastAPI backend, presigned S3 URLs for uploads, and AsyncStorage for tokens.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **AsyncStorage** | On-device key-value storage | [Docs](https://react-native-async-storage.github.io/async-storage/) |
| <img src="../../../assets/icons/javascript.svg" width="18" height="18"> | **Axios** | HTTP client | [Docs](https://axios-http.com/docs/intro) |
| <img src="../../../assets/icons/javascript.svg" width="18" height="18"> | **crypto-js** | Package | [Docs](https://www.npmjs.com/package/crypto-js) |
| <img src="../../../assets/icons/javascript.svg" width="18" height="18"> | **jwt-decode** | Package | [Docs](https://www.npmjs.com/package/jwt-decode) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Native** | Cross-platform mobile UI | [Docs](https://reactnative.dev/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-blob-util** | Package | [Docs](https://www.npmjs.com/package/react-native-blob-util) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-device-info** | Package | [Docs](https://www.npmjs.com/package/react-native-device-info) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-fs** | Package | [Docs](https://www.npmjs.com/package/react-native-fs) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-keychain** | Package | [Docs](https://www.npmjs.com/package/react-native-keychain) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Single-flight refresh** removes the race that otherwise turns one expiry into several refresh calls and a reuse alarm.
- **Endpoint table.** endpoints holds shared paths so a rename touches one file.
- **Stable device id.** deviceId builds a SHA-256 id from the first available source: on iOS a Keychain-stored random id (survives reinstall), then the vendor id; on Android the `ANDROID_ID`, then the app-set id from the [native module](native-android.md), then a stored random id; last resort a device fingerprint. The id is sent as `X-Device-ID` and the backend binds tokens to it ([authentication](../backend/authentication.md)).
- **Small modules.** Each feature has a request file named after the screen area.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Token lifetimes are set by the backend (15-minute access, 30-day refresh; see [configuration files](../backend/config-files.md)).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Expired access token: refreshed once, request retried.
- Refresh rejected (401, 403 or a permanent reason such as reuse): tokens cleared and the user returns to sign-in.
- Offline: the request fails and the screen shows its error state; NetInfo informs the UI.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Tokens are kept in AsyncStorage on both platforms; the Keychain holds only the iOS install id.
- The Authorization header is never logged.
- Uploads go straight to storage with a short-lived signed URL.

## <img src="../../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Request modules

| Module | Endpoint paths | Backend packages reached |
|---|---|---|
| upload | 1 | `services` |
| core | 0 | – |
| faceoffs | 0 | – |
| deviceId | 0 | – |
| endpoints | 16 | `authentication`, `base`, `interactions`, `services`, `events` |
| actions | 13 | `base`, `instagram_publish`, `interactions`, `services` |
| instagramVote | 0 | – |
| faceoffs | 13 | `content`, `services` |
| hashtagFaceoffs | 2 | `content` |
| homeFeed | 1 | `content` |
| publicFaceoffPreview | 0 | – |
| singleFaceoff | 1 | `services` |
| main | 0 | – |
| share | 0 | – |
| faceoffRequests | 2 | `services` |
| main | 0 | – |
| auth | 1 | `authentication` |
| info | 6 | `base`, `content` |
| interactions | 5 | `base`, `interactions` |
| redirect | 1 | `base` |
| register | 1 | `authentication` |
| coreSearch | 6 | `base` |
| recommededEvents | 1 | `base` |
| search | 4 | `base`, `content`, `interactions` |
| topCreators | 1 | `base` |
| topFaceoffs | 1 | `base` |
| trendingHashtags | 1 | `base` |
| session | 0 | – |
| blocked | 2 | `interactions` |
| indiv | 13 | `auth`, `authentication`, `base`, `services`, `services` |
| actions | 1 | `stories` |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** one client, single-flight refresh, and every endpoint path checked against the backend.

**Weaknesses:** core is lines and also holds upload helpers; some request modules are three-line wrappers; access and refresh tokens are stored in AsyncStorage on both platforms (the Keychain library is used only for the iOS install id).

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../../03-api/api-reference.md)

**Decisions**
- [ADR-008: Creator accounts are permanently separate](../../04-decisions/008-creator-accounts-separate.md)

**Core systems**
- [Caching and Redis](../../05-systems/caching.md)
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../backend/authentication.md)
- [Backend: configuration files and settings loader](../backend/config-files.md)
- [Connection map](../connection-map.md)
- [Mobile: native Android project](native-android.md)
- [Mobile: navigation, routes and deep links](navigation.md)
- [Mobile: screens by feature group](screens.md)

<!-- related:end -->
