# 14 · Pod, Worker and Node Scaling

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Which signal scales web pods, which scales queue workers, and what happens when nodes run out?

[![Pod, Worker and Node Scaling](14-pod-worker-and-node-scaling.png)](14-pod-worker-and-node-scaling.png)

Files: [editable source](14-pod-worker-and-node-scaling.drawio) · [SVG](14-pod-worker-and-node-scaling.svg) · [PNG](14-pod-worker-and-node-scaling.png) · [LinkedIn 1080 × 1350](../linkedin/14-pod-worker-and-node-scaling-linkedin.png)

> **Note:** Lab 02 · Production AKS Cluster.

## Business impact

If pods do not scale (AZ-014), customers wait during peaks; if workers do not scale, queued account updates pile up.

## Components

| Component | Role in this view |
|---|---|
| CPU metrics | web and API pods |
| HPA | web 3+, API 4+ |
| More pods | requests set |
| Cluster autoscaler | user pool 3–10 |
| Pods scheduled | pending count back to 0 |
| Queue length | worker queue |
| KEDA scaler | workers 0+ |
| No metrics | HPA shows unknown |
| Pool at 10 nodes | pods stay Pending |

## Numbered flow

1. Metrics report CPU for web and API pods.
2. The HPA keeps at least three web and four API replicas and adds more above its target.
3. New pods carry resource requests.
4. Pending pods trigger the cluster autoscaler, which grows the user pool up to 10 nodes.
5. The recovery signal is the pending pod count returning to zero.
6. KEDA scales queue workers from queue length.
7. Without metrics, the HPA shows unknown and does nothing.
8. At 10 nodes, new pods stay Pending.

## Failure symptom and next observation

- **Failure symptom:** Load rises and the replica count stays flat.
- **Next diagnostic observation:** Read the HPA's current metric value: unknown points to the metrics pipeline; a value below target means the target is set too high.

## Proposed validation

Proposed: an offline review of HPA, KEDA and node-pool settings, then a synthetic load replay in a test cluster. Planned exercise AZ-014; not run; no numbers measured.

## Rollback condition

If a scaling change causes thrashing or cost growth, restore the previous targets and bounds.

## Design trade-off

Higher maximums handle bigger peaks but raise the cost ceiling. The design caps the user pool at 10 and alerts when it is reached.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-014 | AKS pods fail to autoscale |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: HPA metric value, pending pod count, node count. |
| **Consultant:** impact, cost or continuity | Right scaling keeps the customer application responsive at peaks without paying for idle nodes. |
| **Architect:** alternative and deciding constraint | An alternative is fixed capacity sized for peak. Predictable, but pays for idle nodes most of the time. Traffic variability decides. |

<details>
<summary>Five interview questions</summary>

1. Why scale workers on queue length rather than CPU?
2. What does an HPA showing unknown mean?
3. What triggers the cluster autoscaler?
4. What is the recovery signal after a peak?
5. How would you pick the user pool maximum?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
