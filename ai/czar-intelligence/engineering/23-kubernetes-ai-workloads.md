# 23 · Kubernetes AI Workloads

**Status:** Proposed design · **Category:** Engineering · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![Kubernetes AI Workloads](23-kubernetes-ai-workloads.png)](23-kubernetes-ai-workloads.png)

Files: [editable source](23-kubernetes-ai-workloads.drawio) · [SVG](23-kubernetes-ai-workloads.svg) · [PNG](23-kubernetes-ai-workloads.png) · [LinkedIn 4:5 version](../linkedin/23-kubernetes-ai-workloads-linkedin.png) ([source](../linkedin/23-kubernetes-ai-workloads-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-014](../tickets.md#ai-014), [AI-035](../tickets.md#ai-035) |
| Ticket track | AI infrastructure and LLMOps, Enterprise AI architecture |

## Business problem

The chat API, ingestion workers and an optional self-hosted model share a cluster. Wrong probes or limits cause the incident this gallery simulates.

## Components

- Load balancer and target group
- Ingress
- chat-api pods
- Vector store
- Work queue and ingestion workers
- HPA and KEDA
- Optional GPU model server
- Prometheus

## Numbered flow

1. The load balancer sends traffic to healthy targets.
2. Ingress routes to chat-api pods.
3. Readiness decides endpoint membership.
4. Workers scale on queue depth.
5. The optional model server waits on a startup probe.
6. Prometheus alerts on not-ready pods, OOMKilled and queue age.

## Identity checks

- Pods use workload identity (18); no secrets in images.

## Trade-off

Readiness that checks dependencies protects users but can remove all pods if a dependency blips.

## Failure scenario

Kubernetes resource exhaustion (AI-014). Simulation: the readiness path moved but the probe and target group did not.

## Troubleshooting steps

1. kubectl describe pod for probe events.
2. Check Service endpoints.
3. Read the target group health reason.
4. Compare with the release note; fix both paths in one change.

## Proposed validation

In the lab, change the readiness path without the probe; pods must go NotReady and the alert must fire. Proposed, not run.

## Related tickets

- [AI-014](../tickets.md#ai-014): Kubernetes resource exhaustion
- [AI-035](../tickets.md#ai-035): Decide whether to self-host inference or use a managed model

## Three perspectives

- **AI engineer:** Set requests from measurements, avoid CPU limits on latency-sensitive pods, and alert on readiness failures.
- **AI consultant:** Prevents outages caused by deploy details. Ask who owns probe paths.
- **AI architect:** The GPU pool is optional and tainted; managed inference avoids it (AI-035).

<details>
<summary>Five interview questions</summary>

1. What is the difference between readiness and liveness?
2. Why might CPU limits hurt latency?
3. How does KEDA scale workers?
4. How would you troubleshoot the simulated incident?
5. When would you self-host a model?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
