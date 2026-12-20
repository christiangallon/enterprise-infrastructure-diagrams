# 02 · Jenkins Architecture

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Where did the build fail first: the controller, an agent, a credential or a test?

[![Jenkins Architecture](02-jenkins-architecture.png)](02-jenkins-architecture.png)

Files: [editable source](02-jenkins-architecture.drawio) · [SVG](02-jenkins-architecture.svg) · [PNG](02-jenkins-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/02-jenkins-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run.

## Business impact

The build server is slow, configured through the UI, and builds interfere with each other because they share workspaces on long-lived agents. A hand-configured Jenkins controller that runs builds becomes a fragile single point of failure for every team's delivery.

## Components

| Component | Role in this view |
|---|---|
| Push + webhook | Jenkinsfile in the repo · job queued |
| Jenkins controller | 0 executors · SSO, folder RBAC · JCasC |
| Pod agent per build | jnlp, maven, buildkit · deleted afterwards |
| Static + spot agents | Windows, macOS · spot fleet scales to zero |
| Integrations | artifact repo, registry, quality gate, chat, CD |

## Numbered flow

1. A developer pushes a branch and opens a PR; the application repo has a Jenkinsfile at its root.
2. A webhook puts the job in the build queue.
3. The controller (web UI and REST API with SSO and folder RBAC) asks the Kubernetes cloud plugin for an agent with the right label.
4. A fresh pod from the java-build template starts with jnlp, maven and buildkit containers, connects to the controller over WebSocket and runs the build.
5. Shared library steps come from a versioned library repo; credentials come from the secrets vault.
6. The build publishes to the artifact repository and container registry, reports the quality gate and posts status to chat and the PR.
7. Special cases use static agents (Windows for .NET Framework, macOS for iOS signing) or a spot fleet that scales to zero after 10 minutes idle.
8. The controller runs as a Kubernetes pod with JENKINS_HOME on a persistent volume and a nightly backup, and is rebuilt from JCasC in about 2 minutes.

## Failure symptom and next observation

- **Failure symptom:** A Jenkins build fails (DEV-001) and the console log is long.
- **Next diagnostic observation:** Find the first failed stage in the stage view, then check whether it failed on the agent (tool, workspace) or in the code (test).

Failure scenario: A plugin is upgraded through the UI and breaks the pipeline engine for every job. Because plugins.txt pins versions and upgrades are tested first, the controller can be rolled back to the last known-good list.

Diagnostic order:

1. Check the build queue for jobs waiting on a label nobody provides.
2. Read the cloud plugin logs and the pod events for scheduling or image pull errors.
3. Compare the running plugin versions with plugins.txt.
4. Check the agent's connection log for WebSocket or inbound agent errors.

## Proposed validation

Proposed: rebuild the controller from JCasC in a test namespace and run one sample pipeline on a pod agent. Not run.

## Rollback condition

If a plugin or controller change breaks builds, restore the pinned plugin list and configuration-as-code from the last known good version.

## Design trade-off

A fresh pod per build gives clean, isolated workspaces but loses local caches, so builds can be slower. The design mounts a shared dependency cache read-only and uses BuildKit layer caching.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-001 | Jenkins build fails |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | The controller is rebuilt from JCasC and plugins.txt in a test namespace each month to prove it can be recreated without manual steps. |
| **Consultant:** impact, cost or continuity | A hand-configured Jenkins controller that runs builds becomes a fragile single point of failure for every team's delivery. Build wait times, cost of agents and the risk of one fragile server. |
| **Architect:** alternative and deciding constraint | Current decision: The controller only schedules and records (0 executors); builds run on short-lived Kubernetes pod agents chosen by label; configuration is code. Alternative: Static, Ansible-configured Linux agents (view 28) instead of Kubernetes pod agents. Simpler when there is no cluster, at the cost of drift risk. Whether a cluster is available to the build system decides. |

<details>
<summary>Five interview questions</summary>

1. Why should the controller run 0 executors?
2. What does Jenkins Configuration as Code solve?
3. Why use a fresh pod for every build?
4. How do shared libraries keep pipelines consistent?
5. How would you recover if JENKINS_HOME were lost?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
