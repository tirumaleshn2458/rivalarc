# Mobile: screens by feature group

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile: screens by feature group
← [Mobile: request layer (HTTP client, endpoints and token handling)](requests-layer.md)  ·  [Mobile: state, query cache and push setup](state-and-cache.md) →
<!-- nav:end -->

Every screen and its hooks, grouped by feature folder: authentication, feed, create, compete (native and web cycle flows), profile, explore, leaderboard, notifications, messages, saved, settings, events, guide and Instagram.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/react-instagram-google-onesignal-dark.svg">
  <img alt="Built with React Native, Instagram, Google, OneSignal" src="../../../assets/stacks/react-instagram-google-onesignal-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Screens sit between navigation and the request layer. Each group folder holds its screens, hooks and small helpers.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/screens/fit-1-dark.svg">
  <img alt="Diagram: Navigation → Authentication → Feed: home, faceoff viewer, hashtag, stories, announcements → Compete: cycle web" src="../../../assets/pages/10-code/mobile/screens/fit-1-light.svg" width="100%">
</picture>
</a>

## Screen areas

| Area | What it contains |
|---|---|
| **Authentication** | login, register and store-info screens; Google, Apple and Instagram sign-in start here. |
| **Feed** | home feed, single face-off viewer with comments, hashtag feeds and highlights, showcase, story stack and tournament announcements. |
| **Create post and Compete** | media selection, camera, hashtag and caption, opponent manager, upload tracker overlay; the Compete tab hosts the weekly cycle flow in two forms (web-style Instagram entries and native gallery upload). |
| **Profile** | own and other users' profiles, connections lists, moderation actions. |
| **Explore** | search for users, hashtags, trending and recommended items. |
| **Leaderboard** | weekly, overall and category views from the leaderboard routes. |
| **Notifications** | list and face-off requests with a countdown timer. |
| **Messages** | received and shared message feeds. |
| **Saved** | saved face-offs. |
| **Settings** | home plus personal information, authentication, password, account status, privacy, manage account, notifications, theme, support and about, session, Instagram and blocked users. |
| **Events** | event list and details, create event, create event face-off, tournament moments (stories). |
| **Guide and Instagram** | an in-app face-off guide and an Instagram media test screen for development. |
| **Marketplace folder** | a single screen listing arcCoin redeem records; it does not host a store. |

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- React Navigation stacks and tabs ([navigation](navigation.md)).

**Talks to**

- The request layer, the component kit, the stores, and native modules for camera, share and permissions.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Bottom Sheet** | Bottom sheets | [Docs](https://gorhom.dev/react-native-bottom-sheet/) |
| <img src="../../../assets/icons/apple.svg" width="18" height="18"> | **Apple Authentication** | Sign in with Apple | [Docs](https://github.com/invertase/react-native-apple-authentication) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **AsyncStorage** | On-device key-value storage | [Docs](https://react-native-async-storage.github.io/async-storage/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **@react-native-camera-roll/camera-roll** | Package | [Docs](https://www.npmjs.com/package/@react-native-camera-roll/camera-roll) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **@react-native-community/netinfo** | Package | [Docs](https://www.npmjs.com/package/@react-native-community/netinfo) |
| <img src="../../../assets/icons/google-icon.svg" width="18" height="18"> | **Google Sign-In** | Google sign-in | [Docs](https://react-native-google-signin.github.io/docs/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation** | Screen navigation | [Docs](https://reactnavigation.org/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation Stack** | Stack navigator | [Docs](https://reactnavigation.org/docs/stack-navigator) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **@swan-io/react-native-browser** | Package | [Docs](https://www.npmjs.com/package/@swan-io/react-native-browser) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **TanStack Query** | Server-state cache | [Docs](https://tanstack.com/query/latest) |
| <img src="../../../assets/icons/javascript.svg" width="18" height="18"> | **Day.js** | Dates | [Docs](https://day.js.org/) |
| <img src="../../../assets/icons/javascript.svg" width="18" height="18"> | **Lodash** | Utilities | [Docs](https://lodash.com/docs) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Lottie** | Vector animations | [Docs](https://github.com/lottie-react-native/lottie-react-native) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React** | UI library | [Docs](https://react.dev/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Native** | Cross-platform mobile UI | [Docs](https://reactnative.dev/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-fs** | Package | [Docs](https://www.npmjs.com/package/react-native-fs) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Gesture Handler** | Touch gestures | [Docs](https://docs.swmansion.com/react-native-gesture-handler/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-image-picker** | Package | [Docs](https://www.npmjs.com/package/react-native-image-picker) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-linear-gradient** | Package | [Docs](https://www.npmjs.com/package/react-native-linear-gradient) |
| <img src="../../../assets/icons/onesignal.svg" width="18" height="18"> | **OneSignal SDK** | Push notifications | [Docs](https://documentation.onesignal.com/docs/react-native-sdk-setup) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-permissions** | Package | [Docs](https://www.npmjs.com/package/react-native-permissions) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-progress** | Package | [Docs](https://www.npmjs.com/package/react-native-progress) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Reanimated** | Animations | [Docs](https://docs.swmansion.com/react-native-reanimated/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-safe-area-context** | Package | [Docs](https://www.npmjs.com/package/react-native-safe-area-context) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-toast-message** | Package | [Docs](https://www.npmjs.com/package/react-native-toast-message) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-video** | Video playback | [Docs](https://github.com/TheWidlarzGroup/react-native-video) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-view-shot** | Package | [Docs](https://www.npmjs.com/package/react-native-view-shot) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Folder per feature, hooks next to screens** (`useLeaderboard`, `useCreatePost`, `useProfileConnections`) so logic is testable.
- **Skeleton while loading, empty state when none,** shown by shared components.
- **Tests protect hooks and utilities,** not rendered screens ([build and tests](build-release-tests.md)).

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Page sizes and cache windows come from the backend (see [API reference](../../03-api/api-reference.md)); no numeric limits are set in screen code beyond library defaults.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Request error: each screen shows an error state with retry.
- Empty data: a no-data label.
- Upload interrupted: the upload tracker lets the user resume or retry ([state and cache](state-and-cache.md)).

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Screens render server data; no secrets are present.
- The Instagram media test screen is a development tool.

## Screen groups

| Group | Files | Lines | Request folders used (import count in graph) |
|---|---|---|---|
| `authentication` | 5 | 2,813 | `core`, `deviceId`, `feed`, `register` |
| `cycle` | 11 | 1,606 | `core`, `profile` |
| `compete` | 3 | 880 | `core` |
| `createPost` | 16 | 3,392 | `core` |
| `events` | 30 | 9,472 | `core`, `endpoints` |
| `explore` | 5 | 896 | `search` |
| `feed` | 30 | 10,843 | `core`, `faceoffs`, `feed` |
| `guide` | 2 | 508 | – |
| `instagram` | 1 | 317 | `core` |
| `leaderboard` | 2 | 549 | `leaderboard` |
| `marketplace` | 1 | 300 | `profile` |
| `messages` | 5 | 619 | `core`, `endpoints` |
| `mock` | 1 | 949 | – |
| `nativeCycle` | 4 | 268 | `core` |
| `notifications` | 6 | 1,436 | `core`, `notifications` |
| `profile` | 15 | 2,873 | `core`, `endpoints`, `faceoffs`, `profile` |
| `saved` | 2 | 562 | `core` |
| `settings` | 35 | 2,848 | `core`, `settings` |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** consistent folder layout; heavy logic is in hooks.

**Weaknesses:** the `feed` and `events` groups are large; screenshotPreviewData ships in the app source for screenshot mode; two full-face-off screens exist (fullFaceoffScreen and FullFaceoffScreenV2).

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../../03-api/api-reference.md)

**Decisions**
- [ADR-015: Poll for live counts instead of WebSockets](../../04-decisions/015-polling-over-websockets.md)

**Core systems**
- [Leaderboards](../../05-systems/leaderboard.md)
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)
- [Content moderation](../../05-systems/moderation.md)
- [Notifications](../../05-systems/notifications.md)
- [Weekly submission cycles and blind matching](../../05-systems/submission-cycles.md)
- [Tournaments](../../05-systems/tournaments.md)
- [Real-time voting](../../05-systems/voting.md)

**Product**
- [User flows and design](../../09-product/user-flows-and-design.md)

**Code reference**
- [Mobile: build configuration, scripts, patches and tests](build-release-tests.md)
- [Mobile: RivalarcUI component kit and design system](component-kit.md)
- [Mobile: navigation, routes and deep links](navigation.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](requests-layer.md)
- [Mobile: state, query cache and push setup](state-and-cache.md)

<!-- related:end -->
