# 05 · AWS Security Architecture

**Status:** Proposed design · **Category:** Architecture · **Set:** AWS Enterprise Infrastructure · [Back to the set](../README.md)

[![AWS Security Architecture](05-aws-security-architecture.png)](05-aws-security-architecture.png)

Files: [editable source](05-aws-security-architecture.drawio) · [SVG](05-aws-security-architecture.svg) · [PNG](05-aws-security-architecture.png) · [LinkedIn 4:5 version](../linkedin/05-aws-security-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Security Hub's score and open high-severity findings are reviewed weekly; each automated remediation writes an event that is checked against a ticket. |
| **Business consequence** | If one control fails and nothing else stands behind it, a single mistake exposes customer data. |
| **Architectural decision** | Five independent layers (perimeter, network, identity, workload, data) plus a detect-and-respond pipeline that runs all the time. |

## Business problem

The company must protect customer data in Aurora and S3 against internet attacks, stolen credentials, vulnerable images and insider mistakes, and show auditors that controls are monitored.

## Walkthrough

1. Perimeter: AWS Shield and WAF stop DDoS and bad L7 traffic; CloudFront with ACM enforces TLS 1.2+ and origin access control.
2. Network: only the ALB is reachable; security groups allow named ports, Network Firewall filters egress domains, and VPC endpoints keep AWS API calls off the internet.
3. Identity: people use IAM Identity Center with SSO and MFA, workloads use roles, and SCPs set org-wide guardrails. No long-lived keys.
4. Workload: Inspector and ECR scanning block vulnerable images; Systems Manager patches and gives shell access without SSH.
5. Data: KMS customer-managed keys, Secrets Manager rotation and Macie for PII in S3 protect the data itself.
6. Detection: CloudTrail, Config and VPC Flow Logs feed GuardDuty, Inspector and Macie, which send findings to Security Hub.
7. EventBridge rules route high-severity findings to Lambda remediation and SNS paging.
8. The security team triages and investigates root cause with Amazon Detective.
9. Example: GuardDuty flags crypto-mining from a task; EventBridge triggers Lambda to move it to a quarantine security group.

## Design trade-off

Automatic remediation contains threats in seconds, but a false positive can isolate a healthy production task. The design auto-remediates only narrow, high-confidence findings and pages a human for the rest.

## Realistic failure

An SCP blocks CloudTrail changes in workload accounts, but a new account is created outside the Workloads OU and has no such SCP. A developer disables logging there and nothing alerts. Config's org-wide rule for CloudTrail enabled would catch it.

## Troubleshooting steps

1. Check which OU the account is in and which SCPs apply.
2. Look for the finding in Security Hub, then follow it to the source service (GuardDuty, Config, Inspector).
3. Check the EventBridge rule's metrics to see whether it matched and invoked the Lambda.
4. Read the Lambda logs and CloudTrail to confirm the remediation actually changed the resource.

## Proposed validation check

Proposed: in a sandbox account, generate GuardDuty sample findings and confirm the EventBridge rule, Lambda and SNS path fires as designed. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Which service detects what, and how a finding turns into an automated action. |
| **Consultant** | How the layers map to the company's compliance obligations and how results are reported to leadership. |
| **Architect** | Whether each layer can fail without exposing data, and where layers depend on each other. |

<details>
<summary>Five interview questions</summary>

1. Why is defense in depth needed if the perimeter blocks most attacks?
2. What do SCPs control that IAM policies in the account cannot?
3. Which findings would you remediate automatically, and which would you page on?
4. How does Session Manager remove the need for SSH and bastion hosts?
5. What does Macie find, and what does it not cover?

</details>

<sub>Christian Gallon · Proposed design · example AWS platform · sizes and costs are illustrative. Nothing shown here has been deployed or measured.</sub>
