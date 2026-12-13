# TestOps: frontend and configuration

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › TestOps: frontend and configuration
← [TestOps: backend (internal admin API)](backend.md)  ·  [Web: leaderboard data feed (JSON files)](../web/leaderboard-data-feed.md) →
<!-- nav:end -->

The React and Vite single-page dashboard for TestOps and the configuration files that drive both halves.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

The frontend is the operator interface of [TestOps backend](backend.md). It stores no secrets and reads its API address from a runtime JSON file at load time.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/testops/frontend-and-config/fit-1-dark.svg">
  <img alt="Diagram: Testops frontend config → App → Api: fetch with credentials → TestOps backend" src="../../../assets/pages/10-code/testops/frontend-and-config/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/testops/frontend-and-config/flow-dark.svg">
  <img alt="Step by step flow of TestOps: frontend and configuration" src="../../../assets/pages/10-code/testops/frontend-and-config/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | api loads testops.frontend.config (no cache) for the API base URL, falling back to a Vite environment variable and then a local address. |
| 2 | Every call uses `fetch` with `credentials: include` so the session cookie is sent. |
| 3 | App holds the whole dashboard state: login form, environment list and selection, user creation, face-off and tournament actions with their results. |
| 4 | Two config files are copied from sample files and edited: the backend config (admin account, secrets, per-environment API address, database and storage names) and the small frontend config. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The developer's browser.

**Talks to**

- The TestOps backend only.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **@vitejs/plugin-react** | Package | [Docs](https://www.npmjs.com/package/@vitejs/plugin-react) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React** | UI library | [Docs](https://react.dev/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React DOM** | Web rendering | [Docs](https://react.dev/reference/react-dom) |
| <img src="../../../assets/icons/javascript.svg" width="18" height="18"> | **Vite** | Web build tool | [Docs](https://vite.dev/) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Runtime config** lets the same build point at different backends.
- **One component** keeps the tool small; it is not a product surface.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Not applicable (no numeric limits).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Backend unreachable: the page shows the error message and stays on login.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- No secrets in the frontend.
- The real config file holds credentials and is kept out of the public repository.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** tiny and dependency-light.

**Weaknesses:** a single 836-line component; no tests; the checked-in config file is a working copy, so real values must not be committed (the sample files are the committed form).

<!-- related:start -->
---
## Related documents

**Infrastructure and operations**
- [Testing strategy](../../07-infra-ops/testing-strategy.md)

**Code reference**
- [TestOps: backend (internal admin API)](backend.md)
- [Web: leaderboard data feed (JSON files)](../web/leaderboard-data-feed.md)

<!-- related:end -->
