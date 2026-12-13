# Core systems

<!-- nav:start -->
[Home](../../README.md) › 05 Core systems
<!-- nav:end -->

Each document covers one subsystem: purpose, data model, flow, failure modes and the decisions behind it.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-redis-react-lambda-github-dark.svg">
  <img alt="Built with Instagram, Redis, React Native, AWS Lambda, GitHub" src="../../assets/stacks/instagram-redis-react-lambda-github-light.svg" width="100%">
</picture>
</a>

## Competition engine

| System | What it covers |
|---|---|
| [Voting](voting.md) | Source-of-truth votes, toggle/switch semantics, reconcile, voting modes, percentage maths |
| [Submission cycles](submission-cycles.md) | Weekly windows, anchoring, blind matching, claims, carry-over |
| [Scheduling and win check](scheduling-and-win-check.md) | One-shot schedules, deciding results, ArcCoins, resumable notifications |
| [Tournaments](tournaments.md) | Multi-round brackets built on the face-off engine |
| [Leaderboard](leaderboard.md) | Computed snapshots, caching, GitHub and Instagram publishing |

## Media and safety

| System | What it covers |
|---|---|
| [Media pipeline](media-pipeline.md) | FFmpeg compression, thumbnails, the ~9,750-line Lambda |
| [Moderation](moderation.md) | NudeNet + OpenCV sampling, three-outcome verdicts |
| [Rendering pipeline](rendering-pipeline.md) | Headless Chromium and Pillow fallback for carousels and boards |

## Instagram and engagement

| System | What it covers |
|---|---|
| [DM entry intake](dm-entry-intake.md) | The conversation state machine that turns a DM into an entry |
| [Notifications](notifications.md) | Outbox, dedupe keys, push delivery, replay |
| [Caching](caching.md) | Redis sessions and blacklist, per-worker snapshot cache |

## Clients and tooling

| System | What it covers |
|---|---|
| [Mobile app](mobile-app.md) | React Native architecture, auth refresh, performance |
| [Web and marketing](web-and-marketing.md) | Submission wizard, share pages, handoff codes |
| [Admin tooling](admin-tooling.md) | Instagram publish dashboard, cycle admin routes, TestOps |
| [Analytics](analytics.md) | Request logs, crash reports and usage counters |

Cross-cutting: [security](../06-integrations-security/auth-security.md), [infrastructure](../07-infra-ops/infrastructure.md), [decisions](../04-decisions/README.md), [incidents](../08-incidents/README.md).
