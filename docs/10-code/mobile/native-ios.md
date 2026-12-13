# Mobile: native iOS project

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile: native iOS project
← [Mobile: native Android project](native-android.md)  ·  [Mobile: navigation, routes and deep links](navigation.md) →
<!-- nav:end -->

The Xcode project around the React Native app: app delegate, Info with permission texts and URL scheme, assets, a OneSignal notification service extension and Firebase configuration.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/react-apple-onesignal-google-android-dark.svg">
  <img alt="Built with React Native, Apple, OneSignal, Google, Android" src="../../../assets/stacks/react-apple-onesignal-google-android-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

iOS builds the same JavaScript bundle as Android. This folder holds the Xcode project, app delegate, notification extension and plist configuration.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/native-ios/fit-1-dark.svg">
  <img alt="Diagram: React Native JS bundle (Hermes) → AppDelegate → URL scheme rivalarc:// → OneSignalNotificationServiceExtension" src="../../../assets/pages/10-code/mobile/native-ios/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/native-ios/flow-dark.svg">
  <img alt="Step by step flow of Mobile: native iOS project" src="../../../assets/pages/10-code/mobile/native-ios/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | `AppDelegate` starts the React Native runtime and passes URL opens to React Native linking. |
| 2 | The `rivalarc` URL scheme is registered in Info for deep links. |
| 3 | The notification service extension handles rich notification content. |
| 4 | Permission prompts use the usage strings declared in Info. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- iOS launches, URL scheme opens, push delivery.

**Talks to**

- OneSignal, Firebase, Apple sign-in and Google sign-in SDKs.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Extension for rich push** keeps media attachments out of the main app.
- **Both a Swift and an Objective-C app delegate file exist;** only one is built.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Not applicable (no numeric limits).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Permission denied: features that need it (camera, photos) show a prompt to open settings.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- ATS allows arbitrary loads (see above); the API itself is served over HTTPS.
- The Firebase plist contains project identifiers and is not documented here.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** standard structure; permission texts present for every capability used.

**Weaknesses:** Info enables arbitrary loads in App Transport Security and local networking, which is broader than production needs and should be limited to the development configuration. A user-specific Xcode scheme file is checked in.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-015: Poll for live counts instead of WebSockets](../../04-decisions/015-polling-over-websockets.md)

**Core systems**
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)

**Integrations and security**
- [Privacy and data handling](../../06-integrations-security/privacy-data-handling.md)

**Code reference**
- [Mobile: native Android project](native-android.md)
- [Mobile: navigation, routes and deep links](navigation.md)

<!-- related:end -->
