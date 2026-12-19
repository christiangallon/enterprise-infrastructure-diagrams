# 19 · Capacity and Autoscaling

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Is the pod being killed for memory, or are there not enough nodes to schedule it?

[![Capacity and Autoscaling](19-capacity-and-autoscaling.png)](19-capacity-and-autoscaling.png)

Files: [editable source](19-capacity-and-autoscaling.drawio) · [SVG](19-capacity-and-autoscaling.svg) · [PNG](19-capacity-and-autoscaling.png) · [LinkedIn 1080 × 1350](../linkedin/19-capacity-and-autoscaling-linkedin.png)

## Business impact

During a synthetic peak, a memory kill drops in-flight transactions and a capacity shortage leaves new replicas waiting. Each needs a different fix and a different budget conversation.

## Components

| Component | Role in this view |
|---|---|
| Synthetic load | requests per second |
| Metrics | CPU and memory per pod |
| HorizontalPodAutoscaler | target CPU 70% (illustrative) |
| More replicas | requests: cpu, memory |
| Node capacity | allocatable resources |
| No metrics | HPA cannot decide |
| OOMKilled | pod exceeded memory limit |
| Pending pods | Insufficient memory/cpu |
| Adjust limit | from measured usage |
| Add node capacity | or lower requests |

## Numbered flow

1. Synthetic load raises requests per second.
2. The metrics pipeline reports CPU and memory per pod.
3. The HorizontalPodAutoscaler compares CPU with its target (70%, illustrative).
4. It adds replicas, each with CPU and memory requests.
5. The scheduler places them on nodes with enough allocatable resources.
6. Without metrics, the autoscaler cannot decide (DEV-016).
7. A pod over its memory limit is OOMKilled (DEV-007).
8. When nodes are full, new pods stay Pending with an Insufficient reason (DEV-011).

## Failure symptom and next observation

- **Failure symptom:** Requests fail during a load test and the replica count does not reach the expected number.
- **Next diagnostic observation:** Check pod status reasons: OOMKilled in the last state, or Pending with a FailedScheduling event.

## Proposed validation

Proposed: replay the same synthetic load in kind with a low memory limit, then with a small node, and record the events. Not run; no numbers are measured.

## Rollback condition

If a new limit or request value causes kills or pending pods, restore the previous values.

## Design trade-off

Generous requests guarantee scheduling but waste capacity; tight limits save cost but risk kills. The design sets requests from measured usage and keeps limits above peak.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-007 | Container is terminated for memory use |
| DEV-011 | Kubernetes node runs out of resources |
| DEV-016 | Autoscaling does not respond to demand |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: last termination reason and FailedScheduling events. |
| **Consultant:** impact, cost or continuity | Right-sized capacity avoids both dropped transactions and paying for idle nodes. |
| **Architect:** alternative and deciding constraint | An alternative is a cluster autoscaler adding nodes automatically. It removes manual capacity work but adds cost variability. Budget predictability decides. |

<details>
<summary>Five interview questions</summary>

1. How do you tell OOMKilled from Pending?
2. What does the HPA need to work?
3. How should requests and limits be set?
4. Why can adding replicas fail even when the HPA decides correctly?
5. When would you add a cluster autoscaler?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
