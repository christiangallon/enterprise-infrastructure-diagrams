# 21 · Secure Static Website

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Can visitors reach the public information site only through Front Door, while uploads use a separate endpoint?

[![Secure Static Website](21-secure-static-website.png)](21-secure-static-website.png)

Files: [editable source](21-secure-static-website.drawio) · [SVG](21-secure-static-website.svg) · [PNG](21-secure-static-website.png) · [LinkedIn 1080 × 1350](../linkedin/21-secure-static-website-linkedin.png)

> **Note:** Lab 05 · Secure Static Website.

## Business impact

The public information site carries Czar's product and regulatory notices. If visitors can bypass the WAF, or the origin breaks (AZ-016), the site is either exposed or down.

## Components

| Component | Role in this view |
|---|---|
| DNS | www.czar.example (fictional) |
| Front Door Premium | managed TLS + WAF |
| Private origin (proposed) | Private Link |
| Static website endpoint | $web container |
| Page served | cached at edge |
| Publisher pipeline | identity, not keys |
| Blob upload endpoint | separate from website endpoint |
| Front Door 502 | origin host or approval wrong |
| Direct origin access | blocked |

## Numbered flow

1. DNS points the fictional hostname at Front Door.
2. Front Door Premium terminates TLS with a managed certificate and applies the WAF.
3. A proposed Private Link origin reaches the storage account; the private endpoint connection must be approved, and support for the static website endpoint must be verified per region.
4. The static website endpoint serves the $web container.
5. Pages are cached at the edge.
6. The publisher pipeline uploads through the blob endpoint, a different hostname from the website endpoint.
7. A wrong origin host header or an unapproved private connection gives 502.
8. Direct requests to the origin are blocked.

## Failure symptom and next observation

- **Failure symptom:** Visitors receive 502 from Front Door.
- **Next diagnostic observation:** Check the origin's host header and the private endpoint connection's approval state.

## Proposed validation

Proposed: a written check that the origin uses the website endpoint hostname and that public access to the account is disabled. Not deployed; the private origin is a proposal pending service and region checks.

## Rollback condition

If an origin change causes 502s, restore the previous origin settings.

## Design trade-off

A private origin removes direct access but adds an approval step and region constraints. A public origin restricted to Front Door's service tag is simpler.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-016 | Azure Front Door returns HTTP 502 |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: origin host header and private endpoint connection state. |
| **Consultant:** impact, cost or continuity | A protected public site avoids defacement and keeps regulatory notices available. |
| **Architect:** alternative and deciding constraint | An alternative is Azure Static Web Apps. Simpler deployment, less control over the edge. The need for Front Door WAF rules decides. |

<details>
<summary>Five interview questions</summary>

1. Why are the website and blob endpoints different?
2. What causes a 502 from Front Door here?
3. Why use identity rather than account keys for uploads?
4. How do you block direct origin access?
5. When would Static Web Apps be enough?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
