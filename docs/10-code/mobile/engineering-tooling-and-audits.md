# Mobile project: engineering tooling and generated audit documents

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Mobile project: engineering tooling and generated audit documents
← [Mobile: RivalarcUI component kit and design system](component-kit.md)  ·  [Mobile: native Android project](native-android.md) →
<!-- nav:end -->

The app repository also carries Python tooling and generated documents from earlier engineering reviews: a Mongo schema extractor, a launch-readiness runner, a clean-up documentation generator and the markdown they produced.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-mongo-python-instagram-jest-dark.svg">
  <img alt="Built with AWS Lambda, MongoDB, Python, Instagram, Jest" src="../../../assets/stacks/lambda-mongo-python-instagram-jest-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

These files are not part of the shipped app. They are engineering aids: they scan the three code bases (app, backend, Lambdas) and write reports. They explain how the database map, the API inventory and the clean-up lists were built.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/engineering-tooling-and-audits/fit-1-dark.svg">
  <img alt="Diagram: App + backend + Lambdas source → Mongo schema extract → Run launch readiness → Generate cleanup docs" src="../../../assets/pages/10-code/mobile/engineering-tooling-and-audits/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/mobile/engineering-tooling-and-audits/flow-dark.svg">
  <img alt="Step by step flow of Mobile project: engineering tooling and generated audit documents" src="../../../assets/pages/10-code/mobile/engineering-tooling-and-audits/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | mongo schema extract parses the backend and Lambda code with `ast`, counts collection usage and writes a schema map. |
| 2 | run launch readiness audits frontend, backend and Lambdas: baseline git state, redacted environment key snapshot, endpoint safety, secret-default and hard-coded credential patterns, API inventories and route drift, Lambda event contracts, and local checks (lint, Jest, backend unit tests, Python compile of the Lambdas), then enforces a staging metrics gate. |
| 3 | generate cleanup docs and the architecture-audit generator write the numbered clean-up reports (ecosystem map, frontend map, backend map, Lambda map, API usage, database collection map, dependency graph, unused-code and duplicate-code reports, safe-delete and refactor plans, completion notes). |
| 4 | `docs/events-v2-flow` holds the design notes for the second events API (current flow, target flow, contract, proposed files and APIs, data map and target schema). |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Run by hand by the developer.

**Talks to**

- Reads the local source trees; writes report files.

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `alias_to_collection`

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Evidence by scan.** Reports are generated from the code, so they can be re-run instead of maintained by hand.
- **Gate before launch.** The readiness runner makes secret defaults and missing staging evidence explicit failures.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Not applicable (no runtime limits). The readiness runner's staging metrics gate has its own threshold file described in its README.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- A scan that cannot find a path stops with an error rather than reporting a clean result.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- The readiness runner redacts environment values before writing them.
- One of the markdown files describes Instagram login configuration; it lists configuration names and must not contain live identifiers when published. Nothing from it is repeated here.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** the secret-default scan and the route-drift report catch the classes of mistakes that matter most here.

**Weaknesses:** the scripts contain absolute paths of one developer machine, so they run only there without edits; the generated reports go stale when the code changes; some reports describe code that has since moved.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-018: Publish documentation, not source code](../../04-decisions/018-docs-not-code.md)

**Infrastructure and operations**
- [CI/CD](../../07-infra-ops/ci-cd.md)
- [Observability](../../07-infra-ops/observability.md)
- [Testing strategy](../../07-infra-ops/testing-strategy.md)

**Code reference**
- [Mobile: RivalarcUI component kit and design system](component-kit.md)
- [Mobile: native Android project](native-android.md)

<!-- related:end -->
