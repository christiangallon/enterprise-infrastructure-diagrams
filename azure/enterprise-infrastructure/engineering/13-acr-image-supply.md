# 13 · ACR Image Supply

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** When a pod will not start, is it an image access problem or a startup fault?

[![ACR Image Supply](13-acr-image-supply.png)](13-acr-image-supply.png)

Files: [editable source](13-acr-image-supply.drawio) · [SVG](13-acr-image-supply.svg) · [PNG](13-acr-image-supply.png) · [LinkedIn 1080 × 1350](../linkedin/13-acr-image-supply-linkedin.png)

> **Note:** Lab 02 · Production AKS Cluster.

## Business impact

A pull failure (AZ-015) after a release stops new pods everywhere. Telling it apart from a crash decides whether the network, identity or code team is called.

## Components

| Component | Role in this view |
|---|---|
| Scanned image | pushed by digest |
| ACR (private endpoint) | public access disabled |
| Private DNS | privatelink.azurecr.io |
| Kubelet pull | AcrPull on this registry |
| Pod starts | readiness passes |
| Resolves to public IP | zone not linked |
| 401 / 403 on pull | role missing |
| CrashLoopBackOff | startup fault, not supply |
| Pod events | ErrImagePull vs exit code |

## Numbered flow

1. The pipeline pushes a scanned image by digest.
2. ACR is reached only through its private endpoint; public access is disabled.
3. The private DNS zone resolves the registry name to the endpoint's private IP.
4. The kubelet identity pulls with AcrPull on this registry only.
5. The pod starts and passes readiness.
6. If the zone is not linked to the cluster network, the name resolves publicly and the pull fails.
7. If the role is missing, the pull returns 401 or 403.
8. If the image arrives and the process exits, it is a startup fault (CrashLoopBackOff).

## Failure symptom and next observation

- **Failure symptom:** New pods stay in ImagePullBackOff after a release.
- **Next diagnostic observation:** Read the pod events: an authorization error points to the pull role; a timeout or connection error points to DNS or the private endpoint.

## Proposed validation

Proposed: from a node, resolve the registry name and confirm a private address; review the kubelet identity's role on the registry. Not run.

## Rollback condition

If a registry or DNS change breaks pulls, restore the previous zone link or role assignment; do not re-enable public registry access.

## Design trade-off

A private registry removes public exposure but makes pulls depend on private DNS. The design accepts that dependency and checks it explicitly.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-015 | Container image fails to pull from ACR |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: pod event reason and the registry name's resolved address from a node. |
| **Consultant:** impact, cost or continuity | Separating supply from startup faults shortens release incidents. |
| **Architect:** alternative and deciding constraint | An alternative is a public registry restricted by firewall rules. Fewer DNS dependencies, but internet-reachable. Data-exfiltration controls decide. |

<details>
<summary>Five interview questions</summary>

1. How do you tell an image pull failure from a crash?
2. What does the private DNS zone do for ACR?
3. Why scope AcrPull to one registry?
4. What does ErrImagePull with 403 tell you?
5. Why push and pull by digest?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
