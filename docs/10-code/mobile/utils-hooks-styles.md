# Mobile: utilities, hooks, camera and styles

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile: utilities, hooks, camera and styles
← [Mobile: state, query cache and push setup](state-and-cache.md)  ·  [Collections and indexes](../reference/collections-and-indexes.md) →
<!-- nav:end -->

Shared helpers: the camera screen and its hook, QR scanner, permissions, date and deep-link helpers, onboarding, error logging, instagram auth config, and the style modules used across the app.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/react-instagram-dark.svg">
  <img alt="Built with React Native, Instagram" src="../../../assets/stacks/react-instagram-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Support code under `src/utils`, `src/hooks`, `src/config`, `src/customStyles` and the top-level `hooks/` folder.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/utils-hooks-styles/fit-1-dark.svg">
  <img alt="Diagram: Screens → RivalarcCameraMain + useRivalarcCameraMain → Vision Camera 4 → Permissions" src="../../../assets/pages/10-code/mobile/utils-hooks-styles/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/utils-hooks-styles/flow-dark.svg">
  <img alt="Step by step flow of Mobile: utilities, hooks, camera and styles" src="../../../assets/pages/10-code/mobile/utils-hooks-styles/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | The camera hook (`useRivalarcCameraMain`) manages recording state, camera device choice, limits and permission checks; `RivalarcCameraMain` renders the UI. |
| 2 | permissions wraps camera and media permission checks. |
| 3 | deepLinkQuery parses query strings from deep links. |
| 4 | onboarding decides whether to show the guide and stores that choice. |
| 5 | errorLogger posts a crash report to the backend with `postPlainApi`; an upload failure is only logged to the console. |
| 6 | instagramAuth holds the in-app Instagram login configuration: an enable flag, a debug flag, the authorization endpoint, scopes and redirect address, and `buildInstagramAuthorizationUrl(state)`. Identifier values are not recorded here. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Screens and navigation.

**Talks to**

- Vision Camera, react-native-permissions, AsyncStorage, the Instagram OAuth config.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **AsyncStorage** | On-device key-value storage | [Docs](https://react-native-async-storage.github.io/async-storage/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **@react-native-documents/picker** | Package | [Docs](https://www.npmjs.com/package/@react-native-documents/picker) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation** | Screen navigation | [Docs](https://reactnavigation.org/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React** | UI library | [Docs](https://react.dev/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Native** | Cross-platform mobile UI | [Docs](https://reactnative.dev/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-device-info** | Package | [Docs](https://www.npmjs.com/package/react-native-device-info) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-image-picker** | Package | [Docs](https://www.npmjs.com/package/react-native-image-picker) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-onboarding-swiper** | Package | [Docs](https://www.npmjs.com/package/react-native-onboarding-swiper) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-permissions** | Package | [Docs](https://www.npmjs.com/package/react-native-permissions) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-progress** | Package | [Docs](https://www.npmjs.com/package/react-native-progress) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Reanimated** | Animations | [Docs](https://docs.swmansion.com/react-native-reanimated/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-safe-area-context** | Package | [Docs](https://www.npmjs.com/package/react-native-safe-area-context) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-sound-player** | Package | [Docs](https://www.npmjs.com/package/react-native-sound-player) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-trimmer** | Package | [Docs](https://www.npmjs.com/package/react-native-trimmer) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-video** | Video playback | [Docs](https://github.com/TheWidlarzGroup/react-native-video) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-video-trim** | Package | [Docs](https://www.npmjs.com/package/react-native-video-trim) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Vision Camera** | Camera access | [Docs](https://react-native-vision-camera.com/) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Hook and view split** for the camera so the logic can be reasoned about apart from the layout.
- **Style modules instead of inline styles** for shared layouts.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Recording and media limits mirror the backend limits (60 seconds, 250 MiB video, 25 MiB image; see [configuration files](../backend/config-files.md)).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Camera or microphone permission denied: the screen shows how to enable it.
- Recording fails: the hook resets state and reports through `errorLogger`.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Crash reports are sent without the authenticated client; they must be reviewed so they never contain tokens or passwords (stored request logs are on the follow-up list).
- Permission prompts use the strings declared natively.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** camera logic isolated.

**Weaknesses:** the camera hook exists twice (useRivalarcCameraMain and useRivalarcCameraMain) with almost the same length, which is duplicate code; the style modules are large (confirmedFaceoffButtons is lines).

<!-- related:start -->
---
## Related documents

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../../05-systems/media-pipeline.md)
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)

**Product**
- [User flows and design](../../09-product/user-flows-and-design.md)

**Code reference**
- [Backend: configuration files and settings loader](../backend/config-files.md)
- [Mobile: state, query cache and push setup](state-and-cache.md)
- [Collections and indexes](../reference/collections-and-indexes.md)

<!-- related:end -->
