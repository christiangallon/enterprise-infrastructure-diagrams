# 26 · Backup Job and Database Restore

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Can we prove the backup worked and restore a point in time without touching production?

[![Backup Job and Database Restore](26-backup-job-and-database-restore.png)](26-backup-job-and-database-restore.png)

Files: [editable source](26-backup-job-and-database-restore.drawio) · [SVG](26-backup-job-and-database-restore.svg) · [PNG](26-backup-job-and-database-restore.png) · [LinkedIn 1080 × 1350](../linkedin/26-backup-job-and-database-restore-linkedin.png)

## Business impact

If a customer record is deleted by mistake, the portal team must restore it without overwriting the live database and without guessing whether the backup is good.

## Components

| Component | Role in this view |
|---|---|
| AWS Backup plan | daily + weekly rules (proposed on) |
| Backup vault | KMS encrypted |
| Job status | COMPLETED is the evidence |
| Choose point in time | within RDS retention 7 / 14 days |
| Restore to new instance | isolated, never over prod |
| Job FAILED | role, selection or window |
| Reconcile records | synthetic rows before/after |
| Cutover decision | owner approves or rejects |
| Records missing | pick an earlier point |

## Numbered flow

1. An AWS Backup plan runs daily and weekly rules (the repository keeps enable_backup off in examples; shown as proposed on).
2. Recovery points are written to a KMS-encrypted vault.
3. Each job's status is the completion evidence; only COMPLETED counts.
4. For a deletion, choose a point in time inside the RDS backup retention (7 days in dev and staging, 14 in prod).
5. Restore to a new, isolated instance; never over production.
6. Reconcile synthetic records before and after the deletion time.
7. If they match, the owner decides how to bring the rows back; if not, pick an earlier point.

## Failure symptom and next observation

- **Failure symptom:** A backup job shows FAILED, or a restore is requested and nobody knows whether the backups are usable.
- **Next diagnostic observation:** Read the failed job's status message: an IAM role error, a resource missing from the selection, and a window conflict each point to a different fix.

## Proposed validation

Proposed: monthly, restore the latest recovery point to an isolated instance and compare a known set of synthetic rows. Not performed; no AWS environment was used.

## Rollback condition

If a restored instance is connected to the portal by mistake, disconnect it immediately and reconcile writes made to it.

## Design trade-off

Restoring to a new instance is safer but slower and costs a second database while it runs. The design accepts that over in-place restores.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-028 | AWS Backup job failed (AWS Backup) |
| TKT-029 | Accidental data deletion requires point-in-time recovery (Database) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the job status, the latest restorable time, and a row count comparison on the restored instance. |
| **Consultant:** impact, cost or continuity | Proven restores turn 'we have backups' into evidence an auditor and a customer can rely on. |
| **Architect:** alternative and deciding constraint | An alternative is relying on RDS automated backups alone. It is simpler but gives no cross-account copy or central reporting. A requirement to survive account compromise decides. |

<details>
<summary>Five interview questions</summary>

1. Why is a COMPLETED job status not the same as a proven restore?
2. Why restore to a new instance instead of in place?
3. How do you choose the point in time for a deletion?
4. What would you reconcile after a restore?
5. When would cross-account backup copies be required?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
