# 19 · S3 Access and Retention

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Who can read a customer document, how is it protected, and when is it deleted?

[![S3 Access and Retention](19-s3-access-and-retention.png)](19-s3-access-and-retention.png)

Files: [editable source](19-s3-access-and-retention.drawio) · [SVG](19-s3-access-and-retention.svg) · [PNG](19-s3-access-and-retention.png) · [LinkedIn 1080 × 1350](../linkedin/19-s3-access-and-retention-linkedin.png)

## Business impact

Customer statements and documents carry legal retention requirements. Deleting them early is a compliance failure; keeping them readable by the wrong principal is a privacy incident.

## Components

| Component | Role in this view |
|---|---|
| Portal role | GetObject / PutObject |
| Bucket policy | TLS only · public access blocked |
| SSE-KMS | customer-managed key |
| Documents bucket | versioning enabled |
| Lifecycle | IA after 90 days · old versions expire |
| Delete request | creates a delete marker |
| Gone before retention | rule shorter than policy |
| Compare rule vs policy | days in rule vs records policy |
| Object Lock (proposed) | retention period enforced |
| Restore prior version | if within noncurrent window |

## Numbered flow

1. The portal role requests GetObject or PutObject on the documents bucket.
2. The bucket policy requires TLS; public access is blocked at the bucket.
3. Objects are encrypted with SSE-KMS, so the role also needs decrypt on the key (16).
4. Versioning keeps prior versions; a delete creates a delete marker.
5. Lifecycle moves documents to infrequent access after 90 days and expires noncurrent versions on a schedule.
6. If the lifecycle rule is shorter than the records policy, documents disappear early.
7. Compare the rule's days with the policy; propose Object Lock for documents that must not be deleted early.
8. A deleted object can be restored from its prior version while the noncurrent window lasts.

## Failure symptom and next observation

- **Failure symptom:** A synthetic customer document requested within its retention period is missing, or an access request is denied unexpectedly.
- **Next diagnostic observation:** List the object's versions and delete markers: a delete marker means a delete request; no versions at all means lifecycle expiry.

## Proposed validation

Proposed: a mock test asserting versioning enabled, public access blocked and lifecycle days that are not shorter than the stated retention. Object Lock is not configured in the repository and is shown as proposed.

## Rollback condition

If a lifecycle change shortens retention, revert it before its next daily evaluation; lifecycle deletions cannot be undone once versions expire.

## Design trade-off

Object Lock in compliance mode stops anyone, including administrators, deleting early. That also blocks legitimate corrections, so it suits only records with fixed legal periods.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-009 | Application cannot write to S3 documents bucket (S3) |
| TKT-030 | S3 objects deleted earlier than retention policy (S3) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: list-object-versions for one document and compare with the lifecycle configuration. |
| **Consultant:** impact, cost or continuity | Retention mistakes are found by auditors or customers, not monitoring; checking rules against the records policy prevents a regulatory finding. |
| **Architect:** alternative and deciding constraint | The alternative to lifecycle-plus-versioning is Object Lock. It enforces retention but needs a new bucket setting and careful legal holds. A legal requirement that records cannot be altered is the constraint that would force it. |

<details>
<summary>Five interview questions</summary>

1. How does versioning change what a delete does?
2. What is the difference between a lifecycle rule and Object Lock?
3. Why does an S3 read also need KMS permission here?
4. How would you prove a document was deleted by lifecycle, not by a person?
5. When would compliance-mode retention be the wrong choice?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
