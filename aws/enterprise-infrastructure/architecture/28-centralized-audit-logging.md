# 28 · Centralized Audit Logging

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Does every API call reach protected storage that only auditors can read?

[![Centralized Audit Logging](28-centralized-audit-logging.png)](28-centralized-audit-logging.png)

Files: [editable source](28-centralized-audit-logging.drawio) · [SVG](28-centralized-audit-logging.svg) · [PNG](28-centralized-audit-logging.png) · [LinkedIn 1080 × 1350](../linkedin/28-centralized-audit-logging-linkedin.png)

## Business impact

After a security incident at the fictional fintech, investigators need a trustworthy record of who changed what. If the people being investigated could edit those logs, the record is worthless.

## Components

| Component | Role in this view |
|---|---|
| API call | e.g. ModifySecurityGroupRules |
| Organization trail | every account, every region |
| Audit bucket | versioned · KMS · SCP protected |
| Bucket + key policy | CloudTrail writes, auditors read |
| Audit reader role | read-only, no delete |
| Application logs | CloudWatch Logs, workload account |
| Logs not arriving | bucket or key policy denies |
| Check trail status | last delivery error |

## Numbered flow

1. A person or role makes an API call in the workload account.
2. An organization trail records calls in every account and region (proposed; the repository's logging module configures a trail per environment).
3. CloudTrail delivers to a versioned, KMS-encrypted audit bucket in a separate log archive account.
4. The bucket policy and key policy allow CloudTrail to write and the audit reader role to read; an SCP protects the trail and buckets.
5. Auditors read with a read-only role that cannot delete.
6. Application logs stay in CloudWatch Logs in the workload account; they are not audit records.
7. If delivery is denied, the trail reports a last delivery error.

## Failure symptom and next observation

- **Failure symptom:** CloudTrail events stop appearing in the log archive bucket.
- **Next diagnostic observation:** Read the trail's status for the latest delivery error, then compare the bucket and key policies with the trail's ARN and account.

## Proposed validation

Proposed: in a sandbox organization, make one tagged API call and confirm it lands in the archive bucket within the expected delivery time. The SCP template protect-audit-logging exists in the project repository.

## Rollback condition

If a policy change stops delivery, restore the previous bucket or key policy version; a gap in audit logs is itself a finding.

## Design trade-off

A separate log archive account protects integrity but adds cross-account policies to maintain. The design accepts that for audit records only.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-032 | CloudTrail logs not arriving in log archive account (Logging) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: trail status delivery fields and the newest object timestamp in the archive bucket. |
| **Consultant:** impact, cost or continuity | Tamper-resistant audit logs shorten investigations and satisfy regulators that ask who changed customer-data controls. |
| **Architect:** alternative and deciding constraint | An alternative is CloudTrail Lake for queryable storage instead of S3. It simplifies queries but changes the cost model and retention controls. Query volume and retention length decide. |

<details>
<summary>Five interview questions</summary>

1. Why keep audit logs in a different account?
2. Why are application logs not audit records?
3. Which two policies must allow CloudTrail delivery?
4. How would you detect a gap in audit logs?
5. What does an SCP add on top of the bucket policy?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
