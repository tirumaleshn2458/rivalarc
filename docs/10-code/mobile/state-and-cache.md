# Mobile: state, query cache and push setup

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile: state, query cache and push setup
← [Mobile: screens by feature group](screens.md)  ·  [Mobile: utilities, hooks, camera and styles](utils-hooks-styles.md) →
<!-- nav:end -->

Where the app keeps data: TanStack Query for server data, two small Zustand stores for upload jobs and notifications, AsyncStorage for tokens and flags, a runtime cache reset and the OneSignal initialisation.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/react-onesignal-dark.svg">
  <img alt="Built with React Native, OneSignal" src="../../../assets/stacks/react-onesignal-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

`src/app` holds the shared setup, `src/cache` the endpoint and cache-reset helpers. Server data is cached by query key; local-only state lives in the stores.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/state-and-cache/fit-1-dark.svg">
  <img alt="Diagram: Screens → TanStack Query: queryClient → uploadJobsStore (Zustand) → notificationStore (Zustand)" src="../../../assets/pages/10-code/mobile/state-and-cache/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/state-and-cache/flow-dark.svg">
  <img alt="Step by step flow of Mobile: state, query cache and push setup" src="../../../assets/pages/10-code/mobile/state-and-cache/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | queryClient creates the shared `QueryClient` used by `QueryClientProvider`. |
| 2 | `uploadJobsStore` tracks in-flight face-off creation jobs (`checkForPendingUploads` runs from App at launch). |
| 3 | `notificationStore` holds the unread count shown on the tab badge. |
| 4 | oneSignal initialises OneSignal, requests permission, reads push-subscription state and links the signed-in user (`OneSignal.login` with an alias); App calls `OneSignal.logout` on sign-out. |
| 5 | `resetRuntimeCaches` clears the Query cache and the home-feed, stories-overview and tournament-moments caches; screens call it from sign-out, account-management and profile-auth code so the next account never sees the previous one's data. |
| 6 | main exports the API base `endpoint` that the request layer and the linking configuration use. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Screens, hooks and App.

**Talks to**

- The request layer, OneSignal and AsyncStorage.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **AsyncStorage** | On-device key-value storage | [Docs](https://react-native-async-storage.github.io/async-storage/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **TanStack Query** | Server-state cache | [Docs](https://tanstack.com/query/latest) |
| <img src="../../../assets/icons/onesignal.svg" width="18" height="18"> | **OneSignal SDK** | Push notifications | [Docs](https://documentation.onesignal.com/docs/react-native-sdk-setup) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Zustand** | State store | [Docs](https://zustand.docs.pmnd.rs/) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Server state and client state are separate**: Query owns anything fetched, stores own only upload and notification counters.
- **Reset on sign-out** closes a cross-account data leak.
- **Two stores only,** which keeps global state small.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Default OneSignal and cache behaviour is library-defined; no numeric limits are set in this code.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Push permission denied: the app still works; notifications appear in the in-app list (a separate notifications screen reads them from the backend).
- Stale cache: refetch on focus and manual refresh.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- The OneSignal application id is configuration and is not recorded here.
- Cached data is cleared on sign-out.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** small global state; reset path on sign-out.

**Weaknesses:** the API base URL helper lives in main, which hides an important setting in a cache module; rn blueprint 2025 is a notes file kept inside the source tree.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-015: Poll for live counts instead of WebSockets](../../04-decisions/015-polling-over-websockets.md)

**Core systems**
- [Caching and Redis](../../05-systems/caching.md)
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)

**Code reference**
- [Mobile: screens by feature group](screens.md)
- [Mobile: utilities, hooks, camera and styles](utils-hooks-styles.md)

<!-- related:end -->
