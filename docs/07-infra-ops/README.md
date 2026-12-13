# Infrastructure and operations

<!-- nav:start -->
[Home](../../README.md) › 07 Infrastructure and operations
<!-- nav:end -->

| Document | What it covers |
|---|---|
| [Infrastructure](infrastructure.md) | Hosts, Lambdas, storage, CDN, networking |
| [Deployment](deployment.md) | deploy, Lambda images, rollbacks |
| [CI/CD](ci-cd.md) | What is automated, what isn't, and the gap |
| [Testing strategy](testing-strategy.md) | The 318-test suite and what it protects |
| [Observability](observability.md) | Logging, health checks, diagnostics |
| [Scaling and cost](scaling-and-cost.md) | Cost profile, limits, what breaks first |

Decisions: [ADR-003](../04-decisions/003-lambda-for-async-work.md) · [ADR-012](../04-decisions/012-single-docker-host.md) · [ADR-013](../04-decisions/013-oracle-cloud-migration-on-hold.md)

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/lambda-docker-dark.svg">
  <img alt="Built with AWS Lambda, Docker" src="../../assets/stacks/lambda-docker-light.svg" width="100%">
</picture>
</a>
