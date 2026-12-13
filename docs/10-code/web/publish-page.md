# Web: Instagram publish dashboard (ig-publish)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Web: Instagram publish dashboard (ig-publish)
← [Web: leaderboard data feed (JSON files)](leaderboard-data-feed.md)  ·  [Web: marketing home, rankings, showcase and legal pages](static-pages.md) →
<!-- nav:end -->

A dashboard for the Instagram publishing system: connected accounts, entries, face-off pairing, results, leaderboards, account health, alerts, settings and an activity log. It is one HTML file with a tabbed single-page layout driven by the URL hash.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

This page is the web client for the [Instagram publish package](../backend/instagram-publish.md). It calls the `/admin/ig/*` routes. It is meant for the person who owns the connected Instagram account (and the developer), not for the general public.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/web/publish-page/fit-1-dark.svg">
  <img alt="Diagram: Operator → Sign in: Facebook publish login → Exchange for tokens → Tabs via URL hash" src="../../../assets/pages/10-code/web/publish-page/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/web/publish-page/flow-dark.svg">
  <img alt="Step by step flow of Web: Instagram publish dashboard (ig-publish)" src="../../../assets/pages/10-code/web/publish-page/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | On load the page checks for a provider error or a handoff code in the URL and exchanges the code for tokens. |
| 2 | Without a token the page shows a sign-in view; otherwise it loads the accounts and selects one. |
| 3 | The hash picks the tab. Each tab renders from API data: entries (with private media previews fetched with the bearer token), face-off slots A and B, queued results, weekly and overall leaderboard publish actions and schedule, account health and DM login, alerts, settings and the activity log. |
| 4 | A 401 sends the operator back to sign-in; a 403 shows a message that the account lacks Instagram access. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Any signed-in RivalArc user who connects an Instagram account; in practice the operator.

**Talks to**

- `/admin/ig/*` backend routes with a bearer token.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Hash routing** keeps the page one file and allows direct links to a tab.
- **Private media through fetch.** Previews are fetched with the Authorization header and shown as local blobs, so media URLs are never public.
- **Backend authority.** Every action is a backend call; the page holds no business rules.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Rate and lane limits are enforced by the backend ([Instagram publish package](../backend/instagram-publish.md)); the page adds none.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- 401: session cleared and sign-in shown.
- 403: access message.
- Network error: a retry button on the empty state.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- The routes require a valid bearer session; the backend does not check an admin flag for them (a deliberate policy noted in code), and the connected Instagram account, authorised through Meta OAuth, bounds what the dashboard can manage. The page is only a client.
- Tokens in local storage are readable by scripts on the page.
- The page loads no third-party scripts besides fonts.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** complete operator view of a complex pipeline in one file; clean error mapping for 401 and 403.

**Weaknesses:** lines of dense inline script; the session (access and refresh tokens) is kept in local storage; there is no automated test for the page.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](../../04-decisions/007-instagram-business-login-identity.md)

**Core systems**
- [Web properties](../../05-systems/web-and-marketing.md)

**Integrations and security**
- [Meta / Instagram integration guide](../../06-integrations-security/meta-instagram-integration.md)

**Code reference**
- [Backend: Instagram publishing and DM entry intake](../backend/instagram-publish.md)
- [Web: leaderboard data feed (JSON files)](leaderboard-data-feed.md)
- [Web: marketing home, rankings, showcase and legal pages](static-pages.md)

<!-- related:end -->
