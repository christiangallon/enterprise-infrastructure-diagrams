# 11 · AKS Ingress and TLS

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Where is TLS terminated and re-established, and which component owns each probe?

[![AKS Ingress and TLS](11-aks-ingress-and-tls.png)](11-aks-ingress-and-tls.png)

Files: [editable source](11-aks-ingress-and-tls.drawio) · [SVG](11-aks-ingress-and-tls.svg) · [PNG](11-aks-ingress-and-tls.png) · [LinkedIn 1080 × 1350](../linkedin/11-aks-ingress-and-tls-linkedin.png)

> **Note:** Lab 02 · Production AKS Cluster.

## Business impact

A 502 at the edge (AZ-016) takes the customer application offline even when pods are healthy. The fault can sit at any of three TLS or probe boundaries.

## Components

| Component | Role in this view |
|---|---|
| Customer | app.czar.example (fictional) |
| Front Door Premium + WAF | TLS 1: edge certificate |
| Private origin (proposed) | Private Link to App Gateway |
| Application Gateway | TLS 2: origin certificate |
| Supported ingress | one controller owns routes |
| Edge health probe | Front Door → origin |
| Backend probe | App Gateway → pods |
| HTTP 502 at the edge | origin TLS or probe fails |
| Two controllers | routes overwritten |

## Numbered flow

1. The customer connects to a fictional hostname.
2. Front Door Premium with WAF terminates the first TLS session with the edge certificate.
3. A proposed private origin connects Front Door to Application Gateway over Private Link; regional support must be checked.
4. Application Gateway presents the origin certificate and terminates the second TLS session.
5. One supported ingress controller owns the routes into the cluster.
6. Front Door probes the origin; Application Gateway probes the backends.
7. If the origin's certificate name or the edge probe fails, Front Door returns 502.
8. Two controllers competing for the same routes overwrite each other.

## Failure symptom and next observation

- **Failure symptom:** Customers receive HTTP 502 from Front Door while pods report ready.
- **Next diagnostic observation:** Check the origin's health in Front Door, then whether the origin certificate's name matches the origin host header.

## Proposed validation

Proposed: a written path check of hostnames, certificates and probe paths for each hop. Nothing is deployed; the Private Link origin is a proposal pending service and region checks.

## Rollback condition

If a certificate or origin change causes 502s, restore the previous origin configuration and certificate binding.

## Design trade-off

Two layers (Front Door and Application Gateway) give global edge protection and regional routing but double the TLS and probe configuration.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-016 | Azure Front Door returns HTTP 502 |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: origin health status in Front Door and backend health in Application Gateway. |
| **Consultant:** impact, cost or continuity | Knowing which boundary failed shortens customer-facing outages. |
| **Architect:** alternative and deciding constraint | An alternative is Front Door straight to an internal load balancer for the ingress controller. One fewer hop, but loses the regional WAF. Whether regional inspection is required decides. |

<details>
<summary>Five interview questions</summary>

1. How many TLS sessions does one request create here?
2. Why must the origin certificate match the host header?
3. Who owns each health probe?
4. Why must only one ingress controller own routes?
5. When would you drop Application Gateway?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
