# Web: marketing home, rankings, showcase and legal pages

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Web: marketing home, rankings, showcase and legal pages
← [Web: Instagram publish dashboard (ig-publish)](publish-page.md)  ·  [Web: Instagram submission wizard (ig-submit)](submission-wizard.md) →
<!-- nav:end -->

The public static site: a home page with store links, a rankings page, a showcase page and four legal or info pages (about, contact, privacy policy, terms and conditions, community guidelines). No framework and no build step: each page is a single HTML file with inline CSS and script.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-instagram-apple-android-dark.svg">
  <img alt="Built with AWS Lambda, Instagram, Apple, Android" src="../../../assets/stacks/lambda-instagram-apple-android-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

These pages are served as static files. The rankings and showcase pages read JSON files from the `data/` folder; the other pages are text. The dynamic pages ([submission wizard](submission-wizard.md), [publish page](publish-page.md)) share the same visual style and call the backend.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/web/static-pages/fit-1-dark.svg">
  <img alt="Diagram: Visitor → Home page: home + store links → rankings/: weekly + overall tabs → showcase/: top face-offs by categ" src="../../../assets/pages/10-code/web/static-pages/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/web/static-pages/flow-dark.svg">
  <img alt="Step by step flow of Web: marketing home, rankings, showcase and legal pages" src="../../../assets/pages/10-code/web/static-pages/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | The home page presents the product, links to the iOS and Android store listings and to the social profiles. |
| 2 | `rankings/` fetches weekly leaderboard and overall rankings, renders a weekly list with category filters and paging, and an overall ranking table. |
| 3 | `showcase/` fetches top faceoffs and renders face-offs with category filter buttons. |
| 4 | The legal pages are static text pages with the same header and footer. |
| 5 | The data files are produced by the weekly publish step in the [tournament Lambda](../lambdas/tournament-handle.md) and committed to the site repository ([leaderboard data feed](leaderboard-data-feed.md)). |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Browsers; links from social profiles and the apps.
- The [tournament Lambda](../lambdas/tournament-handle.md), which writes the data files.

**Talks to**

- Google Fonts, social profile links, App Store and Google Play links.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **No build step.** Each page is self-contained, so a change is one file and hosting is any static host.
- **Data as files.** Rankings are read from committed JSON, so the page needs no API and cannot be overloaded by traffic.
- **Shared look.** The same CSS variables, fonts and footer are repeated in each file.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Not applicable (no numeric limits beyond list paging in the rankings script).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- A data file is missing or empty: the page shows its empty state instead of an error screen.
- A visitor with scripts disabled sees the page frame only.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- No cookies and no sign-in on these pages.
- The overall ranking file lists public usernames and Instagram profile links; it is generated from public leaderboard data.
- Fonts load from Google Fonts, which is a third-party request on each visit.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** zero runtime dependencies; fast and cheap to host.

**Weaknesses:**
- The showcase page requests top faceoffs, which is not in the repository's `data/` folder, so that page has nothing to show until the file is published.
- categories and weekly leaderboard are empty lists in the committed copy.
- The four info pages are 154-line copies of one template, so text changes are repeated by hand.
- CSS is copied into every page.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-015: Poll for live counts instead of WebSockets](../../04-decisions/015-polling-over-websockets.md)

**Core systems**
- [Web properties](../../05-systems/web-and-marketing.md)

**Integrations and security**
- [Privacy and data handling](../../06-integrations-security/privacy-data-handling.md)

**Code reference**
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../lambdas/tournament-handle.md)
- [Web: leaderboard data feed (JSON files)](leaderboard-data-feed.md)
- [Web: Instagram publish dashboard (ig-publish)](publish-page.md)
- [Web: Instagram submission wizard (ig-submit)](submission-wizard.md)

<!-- related:end -->
