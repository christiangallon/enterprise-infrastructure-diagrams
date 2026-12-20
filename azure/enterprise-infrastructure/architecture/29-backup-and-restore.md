# 29 · Backup and Restore

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Can we restore a VM, a database and a deleted file, and prove each restore with synthetic records?

[![Backup and Restore](29-backup-and-restore.png)](29-backup-and-restore.png)

Files: [editable source](29-backup-and-restore.drawio) · [SVG](29-backup-and-restore.svg) · [PNG](29-backup-and-restore.png) · [LinkedIn 1080 × 1350](../linkedin/29-backup-and-restore-linkedin.png)

> **Note:** Lab 10 · Backup & Disaster Recovery.

## Business impact

Customer account data must be recoverable after mistakes and attacks. A failing backup job (AZ-024) is only found when a restore is needed, unless someone checks.

## Components

| Component | Role in this view |
|---|---|
| Recovery Services vault | VM policy: daily |
| VM restore | to a new VM |
| Azure SQL PITR | within retention |
| Restore as new database | never overwrite |
| Blob versioning | + soft delete |
| Restore prior version |  |
| Verify synthetic records | counts and known rows |
| Restore proven |  |
| Backup job failed | AZ-024 |

## Numbered flow

1. VMs are backed up daily to a Recovery Services vault.
2. A VM restore creates a new VM rather than overwriting.
3. Azure SQL supports point-in-time restore within its retention period.
4. The restore is made as a new database.
5. Blob versioning and soft delete keep earlier versions of files.
6. A prior version can be restored.
7. Each restore is verified with synthetic records: counts and known rows.
8. A failed backup job means no recent recovery point; it must be found before it is needed.

## Failure symptom and next observation

- **Failure symptom:** A VM backup job reports failure.
- **Next diagnostic observation:** Read the job's error code: agent, snapshot or permission errors each point to a different fix.

## Proposed validation

Proposed: a quarterly restore test for each data type, compared with synthetic records. Not performed.

## Rollback condition

If a restored copy is connected to production by mistake, disconnect it and reconcile any writes.

## Design trade-off

Restoring to the side is slower and costs temporary resources but never destroys the current data.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-024 | Virtual machine backup fails |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: last successful recovery point per VM and the verification result per restore. |
| **Consultant:** impact, cost or continuity | Proven restores make recovery commitments credible to customers and auditors. |
| **Architect:** alternative and deciding constraint | An alternative is geo-redundant backup storage with cross-region restore. Survives a region loss, costs more. The regional recovery plan (view 30) decides. |

<details>
<summary>Five interview questions</summary>

1. Why restore to a new resource?
2. How do VM, SQL and blob restores differ?
3. What makes a restore 'proven'?
4. How would you detect a failing backup job early?
5. When is cross-region restore needed?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
