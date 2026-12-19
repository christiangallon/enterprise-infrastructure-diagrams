# 08 · Automated Rollback

**Status:** Proposed design · **Category:** Engineering · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![Automated Rollback](08-automated-rollback.png)](08-automated-rollback.png)

Files: [editable source](08-automated-rollback.drawio) · [SVG](08-automated-rollback.svg) · [PNG](08-automated-rollback.png) · [LinkedIn 4:5 version](../linkedin/08-automated-rollback-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Rollback rules are agreed before each release, and every automatic rollback opens an incident with a timeline, so its decisions can be reviewed. |
| **Business consequence** | A manual rollback (notice, find, decide, redeploy) typically takes 30-60 minutes of customer impact. |
| **Architectural decision** | Watch every release against agreed health signals and thresholds; when a breach holds for its window, restore the previous version by the fastest safe mechanism. |

## Business problem

When a payments/api release goes wrong at night, it takes the on-call engineer a long time to notice, diagnose and redeploy the old version.

## Walkthrough

1. Deploy v1.9 while v1.8 is kept ready.
2. Watch health signals: Kubernetes probes, SLO burn rate, p99 latency against the previous version, synthetic journeys every minute and business KPIs.
3. Detect a breach that holds for N minutes, not a blip.
4. Roll back automatically by the fastest safe path: feature flag off, traffic shift, rollout undo, GitOps revert or infrastructure revert.
5. Verify recovery: signals back to normal, then an incident is opened.
6. Example: T+0:00 canary 10%; T+3:10 5xx on v1.9 rises to 4%; T+4:10 burn-rate alert holds; T+4:20 traffic shifts back; T+5:30 error rate at baseline; T+6:00 timeline posted.
7. Databases roll forward: migrations are backward-compatible and down scripts are never run automatically.
8. Fix forward: the next release goes through the same loop.

## Design trade-off

Fast, automatic rollback limits impact but may roll back a good release on a noisy signal. The design requires the breach to hold for a window and uses several signals.

## Realistic failure

v1.9 also ran a migration that dropped a column. The rollback to v1.8 succeeds, but v1.8 fails because the column is gone. Backward-compatible migrations are the precondition for automatic rollback.

## Troubleshooting steps

1. Read the rollout controller's events to see which rule triggered.
2. Compare the triggering signal for both versions over the window.
3. Confirm which mechanism ran (flag, traffic, undo, revert) and that it completed.
4. Check the migration history if the old version fails after rollback.

## Proposed validation check

Proposed: inject errors into a canary in staging and measure time from breach to recovery. The 6-minute timeline is an illustrative example, not a measurement.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Signals, thresholds, windows and rollback mechanisms by layer. |
| **Consultant** | Customer impact time and on-call load compared with manual rollback. |
| **Architect** | Which rollback path fits each layer, and why databases roll forward. |

<details>
<summary>Five interview questions</summary>

1. Why require a breach to hold for a window before rolling back?
2. Which rollback mechanism is fastest, and when can you not use it?
3. Why should database migrations be backward-compatible?
4. What business KPI would you watch for a payments service?
5. What happens after an automatic rollback?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
