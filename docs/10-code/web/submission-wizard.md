# Web: Instagram submission wizard (ig-submit)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Web: Instagram submission wizard (ig-submit)
← [Web: marketing home, rankings, showcase and legal pages](static-pages.md)
<!-- nav:end -->

A five-step browser wizard where a creator signs in with Instagram, picks a post and enters it in the weekly cycle: category, connect, media, review and confirmation. It is a single HTML file plus a 9-line rollout switch.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/instagram-lambda-dark.svg">
  <img alt="Built with Instagram, AWS Lambda" src="../../../assets/stacks/instagram-lambda-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

The wizard is the web front end of the [cycle submission package](../backend/cycle-submission-package.md). It talks to the backend on `app.rivalarc.com`; Instagram sign-in is handled by the backend ([authentication](../backend/authentication.md)).

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  participant C as Creator browser
  participant W as ig-submit page
  participant B as Backend
  participant I as Instagram
  C->>W: open, pick category
  W->>B: GET categories
  W->>B: GET /auth/instagram/web/start?return_to=...
  B->>I: OAuth redirect
  I-->>B: code
  B-->>W: redirect with one-time handoff code
  W->>B: exchange handoff, store tokens
  W->>B: GET instagram media (cursor)
  C->>W: choose post, caption, consent
  W->>B: POST entries
  B-->>W: entry accepted, countdown to close
```

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/web/submission-wizard/flow-dark.svg">
  <img alt="Step by step flow of Web: Instagram submission wizard (ig-submit)" src="../../../assets/pages/10-code/web/submission-wizard/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | **Step 1, category.** The page loads the open categories and shows a countdown to the entry deadline. cycle category access can switch a category off locally (it defaults to one open category); the backend grant stays authoritative. |
| 2 | **Step 2, connect.** The chosen category is saved in session and local storage, because the OAuth redirect leaves the page. The creator is sent to the backend OAuth start route with a `return_to` address. |
| 3 | **Return.** The page reads a one-time handoff code (or an error such as `access_denied`) from the URL and exchanges it for tokens. Tokens are kept in local storage only if the creator ticked "remember this browser". |
| 4 | **Step 3, media.** The page loads the creator's Instagram posts with cursor paging ("Load more") and a full-screen preview. |
| 5 | **Step 4, review.** The creator edits the caption and ticks the consent box; the submit button stays disabled until both are valid. |
| 6 | **Step 5, confirm.** The backend response confirms the entry; matching happens later in the cycle. |
| 7 | A sign-out button clears both storages. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Creators following a link from social posts or the app.

**Talks to**

- Backend routes for categories, Instagram media and entries (on the wire these paths contain the word for a weekly submission cycle), and the Instagram OAuth start route.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Handoff code instead of tokens in the URL.** The redirect carries a short-lived code that is exchanged by request, so tokens never appear in a URL.
- **Category survives the redirect** through local storage with a timestamp.
- **Backend is the authority.** The local category switch can only hide an option, never grant one.
- **Accessible regions.** Live regions announce errors and the countdown; reduced-motion is respected.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Entry rules (one entry per category per session, caption cut to 500 characters, window set by the tournament Lambda) are enforced by the backend; see [cycle submission package](../backend/cycle-submission-package.md).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- OAuth denied or failed: the wizard returns to the connect step with a message.
- Entry window closed or category already entered: the backend answers with an error that the review step shows.
- Browser storage blocked: the code wraps storage calls in try/catch and falls back to in-memory state.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Only the Instagram permissions requested by the backend are used ([ADR-009](../../04-decisions/009-minimal-instagram-scopes.md)).
- The consent box is required before any entry is sent.
- Tokens in local storage are readable by any script on the page; the page loads no third-party scripts besides fonts.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** the redirect problem is handled explicitly; small and dependency-free.

**Weaknesses:** all logic is inline in one 1,610-line HTML file; the tokens are held in browser storage when remember is on; the rollout switch file still carries the old internal name for the cycle feature.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](../../04-decisions/007-instagram-business-login-identity.md)
- [ADR-009: Request only the scopes you can justify](../../04-decisions/009-minimal-instagram-scopes.md)

**Core systems**
- [Weekly submission cycles and blind matching](../../05-systems/submission-cycles.md)
- [Web properties](../../05-systems/web-and-marketing.md)

**Integrations and security**
- [Meta / Instagram integration guide](../../06-integrations-security/meta-instagram-integration.md)

**Code reference**
- [Backend: authentication, sessions and tokens](../backend/authentication.md)
- [Backend: cycle submission package (weekly entries)](../backend/cycle-submission-package.md)
- [Web: marketing home, rankings, showcase and legal pages](static-pages.md)

<!-- related:end -->
