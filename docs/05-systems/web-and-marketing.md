# Web properties

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Web properties
← [Mobile app (iOS + Android)](mobile-app.md)  ·  [Admin tooling](admin-tooling.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-lambda-github-dark.svg">
  <img alt="Built with Instagram, AWS Lambda, GitHub" src="../../assets/stacks/instagram-lambda-github-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose

The web layer does three jobs the mobile app can't or shouldn't: **explain the product** (marketing and legal pages), **let creators submit from a browser** (the Instagram submission wizard), and **show public results** (rankings and top face-offs). It is deliberately **thin**: static pages that call the same API, with long-lived credentials never reaching the browser.

## Properties

| Property | What it is | Stack / hosting |
|---|---|---|
| **Marketing site** (`rivalarc.com`) | Home, About, Contact, Privacy Policy, Terms and Conditions, Community Guidelines | Static HTML/CSS/JS; copy and footer links driven by one content file so text changes need no code change |
| **Landing page** (`welcome.rivalarc.com`) | Pre-launch page pointing visitors to follow the host account | Static |
| **Submission wizard** | Five-step flow for entering the weekly cycle from a browser | Static page + backend OAuth web handoff |
| **Winners page** (rankings) | Weekly leaderboard and overall rankings | Static page reading JSON feeds |
| **Top face-offs page** (showcase) | Highlights of the best face-offs | Static page reading a JSON feed |
| **Instagram publish dashboard** | A signed-in page for pairing entries, scheduling and publishing leaderboard and face-off posts to Instagram | Static page; the Instagram token never reaches the browser |

## The submission wizard

The wizard lets a creator enter the current cycle without installing the app ([submission cycles](submission-cycles.md), [product flows](../09-product/user-flows-and-design.md)).

```mermaid
%%{init: {"theme":"neutral"}}%%
sequenceDiagram
  participant U as Creator (browser)
  participant W as Web page
  participant API as API
  participant IG as Instagram
  U->>W: Open wizard, choose category
  W->>API: Start Instagram login
  API->>IG: OAuth (Business Login)
  IG-->>API: Code
  API->>API: Complete OAuth server-side, store result under one-time code
  API-->>W: Redirect with the one-time handoff code only
  W->>API: Exchange handoff code (POST)
  API-->>W: Session for this creator
  W->>API: List my recent posts
  API-->>W: Media grid (step 3)
  U->>W: Pick a post, confirm
  W->>API: Create entry
  API-->>W: Entry status
```

Five steps are shown in a progress rail (category first, the media grid third). Details that matter:
- **Media filtering by category.** Only categories that accept the chosen media type are selectable ([submission cycles](submission-cycles.md)).
- **Rollout gate on the client.** A small configuration can switch a category off *locally* so it can be rolled out one at a time. It can only turn things **off**; the **backend's stored grant stays authoritative**, so editing the page can't unlock a category.
- **State survives the login redirect.** Because the user leaves for Instagram and comes back, the page keeps the in-progress choice in browser storage across the round trip.
- **Entry preview and status** come from the same API the app uses.

### Why a handoff code
A browser must not receive long-lived tokens in a redirect URL, since URLs end up in history, logs and referrers. The backend completes OAuth **server-side**, stores the result under a **one-time code that expires in 60 seconds and is read with an atomic get-and-delete**, and redirects with only that code. The page **exchanges it with a POST**; a second attempt finds nothing. This is the same mechanism described in [auth and security](../06-integrations-security/auth-security.md) and [ADR-007](../04-decisions/007-instagram-business-login-identity.md).

## Public results

The rankings and top-face-offs pages are **static**. They read JSON files (weekly leaderboard, overall rankings, categories, top face-offs) that the **tournament Lambda commits to the site repository** after each leaderboard run ([leaderboard](leaderboard.md)). Consequences:
- Results appear **without a web deploy** and without hitting the API or the database.
- The pages cost nothing to serve and survive API downtime.
- Publishing is **best-effort**: a failed push is recorded but never blocks the primary snapshot ([incident 009](../08-incidents/009-duplicate-leaderboard-snapshots.md)).
- The site repository doubles as an audit trail of past leaderboards.

## The Instagram publish dashboard

A signed-in page for the Instagram publishing system ([ADR-016](../04-decisions/016-resumable-publish-state-machine.md), [Meta integration](../06-integrations-security/meta-instagram-integration.md)). It schedules and triggers **leaderboard publishing** (weekly and overall), shows the next publish time and running status, and talks to the `/admin/ig/*` endpoints on the API. Any valid session may open it by policy; the Instagram account it manages is the one connected through Meta OAuth ([admin tooling](admin-tooling.md)). All Instagram calls happen **server-side**; the page holds only the user's session.

## Content and legal

Marketing copy, footer social links and legal text live in a content file the pages render, so the same wording is reused across pages. The Privacy Policy, Terms and Community Guidelines are static documents; the Meta-required public pages are served from the production domain ([privacy](../06-integrations-security/privacy-data-handling.md)).

## CORS and origins

The API allows the production web origins plus local development ports, matched explicitly, and allows credentials **only** for those. Wildcard credentials are never used ([auth and security](../06-integrations-security/auth-security.md)).

## Performance and operations

- Static hosting means no origin server to scale or patch for these pages.
- Each page is self-contained HTML with inline logic, which keeps hosting trivial but makes the shared behaviour (header, footer, fetch helpers) duplicated.
- Cache behaviour is controlled at the CDN; JSON feeds update on commit.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Known gaps

- Marketing and wizard pages share code by copy, not by a build step, so a fix must be applied in several places.
- No automated browser tests for the wizard (only static checks of its files; see [testing](../07-infra-ops/testing-strategy.md)).
- The client rollout gate is a convenience, not a security control; only the backend grant is.

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Failure modes and limits

| Situation | Behaviour |
|---|---|
| The events module is unavailable | Clients receive 503 with `Retry-After: 60` and no-store caching, so failures are not cached ([rate limiting](../06-integrations-security/rate-limiting-abuse.md)) |
| A login handoff code is reused or late | It is valid for about a minute and consumed once with an atomic get-and-delete ([caching](caching.md)) |
| The leaderboard GitHub push fails | The snapshot is already saved and the run reports the error ([leaderboard](leaderboard.md)) |
| A category isn't accepted for a media type | The submission wizard disables it, and the client gate can only turn categories off |

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [API reference](../03-api/api-reference.md)

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](../04-decisions/007-instagram-business-login-identity.md)
- [ADR-008: Creator accounts are permanently separate](../04-decisions/008-creator-accounts-separate.md)

**Core systems**
- [Instagram DM entry intake](dm-entry-intake.md)
- [Mobile app (iOS + Android)](mobile-app.md)
- [Weekly submission cycles and blind matching](submission-cycles.md)

**Integrations and security**
- [Auth and security model](../06-integrations-security/auth-security.md)
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Infrastructure and operations**
- [Deployment and rollback](../07-infra-ops/deployment.md)

**Product**
- [Features](../09-product/features.md)
- [Product spec](../09-product/product-spec.md)
- [User flows and design](../09-product/user-flows-and-design.md)

**Code reference**
- [Backend: cycle submission package (weekly entries)](../10-code/backend/cycle-submission-package.md)
- [Web: leaderboard data feed (JSON files)](../10-code/web/leaderboard-data-feed.md)
- [Web: Instagram publish dashboard (ig-publish)](../10-code/web/publish-page.md)
- [Web: marketing home, rankings, showcase and legal pages](../10-code/web/static-pages.md)
- [Web: Instagram submission wizard (ig-submit)](../10-code/web/submission-wizard.md)

<!-- related:end -->
