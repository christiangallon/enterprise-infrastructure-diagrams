# 02 · Jenkins Architecture

**Status:** Proposed design · **Category:** Engineering · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![Jenkins Architecture](02-jenkins-architecture.png)](02-jenkins-architecture.png)

Files: [editable source](02-jenkins-architecture.drawio) · [SVG](02-jenkins-architecture.svg) · [PNG](02-jenkins-architecture.png) · [LinkedIn 4:5 version](../linkedin/02-jenkins-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | The controller is rebuilt from JCasC and plugins.txt in a test namespace each month to prove it can be recreated without manual steps. |
| **Business consequence** | A hand-configured Jenkins controller that runs builds becomes a fragile single point of failure for every team's delivery. |
| **Architectural decision** | The controller only schedules and records (0 executors); builds run on short-lived Kubernetes pod agents chosen by label; configuration is code. |

## Business problem

The build server is slow, configured through the UI, and builds interfere with each other because they share workspaces on long-lived agents.

## Walkthrough

1. A developer pushes a branch and opens a PR; the application repo has a Jenkinsfile at its root.
2. A webhook puts the job in the build queue.
3. The controller (web UI and REST API with SSO and folder RBAC) asks the Kubernetes cloud plugin for an agent with the right label.
4. A fresh pod from the java-build template starts with jnlp, maven and buildkit containers, connects to the controller over WebSocket and runs the build.
5. Shared library steps come from a versioned library repo; credentials come from the secrets vault.
6. The build publishes to the artifact repository and container registry, reports the quality gate and posts status to chat and the PR.
7. Special cases use static agents (Windows for .NET Framework, macOS for iOS signing) or a spot fleet that scales to zero after 10 minutes idle.
8. The controller runs as a Kubernetes pod with JENKINS_HOME on a persistent volume and a nightly backup, and is rebuilt from JCasC in about 2 minutes.

## Design trade-off

A fresh pod per build gives clean, isolated workspaces but loses local caches, so builds can be slower. The design mounts a shared dependency cache read-only and uses BuildKit layer caching.

## Realistic failure

A plugin is upgraded through the UI and breaks the pipeline engine for every job. Because plugins.txt pins versions and upgrades are tested first, the controller can be rolled back to the last known-good list.

## Troubleshooting steps

1. Check the build queue for jobs waiting on a label nobody provides.
2. Read the cloud plugin logs and the pod events for scheduling or image pull errors.
3. Compare the running plugin versions with plugins.txt.
4. Check the agent's connection log for WebSocket or inbound agent errors.

## Proposed validation check

Proposed: rebuild the controller from JCasC in a test namespace and run one sample pipeline on a pod agent. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Pod templates, labels, JCasC, shared libraries and credential handling. |
| **Consultant** | Build wait times, cost of agents and the risk of one fragile server. |
| **Architect** | Separating orchestration from execution and keeping the controller reproducible. |

<details>
<summary>Five interview questions</summary>

1. Why should the controller run 0 executors?
2. What does Jenkins Configuration as Code solve?
3. Why use a fresh pod for every build?
4. How do shared libraries keep pipelines consistent?
5. How would you recover if JENKINS_HOME were lost?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
