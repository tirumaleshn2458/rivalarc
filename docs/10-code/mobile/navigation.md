# Mobile: navigation, routes and deep links

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile: navigation, routes and deep links
← [Mobile: native iOS project](native-ios.md)  ·  [Mobile: request layer (HTTP client, endpoints and token handling)](requests-layer.md) →
<!-- nav:end -->

How the app moves between screens: one bottom-tab navigator with five tabs, a stack per tab, a shared route-name table, a tab-bar visibility policy and deep-link handling for Instagram sign-in and share links.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/react-instagram-dark.svg">
  <img alt="Built with React Native, Instagram" src="../../../assets/stacks/react-instagram-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Navigation is built with React Navigation 7. App mounts the container and the providers; the files in `navigation/` define each stack and the route constants. Screens themselves are in [screens](screens.md).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/navigation/fit-1-dark.svg">
  <img alt="Diagram: App: providers + NavigationContainer → authScreenStack (signed out) → mainScreenTabNavigation → Rivals tab: ho" src="../../../assets/pages/10-code/mobile/navigation/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/navigation/flow-dark.svg">
  <img alt="Step by step flow of Mobile: navigation, routes and deep links" src="../../../assets/pages/10-code/mobile/navigation/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | App wraps the tree in `QueryClientProvider`, `SafeAreaProvider`, `GestureHandlerRootView`, bottom-sheet providers and the theme `StateProvider`, then renders `NavigationContainer`. |
| 2 | When there is no valid session, the auth stack (`authScreenStackNavigation`) is shown; otherwise `mainScreenTabNavigation` renders the five tabs. |
| 3 | `competeModeNavigator` picks the native-upload or the web cycle flow for the Compete tab (`NativeAccessRoute` and the frontend native-mode flag decide). |
| 4 | `shouldHideTabBar` (in `tabBarVisibilityPolicy`) hides the tab bar when the current route name is in `HIDDEN_TAB_ROUTES` or the route params carry `hideTabBar` or `fromRedirect`; `scrollToTopHelpers` resolves a list ref and scrolls it to the top. |
| 5 | The linking configuration accepts the `rivalarc://` scheme and the API host as prefixes; App documents the link shape `rivalarc://app/{type}?id={value}`. `parseDeepLinkQuery` turns the query into route params. The in-app Instagram sign-in watches for a redirect that starts with `rivalarc://auth/instagram/callback` ([authentication](../backend/authentication.md)). |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The operating system (app launch, deep links, push taps) and App.

**Talks to**

- Screens, the notification store (badge counts) and the deep-link parser.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **AsyncStorage** | On-device key-value storage | [Docs](https://react-native-async-storage.github.io/async-storage/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation** | Screen navigation | [Docs](https://reactnavigation.org/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation Native Stack** | Native stack navigator | [Docs](https://reactnavigation.org/docs/native-stack-navigator) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation Stack** | Stack navigator | [Docs](https://reactnavigation.org/docs/stack-navigator) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React** | UI library | [Docs](https://react.dev/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Native** | Cross-platform mobile UI | [Docs](https://reactnative.dev/docs/getting-started) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **One stack per tab** keeps back-stack history independent per tab.
- **Route names are constants.** routes exports `TAB_ROUTES` and `STACK_ROUTES` so screens never use string literals for navigation.
- **Policy as data.** The tab-bar rule is a small pure function that is easy to test.
- **Compete is a mode switch,** so the same tab serves both upload paths.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Not applicable (no numeric limits). Counts below come from routes.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Deep link with an unknown shape: the parser returns no params and the app opens at home.
- Signed-out user opening a protected deep link: the auth stack is shown first.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Deep-link parameters are parsed, not evaluated.
- Web return URLs are validated server-side ([authentication](../backend/authentication.md)).

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Route names

**Tabs:** `Rivals`, `Leaderboard`, `Compete`, `Notifications`, `Profile`

**Stack routes:** `RivalsScreen`, `ProfileMain`, `SearchMain`, `CompeteMain`, `NotificationsMain`, `SecondProfileMain`, `SavedFaceoffs`, `SingleFaceoffScreen`, `FaceoffFromURL`, `ExpandedProfileFaceoffs`, `ExpandedEventFaceoffs`, `SearchHashtagSpecificScreen`, `EventDetailsScreen`, `FaceoffRequests`, `ArcoinsMainScreen`, `BlockedUsers`, `SettingsHome`, `SettingsPersonalInfo`, `SettingsAuthentication`, `SettingsPassword`, `SettingsAccountStatus`, `SettingsPrivacy`, `SettingsManageAccount`, `SettingsNotifications`, `SettingsTheme`, `SettingsSupportAbout`, `SettingsSession`, `SettingsBlockedUsers`

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** constants for route names; stacks isolated per tab.

**Weaknesses:** App is 1 and also holds provider setup, push handling, pending-upload checks and deep-link logic, so it is the app's biggest single file. Several screens are registered in more than one stack.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-015: Poll for live counts instead of WebSockets](../../04-decisions/015-polling-over-websockets.md)

**Core systems**
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)

**Product**
- [User flows and design](../../09-product/user-flows-and-design.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../backend/authentication.md)
- [Mobile: native iOS project](native-ios.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](requests-layer.md)
- [Mobile: screens by feature group](screens.md)

<!-- related:end -->
