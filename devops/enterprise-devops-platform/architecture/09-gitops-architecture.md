# 09 · GitOps Architecture

**Status:** Proposed design · **Category:** Architecture · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![GitOps Architecture](09-gitops-architecture.png)](09-gitops-architecture.png)

Files: [editable source](09-gitops-architecture.drawio) · [SVG](09-gitops-architecture.svg) · [PNG](09-gitops-architecture.png) · [LinkedIn 4:5 version](../linkedin/09-gitops-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Each GitOps agent reports sync status; any cluster out of sync with Git for longer than the agreed window raises an alert. |
| **Business consequence** | When CI holds cluster admin credentials, one leaked pipeline token can change production. |
| **Architectural decision** | Git holds the desired state of every environment; CI only builds and opens PRs; an agent in each cluster pulls and reconciles. |

## Business problem

Deployments of payments/api were kubectl commands run by CI with cluster-admin credentials. Nobody could tell what was running in each cluster or who changed it.

## Walkthrough

1. CI builds, tests, scans and signs the image and pushes payments/api:1.9.0 to the registry.
2. An image updater opens a PR in the app-config repo to bump the tag. CI has no cluster credentials.
3. app-config holds Kustomize overlays per environment; platform-config holds ingress, cert-manager, policies and RBAC.
4. The PR is the change request: review, CODEOWNERS, manifest and policy checks.
5. In dev and staging, the GitOps agent (Argo CD or Flux) auto-syncs on merge.
6. In prod, the agent syncs in the change window after staging is healthy.
7. Agents continuously compare the cluster with Git and correct drift.
8. Day-2 operations become Git operations: deploy by merging, roll back with git revert, audit with git log.

## Design trade-off

Pull-based delivery removes cluster credentials from CI and corrects drift, but emergency changes must also go through Git. The design keeps a fast-track review path for incidents instead of allowing direct kubectl.

## Realistic failure

During an incident an engineer scales a deployment by hand with kubectl. The agent reverts it a minute later and the incident gets worse. The runbook says to change replicas in Git or pause auto-sync first.

## Troubleshooting steps

1. Check the application's sync and health status in the agent.
2. Diff the live manifest against Git to see what drifted.
3. Check the agent's logs for errors applying a manifest (policy or RBAC denial).
4. Confirm the PR that bumped the tag was merged into the right overlay.

## Proposed validation check

Proposed: change a replica count by hand in a test cluster and confirm the agent restores the Git value within its sync interval. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Repo layout, overlays, sync policies and drift detection. |
| **Consultant** | Audit trail and reduced risk from removing credentials from CI. |
| **Architect** | Push versus pull, repo boundaries and how environments are promoted. |

<details>
<summary>Five interview questions</summary>

1. What are the four GitOps principles?
2. Why does CI have no cluster credentials in this design?
3. How do you roll back in GitOps?
4. How do you handle an emergency change?
5. Why separate app-config and platform-config repos?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
