# User flows and design

<!-- nav:start -->
[Home](../../README.md) › [09 Product](README.md) › User flows and design
← [Roadmap and open problems](roadmap-and-open-problems.md)
<!-- nav:end -->

UI was designed in **Figma**, then built with an in-house component kit (`RivalarcUI`: alerts, sheets, buttons) on React Native.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Primary flows

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/09-product/user-flows-and-design/primaryf-1-dark.svg">
  <img alt="Diagram: Onboarding → Sign in → Regular account → Creator account" src="../../assets/pages/09-product/user-flows-and-design/primaryf-1-light.svg" width="100%">
</picture>

## Web submission wizard

Login with Instagram → list of the creator's recent posts → choose a category (only categories accepting that media type are enabled) → confirm → entry status page. One-time handoff codes keep tokens out of URLs ([web-and-marketing](../05-systems/web-and-marketing.md)).

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Design decisions

- **Instagram login from a regular session** triggers an explicit alert before continuing, because creator accounts are separate ([ADR-008](../04-decisions/008-creator-accounts-separate.md)).
- **Upload states are first-class:** processing, live, rejected (moderation) and failed (retryable) each have distinct UI copy.
- **Instagram-voted face-offs** show a "Vote on Instagram" call to action instead of vote buttons.

## Assets

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Flow details (as implemented)

### Sign-up (regular account)
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/09-product/user-flows-and-design/flowdeta-1-dark.svg">
  <img alt="Diagram: Start: signup id created → Date of birth: 13+ check → Email: unique check, code emailed → Verify code" src="../../assets/pages/09-product/user-flows-and-design/flowdeta-1-light.svg" width="100%">
</picture>
- The server holds the progress, so the app can't skip a step; a lapsed session shows "restart registration".
- Each step returns a specific, human message (invalid date, under age, email exists, wrong code, username taken).
- Username suggestions are offered when a name is taken, up to three available alternatives ([auth](../06-integrations-security/auth-security.md)).

### Uploading and creating a face-off
| User action | System state | What the user sees |
|---|---|---|
| Pick media | Validated against size, duration and creation access | Immediate error if it can't be used |
| Upload in background | Direct to storage | Progress, app can be backgrounded |
| Submit | Job created, processing starts | "Processing" |
| Success | Face-off live | Opens the face-off |
| Unsafe | Quarantined, reviewable | "Rejected" with a clear reason |
| Fault | Retryable failure | "Try again", never an accusation |
The three failure copies are different on purpose ([moderation](../05-systems/moderation.md), [media pipeline](../05-systems/media-pipeline.md)).

### Voting
Tap an entry to vote, tap the same entry to **withdraw**, tap the other to **switch**. The totals and percentages update from the server's recount, so the screen can't show a number the database disagrees with. Percentages are rounded so they always add to 100 ([voting](../05-systems/voting.md)). On an Instagram-voted face-off the vote buttons are replaced by a prompt to vote on the post.

### Notifications
Results, votes on your entry, follows and content decisions arrive in-app and, if allowed, as push. The user's push preference is checked again at delivery time, and expired notifications disappear on their own ([notifications](../05-systems/notifications.md)).

### Leaderboards
Weekly (last seven days), overall (ranked, up and down arrows from the previous snapshot) and categories. The lists are served from a stored snapshot, so everyone sees the same board until the next publish ([leaderboard](../05-systems/leaderboard.md)).

### Account controls
Deactivate (reversible) or delete (grace period, then irreversible). While in an ongoing tournament the app explains why neither is possible yet ([privacy](../06-integrations-security/privacy-data-handling.md)).

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Design principles seen across the flows

1. **State is explicit and recoverable.** Every long operation has a visible state and a retry.
2. **Errors say what the user can do**, not what broke.
3. **The server is the source of truth**, so the client re-renders from its answer.
4. **Dangerous actions explain themselves** (creator login from a regular session, deletion during a tournament).

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-008: Creator accounts are permanently separate](../04-decisions/008-creator-accounts-separate.md)

**Core systems**
- [Instagram DM entry intake](../05-systems/dm-entry-intake.md)
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)
- [Web properties](../05-systems/web-and-marketing.md)

**Incidents**
- [004: ~750 ms UI freeze opening the face-off viewer](../08-incidents/004-faceoff-viewer-freeze.md)

**Product**
- [Features](features.md)
- [Product evolution](product-evolution.md)
- [Product spec](product-spec.md)

**Code reference**
- [Mobile: RivalarcUI component kit and design system](../10-code/mobile/component-kit.md)
- [Mobile: navigation, routes and deep links](../10-code/mobile/navigation.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)
- [Mobile: utilities, hooks, camera and styles](../10-code/mobile/utils-hooks-styles.md)

<!-- related:end -->
