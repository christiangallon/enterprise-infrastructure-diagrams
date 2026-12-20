# 15 · Application Gateway Health

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Is the backend unhealthy because the probe is wrong, or because a dependency is down?

[![Application Gateway Health](15-application-gateway-health.png)](15-application-gateway-health.png)

Files: [editable source](15-application-gateway-health.drawio) · [SVG](15-application-gateway-health.svg) · [PNG](15-application-gateway-health.png) · [LinkedIn 1080 × 1350](../linkedin/15-application-gateway-health-linkedin.png)

> **Note:** Lab 03 · Highly Available Web App.

## Business impact

AZ-006 shows every backend unhealthy and customers get 502. Restarting VMs does not help if the probe itself is wrong.

## Components

| Component | Role in this view |
|---|---|
| Listener | HTTPS 443 |
| Path rule | /app/* → web pool |
| Backend pool | scale set VMs |
| Health probe | /health, expected 200 |
| Response | returns via gateway |
| Probe path wrong | 404, all backends down |
| SQL unavailable | deep probe fails everywhere |
| Compare probe vs direct curl | on one VM |

## Numbered flow

1. The HTTPS listener receives the request.
2. A path rule sends /app/* to the web backend pool.
3. The pool contains the scale set VMs.
4. A health probe calls /health and expects 200.
5. Healthy backends return responses through the gateway.
6. A wrong probe path returns 404 and marks every backend down.
7. A probe that checks the database marks every backend down when SQL is briefly unavailable.
8. Compare the probe result with a direct request on one VM.

## Failure symptom and next observation

- **Failure symptom:** Application Gateway shows all backends unhealthy.
- **Next diagnostic observation:** Read the backend health detail: a status-code mismatch points to the probe; a timeout points to the network or the application.

## Proposed validation

Proposed: review the probe path, port and expected codes against the application's health endpoint. Planned exercise AZ-006; not run.

## Rollback condition

If a probe change marks backends unhealthy, restore the previous probe settings.

## Design trade-off

A shallow probe keeps VMs in service when a dependency blinks but can route to a VM that cannot serve. The design probes the VM itself and monitors dependencies separately.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-006 | Application Gateway reports unhealthy backends |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: backend health reason and a direct request to /health on one VM. |
| **Consultant:** impact, cost or continuity | A correct probe avoids self-inflicted outages. |
| **Architect:** alternative and deciding constraint | An alternative is a deep probe that checks SQL and Redis. It catches broken VMs but couples availability to dependencies. How often dependencies fail briefly decides. |

<details>
<summary>Five interview questions</summary>

1. What does a status-code mismatch in backend health mean?
2. Why can a deep probe cause an outage?
3. How would you compare the probe with a direct request?
4. What is the return path for a response?
5. Where would you monitor dependencies instead?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
