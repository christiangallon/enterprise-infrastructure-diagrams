# Featured walkthrough · AZ-005: private endpoint DNS resolution fails

**Status:** Proposed design · **Category:** Featured · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Does each client's answer match the expected private address?

[![Featured walkthrough: AZ-005](featured-az-005-private-endpoint-dns.png)](featured-az-005-private-endpoint-dns.png)

Files: [editable source](featured-az-005-private-endpoint-dns.drawio) · [SVG](featured-az-005-private-endpoint-dns.svg) · [PNG](featured-az-005-private-endpoint-dns.png)

## Business impact

The customer application is healthy, yet a private dependency is unreachable from one network. Without a disciplined order of checks, the team changes firewall rules or permissions that were never the problem.

## Components

| Component | Role in this view |
|---|---|
| Healthy client | spoke A (synthetic) |
| Hub resolver | zone linked |
| Answer 10.30.2.5 | matches endpoint |
| Affected client | office (synthetic) |
| Resolver path | forwarder? zone? record? |
| Answer ≠ 10.30.2.5 | e.g. public address |
| Answer matches? | compare with endpoint IP |
| Route check | next hop to endpoint |
| Transport check | TCP to service port |
| Identity check | data-plane permission |
| Control: DNS correct, access denied | proposed |
| Stop: fix resolution first | fix not disclosed |

## Numbered flow

1. Place a healthy client (a spoke network) and an affected client (the office) beside the same private endpoint. All records are synthetic.
2. Trace the healthy client: hub resolver, linked private zone, A record, answer 10.30.2.5.
3. Trace the affected client hop by hop: its resolver, any forwarder, which zone answers, which record, which IP.
4. Ask whether the answer matches the endpoint's private address.
5. If it does not, stop: the issue is resolution. The learner's fix is left undisclosed.
6. Only when the answer matches, check the route (next hop), then transport (a TCP connection to the service port), then identity (data-plane permission).
7. A proposed control case has DNS correct and the route open, but access fails on identity, showing why DNS is only the first check.

## Failure symptom and next observation

- **Failure symptom:** The application works from spoke A but its database calls time out from the office network.
- **Next diagnostic observation:** Resolve the service name from the affected client and compare the answer with the endpoint's private IP.

## Proposed validation

Proposed: offline exercise with synthetic DNS records for both clients, recording each hop's answer. Planned exercise AZ-005; not run.

## Rollback condition

Revert any DNS or forwarding change that makes the healthy client's answer differ from the endpoint IP.

## Design trade-off

Checking DNS before anything else feels slow when users are waiting, but it prevents changes to firewalls and permissions that were never broken.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-005 | Private endpoint DNS resolution fails |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the resolved address from each client, then next hop, TCP connect and authorization result in that order. |
| **Consultant:** impact, cost or continuity | A fixed diagnostic order shortens outages that look like application failures and avoids risky unnecessary changes. |
| **Architect:** alternative and deciding constraint | An alternative is hosting all name resolution on Azure (clients use the hub resolver directly over VPN). Fewer hops, but office DNS policies must change. Who owns office DNS decides. |

## Evidence boundary

All addresses and records are synthetic. The resolution of this exercise is intentionally left out of the gallery.

<details>
<summary>Five interview questions</summary>

1. Why compare the answer with the endpoint IP before anything else?
2. Which hops can return a public answer for a privatelink name?
3. Why check the route before transport, and transport before identity?
4. What does the control case teach?
5. How would you test this offline without any Azure resources?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
