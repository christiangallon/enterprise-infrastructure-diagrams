# 10 · Highly Available Web App

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** If one zone or one VM fails, do customers still reach the app and keep their session?

[![Highly Available Web App](10-highly-available-web-app.png)](10-highly-available-web-app.png)

Files: [editable source](10-highly-available-web-app.drawio) · [SVG](10-highly-available-web-app.svg) · [PNG](10-highly-available-web-app.png) · [LinkedIn 1080 × 1350](../linkedin/10-highly-available-web-app-linkedin.png)

> **Note:** Lab 03 · Highly Available Web App.

## Business impact

The customer account application must survive a zone failure without logging customers out mid-task. Sessions stored on one VM disappear with it.

## Components

| Component | Role in this view |
|---|---|
| Customer | HTTPS |
| Application Gateway WAF | TLS, probes |
| VM zone 1 | NGINX + app |
| VM zone 2 | NGINX + app |
| Azure SQL | private endpoint |
| Azure Managed Redis | shared sessions |
| Response | session kept |
| Zone 1 lost | probe removes VM |
| Zone 2 serves | session read from Redis |

## Numbered flow

1. Customers connect over HTTPS.
2. Application Gateway with WAF terminates TLS, inspects requests and probes each VM.
3. VMs run NGINX and the application in two zones of the scale set (view 16 covers scaling).
4. The application queries Azure SQL through a private endpoint.
5. Sessions are stored in Azure Managed Redis, not on the VM.
6. If zone 1 fails, the probe removes its VMs from the pool.
7. Zone 2 serves the next request and reads the session from Redis.

## Failure symptom and next observation

- **Failure symptom:** Customers are logged out whenever a VM is replaced.
- **Next diagnostic observation:** Check where the application stores session state: local memory or files on the VM explain lost sessions.

## Proposed validation

Proposed: in a test environment, stop one VM and confirm a signed-in synthetic user keeps the session. Not run; no environment exists.

## Rollback condition

If a change to session storage logs users out, revert to the previous session configuration before investigating.

## Design trade-off

An external session store adds a dependency and cost, but makes VMs replaceable. The design accepts it because scaling and zone loss both replace VMs.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-006 | Application Gateway reports unhealthy backends |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: a synthetic session survives the loss of the VM that created it. |
| **Consultant:** impact, cost or continuity | Customers keep working through a zone failure, which protects trust and support volume. |
| **Architect:** alternative and deciding constraint | An alternative is App Service with built-in zone redundancy instead of VMs. Less to manage, but less control over NGINX and the OS. Legacy dependencies on the VM decide. |

<details>
<summary>Five interview questions</summary>

1. Why store sessions outside the VM?
2. What does the Application Gateway probe decide?
3. How does a zone failure look to a customer here?
4. Why use a private endpoint for SQL?
5. When would App Service replace the VMs?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
