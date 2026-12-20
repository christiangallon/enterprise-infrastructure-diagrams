# 18 · Kubernetes Startup and Image Pulls

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Is the pod failing to get its image, failing to start, or starting but never ready?

[![Kubernetes Startup and Image Pulls](18-kubernetes-startup-and-image-pulls.png)](18-kubernetes-startup-and-image-pulls.png)

Files: [editable source](18-kubernetes-startup-and-image-pulls.drawio) · [SVG](18-kubernetes-startup-and-image-pulls.svg) · [PNG](18-kubernetes-startup-and-image-pulls.png) · [LinkedIn 1080 × 1350](../linkedin/18-kubernetes-startup-and-image-pulls-linkedin.png)

## Business impact

DEV-003 and DEV-004 both leave the API unavailable after a release. Telling the stages apart decides whether to fix the registry, the image or the configuration.

## Components

| Component | Role in this view |
|---|---|
| Scheduled | node assigned |
| Image pull | by digest |
| Process start | command + env |
| Readiness probe | /readyz |
| Ready | added to endpoints |
| ImagePullBackOff | digest missing or no pull access |
| CrashLoopBackOff | exits, restart count rising |
| Running, not ready | dependency failing |
| kubectl describe pod | events + last state |

## Numbered flow

1. The scheduler assigns the pod to a node.
2. The kubelet pulls the image by digest.
3. The container process starts with its command and environment.
4. The readiness probe calls /readyz.
5. When ready, the pod is added to the Service's endpoints.
6. A missing digest or missing pull permission gives ImagePullBackOff.
7. A process that exits gives CrashLoopBackOff and a rising restart count.
8. A running process that fails readiness never receives traffic.

## Failure symptom and next observation

- **Failure symptom:** After a release, the new pods never become ready.
- **Next diagnostic observation:** Read the pod's events and the container's last state. The reason (ErrImagePull, Error with exit code, readiness failure) names the stage.

## Proposed validation

Proposed: in kind, reference a non-existent digest and a bad command in turn and record the events each produces. Not run.

## Rollback condition

If new pods do not become ready within the rollout deadline, roll the Deployment back to the previous revision.

## Design trade-off

Pulling by digest means a missing digest fails loudly instead of silently running another image. The design prefers the loud failure.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-003 | Pod enters CrashLoopBackOff |
| DEV-004 | Pod enters ImagePullBackOff |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: pod events, container last state and exit code, restart count. |
| **Consultant:** impact, cost or continuity | Fast stage identification keeps a failed release from becoming a long outage. |
| **Architect:** alternative and deciding constraint | An alternative is pre-pulling images to nodes. It speeds startup but needs node-level tooling. Image size and scale-out speed decide. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between ImagePullBackOff and CrashLoopBackOff?
2. Where do you find the exit code of a crashed container?
3. Why pull by digest?
4. What makes a pod running but not ready?
5. When does a rollout deadline matter?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
