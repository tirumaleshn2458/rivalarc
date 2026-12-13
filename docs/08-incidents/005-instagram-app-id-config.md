# 005: Wrong-length Instagram app id broke OAuth

<!-- nav:start -->
[Home](../../README.md) › [08 Incidents](README.md) › 005: Wrong-length Instagram app id broke OAuth
← [004: ~750 ms UI freeze opening the face-off viewer](004-faceoff-viewer-freeze.md)  ·  [006: Undecodable videos passed moderation (fail-open)](006-moderation-fail-open.md) →
<!-- nav:end -->

| | |
|---|---|
| **Category** | Configuration · integrations |
| **Severity** | High while it lasted: creators could not log in |
| **Area** | Instagram Business Login |
| **Status** | Fixed; validation added |

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Cause and fix**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/08-incidents/005-instagram-app-id-config/ataglanc-1-dark.svg">
  <img alt="Diagram: Environment change → App id wrong length → Meta rejects login with unhelpful error → Fix: validate config at s" src="../../assets/pages/08-incidents/005-instagram-app-id-config/ataglanc-1-light.svg" width="100%">
</picture>

## Summary

Instagram login failed on Meta's side with an error that said nothing useful about the cause. The backend logs showed a normal redirect being issued. The underlying problem was a configuration value, the Instagram app id, with the wrong length after an environment change.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was painful

- The failure happened **at Meta**, after the redirect, so the backend never saw an error.
- The app id looked plausible to the eye. Only a digit-count check revealed it.
- The project has two Meta auth paths and several environments, so "which value is wrong where?" was a real question ([ADR-010](../04-decisions/010-two-meta-auth-paths.md)).

## Impact

Instagram login failed for users until the configuration value was corrected.

## Symptoms

- Meta returned an error that named no specific cause.
- Backend logs showed a normal redirect being issued.
- Nothing in the application code had changed.

## Root cause

An environment change left the Instagram app id with the wrong length, and the application accepted it without validation. The failure then appeared only at Meta's side, far from where the value was set.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it was hard to find

Meta's error named no cause, the application's own logs looked healthy, and the faulty value was configuration, not code, so code review could not find it.

## Fix

1. **Validate configuration at startup** and refuse to run with malformed values for integration settings.
2. Added **Instagram environment diagnostics** to logs: for each setting, whether it is present and whether its *shape* is valid (length, character set), never the value itself.
3. `deploy check` and a configuration-layout test suite run before a deploy so a wrong value is caught on the way out, not by a user on the way in.

## Prevention

- Fail fast on bad configuration, with an error that names the setting.
- Never log secret values, but do log *validity*.
- Keep one documented source of truth for each environment's expected settings.

## <img src="../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Takeaway

Integration failures at someone else's boundary are cheap to prevent and expensive to diagnose. Validate your side before you hand off.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-009: Request only the scopes you can justify](../04-decisions/009-minimal-instagram-scopes.md)
- [ADR-010: A separate Facebook Login path for publishing with polls](../04-decisions/010-two-meta-auth-paths.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Infrastructure and operations**
- [CI/CD](../07-infra-ops/ci-cd.md)
- [Deployment and rollback](../07-infra-ops/deployment.md)
- [Testing strategy](../07-infra-ops/testing-strategy.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../10-code/backend/authentication.md)
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)

<!-- related:end -->
