# 18 · Telemetry and Log Analytics

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Which path does each kind of telemetry take into Log Analytics, and which one stopped?

[![Telemetry and Log Analytics](18-telemetry-and-log-analytics.png)](18-telemetry-and-log-analytics.png)

Files: [editable source](18-telemetry-and-log-analytics.drawio) · [SVG](18-telemetry-and-log-analytics.svg) · [PNG](18-telemetry-and-log-analytics.png) · [LinkedIn 1080 × 1350](../linkedin/18-telemetry-and-log-analytics-linkedin.png)

> **Note:** Lab 04 · Monitoring & Cost Control.

## Business impact

When diagnostic logs stop (AZ-009), alerts built on them go silent and incidents are detected late.

## Components

| Component | Role in this view |
|---|---|
| Resource logs | diagnostic settings |
| VM logs | data collection rule + agent |
| AKS | Container Insights |
| Log Analytics workspace | tables per source |
| KQL consumers | dashboards, alerts |
| App telemetry | Application Insights |
| Table goes quiet | e.g. diagnostic setting removed |
| Last record per table | finds the silent source |

## Numbered flow

1. Azure resources send logs through diagnostic settings.
2. VMs send logs through a data collection rule and the monitoring agent.
3. AKS sends container logs and metrics through Container Insights.
4. Applications send telemetry through Application Insights.
5. All land in Log Analytics tables, one family per source.
6. Dashboards and alerts query them with KQL.
7. When one source stops, its table goes quiet.
8. A query for the last record per table finds the silent source.

## Failure symptom and next observation

- **Failure symptom:** An alert that used to fire regularly has not fired for days.
- **Next diagnostic observation:** Query the latest record time for each table the alert uses; the stale table names the broken path.

## Proposed validation

Proposed: a KQL query listing last ingestion time per table, reviewed weekly. Not run; no workspace exists.

## Rollback condition

If a change to diagnostic settings or collection rules stops ingestion, restore the previous configuration.

## Design trade-off

One central workspace makes queries simple but concentrates cost and access control. The design uses one per environment.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-009 | Log Analytics stops receiving diagnostic logs |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: last ingestion time per table. |
| **Consultant:** impact, cost or continuity | Reliable telemetry keeps detection times short. |
| **Architect:** alternative and deciding constraint | An alternative is a workspace per team. Clear cost ownership, harder cross-team queries. Organization size decides. |

<details>
<summary>Five interview questions</summary>

1. What are the four telemetry paths here?
2. How do you find which source stopped?
3. Why does a silent table silence alerts?
4. One workspace or several: how would you decide?
5. What would you check after removing a diagnostic setting?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
