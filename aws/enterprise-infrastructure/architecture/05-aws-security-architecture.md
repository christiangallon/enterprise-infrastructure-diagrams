# 05 · AWS Security Architecture

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Which security layer stops each kind of attack, and which layer only detects it?

[![AWS Security Architecture](05-aws-security-architecture.png)](05-aws-security-architecture.png)

Files: [editable source](05-aws-security-architecture.drawio) · [SVG](05-aws-security-architecture.svg) · [PNG](05-aws-security-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/05-aws-security-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design.

## Business impact

The company must protect customer data in Aurora and S3 against internet attacks, stolen credentials, vulnerable images and insider mistakes, and show auditors that controls are monitored. If one control fails and nothing else stands behind it, a single mistake exposes customer data.

## Components

| Component | Role in this view |
|---|---|
| Perimeter | Shield, WAF, CloudFront + ACM |
| Network | security groups, Network Firewall, VPC endpoints |
| Identity | Identity Center SSO + MFA, roles, SCPs |
| Workload | Inspector, ECR scanning, Systems Manager |
| Data | KMS keys, Secrets Manager rotation, Macie |
| Detect → respond | GuardDuty → Security Hub → EventBridge → Lambda |

## Numbered flow

1. Perimeter: AWS Shield and WAF stop DDoS and bad L7 traffic; CloudFront with ACM enforces TLS 1.2+ and origin access control.
2. Network: only the ALB is reachable; security groups allow named ports, Network Firewall filters egress domains, and VPC endpoints keep AWS API calls off the internet.
3. Identity: people use IAM Identity Center with SSO and MFA, workloads use roles, and SCPs set org-wide guardrails. No long-lived keys.
4. Workload: Inspector and ECR scanning block vulnerable images; Systems Manager patches and gives shell access without SSH.
5. Data: KMS customer-managed keys, Secrets Manager rotation and Macie for PII in S3 protect the data itself.
6. Detection: CloudTrail, Config and VPC Flow Logs feed GuardDuty, Inspector and Macie, which send findings to Security Hub.
7. EventBridge rules route high-severity findings to Lambda remediation and SNS paging.
8. The security team triages and investigates root cause with Amazon Detective.
9. Example: GuardDuty flags crypto-mining from a task; EventBridge triggers Lambda to move it to a quarantine security group.

## Failure symptom and next observation

- **Failure symptom:** A security finding appears and the team cannot tell which preventive layer should have stopped it.
- **Next diagnostic observation:** Classify the finding by layer (perimeter, network, identity, workload, data) and read the matching control's configuration.

Failure scenario: An SCP blocks CloudTrail changes in workload accounts, but a new account is created outside the Workloads OU and has no such SCP. A developer disables logging there and nothing alerts. Config's org-wide rule for CloudTrail enabled would catch it.

Diagnostic order:

1. Check which OU the account is in and which SCPs apply.
2. Look for the finding in Security Hub, then follow it to the source service (GuardDuty, Config, Inspector).
3. Check the EventBridge rule's metrics to see whether it matched and invoked the Lambda.
4. Read the Lambda logs and CloudTrail to confirm the remediation actually changed the resource.

## Proposed validation

Proposed: in a sandbox account, generate GuardDuty sample findings and confirm the EventBridge rule, Lambda and SNS path fires as designed. Not run.

## Rollback condition

If a new preventive control blocks legitimate portal traffic, roll it back to detect-only mode and tune before re-enabling.

## Design trade-off

Automatic remediation contains threats in seconds, but a false positive can isolate a healthy production task. The design auto-remediates only narrow, high-confidence findings and pages a human for the rest.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-033 | GuardDuty finding: unusual API calls (GuardDuty) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Security Hub's score and open high-severity findings are reviewed weekly; each automated remediation writes an event that is checked against a ticket. |
| **Consultant:** impact, cost or continuity | If one control fails and nothing else stands behind it, a single mistake exposes customer data. How the layers map to the company's compliance obligations and how results are reported to leadership. |
| **Architect:** alternative and deciding constraint | Current decision: Five independent layers (perimeter, network, identity, workload, data) plus a detect-and-respond pipeline that runs all the time. Alternative: Start with the Terraform's current set (security groups, IAM, KMS, flow logs) and keep WAF, GuardDuty, Security Hub and Config proposed, as the example variables do. Lower cost and noise; a regulator or customer requirement for continuous detection decides. |

<details>
<summary>Five interview questions</summary>

1. Why is defense in depth needed if the perimeter blocks most attacks?
2. What do SCPs control that IAM policies in the account cannot?
3. Which findings would you remediate automatically, and which would you page on?
4. How does Session Manager remove the need for SSH and bastion hosts?
5. What does Macie find, and what does it not cover?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
