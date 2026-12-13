# Web: leaderboard data feed (JSON files)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Web: leaderboard data feed (JSON files)
← [TestOps: frontend and configuration](../testops/frontend-and-config.md)  ·  [Web: Instagram publish dashboard (ig-publish)](publish-page.md) →
<!-- nav:end -->

The contract between the weekly publish step and the rankings page: three JSON files in `data/`, their shapes, who writes them and who reads them.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/github-lambda-eventbridge-instagram-mongo-dark.svg">
  <img alt="Built with GitHub, AWS Lambda, EventBridge, Instagram, MongoDB" src="../../../assets/stacks/github-lambda-eventbridge-instagram-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

The tournament Lambda builds the weekly and overall leaderboards and pushes them to the site repository over the GitHub API; the static host serves them. See [scheduling and win check](../../05-systems/scheduling-and-win-check.md) and [tournament Lambda](../lambdas/tournament-handle.md).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/web/leaderboard-data-feed/fit-1-dark.svg">
  <img alt="Diagram: EventBridge Scheduler → tournament-handle: publish-leaderboard → MongoDB: results → Site repository" src="../../../assets/pages/10-code/web/leaderboard-data-feed/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/web/leaderboard-data-feed/flow-dark.svg">
  <img alt="Step by step flow of Web: leaderboard data feed (JSON files)" src="../../../assets/pages/10-code/web/leaderboard-data-feed/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | The scheduler invokes the tournament handler with the publish action. |
| 2 | The handler reads the ranked results, caps ranks at 500 and writes JSON documents. |
| 3 | It sends each file to the site repository with the GitHub contents API (15-second request timeout, one retry after 2 seconds). |
| 4 | The static host rebuilds from the commit; the pages fetch the new files. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The scheduled `publish-leaderboard` action.

**Talks to**

- The GitHub contents API (token read from Secrets Manager); the static host.

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Files, not an API.** Reads cost nothing and the page works even when the backend is down.
- **Commit history is the archive.** Each publish is a commit, so past weeks can be recovered.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

| Item | Value |
|---|---|
| Rank cap | 500 |
| GitHub request timeout | 15 s |
| Retry | one, after 2 s |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- GitHub request fails twice: the publish step reports failure and the old files stay live.
- Empty file: the page shows its empty state.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- The repository token is stored in a secrets store, never in code or in this documentation.
- Files contain only public leaderboard fields.

## Overall ranking entry

| Field | Type |
|---|---|
| `rank` | integer |
| `username` | string |
| `votes` | integer |
| `faceoffs` | integer |
| `winPct` | number |
| `instagramUrl` | string |
| `previousRank` | integer |
| `rankTrend` | string |
| `coverPicture` | string |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** simple contract; stale data is still valid data.

**Weaknesses:** the committed categories and weekly leaderboard are empty; the showcase file the page expects is not part of this folder; there is no schema file, so the shape lives only in code.

<!-- related:start -->
---
## Related documents

**Core systems**
- [Leaderboards](../../05-systems/leaderboard.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)
- [Tournaments](../../05-systems/tournaments.md)
- [Web properties](../../05-systems/web-and-marketing.md)

**Code reference**
- [Lambda: tournament handler (rounds, weekly cycles, leaderboard publish)](../lambdas/tournament-handle.md)
- [Map 4: integrations](../maps/4-integrations.md)
- [TestOps: frontend and configuration](../testops/frontend-and-config.md)
- [Web: Instagram publish dashboard (ig-publish)](publish-page.md)
- [Web: marketing home, rankings, showcase and legal pages](static-pages.md)

<!-- related:end -->
