# Mobile: RivalarcUI component kit and design system

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile: RivalarcUI component kit and design system
← [Mobile: build configuration, scripts, patches and tests](build-release-tests.md)  ·  [Mobile project: engineering tooling and generated audit documents](engineering-tooling-and-audits.md) →
<!-- nav:end -->

The app's own UI kit under `src/RivalarcUI`: base components (`RView`, `RText`, `RButton`, `RScreen`, lists, sheets), a design-system folder (colours, typography, spacing, gradients), loaders, skeletons and feature components for faceoffs, profile, search, stories, camera, share and settings.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Screens compose these components rather than raw React Native views, so look and behaviour change in one place.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/component-kit/fit-1-dark.svg">
  <img alt="Diagram: designSystem: colors, typography, spacing, gradients → Components: RView, RText, RButton, RScreen, lists, shee" src="../../../assets/pages/10-code/mobile/component-kit/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/component-kit/flow-dark.svg">
  <img alt="Step by step flow of Mobile: RivalarcUI component kit and design system" src="../../../assets/pages/10-code/mobile/component-kit/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | The theme provider supplies colours and the mode (light or dark) through `useTheme`. |
| 2 | Base components read tokens from `designSystem`. |
| 3 | Feature components assemble base components for one product area, for example a face-off card or a profile header. |
| 4 | Skeleton components show placeholders while queries load. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Every screen group ([screens](screens.md)).

**Talks to**

- FlashList, fast-image, Lottie, SVG, gradients, bottom sheets and the theme provider.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Bottom Sheet** | Bottom sheets | [Docs](https://gorhom.dev/react-native-bottom-sheet/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **@react-native-camera-roll/camera-roll** | Package | [Docs](https://www.npmjs.com/package/@react-native-camera-roll/camera-roll) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **@react-native-clipboard/clipboard** | Package | [Docs](https://www.npmjs.com/package/@react-native-clipboard/clipboard) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Navigation** | Screen navigation | [Docs](https://reactnavigation.org/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **FlashList** | Fast lists | [Docs](https://shopify.github.io/flash-list/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **@swan-io/react-native-browser** | Package | [Docs](https://www.npmjs.com/package/@swan-io/react-native-browser) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React** | UI library | [Docs](https://react.dev/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-fancy-qrcode** | Package | [Docs](https://www.npmjs.com/package/react-fancy-qrcode) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Native** | Cross-platform mobile UI | [Docs](https://reactnative.dev/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-fs** | Package | [Docs](https://www.npmjs.com/package/react-native-fs) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Gesture Handler** | Touch gestures | [Docs](https://docs.swmansion.com/react-native-gesture-handler/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-keyboard-aware-scroll-view** | Package | [Docs](https://www.npmjs.com/package/react-native-keyboard-aware-scroll-view) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-linear-gradient** | Package | [Docs](https://www.npmjs.com/package/react-native-linear-gradient) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-progress** | Package | [Docs](https://www.npmjs.com/package/react-native-progress) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **Reanimated** | Animations | [Docs](https://docs.swmansion.com/react-native-reanimated/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-reanimated-skeleton** | Package | [Docs](https://www.npmjs.com/package/react-native-reanimated-skeleton) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-safe-area-context** | Package | [Docs](https://www.npmjs.com/package/react-native-safe-area-context) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-share** | Package | [Docs](https://www.npmjs.com/package/react-native-share) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-svg** | Package | [Docs](https://www.npmjs.com/package/react-native-svg) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-switch** | Package | [Docs](https://www.npmjs.com/package/react-native-switch) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-video** | Video playback | [Docs](https://github.com/TheWidlarzGroup/react-native-video) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-view-shot** | Package | [Docs](https://www.npmjs.com/package/react-native-view-shot) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **tinycolor2** | Package | [Docs](https://pypi.org/project/tinycolor2/) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Own kit, not a third-party UI library.** Names are prefixed `R` so they are easy to find.
- **Design tokens in code** (colors, typography, spacing radius borders, component rules).
- **Skeletons per area** make loading states consistent.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Not applicable (no numeric limits).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Missing token: falls back to the default theme value.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Presentation only; no network access or secrets in this layer.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** consistent look; one place to change tokens.

**Weaknesses:** files plus 34 asset files, and the feature layer overlaps with `src/screens` in places; some components are very large and style-heavy.

<!-- related:start -->
---
## Related documents

**Core systems**
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)

**Product**
- [User flows and design](../../09-product/user-flows-and-design.md)

**Code reference**
- [Mobile: build configuration, scripts, patches and tests](build-release-tests.md)
- [Mobile project: engineering tooling and generated audit documents](engineering-tooling-and-audits.md)
- [Mobile: screens by feature group](screens.md)

<!-- related:end -->
