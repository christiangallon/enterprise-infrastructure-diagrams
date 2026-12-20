# 16 · Helm and Environment Promotion

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Do dev, staging and prod-sim run the same image with only their values changed, and who owns each release?

[![Helm and Environment Promotion](16-helm-and-environment-promotion.png)](16-helm-and-environment-promotion.png)

Files: [editable source](16-helm-and-environment-promotion.drawio) · [SVG](16-helm-and-environment-promotion.svg) · [PNG](16-helm-and-environment-promotion.png) · [LinkedIn 1080 × 1350](../linkedin/16-helm-and-environment-promotion-linkedin.png)

## Business impact

If staging and prod-sim run different builds, staging tests prove nothing about production. If two tools own one release, changes flip back and forth and nobody knows what is running.

## Components

| Component | Role in this view |
|---|---|
| One digest | built once |
| values-dev.yaml | 1 replica, debug off |
| values-staging.yaml | 2 replicas |
| values-prod-sim.yaml | 3 replicas, stricter limits |
| Release owner | manual Helm or Argo CD |
| Argo CD reconciles | desired revision in Git |
| Rebuild per env | different digest |
| Both owners act | Helm upgrade, then Argo reverts it |

## Numbered flow

1. The image is built once and identified by digest.
2. Dev, staging and prod-sim each have a values file: replicas, limits, feature flags.
3. Only values differ between environments; the digest does not.
4. Each release has exactly one owner: the local manual Helm path or Argo CD reconciliation.
5. With Argo CD, the desired revision lives in Git and is reconciled.
6. If someone runs a manual helm upgrade on an Argo-owned release, Argo reverts it.
7. Rebuilding per environment produces a different digest and breaks promotion.

## Failure symptom and next observation

- **Failure symptom:** A change applied with helm upgrade disappears a few minutes later.
- **Next diagnostic observation:** Check whether the release is managed by Argo CD (application resource and its sync history). A revert by Argo means two owners.

## Proposed validation

Proposed: render the three values files with helm template and diff them; confirm the image digest line is identical. Not run.

## Rollback condition

If an environment runs a digest different from the one promoted, stop promotion and redeploy the promoted digest.

## Design trade-off

Strict build-once promotion means environment-specific behaviour must live in values or configuration, not in the image. The design accepts that constraint.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-018 | Developers request a new staging environment |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the image digest in the rendered manifests for all three environments. |
| **Consultant:** impact, cost or continuity | Same-artifact promotion makes staging results predictive, which reduces failed changes in production. |
| **Architect:** alternative and deciding constraint | An alternative is Kustomize overlays instead of Helm values. Fewer templates, less logic. The amount of per-environment variation decides. |

<details>
<summary>Five interview questions</summary>

1. Why must the digest stay the same across environments?
2. What belongs in values files, and what does not?
3. Why can manual Helm and Argo CD not both own a release?
4. How would you diff environments safely?
5. When would you choose Kustomize over Helm?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
