# 08 · Automated Rollback

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Can we return to the last healthy digest, and do we know the data is compatible before we do?

[![Automated Rollback](08-automated-rollback.png)](08-automated-rollback.png)

Files: [editable source](08-automated-rollback.drawio) · [SVG](08-automated-rollback.svg) · [PNG](08-automated-rollback.png) · [LinkedIn 1080 × 1350](../linkedin/08-automated-rollback-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run.

## Business impact

When a payments/api release goes wrong at night, it takes the on-call engineer a long time to notice, diagnose and redeploy the old version. A manual rollback (notice, find, decide, redeploy) typically takes 30-60 minutes of customer impact.

## Components

| Component | Role in this view |
|---|---|
| Deploy v1.9 | v1.8 kept ready |
| Health signals | probes, SLO burn rate, p99, synthetics, KPIs |
| Roll back | flag off · traffic shift · rollout undo · Git revert |
| Verify recovery | signals back to normal |
| Incident + fix forward | timeline posted; next release uses the same loop |

## Numbered flow

1. Deploy v1.9 while v1.8 is kept ready.
2. Watch health signals: Kubernetes probes, SLO burn rate, p99 latency against the previous version, synthetic journeys every minute and business KPIs.
3. Detect a breach that holds for N minutes, not a blip.
4. Roll back automatically by the fastest safe path: feature flag off, traffic shift, rollout undo, GitOps revert or infrastructure revert.
5. Verify recovery: signals back to normal, then an incident is opened.
6. Example: T+0:00 canary 10%; T+3:10 5xx on v1.9 rises to 4%; T+4:10 burn-rate alert holds; T+4:20 traffic shifts back; T+5:30 error rate at baseline; T+6:00 timeline posted.
7. Databases roll forward: migrations are backward-compatible and down scripts are never run automatically.
8. Fix forward: the next release goes through the same loop.

## Failure symptom and next observation

- **Failure symptom:** An emergency rollback is needed (DEV-025) and nobody is sure which digest was last healthy.
- **Next diagnostic observation:** Read the release manifest for the previous digest that passed correctness checks, then check schema compatibility.

Failure scenario: v1.9 also ran a migration that dropped a column. The rollback to v1.8 succeeds, but v1.8 fails because the column is gone. Backward-compatible migrations are the precondition for automatic rollback.

Diagnostic order:

1. Read the rollout controller's events to see which rule triggered.
2. Compare the triggering signal for both versions over the window.
3. Confirm which mechanism ran (flag, traffic, undo, revert) and that it completed.
4. Check the migration history if the old version fails after rollback.

## Proposed validation

Proposed: inject errors into a canary in staging and measure time from breach to recovery. The 6-minute timeline is an illustrative example, not a measurement.

## Rollback condition

Restore the previous digest only when schema compatibility is known; otherwise escalate for forward repair (view 26).

## Design trade-off

Fast, automatic rollback limits impact but may roll back a good release on a noisy signal. The design requires the breach to hold for a window and uses several signals.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-025 | Emergency production rollback is required |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Rollback rules are agreed before each release, and every automatic rollback opens an incident with a timeline, so its decisions can be reviewed. |
| **Consultant:** impact, cost or continuity | A manual rollback (notice, find, decide, redeploy) typically takes 30-60 minutes of customer impact. Customer impact time and on-call load compared with manual rollback. |
| **Architect:** alternative and deciding constraint | Current decision: Watch every release against agreed health signals and thresholds; when a breach holds for its window, restore the previous version by the fastest safe mechanism. Alternative: Manual rollback by an on-call engineer, which is what the simulator models. Slower, but a person checks compatibility. Confidence in automated compatibility checks decides. |

<details>
<summary>Five interview questions</summary>

1. Why require a breach to hold for a window before rolling back?
2. Which rollback mechanism is fastest, and when can you not use it?
3. Why should database migrations be backward-compatible?
4. What business KPI would you watch for a payments service?
5. What happens after an automatic rollback?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
