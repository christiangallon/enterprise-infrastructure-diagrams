# 09 · Private AKS Cluster

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** How do operators reach a private AKS API while customer traffic takes a completely different path?

[![Private AKS Cluster](09-private-aks-cluster.png)](09-private-aks-cluster.png)

Files: [editable source](09-private-aks-cluster.drawio) · [SVG](09-private-aks-cluster.svg) · [PNG](09-private-aks-cluster.png) · [LinkedIn 1080 × 1350](../linkedin/09-private-aks-cluster-linkedin.png)

> **Note:** Lab 02 · Production AKS Cluster.

## Business impact

The customer account application runs on AKS. A public control plane would let anyone on the internet attempt to reach the cluster API; mixing operator and customer paths makes both harder to secure and to troubleshoot.

## Components

| Component | Role in this view |
|---|---|
| Operator | Entra ID sign-in + MFA |
| Private runner | jump host or self-hosted agent |
| Private API server | private endpoint, Entra RBAC |
| System pool | 3 nodes across zones |
| User pool | 3–10 nodes · web 3, API 4 |
| ACR (private) | images by digest |
| Customer | HTTPS |
| Ingress path | Front Door / App Gateway (view 11) |
| Web, API and worker pods | worker reads a queue |
| Public kubectl attempt | no public endpoint |
| Private DNS zone | privatelink AKS zone |

## Numbered flow

1. An operator signs in with Entra ID and MFA.
2. They connect through a private runner (jump host or self-hosted agent) inside the network.
3. kubectl reaches the API server through its private endpoint; authorization uses Entra RBAC.
4. The system pool runs three nodes across Availability Zones.
5. A separate user pool scales from 3 to 10 nodes and runs three web and four API replicas, plus a worker that reads a queue.
6. Nodes pull images by digest from a private ACR.
7. Customers arrive through the ingress path (view 11), never through the API server.
8. An attempt from the internet finds no public endpoint; the private DNS zone resolves the API name only inside linked networks.

## Failure symptom and next observation

- **Failure symptom:** An operator cannot run kubectl against the cluster.
- **Next diagnostic observation:** Resolve the API server name from the operator's location. A public or no answer means the operator is outside the linked networks; a private answer points to authorization.

## Proposed validation

Proposed: from the private runner, resolve the API name and run a read-only kubectl command; from outside, confirm the name does not resolve to a reachable address. Not run; no cluster exists. Regional support for each optional networking feature must be checked first.

## Rollback condition

If a networking change blocks operator access, restore the previous private DNS link or runner configuration; never re-enable a public API endpoint as a shortcut.

## Design trade-off

A private API needs a runner inside the network and private DNS, which adds operating work. The design accepts it because the control plane holds the keys to every workload.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the API name's resolved address from the runner and from outside. |
| **Consultant:** impact, cost or continuity | A private control plane removes an internet-facing attack surface for the customer application. |
| **Architect:** alternative and deciding constraint | An alternative is a public API restricted by authorized IP ranges. Simpler access, but still internet-reachable. A requirement that no control plane is internet-facing decides. |

<details>
<summary>Five interview questions</summary>

1. Why separate the system pool from the user pool?
2. How does an operator reach a private API server?
3. What does the private DNS zone do here?
4. Why is the customer path different from the operator path?
5. When would authorized IP ranges be acceptable instead?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
