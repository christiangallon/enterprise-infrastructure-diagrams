# 01 · Enterprise AWS Architecture

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Which failure domain (zone, region or account) does each part of the portal survive?

[![Enterprise AWS Architecture](01-enterprise-aws-architecture.png)](01-enterprise-aws-architecture.png)

Files: [editable source](01-enterprise-aws-architecture.drawio) · [SVG](01-enterprise-aws-architecture.svg) · [PNG](01-enterprise-aws-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/01-enterprise-aws-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design.

## Business impact

An example company runs a customer web and mobile app. It needs the app to survive the loss of a data center, keep customer data private, reach on-premises systems over an encrypted link, and give admins one controlled way into every account. If one zone, one service or one account mistake can take the customer app down, every outage is a revenue and trust problem.

## Components

| Component | Role in this view |
|---|---|
| Edge | Route 53, CloudFront, AWS WAF and Shield |
| Application Load Balancer | spans both Availability Zones |
| ECS Fargate in private subnets | web and API tasks in us-east-1a and 1b |
| Aurora + ElastiCache | writer, failover reader, Redis replica |
| us-west-2 pilot light | Aurora Global Database, S3 replica, ECS at 0 |
| Multi-account foundation | Organizations, SCPs, Identity Center, central logs |

## Numbered flow

1. Customers resolve the app name in Route 53, which returns a CloudFront alias.
2. CloudFront terminates TLS at the edge; AWS WAF and Shield inspect the request before it goes further.
3. Static assets come from S3 as a CloudFront origin. API calls go to the Application Load Balancer, which spans both AZs.
4. The ALB forwards to ECS Fargate tasks in private app subnets (10.0.10.0/24 and 10.0.11.0/24).
5. Tasks read and write Aurora PostgreSQL (writer in us-east-1a, reader for failover in us-east-1b) and cache in ElastiCache Redis.
6. Outbound calls leave through a NAT gateway per AZ; AWS APIs (S3, ECR, Secrets Manager, CloudWatch) are reached through VPC endpoints.
7. Employees and the corporate data center connect over Site-to-Site VPN or Direct Connect.
8. Data replicates to us-west-2: Aurora Global Database (async), S3 Cross-Region Replication, and an ECS service scaled to zero as a pilot light.
9. Every account sits under AWS Organizations; IAM Identity Center provides SSO, and the Log Archive and Security accounts collect CloudTrail, Config, GuardDuty and Security Hub findings.

## Failure symptom and next observation

- **Failure symptom:** The portal fails in one zone, one region, or after a change in one account, and nobody can say which boundary should have contained it.
- **Next diagnostic observation:** Compare ALB target health per Availability Zone first: one unhealthy zone points at the zone boundary; both unhealthy points at the application, the region or an account-level change.

Failure scenario: Someone removes the S3 VPC endpoint route from one private route table. Tasks in that AZ now reach S3 through the NAT gateway: it still works, so nobody notices, but NAT data charges rise and S3 bucket policies that require the endpoint start denying requests from that AZ only.

Diagnostic order:

1. Compare ALB target health per AZ to see whether the problem is limited to one zone.
2. Check the private route tables for the S3 gateway endpoint and the 0.0.0.0/0 route to the local NAT gateway.
3. Read CloudTrail in the Log Archive account for recent route-table or endpoint changes.
4. Check VPC Flow Logs for traffic to S3 public ranges leaving through the NAT gateway.

## Proposed validation

Proposed: run a game day in a non-production copy that stops all tasks in one AZ and confirm the ALB keeps serving from the other; separately check Aurora Global Database replication lag in CloudWatch. Not run; the platform is an example design.

## Rollback condition

If a proposed regional or account change increases blast radius in a game day, return to the single-region two-AZ baseline the Terraform builds today.

## Design trade-off

A pilot light in us-west-2 costs far less than a second full stack, but recovery takes longer because compute must scale from zero and the Aurora secondary must be promoted. Diagram 06 shows the warm-standby option for the tier that needs faster recovery.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | A scheduled Route 53 health check and a synthetic request through CloudFront confirm the primary path; a separate check confirms the us-west-2 replicas are current. |
| **Consultant:** impact, cost or continuity | If one zone, one service or one account mistake can take the customer app down, every outage is a revenue and trust problem. What the platform costs to run, how much a regional outage would cost the business, and whether pilot light is enough for the app's tier. |
| **Architect:** alternative and deciding constraint | Current decision: Production runs in two AZs in us-east-1 with private app and data subnets, a pilot-light copy in us-west-2, and every account governed by AWS Organizations, Control Tower and SCPs. Alternative: Run the portal as the Terraform builds it today: one region and two AZs, with backups as the only regional recovery. It is cheaper and simpler. A business recovery target shorter than a backup restore would justify the second region. |

<details>
<summary>Five interview questions</summary>

1. Why put the ECS tasks and the database in private subnets?
2. What does a VPC endpoint give you that the NAT gateway does not?
3. What has to happen in us-west-2 before it can serve traffic in a pilot-light design?
4. Why separate Log Archive and Security accounts from the workload account?
5. Where would you put AWS WAF, and what does it not protect against?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
