# 07 · Canary Deployment

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Is the candidate correct, not just fast and error-free, on a large enough synthetic sample?

[![Canary Deployment](07-canary-deployment.png)](07-canary-deployment.png)

Files: [editable source](07-canary-deployment.drawio) · [SVG](07-canary-deployment.svg) · [PNG](07-canary-deployment.png) · [LinkedIn 1080 × 1350](../linkedin/07-canary-deployment-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run.

## Business impact

Some payments/api bugs only appear under real traffic. The team wants to find them while only a small share of users is affected. A bad release sent to all users at once turns a bug into a company-wide incident.

## Components

| Component | Role in this view |
|---|---|
| Weighted routing | ingress or service mesh, sticky per user |
| 1% → 5% → 25% → 50% | each step pauses 10 minutes |
| Canary analysis | error rate, p99 latency, business metrics vs. baseline |
| Promote | score ≥ 90 and no hard threshold broken |
| Abort | weight to 0% in seconds, canary scaled to zero |

## Numbered flow

1. Customers reach an ingress or service mesh that splits traffic by weight, sticky per user.
2. Stable v1.8 runs 4 pods; canary v1.9 pods scale to their share.
3. Steps: 1% → 5% → 25% → 50% → 100%, each pausing 10 minutes for analysis.
4. A metrics provider (Prometheus or APM) labels metrics per version.
5. An analysis and rollout controller (such as Argo Rollouts or Flagger) compares canary with baseline: error rate, p99 latency and business metrics.
6. Example decision: score 96 out of 100, so promote to 50%.
7. Abort path: weight back to 0% within seconds, canary pods scaled to zero, release marked failed.
8. First audiences can be internal staff, one low-risk region, a random sticky percentage or a beta cohort.

## Failure symptom and next observation

- **Failure symptom:** A canary passes on errors and latency but returns wrong amounts (DEV-006).
- **Next diagnostic observation:** Check that the analysis includes a correctness metric and that the sample met its minimum.

Failure scenario: The canary gets so little traffic at 1% that error rates are statistically meaningless, and the analysis passes a broken release. Setting a minimum request count per step fixes it.

Diagnostic order:

1. Check the rollout status and which analysis run failed.
2. Compare per-version metrics in the metrics provider directly.
3. Confirm traffic weights in the mesh match what the controller set.
4. Check that sticky routing keeps a user on one version.

## Proposed validation

Proposed: deploy a deliberately faulty build in staging and confirm the analysis aborts at the first step. Not run; thresholds and timings are illustrative.

## Rollback condition

Hold or abort the canary when correctness fails or the sample is below the minimum.

## Design trade-off

Smaller, longer steps reduce how many users see a bad release but make each rollout slower (about 45 minutes here). Low-risk changes can use fewer steps.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-006 | A bad release reaches simulated production |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | At every step the analysis compares canary and baseline over 10 minutes; any broken hard threshold, or a score below 90, aborts the rollout. |
| **Consultant:** impact, cost or continuity | A bad release sent to all users at once turns a bug into a company-wide incident. How many users a bad release can reach, and release speed. |
| **Architect:** alternative and deciding constraint | Current decision: Shift a growing share of real traffic to the new version in five steps, with automated canary analysis deciding to promote or abort at each one. Alternative: Here the traffic split is modelled by a local test harness, not a router. A real router (service mesh or ingress weights) gives true traffic shares but needs more infrastructure. Whether the release runs in a cluster with a router decides. |

<details>
<summary>Five interview questions</summary>

1. What does automated canary analysis compare?
2. Why make routing sticky per user?
3. How do you choose step sizes and pause durations?
4. What happens when traffic is too low for meaningful metrics?
5. When is canary a poor fit?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
