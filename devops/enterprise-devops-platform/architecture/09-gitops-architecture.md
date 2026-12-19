# 09 · GitOps Architecture

**Status:** Proposed design · **Category:** Architecture · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Does Argo CD's sync status match what is actually healthy in the cluster?

[![GitOps Architecture](09-gitops-architecture.png)](09-gitops-architecture.png)

Files: [editable source](09-gitops-architecture.drawio) · [SVG](09-gitops-architecture.svg) · [PNG](09-gitops-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/09-gitops-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run.

## Business impact

Deployments of payments/api were kubectl commands run by CI with cluster-admin credentials. Nobody could tell what was running in each cluster or who changed it. When CI holds cluster admin credentials, one leaked pipeline token can change production.

## Components

| Component | Role in this view |
|---|---|
| CI | build, test, scan, sign · no cluster credentials |
| Pull request | bump image tag in app-config · reviewed |
| Git | Kustomize overlays per environment |
| GitOps agent per cluster | dev and staging auto-sync · prod in change window |
| Cluster = Git | drift corrected · git revert to roll back |

## Numbered flow

1. CI builds, tests, scans and signs the image and pushes payments/api:1.9.0 to the registry.
2. An image updater opens a PR in the app-config repo to bump the tag. CI has no cluster credentials.
3. app-config holds Kustomize overlays per environment; platform-config holds ingress, cert-manager, policies and RBAC.
4. The PR is the change request: review, CODEOWNERS, manifest and policy checks.
5. In dev and staging, the GitOps agent (Argo CD or Flux) auto-syncs on merge.
6. In prod, the agent syncs in the change window after staging is healthy.
7. Agents continuously compare the cluster with Git and correct drift.
8. Day-2 operations become Git operations: deploy by merging, roll back with git revert, audit with git log.

## Failure symptom and next observation

- **Failure symptom:** Argo CD reports OutOfSync, or Synced while the application is unhealthy (DEV-012).
- **Next diagnostic observation:** Compare the desired revision in Git with the observed revision, then check application health separately from sync status.

Failure scenario: During an incident an engineer scales a deployment by hand with kubectl. The agent reverts it a minute later and the incident gets worse. The runbook says to change replicas in Git or pause auto-sync first.

Diagnostic order:

1. Check the application's sync and health status in the agent.
2. Diff the live manifest against Git to see what drifted.
3. Check the agent's logs for errors applying a manifest (policy or RBAC denial).
4. Confirm the PR that bumped the tag was merged into the right overlay.

## Proposed validation

Proposed: change a replica count by hand in a test cluster and confirm the agent restores the Git value within its sync interval. Not run.

## Rollback condition

If a desired-state revision breaks the application, revert the commit in Git and let Argo CD reconcile.

## Design trade-off

Pull-based delivery removes cluster credentials from CI and corrects drift, but emergency changes must also go through Git. The design keeps a fast-track review path for incidents instead of allowing direct kubectl.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-012 | Argo CD reports OutOfSync |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Each GitOps agent reports sync status; any cluster out of sync with Git for longer than the agreed window raises an alert. |
| **Consultant:** impact, cost or continuity | When CI holds cluster admin credentials, one leaked pipeline token can change production. Audit trail and reduced risk from removing credentials from CI. |
| **Architect:** alternative and deciding constraint | Current decision: Git holds the desired state of every environment; CI only builds and opens PRs; an agent in each cluster pulls and reconciles. Alternative: Manual Helm releases (view 16). Simpler for one environment; never both for the same release. The number of environments and the need for an audit trail in Git decide. |

<details>
<summary>Five interview questions</summary>

1. What are the four GitOps principles?
2. Why does CI have no cluster credentials in this design?
3. How do you roll back in GitOps?
4. How do you handle an emergency change?
5. Why separate app-config and platform-config repos?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
