# 07 · Canary Deployment

**Status:** Proposed design · **Category:** Engineering · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![Canary Deployment](07-canary-deployment.png)](07-canary-deployment.png)

Files: [editable source](07-canary-deployment.drawio) · [SVG](07-canary-deployment.svg) · [PNG](07-canary-deployment.png) · [LinkedIn 4:5 version](../linkedin/07-canary-deployment-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | At every step the analysis compares canary and baseline over 10 minutes; any broken hard threshold, or a score below 90, aborts the rollout. |
| **Business consequence** | A bad release sent to all users at once turns a bug into a company-wide incident. |
| **Architectural decision** | Shift a growing share of real traffic to the new version in five steps, with automated canary analysis deciding to promote or abort at each one. |

## Business problem

Some payments/api bugs only appear under real traffic. The team wants to find them while only a small share of users is affected.

## Walkthrough

1. Customers reach an ingress or service mesh that splits traffic by weight, sticky per user.
2. Stable v1.8 runs 4 pods; canary v1.9 pods scale to their share.
3. Steps: 1% → 5% → 25% → 50% → 100%, each pausing 10 minutes for analysis.
4. A metrics provider (Prometheus or APM) labels metrics per version.
5. An analysis and rollout controller (such as Argo Rollouts or Flagger) compares canary with baseline: error rate, p99 latency and business metrics.
6. Example decision: score 96 out of 100, so promote to 50%.
7. Abort path: weight back to 0% within seconds, canary pods scaled to zero, release marked failed.
8. First audiences can be internal staff, one low-risk region, a random sticky percentage or a beta cohort.

## Design trade-off

Smaller, longer steps reduce how many users see a bad release but make each rollout slower (about 45 minutes here). Low-risk changes can use fewer steps.

## Realistic failure

The canary gets so little traffic at 1% that error rates are statistically meaningless, and the analysis passes a broken release. Setting a minimum request count per step fixes it.

## Troubleshooting steps

1. Check the rollout status and which analysis run failed.
2. Compare per-version metrics in the metrics provider directly.
3. Confirm traffic weights in the mesh match what the controller set.
4. Check that sticky routing keeps a user on one version.

## Proposed validation check

Proposed: deploy a deliberately faulty build in staging and confirm the analysis aborts at the first step. Not run; thresholds and timings are illustrative.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Traffic weights, analysis templates, metrics labels and abort behaviour. |
| **Consultant** | How many users a bad release can reach, and release speed. |
| **Architect** | Which metrics define 'healthy' and who agrees the thresholds. |

<details>
<summary>Five interview questions</summary>

1. What does automated canary analysis compare?
2. Why make routing sticky per user?
3. How do you choose step sizes and pause durations?
4. What happens when traffic is too low for meaningful metrics?
5. When is canary a poor fit?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
