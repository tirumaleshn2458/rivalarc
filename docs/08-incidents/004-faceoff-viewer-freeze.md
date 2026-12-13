# 004: ~750 ms UI freeze opening the face-off viewer

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 004: ~750 ms UI freeze opening the face-off viewer
← [003: Duplicate votes under concurrent requests](003-duplicate-vote-race.md)  ·  [005: Wrong-length Instagram app id broke OAuth](005-instagram-app-id-config.md) →
<!-- nav:end -->

| | |
|---|---|
| **Category** | Mobile performance |
| **Severity** | Medium: the core screen felt broken |
| **Area** | React Native app |
| **Status** | Fixed |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Cause and fix**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/004-faceoff-viewer-freeze/ataglanc-1-dark.svg">
  <img alt="Diagram: Tap face-off → Mount players, controls, comments during transition → JS thread blocked, frame dropped → Fix: r" src="../../assets/pages/08-incidents/004-faceoff-viewer-freeze/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

Tapping a face-off froze the UI for roughly three-quarters of a second on mid-range Android devices before the screen appeared. On a flagship phone it looked like a small hitch; on the devices many users actually own, it looked like a crash.

## Impact

Opening a face-off, the app's core screen, felt broken on mid-range Android phones, which are a large share of real devices.

## Symptoms

- A pause of about three-quarters of a second after tapping a face-off.
- A stalled transition animation and dropped touches.

## Root cause

The viewer mounted everything synchronously during the navigation transition: both video players, the vote controls, the comments sheet and supporting state. On React Native the JS thread had to build and lay out all of it before the transition could paint, so the animation stalled and touches were dropped.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it was measured

By timing from press to first painted frame on a low-end device rather than a simulator. The simulator number was fine, which is why this existed at all.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

Nothing failed outright. The delay was small on a flagship phone and large on mid-range Android devices, so it looked like a minor hitch unless tested on the slower hardware many users own.

## Fix

- **Lazy mount**: render the lightweight shell first, and mount the heavy children (players, comments sheet) after the transition completes.
- **Defer off-screen players** until they are about to be visible.
- Keep the first frame cheap and let content fill in.

## Prevention

- A per-screen "first frame" budget, measured on a real low-end Android device.
- Rule of thumb adopted: nothing heavier than a skeleton in the render path of a navigation transition.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

Performance bugs hide in your fastest device. Measure on your slowest.

<!-- related:start -->
---
## Related documents

**Core systems**
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)

**Infrastructure and operations**
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)
- [User flows and design](../09-product/user-flows-and-design.md)

**Code reference**
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../10-code/backend/core-faceoffs-interactions-stories.md)

<!-- related:end -->
