# 27 · Private Endpoint DNS

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Do office and spoke clients resolve the service name to the same private address?

[![Private Endpoint DNS](27-private-endpoint-dns.png)](27-private-endpoint-dns.png)

Files: [editable source](27-private-endpoint-dns.drawio) · [SVG](27-private-endpoint-dns.svg) · [PNG](27-private-endpoint-dns.png) · [LinkedIn 1080 × 1350](../linkedin/27-private-endpoint-dns-linkedin.png)

> **Note:** Lab 08 · Hybrid Hub-and-Spoke.

## Business impact

AZ-005: the application is healthy, but a private dependency is unreachable because one client network resolves its name to the public address.

## Components

| Component | Role in this view |
|---|---|
| Office client | on-premises DNS |
| Conditional forwarder | privatelink zone → resolver |
| DNS Private Resolver | inbound endpoint in hub |
| Private DNS zone | linked to hub VNet |
| Private endpoint | 10.30.2.5 (synthetic) |
| Spoke client | Azure-provided DNS |
| Zone linked to spoke? |  |
| Public IP returned | wrong answer |
| Then: route, port, identity | only after DNS is right |

## Numbered flow

1. An office client asks its on-premises DNS.
2. A conditional forwarder sends the privatelink zone to the hub's DNS Private Resolver.
3. The resolver's inbound endpoint queries the private DNS zone linked to the hub.
4. The zone's A record returns the endpoint's synthetic private IP.
5. A spoke client uses Azure-provided DNS; it gets the private answer only if the zone is linked to its network (or it uses the hub resolver).
6. If not, it receives the public IP.
7. Only after the answer is the expected private IP, check routing, the port and identity.

## Failure symptom and next observation

- **Failure symptom:** An application in one network cannot reach its database, while the same application elsewhere can.
- **Next diagnostic observation:** Resolve the service name from the affected client and compare the answer with the expected private IP.

## Proposed validation

Proposed: nslookup from an office test client and a spoke test client, compared with the endpoint's IP. Planned exercise AZ-005; not run; records are synthetic.

## Rollback condition

If a zone link or forwarder change breaks resolution, restore the previous configuration.

## Design trade-off

A central resolver in the hub gives one answer for every network but becomes a dependency for all of them.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-005 | Private endpoint DNS resolution fails |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the resolved IP from each client network. |
| **Consultant:** impact, cost or continuity | Consistent private name resolution prevents outages that look like application failures. |
| **Architect:** alternative and deciding constraint | An alternative is linking every private zone to every spoke and skipping the resolver. Simple for few spokes, unmanageable for many. The number of spokes and on-premises clients decides. |

<details>
<summary>Five interview questions</summary>

1. What does the conditional forwarder do?
2. Why can a spoke get the public IP?
3. What should you check after DNS returns the right IP?
4. Why use a DNS Private Resolver instead of DNS VMs?
5. How would you test resolution from both networks?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
