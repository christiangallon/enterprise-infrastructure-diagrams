# 17 · Service and Gateway Routing

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Is a 502 coming from the gateway, from a Service with no endpoints, or from the container?

[![Service and Gateway Routing](17-service-and-gateway-routing.png)](17-service-and-gateway-routing.png)

Files: [editable source](17-service-and-gateway-routing.drawio) · [SVG](17-service-and-gateway-routing.svg) · [PNG](17-service-and-gateway-routing.png) · [LinkedIn 1080 × 1350](../linkedin/17-service-and-gateway-routing-linkedin.png)

## Business impact

DEV-005 (customers receive 502) and DEV-021 (Service unreachable) look the same from outside. Telling them apart in minutes shortens the outage.

## Components

| Component | Role in this view |
|---|---|
| Client | synthetic request |
| Gateway / Ingress | routes /transactions |
| Service | selector app=txn-api |
| Endpoints | ready pod IPs |
| Container :8000 | FastAPI |
| No endpoints | selector or readiness wrong |
| Port mismatch | targetPort 8080 vs 8000 |
| Gateway returns 502/503 |  |
| In-cluster client test | curl Service, check body |

## Numbered flow

1. A synthetic client calls the gateway.
2. The gateway or Ingress routes /transactions to the Service.
3. The Service selects pods by label app=txn-api (fictional).
4. Only ready pods appear as endpoints.
5. Traffic reaches the container on port 8000.
6. A wrong selector or failing readiness leaves the Service with no endpoints.
7. A targetPort that does not match the container port produces connection errors.
8. The gateway reports 502 or 503. An in-cluster client test separates the layers.

## Failure symptom and next observation

- **Failure symptom:** Customers (synthetic) receive HTTP 502 from the gateway.
- **Next diagnostic observation:** List the Service's endpoints. Empty means selector or readiness; populated means port or application.

## Proposed validation

Proposed: from a pod in the cluster, call the Service and verify both status and response content (DEV-005, DEV-021). Not run.

## Rollback condition

If a Service or Ingress change caused the 502, revert that manifest to the last revision that served a correct transaction.

## Design trade-off

A gateway adds TLS and routing control but one more hop to debug. The design keeps it because external TLS and path routing are needed.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-005 | Customers receive HTTP 502 |
| DEV-021 | Kubernetes Service is unreachable |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: endpoint list for the Service, then an in-cluster request with a body check. |
| **Consultant:** impact, cost or continuity | Faster isolation of routing faults limits customer-facing error time. |
| **Architect:** alternative and deciding constraint | An alternative is exposing the Service through a cloud load balancer directly (type LoadBalancer). Fewer hops, but one load balancer per service. The number of services decides. |

<details>
<summary>Five interview questions</summary>

1. What does an empty endpoint list tell you?
2. How do targetPort and containerPort relate?
3. Why test from inside the cluster?
4. Why check the response body, not only the status?
5. When would you skip the Ingress layer?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
