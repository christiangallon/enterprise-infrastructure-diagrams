# 28 · High Availability and Disaster Recovery

**Status:** Proposed design · **Category:** Architecture · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![High Availability and Disaster Recovery](28-high-availability-and-disaster-recovery.png)](28-high-availability-and-disaster-recovery.png)

Files: [editable source](28-high-availability-and-disaster-recovery.drawio) · [SVG](28-high-availability-and-disaster-recovery.svg) · [PNG](28-high-availability-and-disaster-recovery.png) · [LinkedIn 4:5 version](../linkedin/28-high-availability-and-disaster-recovery-linkedin.png) ([source](../linkedin/28-high-availability-and-disaster-recovery-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-015](../tickets.md#ai-015), [AI-033](../tickets.md#ai-033) |
| Ticket track | Enterprise AI architecture |

## Business problem

After a disaster, restoring an index without its permissions could expose data. Recovery must restore permissions first.

## Components

- Primary region with two zones
- Recovery region
- Backups and replication
- Permission snapshots
- Index rebuild
- Recovery checks

## Numbered flow

1. Declare the disaster.
2. Restore permissions; stay closed.
3. Restore the database or rebuild the index.
4. Run recovery checks.
5. Open read-only.
6. Review against proposed targets.

## Identity checks

- Fail closed if permissions cannot be restored.

## Trade-off

Fail-closed recovery delays service but prevents exposure.

## Failure scenario

Enterprise AI disaster recovery planning (AI-015); rebuild the index after restoring source permissions (AI-033).

## Troubleshooting steps

1. Compare index backup time with the latest permission change.
2. Re-apply labels from the snapshot.
3. Rebuild affected documents.

## Proposed validation

Restore a stale index in the lab; recovery checks must catch the outdated labels. Proposed, not run. RTO and RPO are proposals.

## Related tickets

- [AI-015](../tickets.md#ai-015): Enterprise AI disaster recovery planning
- [AI-033](../tickets.md#ai-033): Rebuild the index after restoring source permissions

## Three perspectives

- **AI engineer:** Script the runbook steps so they can be rehearsed.
- **AI consultant:** Recovery is predictable and safe. Ask which targets the business needs.
- **AI architect:** Documents are the source of truth; the index is rebuildable.

<details>
<summary>Five interview questions</summary>

1. Why restore permissions first?
2. What is fail closed?
3. When rebuild versus restore?
4. What do recovery checks cover?
5. How would you set RTO and RPO?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
