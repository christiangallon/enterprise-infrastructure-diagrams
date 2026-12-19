# 01 · End-to-End CI/CD Pipeline

**Status:** Proposed design · **Category:** Architecture · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![End-to-End CI/CD Pipeline](01-end-to-end-cicd-pipeline.png)](01-end-to-end-cicd-pipeline.png)

Files: [editable source](01-end-to-end-cicd-pipeline.drawio) · [SVG](01-end-to-end-cicd-pipeline.svg) · [PNG](01-end-to-end-cicd-pipeline.png) · [LinkedIn 4:5 version](../linkedin/01-end-to-end-cicd-pipeline-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | The artifact digest deployed to production must match the digest built in stage 3; the pipeline refuses to promote anything else. |
| **Business consequence** | Rebuilding per environment or skipping gates means production runs code that was never tested as shipped. |
| **Architectural decision** | Build once, promote the same signed artifact through dev, staging and production, with automated gates between stages and progressive rollout in production. |

## Business problem

Releases of payments/api were manual, monthly and risky. The team wants small changes to reach production safely many times a week, with evidence of what was tested.

## Walkthrough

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

## Design trade-off

Many automated gates catch problems early but make the pipeline slower. The design runs fast checks on every commit and keeps long tests (load, end-to-end) to staging, so developers get feedback in minutes.

## Realistic failure

A hotfix is built on a laptop and pushed straight to the registry with the same tag as the release. Production now runs an image that skipped every gate. Immutable tags and signature checks at deploy time block this.

## Troubleshooting steps

1. Compare the image digest and signature in production with the CI build record.
2. Find the failing gate in the pipeline run and read its report.
3. Check whether the failure is in the ephemeral environment (data, config) or in the code.
4. Look at the deployment's SLO dashboard to see what triggered a rollback.

## Proposed validation check

Proposed: a pipeline check that verifies the image signature and digest before every production deploy. Not built; versions, thresholds and timings are illustrative.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Stage order, gate rules, artifact versioning and pipeline templates. |
| **Consultant** | Delivery speed and change failure rate as DORA metrics leadership can track. |
| **Architect** | Shared platform services and principles that keep every team's pipeline consistent. |

<details>
<summary>Five interview questions</summary>

1. Why build the artifact once and promote it?
2. Which checks belong before merge, and which after?
3. What is an SBOM and why attach it to the image?
4. How do feature flags change the meaning of 'deploy' versus 'release'?
5. What are the four DORA metrics?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
