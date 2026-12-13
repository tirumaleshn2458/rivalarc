# Mobile: native Android project

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile: native Android project
← [Mobile project: engineering tooling and generated audit documents](engineering-tooling-and-audits.md)  ·  [Mobile: native iOS project](native-ios.md) →
<!-- nav:end -->

The Android shell around the React Native app: Gradle configuration, the main activity and application classes, a small module that reads the Android app-set id, and the manifest permissions.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/react-android-onesignal-apple-dark.svg">
  <img alt="Built with React Native, Android, OneSignal, Apple" src="../../../assets/stacks/react-android-onesignal-apple-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Android builds the same JavaScript bundle as iOS; this folder holds only what must be native: Gradle files, the application and activity, and one custom native module.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/native-android/fit-1-dark.svg">
  <img alt="Diagram: React Native JS bundle (Hermes) → MainApplication → AppSetPackage + AppSetModule → deviceId: stable id" src="../../../assets/pages/10-code/mobile/native-android/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/native-android/flow-dark.svg">
  <img alt="Step by step flow of Mobile: native Android project" src="../../../assets/pages/10-code/mobile/native-android/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | MainApplication registers the packages, including `AppSetPackage`. |
| 2 | AppSetModule exposes the Android app-set id to JavaScript; deviceId uses it as the second choice after `ANDROID_ID` when building the SHA-256 device id, with a stored random id as the next fallback. |
| 3 | MainActivity hosts the React root. |
| 4 | Gradle builds a release bundle with Hermes (`hermes-android`). |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The React Native runtime and Gradle.

**Talks to**

- Google Play services (app-set id), Firebase configuration, OneSignal.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Hermes enabled** for startup time and memory.
- **One custom native module** keeps native code minimal.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

| Setting | Value |
|---|---|
| minSdk / compileSdk / targetSdk | 24 / 36 / 36 |
| Application id | `com.rivalarc` |
| Version code / name in the repository | 88 / 1.0 |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- App-set id unavailable: the JavaScript side falls back to a stored random id (or uses `ANDROID_ID`, which is tried first).

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Declared permissions: `INTERNET`, `CAMERA`, `RECORD_AUDIO`, `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_AUDIO`, `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE` and the advertising-id permission.
- The Firebase service file contains project identifiers and is not documented here.
- Signing keys are never in the repository.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** minimal native code; modern target SDK.

**Weaknesses:** the Firebase service file and a release output-metadata file are checked into the project folder; release signing is configured outside the repository.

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
- [Mobile project: engineering tooling and generated audit documents](engineering-tooling-and-audits.md)
- [Mobile: native iOS project](native-ios.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](requests-layer.md)

<!-- related:end -->
