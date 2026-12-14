<div align="center">

<img src="assets/logo.png" alt="RivalArc logo" width="88"/>

# RivalArc

### How a creator-competition platform was designed, built and run

**Creators go head to head. Fans decide who wins.**

Weekly cycles · direct challenges · events and tournaments · clans<br/>
Blind category matching · live fan voting across the app, the web and Instagram

**Don't worry, not a vibe-coded app** 😂

<br/>

<a href="docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/built-with-2-dark.svg">
  <img alt="Languages and technologies used: Python, JavaScript, TypeScript, HTML, CSS, Kotlin, Swift, Objective-C; React Native, FastAPI, MongoDB, Redis, AWS Lambda, EventBridge, S3, CloudFront, FFmpeg, OpenCV, NudeNet, Playwright, Instagram API, Meta Graph API, Facebook Login, Sign in with Google, OneSignal, Cloudflare, NGINX, Docker, App Store Connect, TestFlight, Google Play Console, Figma, GitHub, and more" src="assets/readme/built-with-2-light.svg" width="100%">
</picture>
</a>

<sub>Status: parked &nbsp;·&nbsp; Source code: not included in this repository ([why](docs/04-decisions/018-docs-not-code.md)) &nbsp;·&nbsp; Docs: CC BY 4.0</sub>

</div>

---

<div align="center">
<table>
<tr>
<td align="center" width="33%"><img src="assets/screenshots/mobile-feed.png" alt="Feed of live face-offs with a countdown and tap to vote" width="240"/><br/><b>Live feed</b><br/>A countdown on every face-off and one-tap voting</td>
<td align="center" width="33%"><img src="assets/screenshots/mobile-rankings.png" alt="Live rankings by vote share" width="240"/><br/><b>Live rankings</b><br/>Placement by vote share, updating as votes arrive</td>
<td align="center" width="33%"><img src="assets/screenshots/mobile-arccoins.png" alt="ArcCoins balance and claimable rewards" width="240"/><br/><b>ArcCoins</b><br/>Rewards for streaks, wins and tournaments</td>
</tr>
</table>
<sub>Screens from the app's public marketing material. Names, vote counts and balances are sample data.</sub>
</div>

## <img src="assets/icons/lightbulb.svg" width="22" height="22" align="top"> What this is

RivalArc let creators compete in head-to-head face-offs and win by public vote. People could enter a weekly cycle and be matched blind against someone in the same category, challenge a specific person or anyone who answered, or compete in events, tournaments and clans. It spans the iOS and Android apps, the API, the media and moderation pipeline on AWS, and an Instagram integration.

This repository documents **how it was engineered, and why**. It holds the reasoning, the diagrams and the failures. It does not include source code. For what the product does, start with the [feature list](docs/09-product/features.md).

## <img src="assets/icons/trophy.svg" width="22" height="22" align="top"> Ways to compete

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/modes-dark.svg">
  <img alt="Four ways to compete lead into the same face-off, fan vote and result: weekly cycle with blind matching, direct challenge, event and tournament rounds, and clan entry." src="assets/readme/modes-light.svg" width="100%">
</picture>

| Mode | How it works | Read |
|---|---|---|
| **Weekly cycle** | One entry per category per cycle, sent from the app, the web wizard (pick an Instagram post) or an Instagram DM. When the window closes, entries are paired blind within each category and media type. | [Submission cycles](docs/05-systems/submission-cycles.md) |
| **Direct challenge** | A user creates the face-off. In invite mode they name up to 20 opponents; an open challenge can be answered by anyone. Others join by accepting an invite or entering against a named opponent. | [Face-off creation](docs/10-code/routes/faceoff-upload-and-creation.md) |
| **Events and tournaments** | A host creates an event, optionally with a tournament: an entry window, then rounds of face-offs until a final. Hosts can add entries for people who consented; everyone else enters once. | [Tournaments](docs/05-systems/tournaments.md) |
| **Clans** | Groups of users who compete and rank together, with their own entries, banner and tournaments. | [Features](docs/09-product/features.md) |

In every mode, fans vote in the app, on a native Instagram poll, or both, and the result is decided by the same scheduled win check. The full list of features is in the [feature catalog](docs/09-product/features.md).

## <img src="assets/icons/map.svg" width="22" height="22" align="top"> Architecture

<a href="docs/01-architecture/system-architecture.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/architecture-dark.svg">
  <img alt="System architecture. Mobile app and web pages reach a FastAPI monolith through Cloudflare and nginx. The monolith uses MongoDB, Redis, S3 and EventBridge. Lambdas do scheduled and media work. Instagram sends webhooks and DMs into the API." src="assets/readme/architecture-light.svg" width="100%">
</picture>
</a>

One FastAPI service does the request work. Everything slow or time-based moves to Lambdas, so a media job or a result decision never blocks a request. Read more: [system architecture](docs/01-architecture/system-architecture.md) · [system design](docs/01-architecture/system-design.md) · [sequence diagrams](docs/01-architecture/sequence-diagrams.md).

## <img src="assets/icons/graduation-cap.svg" width="22" height="22" align="top"> Key engineering problems

| &nbsp;&nbsp;&nbsp; | The problem | How it was solved | Read |
|---|---|---|---|
| <img src="assets/icons/trophy.svg" width="20" height="20" align="top"> | Vote counting | One vote per voter per face-off, enforced by a unique index. Totals are derived from raw votes, never accumulated. The win check recounts from source. | [Voting](docs/05-systems/voting.md) · [ADR-006](docs/04-decisions/006-derived-vote-totals.md) |
| <img src="assets/icons/git-merge.svg" width="20" height="20" align="top"> | Blind matching | Entries grouped by category and media type, never paired with themselves, claimed in two phases, with stale-claim recovery. | [Submission cycles](docs/05-systems/submission-cycles.md) |
| <img src="assets/icons/clock.svg" width="20" height="20" align="top"> | Timed results | One-shot EventBridge schedules, upserted by name, with idempotent handlers. | [Scheduling](docs/05-systems/scheduling-and-win-check.md) |
| <img src="assets/icons/shield-check.svg" width="20" height="20" align="top"> | Moderation when the check fails | Three outcomes: safe, unsafe, could not evaluate. "Could not evaluate" never publishes. | [Moderation](docs/05-systems/moderation.md) · [ADR-011](docs/04-decisions/011-fail-closed-moderation.md) |
| <img src="assets/icons/send.svg" width="20" height="20" align="top"> | Instagram publishing | A leased, resumable state machine that recovers the media id and verifies the poll. | [ADR-016](docs/04-decisions/016-resumable-publish-state-machine.md) |
| <img src="assets/icons/message-square.svg" width="20" height="20" align="top"> | Entry by direct message | A webhook-driven conversation state machine that turns a DM into a validated entry. | [DM intake](docs/05-systems/dm-entry-intake.md) |
| <img src="assets/icons/key-round.svg" width="20" height="20" align="top"> | Session security | Short-lived access tokens, rotating refresh tokens with reuse detection, per-device sessions and a token blocklist. | [Auth and security](docs/06-integrations-security/auth-security.md) |
| <img src="assets/icons/triangle-alert.svg" width="20" height="20" align="top"> | Known limits | Known weaknesses and the incidents behind the lessons are documented. | [Incidents](docs/08-incidents/README.md) · [Open problems](docs/09-product/roadmap-and-open-problems.md) |

## <img src="assets/icons/clock.svg" width="22" height="22" align="top"> How the product evolved

<a href="docs/09-product/product-evolution.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/evolution-dark.svg">
  <img alt="Five versions: direct challenges, open platform, weekly cycles, Instagram-native, web-first test." src="assets/readme/evolution-light.svg" width="100%">
</picture>
</a>

Every version changed what was voted on and how entries arrived. None changed the core dependency: a contest needs creators and voters in the same place at the same time. The full story is in the [product evolution](docs/09-product/product-evolution.md) and the [post-mortem](docs/09-product/post-mortem.md).

## <img src="assets/icons/book-open.svg" width="22" height="22" align="top"> Where to start

| If you want to | Read, in this order |
|---|---|
| <img src="assets/icons/eye.svg" width="20" height="20" align="top"> **Get an overview in ten minutes** | [Engineering by the numbers](docs/00-overview/engineering-by-the-numbers.md) → the table above → [Post-mortem](docs/09-product/post-mortem.md) |
| <img src="assets/icons/smartphone.svg" width="20" height="20" align="top"> **See what it does** | [Features](docs/09-product/features.md) → [Product spec](docs/09-product/product-spec.md) → [User flows](docs/09-product/user-flows-and-design.md) |
| <img src="assets/icons/layers.svg" width="20" height="20" align="top"> **Understand the design** | [System architecture](docs/01-architecture/system-architecture.md) → [Core systems](docs/05-systems/README.md) → [Decisions](docs/04-decisions/README.md) |
| <img src="assets/icons/rocket.svg" width="20" height="20" align="top"> **Build something similar** | [Start here](docs/00-overview/start-here.md) → [Journeys](docs/01-architecture/sequence-diagrams.md) → [Incidents](docs/08-incidents/README.md) → [Engineering lessons](docs/09-product/engineering-lessons.md) |
| <img src="assets/icons/list-checks.svg" width="20" height="20" align="top"> **Look up a detail** | [Documentation map](MAP.md) → [API reference](docs/03-api/api-reference.md) → [Code reference](docs/10-code/README.md) → [Glossary](GLOSSARY.md) |

## <img src="assets/icons/layers.svg" width="22" height="22" align="top"> What is in the docs

<details open>
<summary><b>Section map</b></summary>

| Section | What you will find |
|---|---|
| <img src="assets/icons/lightbulb.svg" width="20" height="20" align="top"> [Overview](docs/00-overview/README.md) | Numbers and the tech stack, with reasons |
| <img src="assets/icons/map.svg" width="20" height="20" align="top"> [Architecture](docs/01-architecture/README.md) | The system, the design and the key sequences |
| <img src="assets/icons/database.svg" width="20" height="20" align="top"> [Data](docs/02-data/README.md) and <img src="assets/icons/list-checks.svg" width="20" height="20" align="top"> [API](docs/03-api/README.md) | The data model and every route group |
| <img src="assets/icons/scale.svg" width="20" height="20" align="top"> [Decisions](docs/04-decisions/README.md) | 18 decision records with the alternatives weighed |
| <img src="assets/icons/workflow.svg" width="20" height="20" align="top"> [Core systems](docs/05-systems/README.md) | Voting, cycles, scheduling, media, moderation and more, each with its flow |
| <img src="assets/icons/shield-check.svg" width="20" height="20" align="top"> [Integrations and security](docs/06-integrations-security/README.md) | Instagram, auth, abuse control, privacy |
| <img src="assets/icons/cloud.svg" width="20" height="20" align="top"> [Infrastructure and operations](docs/07-infra-ops/README.md) | Deployment, CI/CD, testing, observability, cost |
| <img src="assets/icons/triangle-alert.svg" width="20" height="20" align="top"> [Incidents](docs/08-incidents/README.md) | 10 write-ups: cause, fix and lesson |
| <img src="assets/icons/smartphone.svg" width="20" height="20" align="top"> [Product](docs/09-product/README.md) | Features, spec, evolution, lessons and open problems |
| <img src="assets/icons/flask-conical.svg" width="20" height="20" align="top"> [Code reference](docs/10-code/README.md) | Every part of the backend, Lambdas, app and web pages: what it does, how it flows, what it uses |

</details>

There is also an [interactive connection map](assets/connection-map/index.html) of how the documents and parts link. To serve it, turn on GitHub Pages for this repository.

## <img src="assets/icons/lock.svg" width="22" height="22" align="top"> Scope

**Covered:** the backend, the seven Lambdas, the mobile app, the web pages, TestOps and the deployment setup.
**Never included:** credentials and account identifiers. Source code is not part of this repository.

<div align="center">

---

Documentation by **Tirumalesh Nagothi**

<sub>Documentation licensed under [CC BY 4.0](LICENSE) · [Map](MAP.md) · [Style](STYLE.md) · Technology logos belong to their owners and appear only to show what was used.</sub>

</div>
