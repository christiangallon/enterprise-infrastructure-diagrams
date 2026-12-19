# 07 · Monitoring & Observability

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Which signal tells us customers are affected, and who is told?

[![Monitoring & Observability](07-monitoring-observability.png)](07-monitoring-observability.png)

Files: [editable source](07-monitoring-observability.drawio) · [SVG](07-monitoring-observability.svg) · [PNG](07-monitoring-observability.png) · [LinkedIn 1080 × 1350](../linkedin/07-monitoring-observability-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design.

## Business impact

The team has logs and metrics but no shared view, many noisy alarms and no clear idea of when a human must act. Without SLO-based alerting, teams either miss real outages or get paged so often they stop reacting.

## Components

| Component | Role in this view |
|---|---|
| Emit | ALB, ECS, Lambda, Aurora, CloudTrail · OpenTelemetry |
| Collect | CloudWatch Logs + Metrics, X-Ray, Container Insights |
| Analyze | Logs Insights, dashboards, anomaly detection, Grafana |
| Alert | SLO burn rate, composite alarms, canaries every minute |
| Respond | Incident Manager, Chatbot, EventBridge + Lambda |
| Learn | blameless review → new instrumentation, tuned alarms |

## Numbered flow

1. Emit: ALB, ECS, Lambda, Aurora and CloudTrail produce logs, metrics and traces (OpenTelemetry in the app).
2. Collect: CloudWatch Logs (30 days hot, then S3), CloudWatch Metrics at 1-minute resolution, X-Ray traces and Container Insights.
3. Analyze: Logs Insights queries, dashboards per service, anomaly detection and Managed Grafana across accounts.
4. Alert: CloudWatch alarms on SLO burn rate, composite alarms to suppress storms, and Synthetics canaries every minute.
5. Respond: SNS fans out, Incident Manager pages on-call with runbooks, Chatbot posts to chat, and EventBridge with Lambda or Auto Scaling acts automatically.
6. Learn: every Sev1 and Sev2 gets a blameless review that adds instrumentation and tunes alarms.
7. The SLO is 99.9% of requests under 300 ms per 30 days, measured with the golden signals.

## Failure symptom and next observation

- **Failure symptom:** Many alarms fire at once, or none fire while customers report errors.
- **Next diagnostic observation:** Compare the user-facing signals (ALB 5xx, response time) with the component alarms to see which fired first.

Failure scenario: A deploy changes the log format, the metric filter that counts errors stops matching, and the error-rate alarm stays green during an incident. Synthetics catch the user impact; the post-incident review adds a test for the filter.

Diagnostic order:

1. Check whether the canary and the SLO alarm disagree, which points to a broken metric.
2. Run a Logs Insights query for the raw errors to confirm the metric filter still matches.
3. Look at composite alarm state to see whether a parent alarm suppressed the page.
4. Check the SNS topic and Incident Manager engagement for delivery failures.

## Proposed validation

Proposed: replay a known error pattern in staging and confirm the burn-rate alarm and the page fire within the design window. The SLO and retention figures are illustrative.

## Rollback condition

If a new alert produces repeated false pages, return it to a ticket-only notification and tune the threshold.

## Design trade-off

Burn-rate alerts page less often and only for real user impact, but they need good SLIs and some history. Until then the team keeps a few simple threshold alarms as a safety net.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-012 | No application logs in CloudWatch (CloudWatch Logs) |
| TKT-013 | CPU alarm firing, scaling too slow (CloudWatch) |
| TKT-021 | RDS storage nearly full (Database) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Every alarm has an owner and a runbook link, and a monthly report lists alarms that fired with no action taken so they can be tuned. |
| **Consultant:** impact, cost or continuity | Without SLO-based alerting, teams either miss real outages or get paged so often they stop reacting. Alert noise, on-call load and how reliability is reported to leadership. |
| **Architect:** alternative and deciding constraint | Current decision: Alert on SLO burn rate and user journeys, not on every metric, and send every Sev1 and Sev2 back into instrumentation and alarm tuning. Alternative: Static CloudWatch threshold alarms only, as the Terraform's monitoring module creates (CPU, unhealthy targets, 5xx, response time, RDS CPU). Simpler to own; SLO burn-rate alerting pays off once the team has an agreed SLO. |

<details>
<summary>Five interview questions</summary>

1. What are the four golden signals?
2. What is an error budget burn rate, and why alert on it?
3. How do composite alarms reduce alert storms?
4. What does a Synthetics canary catch that server metrics miss?
5. How do you stop observability costs from growing without limit?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
