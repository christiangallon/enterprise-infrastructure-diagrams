# 02 · VPC Network Architecture

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Can each tier reach only the next tier, on one port, and leave the VPC only through its own zone?

[![VPC Network Architecture](02-vpc-network-architecture.png)](02-vpc-network-architecture.png)

Files: [editable source](02-vpc-network-architecture.drawio) · [SVG](02-vpc-network-architecture.svg) · [PNG](02-vpc-network-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/02-vpc-network-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design. Address plan matches the Terraform (public 10.0.0.0/24 and 10.0.1.0/24, app 10.0.10.0/24 and 10.0.11.0/24, data 10.0.20.0/24 and 10.0.21.0/24); the Terraform app port is 8000, not 8080, and dev and staging use a single NAT gateway.

## Business impact

The team needs a network where only the load balancer and NAT gateways are public, each tier can reach the next on one port, AWS APIs are reached privately, and the corporate network is reachable through the Transit Gateway. A route or rule added by hand can put the database on the internet, or send all egress through one AZ so a single NAT failure takes both zones down.

## Components

| Component | Role in this view |
|---|---|
| Public subnets | ALB nodes and NAT gateways only · 0.0.0.0/0 → igw |
| App subnets | one route table per AZ · egress via the local NAT |
| Data subnets | no default route · only 172.16.0.0/12 → TGW |
| VPC endpoints | S3 gateway endpoint · ECR, Secrets, Logs interface endpoints |
| Transit Gateway | shared services VPC and corporate network over IPsec |

## Numbered flow

1. Internet clients reach the ALB nodes in Public A (10.0.0.0/24) and Public B (10.0.1.0/24) on 443 through the internet gateway igw-0a1b.
2. rt-public sends 0.0.0.0/0 to the internet gateway; only the ALB and NAT gateways live in these subnets.
3. The ALB forwards to the app tier in App A (10.0.10.0/24) and App B (10.0.11.0/24) on 8080.
4. rt-app-a and rt-app-b send 0.0.0.0/0 to the NAT gateway in the same AZ, so losing one AZ does not break egress in the other.
5. The app tier reaches Aurora and ElastiCache in Data A and Data B on 5432 and the Redis port.
6. rt-data has no default route. Its only non-local route is 172.16.0.0/12 to the Transit Gateway.
7. S3 is reached through a free gateway endpoint; ECR, Secrets Manager and CloudWatch Logs through interface endpoints.
8. Security groups chain alb-sg → app-sg → db-sg; network ACLs add a stateless subnet-level allow or deny.
9. The Transit Gateway connects the shared services VPC (10.1.0.0/16) and, over IPsec VPN, the corporate network (172.16.0.0/12).

## Failure symptom and next observation

- **Failure symptom:** A tier can reach something it should not, or instances in one zone lose outbound access.
- **Next diagnostic observation:** Read the effective route table and security group rules for one instance in the affected subnet and compare them with the intended chain alb → app → db.

Failure scenario: An engineer opens 5432 on db-sg to 10.0.0.0/16 to debug a connection. The ALB subnets can now reach the database. Nothing breaks, so it stays. The drift script flags it because db-sg should only allow app-sg as a source.

Diagnostic order:

1. Use VPC Reachability Analyzer from the source ENI to the destination to see which route or rule blocks or allows the path.
2. Check that the subnet is associated with the route table you expect, not the main route table.
3. Compare security group references (source = app-sg) with CIDR-based rules that may be too broad.
4. Read VPC Flow Logs for REJECT records on the destination port to separate security group from NACL problems.

## Proposed validation

Proposed: run Reachability Analyzer for four paths (internet to ALB allowed, internet to app denied, app to db allowed, ALB to db denied) in a non-production VPC. Not run.

## Rollback condition

If a network change opens the data tier to any source other than the app security group, revert that rule before investigating further.

## Design trade-off

One NAT gateway per AZ costs more than a single shared one, but a shared NAT makes the other AZ depend on it. The design pays for two in production; diagram 09 shows dev using one shared NAT to save money.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-001 | Private subnet has no route to NAT gateway (VPC) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | A script compares every route table and security group with the intended layout (rt-public, rt-app-a, rt-app-b, rt-data; alb-sg → app-sg → db-sg) and reports differences. |
| **Consultant:** impact, cost or continuity | A route or rule added by hand can put the database on the internet, or send all egress through one AZ so a single NAT failure takes both zones down. Network cost drivers (NAT data processing, cross-AZ traffic, interface endpoints per AZ) and how much isolation the business needs. |
| **Architect:** alternative and deciding constraint | Current decision: Three tiers across two AZs with a /24 per tier per AZ, a route table per app subnet so egress stays in-zone, and a data tier with no default route at all. Alternative: Use one shared NAT gateway, as dev and staging do in the Terraform. It halves NAT cost but makes both zones depend on one. Whether production must survive a zone loss with outbound access intact decides. |

<details>
<summary>Five interview questions</summary>

1. Why does each app subnet have its own route table?
2. What is the difference between a security group and a network ACL?
3. Why does the data tier have no default route?
4. When would you choose an interface endpoint over the NAT gateway?
5. How would you plan CIDRs so this VPC can later connect to others through the Transit Gateway?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
