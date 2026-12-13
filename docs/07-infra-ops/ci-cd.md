# CI/CD

<!-- nav:start -->
[Home](../../README.md) › [07 Infrastructure and operations](README.md) › CI/CD
[Deployment and rollback](deployment.md) →
<!-- nav:end -->

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/lambda-nginx-jest-fastapi-apple-dark.svg">
  <img alt="Built with AWS Lambda, nginx, Jest, FastAPI, Apple" src="../../assets/stacks/lambda-nginx-jest-fastapi-apple-light.svg" width="100%">
</picture>
</a>

## Summary

There was **no hosted CI/CD pipeline**: no workflow files, no build server. Quality gates ran **locally before a manual deploy**, and the repository encoded as many of them as possible *as tests* so they could not be forgotten. This page documents what existed, what it protected, what it missed, and the pipeline that should replace it.

## What existed

| Gate | Tool | Where it lives |
|---|---|---|
| Lint | Ruff | Backend (a Ruff cache is present in the repo) |
| Unit and regression tests | pytest | Backend and Lambda helpers ([testing strategy](testing-strategy.md)) |
| Contract tests | pytest | Routes and methods, deploy invariants, configuration shape |
| Deploy validation | `deploy check` | Validates the environment per server mode, renders nginx, validates the compose file ([deployment](deployment.md)) |
| Mobile tests | Jest | Configured; coverage thin |

Deploys were manual (`deploy up`), and rollback was one command.

## <img src="../../assets/icons/circle-check.svg" width="22" height="22" align="top"> Gates implemented as tests (the clever part)

Because there was no pipeline to enforce rules, the rules were written as tests that run in any pytest invocation:

- **No duplicate route registrations.** A test fails if two routers register the same method and path, a real hazard in a monolith with legacy v1/v2 duplicates ([ADR-001](../04-decisions/001-monolithic-fastapi.md)).
- **Deployment contract.** Pins the supported modes, that the health route is a *process-only* probe, that stdout logging never opens an empty file path, that production logging is file-backed and uploads without delay, and that the container health probe runs every ten minutes.
- **Configuration layout.** All owned configuration files are valid objects; runtime samples and legacy **secret defaults are absent**; the backend loads only the repository `.env` regardless of working directory; and an update preserves the runtime `.env` even if git removes an old tracked file.
- **Refresh contract.** The refresh response must carry a revoked-reason field the app depends on ([auth](../06-integrations-security/auth-security.md)).

This is "poor man's CI": cheap, but it only runs when a person remembers to run it.

## What it missed

| Gap | Evidence |
|---|---|
| **No secret scanner** | The API repo had a test asserting that secret defaults are absent from *configuration files*, but nothing scanned source code across all repositories, including the Lambdas. A guard for named files is not a scanner |
| **No automated run** | Gates depended on discipline |
| **No staging deploy** | Production was the first real environment |
| **No dependency audit** | Libraries were never scanned for known vulnerabilities |
| **Lambdas outside the test gate** | Tested mostly by invoking with crafted events |
| **Mobile builds manual** | Archive and upload by hand |

The lesson is in [engineering lessons](../09-product/engineering-lessons.md): a guard that protects one repository teaches nothing to the next.

## The pipeline it should have been

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/07-infra-ops/ci-cd/thepipel-1-dark.svg">
  <img alt="Diagram: Pull request → Ruff + type check → Pytest: unit + contract suites → Secret scan + dependency audit" src="../../assets/pages/07-infra-ops/ci-cd/thepipel-1-light.svg" width="100%">
</picture>

### Stage by stage
| Stage | Purpose | Notes |
|---|---|---|
| Lint and types | Cheap, fast feedback | Ruff already in use |
| Tests | Existing suites, unchanged | Fail the PR on any red |
| **Secret scan** | Block credentials entering history | Run over **all** code, including Lambdas and backups; fail the build on any hit |
| Dependency audit | Known-vulnerable packages | Weekly as well as per PR |
| Image build | One build per deployable | Tag with the commit; deploy the tag |
| Staging | Real deploy, isolated | The multi-instance design already supports it on the same host |
| Smoke tests | Health, auth round trip, one vote | Reuse the contract tests as assertions |
| Approval | Human gate for production | |
| Watch and rollback | Detect regressions | Uses the existing one-command rollback |

### Mobile
Fastlane-style lanes for builds, plus automatic uploads to TestFlight and Play internal tracks.

## Priority order

1. **Secret scanning on every repository and branch**, before anything else, because it covers the only critical findings of the whole project ([roadmap](../09-product/roadmap-and-open-problems.md)).
2. Run the existing tests on every pull request.
3. Staging deploy and smoke tests.
4. Automated rollback.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-012: A single Docker host behind nginx and Cloudflare](../04-decisions/012-single-docker-host.md)

**Infrastructure and operations**
- [Deployment and rollback](deployment.md)
- [Infrastructure](infrastructure.md)
- [Testing strategy](testing-strategy.md)

**Incidents**
- [005: Wrong-length Instagram app id broke OAuth](../08-incidents/005-instagram-app-id-config.md)

**Product**
- [Engineering lessons](../09-product/engineering-lessons.md)
- [Roadmap and open problems](../09-product/roadmap-and-open-problems.md)

**Code reference**
- [Backend: test suite (pytest)](../10-code/backend/tests.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../10-code/deploy/docker-and-deploy.md)
- [Mobile: build configuration, scripts, patches and tests](../10-code/mobile/build-release-tests.md)
- [Mobile project: engineering tooling and generated audit documents](../10-code/mobile/engineering-tooling-and-audits.md)

<!-- related:end -->
