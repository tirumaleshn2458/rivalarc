# Mobile: build configuration, scripts, patches and tests

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile: build configuration, scripts, patches and tests
← [Map 4: integrations](../maps/4-integrations.md)  ·  [Mobile: RivalarcUI component kit and design system](component-kit.md) →
<!-- nav:end -->

Everything that builds and checks the app: package and its scripts, Babel, Metro, Jest and ESLint configuration, two patch files applied after install, the app entry files and the Jest tests.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/react-jest-apple-android-instagram-dark.svg">
  <img alt="Built with React Native, Jest, Apple, Android, Instagram" src="../../../assets/stacks/react-jest-apple-android-instagram-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

This is the toolchain of the app in [mobile app](../../05-systems/mobile-app.md). Releases are made by hand from Xcode and Gradle ([deployment](../../07-infra-ops/deployment.md)).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/build-release-tests/fit-1-dark.svg">
  <img alt="Diagram: Package → Postinstall: apply node module patches → Patch: background upload → Patch: gesture handler (Android " src="../../../assets/pages/10-code/mobile/build-release-tests/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/build-release-tests/flow-dark.svg">
  <img alt="Step by step flow of Mobile: build configuration, scripts, patches and tests" src="../../../assets/pages/10-code/mobile/build-release-tests/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | `npm install` runs `postinstall`, which calls apply node module patches. For each patch it first checks whether it is already applied (`git apply --reverse --check`) and applies it otherwise, so the script is safe to repeat. |
| 2 | `npm start` runs Metro; `npm run android` and `npm run ios` build and launch. |
| 3 | `npm test` runs Jest with the React Native preset and jest.setup mocks; `transformIgnorePatterns` lets selected React Native packages be transformed. |
| 4 | Store builds are made from Xcode and Gradle outside the repository's scripts. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The developer's shell: `npm start`, `npm run android`, `npm run ios`, `npm run lint`, `npm test`.

**Talks to**

- npm packages, Xcode, Gradle.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Bottom Sheet** | Bottom sheets | [Docs](https://gorhom.dev/react-native-bottom-sheet/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **AsyncStorage** | On-device key-value storage | [Docs](https://react-native-async-storage.github.io/async-storage/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **@react-native/metro-config** | Package | [Docs](https://www.npmjs.com/package/@react-native/metro-config) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation Bottom Tabs** | Tab navigator | [Docs](https://reactnavigation.org/docs/bottom-tab-navigator) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation** | Screen navigation | [Docs](https://reactnavigation.org/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation Native Stack** | Native stack navigator | [Docs](https://reactnavigation.org/docs/native-stack-navigator) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **TanStack Query** | Server-state cache | [Docs](https://tanstack.com/query/latest) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React** | UI library | [Docs](https://react.dev/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Native** | Cross-platform mobile UI | [Docs](https://reactnative.dev/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Gesture Handler** | Touch gestures | [Docs](https://docs.swmansion.com/react-native-gesture-handler/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Reanimated** | Animations | [Docs](https://docs.swmansion.com/react-native-reanimated/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-safe-area-context** | Package | [Docs](https://www.npmjs.com/package/react-native-safe-area-context) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-toast-message** | Package | [Docs](https://www.npmjs.com/package/react-native-toast-message) |
| <img src="../../../assets/icons/jest.svg" width="18" height="18"> | **React Test Renderer** | Component tests | [Docs](https://reactjs.org/docs/test-renderer.html) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Patches are scripted,** so a fresh checkout gets the same node module fixes.
- **Tests target logic and contracts** (request modules, access flags, formatting, leaderboards, timelines), not screens.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Dependencies: 87 runtime, 21 development. React Native 0.77.1, React 18.3.1.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- A patch that no longer applies after a library upgrade fails the install loudly.
- Missing mocks fail Jest at import.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- No secrets in package or scripts.
- The Facebook SDK package is present in the manifest; whether it is configured is outside this document.

## <img src="../../../assets/icons/circle-check.svg" width="22" height="22" align="top"> Test files

| Area | Test cases |
|---|---|
| App | 1 |
| apiContracts | 2 |
| cycleEntryDeletion | 2 |
| cycleFormat | 3 |
| cycleSessionMode | 2 |
| eventDetailsPreviewUtils | 7 |
| instagramOAuthCancellation | 3 |
| instagramVote | 2 |
| leaderboardRequests | 8 |
| profileGridEmptyState | 1 |
| settingsCreatorCredentials | 3 |
| settingsEmailChange | 3 |
| settingsInstagramUnlink | 1 |
| settingsRootNavigation | 3 |
| storiesOverview | 1 |
| tournamentTimeline | 2 |
| useLeaderboard | 12 |

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> Dependencies not imported by app code

Found by searching the app source and the test folder for each package name. A package can still be required by native code or by a config file, so treat this as a candidates list, not a removal list.

`@devvie/bottom-sheet`, `@gorhom/portal`, `@react-native-community/blur`, `@react-native-masked-view/masked-view`, `@react-navigation/drawer`, `curved-bottom-navigation-bar`, `hermes-engine`, `react-native-animated-spinkit`, `react-native-app-auth`, `react-native-background-fetch`, `react-native-background-upload`, `react-native-collapsible`, `react-native-copilot`, `react-native-drawer-layout`, `react-native-fade`, `react-native-fast-image`, `react-native-fbsdk-next`, `react-native-floating-label-input`, `react-native-masonry-grid`, `react-native-pager-view`, `react-native-pie-chart`, `react-native-portalize`, `react-native-reanimated-carousel`, `react-native-reels-list`, `react-native-restart`, `react-native-screens`, `react-native-url-polyfill`, `react-native-vector-icons`, `react-native-video-player`, `react-native-video-trimmer-ui`, `react-native-webview`, `react-native-worklets`, `react-native-youtube-iframe`, `react-navigation`, `react-navigation-shared-element`, `socket.io-client`, `url-parse`

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** repeatable patching; focused contract tests.

**Weaknesses:** the dependency list carries packages the app code does not import (listed below), including a legacy `react-navigation@5` next to React Navigation 7. There is no CI, so lint and tests run only when the developer remembers. Several tmp and progress markdown files from earlier clean-up work sit at the project root.

<!-- related:start -->
---
## Related documents

**Core systems**
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)

**Infrastructure and operations**
- [CI/CD](../../07-infra-ops/ci-cd.md)
- [Deployment and rollback](../../07-infra-ops/deployment.md)
- [Testing strategy](../../07-infra-ops/testing-strategy.md)

**Code reference**
- [Map 4: integrations](../maps/4-integrations.md)
- [Mobile: RivalarcUI component kit and design system](component-kit.md)
- [Mobile: screens by feature group](screens.md)
- [Dependency inventory](../reference/dependencies.md)

<!-- related:end -->
