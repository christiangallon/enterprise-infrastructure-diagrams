# 01 · End-to-End CI/CD Pipeline

**Status:** Proposed design · **Category:** Architecture · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Which gate would have stopped a bad transaction release before simulated production?

[![End-to-End CI/CD Pipeline](01-end-to-end-cicd-pipeline.png)](01-end-to-end-cicd-pipeline.png)

Files: [editable source](01-end-to-end-cicd-pipeline.drawio) · [SVG](01-end-to-end-cicd-pipeline.svg) · [PNG](01-end-to-end-cicd-pipeline.png) · [LinkedIn 1080 × 1350](../linkedin/01-end-to-end-cicd-pipeline-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run.

## Business impact

Releases of payments/api were manual, monthly and risky. The team wants small changes to reach production safely many times a week, with evidence of what was tested. Rebuilding per environment or skipping gates means production runs code that was never tested as shipped.

## Components

| Component | Role in this view |
|---|---|
| Plan + code | story PAY-142 · signed commits · PR with 2 reviews |
| Build + test | unit, integration, SAST · quality gate |
| Signed image + SBOM | immutable tag in the registry |
| Dev, then staging | same artifact · smoke, E2E and load tests |
| Production | canary 5% → 25% → 100% |
| Rollback + feedback | SLO breach → auto revert · incidents → backlog |

## Numbered flow

1. Plan: story PAY-142 with acceptance criteria, worked on a short-lived feature branch.
2. Code: signed commits linked to the story, pre-commit hooks (lint, format, secret scan) and a pull request with 2 reviews and CODEOWNERS.
3. Build: the PR webhook triggers CI, which compiles, runs unit tests and builds once as version 1.8.3+a1b2c3d.
4. Test: integration tests in an ephemeral environment, SAST and dependency scans, and a quality gate (coverage ≥ 80%, 0 critical). A failure blocks the PR.
5. Package: a signed container image with an SBOM, pushed to a registry with immutable tags.
6. Dev: auto-deploy on every merge to main, then smoke tests.
7. Staging: the same artifact, then end-to-end and load tests. A failure stops promotion.
8. Production: change approval (automatic for low risk), canary 5% → 25% → 100%, and automatic rollback on an SLO breach.
9. Shared services support every stage: secrets manager, Terraform, pipeline templates, feature flags, policy as code and observability.
10. Production feedback (incidents, SLOs, usage) becomes new backlog items; delivery is measured with the DORA metrics.

## Failure symptom and next observation

- **Failure symptom:** A release reaches simulated production and returns wrong amounts while every stage was green (DEV-006).
- **Next diagnostic observation:** Find the release's digest in the manifest and list which gates ran for it; a missing correctness check or a digest that skipped the pipeline is the gap.

Failure scenario: A hotfix is built on a laptop and pushed straight to the registry with the same tag as the release. Production now runs an image that skipped every gate. Immutable tags and signature checks at deploy time block this.

Diagnostic order:

1. Compare the image digest and signature in production with the CI build record.
2. Find the failing gate in the pipeline run and read its report.
3. Check whether the failure is in the ephemeral environment (data, config) or in the code.
4. Look at the deployment's SLO dashboard to see what triggered a rollback.

## Proposed validation

Proposed: a pipeline check that verifies the image signature and digest before every production deploy. Not built; versions, thresholds and timings are illustrative.

## Rollback condition

If any stage is bypassed for a release, stop promotion and return to the last digest that passed every gate.

## Design trade-off

Many automated gates catch problems early but make the pipeline slower. The design runs fast checks on every commit and keeps long tests (load, end-to-end) to staging, so developers get feedback in minutes.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-001 | Jenkins build fails |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | The artifact digest deployed to production must match the digest built in stage 3; the pipeline refuses to promote anything else. |
| **Consultant:** impact, cost or continuity | Rebuilding per environment or skipping gates means production runs code that was never tested as shipped. Delivery speed and change failure rate as DORA metrics leadership can track. |
| **Architect:** alternative and deciding constraint | Current decision: Build once, promote the same signed artifact through dev, staging and production, with automated gates between stages and progressive rollout in production. Alternative: Jenkins owns the release build and GitHub Actions only validates pull requests, as the case study proposes; a single CI system would be simpler but would mix lightweight PR feedback with the controlled release path. How strictly release builds must be separated from contributor checks decides. |

<details>
<summary>Five interview questions</summary>

1. Why build the artifact once and promote it?
2. Which checks belong before merge, and which after?
3. What is an SBOM and why attach it to the image?
4. How do feature flags change the meaning of 'deploy' versus 'release'?
5. What are the four DORA metrics?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
