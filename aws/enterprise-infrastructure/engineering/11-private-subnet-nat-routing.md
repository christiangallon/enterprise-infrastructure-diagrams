# 11 · Private Subnet NAT Routing

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Does a private app instance have a working outbound route to the internet?

[![Private Subnet NAT Routing](11-private-subnet-nat-routing.png)](11-private-subnet-nat-routing.png)

Files: [editable source](11-private-subnet-nat-routing.drawio) · [SVG](11-private-subnet-nat-routing.svg) · [PNG](11-private-subnet-nat-routing.png) · [LinkedIn 1080 × 1350](../linkedin/11-private-subnet-nat-routing-linkedin.png)

## Business impact

When a private app instance loses its outbound route, the Customer Financial Portal may keep serving pages while patching, image pulls and agent check-ins quietly fail in one zone. The portal looks healthy until the next release or security patch needs that path.

## Components

| Component | Role in this view |
|---|---|
| App instance (AZ a) | private app subnet 10.0.10.0/24 |
| Route table app-a | 0.0.0.0/0 → nat-0 |
| NAT gateway nat-0 | public subnet 10.0.0.0/24 |
| Public route table | 0.0.0.0/0 → igw |
| Internet gateway | VPC edge |
| Patch repository | public HTTPS endpoint (fictional) |
| App instance (AZ b) | private app subnet 10.0.11.0/24 |
| Route table app-b | 10.0.0.0/16 local only |
| Outbound HTTPS times out | patch download fails in AZ b only |
| Compare associations | effective routes: app-a vs app-b |
| Restore default route | reviewed Terraform change |
| Re-test from AZ b | same check that passes in AZ a |

## Numbered flow

1. An app instance in AZ a sends outbound HTTPS. Its subnet is associated with route table app-a.
2. Route table app-a matches 0.0.0.0/0 and sends the packet to NAT gateway nat-0 (dev runs one shared gateway).
3. nat-0 sits in public subnet 10.0.0.0/24 and translates the source address.
4. The public route table sends 0.0.0.0/0 to the internet gateway.
5. The patch repository replies along the return path to the instance.
6. In AZ b, route table app-b holds only the local 10.0.0.0/16 route, so outbound HTTPS has no match and times out.
7. Compare the two subnet associations and their effective routes before touching the shared NAT gateway.
8. If the default route is missing, restore it through a reviewed Terraform change, then repeat the same check from AZ b.

## Failure symptom and next observation

- **Failure symptom:** Instances in one zone cannot download patches or reach public endpoints, while the same check from the other zone succeeds. Systems Manager may still work if private endpoints are configured.
- **Next diagnostic observation:** Read the route table associated with the affected subnet. A missing 0.0.0.0/0 entry points to routing; a present route with a failing NAT gateway points elsewhere.

## Proposed validation

Proposed: a Terraform test asserting one default route per private app route table for each nat_mode (single, per_az, disabled). The repository's networking tests include a TKT-001 regression file; this gallery has not re-run it.

## Rollback condition

If the restored route sends traffic somewhere unexpected (wrong NAT gateway or a gateway in another zone in prod), revert the change and keep the affected zone out of service until the plan is reviewed.

## Design trade-off

One shared NAT gateway in dev and staging saves money, but makes AZ b depend on a gateway in AZ a. Prod uses one gateway per zone (nat_mode = per_az) so egress survives a zone failure.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-001 | Private subnet has no route to NAT gateway (VPC) |
| TKT-020 | SSM Session Manager cannot connect (Systems Manager) |
| TKT-023 | NAT gateway data processing spike (Networking cost) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | From an instance in each zone, run the same outbound HTTPS check and compare the effective route tables. One table without a default route is the observable defect. |
| **Consultant:** impact, cost or continuity | A silent loss of egress delays security patches for part of the fleet, which is a compliance and risk issue even before customers notice anything. |
| **Architect:** alternative and deciding constraint | The alternative is no NAT at all: private endpoints for every AWS service the instances need. That removes NAT cost and internet egress, but breaks anything that needs public package repositories. A requirement for public downloads is the constraint that keeps NAT in the design. |

## Evidence boundary

The project repository records a TKT-001 training write-up (`evidence/TKT-001.md` in `aws-enterprise-cloud-infrastructure`). It describes a fault introduced in a disposable copy and a local routing model, not a deployed incident. No AWS queries were run.

<details>
<summary>Five interview questions</summary>

1. Why does each private app subnet have its own route table in this design?
2. How would you tell a missing route from an unhealthy NAT gateway?
3. What still works for an instance with no default route if private endpoints exist?
4. Why can a single-NAT design make one zone depend on another?
5. What would a Terraform test assert to stop this from happening again?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
