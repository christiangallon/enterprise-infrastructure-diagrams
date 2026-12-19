# 07 · Monitoring & Observability

**Status:** Proposed design · **Category:** Engineering · **Set:** AWS Enterprise Infrastructure · [Back to the set](../README.md)

[![Monitoring & Observability](07-monitoring-observability.png)](07-monitoring-observability.png)

Files: [editable source](07-monitoring-observability.drawio) · [SVG](07-monitoring-observability.svg) · [PNG](07-monitoring-observability.png) · [LinkedIn 4:5 version](../linkedin/07-monitoring-observability-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Every alarm has an owner and a runbook link, and a monthly report lists alarms that fired with no action taken so they can be tuned. |
| **Business consequence** | Without SLO-based alerting, teams either miss real outages or get paged so often they stop reacting. |
| **Architectural decision** | Alert on SLO burn rate and user journeys, not on every metric, and send every Sev1 and Sev2 back into instrumentation and alarm tuning. |

## Business problem

The team has logs and metrics but no shared view, many noisy alarms and no clear idea of when a human must act.

## Walkthrough

1. Emit: ALB, ECS, Lambda, Aurora and CloudTrail produce logs, metrics and traces (OpenTelemetry in the app).
2. Collect: CloudWatch Logs (30 days hot, then S3), CloudWatch Metrics at 1-minute resolution, X-Ray traces and Container Insights.
3. Analyze: Logs Insights queries, dashboards per service, anomaly detection and Managed Grafana across accounts.
4. Alert: CloudWatch alarms on SLO burn rate, composite alarms to suppress storms, and Synthetics canaries every minute.
5. Respond: SNS fans out, Incident Manager pages on-call with runbooks, Chatbot posts to chat, and EventBridge with Lambda or Auto Scaling acts automatically.
6. Learn: every Sev1 and Sev2 gets a blameless review that adds instrumentation and tunes alarms.
7. The SLO is 99.9% of requests under 300 ms per 30 days, measured with the golden signals.

## Design trade-off

Burn-rate alerts page less often and only for real user impact, but they need good SLIs and some history. Until then the team keeps a few simple threshold alarms as a safety net.

## Realistic failure

A deploy changes the log format, the metric filter that counts errors stops matching, and the error-rate alarm stays green during an incident. Synthetics catch the user impact; the post-incident review adds a test for the filter.

## Troubleshooting steps

1. Check whether the canary and the SLO alarm disagree, which points to a broken metric.
2. Run a Logs Insights query for the raw errors to confirm the metric filter still matches.
3. Look at composite alarm state to see whether a parent alarm suppressed the page.
4. Check the SNS topic and Incident Manager engagement for delivery failures.

## Proposed validation check

Proposed: replay a known error pattern in staging and confirm the burn-rate alarm and the page fire within the design window. The SLO and retention figures are illustrative.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Which signal answers which question, and how a trace links ALB, task and database. |
| **Consultant** | Alert noise, on-call load and how reliability is reported to leadership. |
| **Architect** | Where telemetry lives across accounts, how long it is kept and what it costs. |

<details>
<summary>Five interview questions</summary>

1. What are the four golden signals?
2. What is an error budget burn rate, and why alert on it?
3. How do composite alarms reduce alert storms?
4. What does a Synthetics canary catch that server metrics miss?
5. How do you stop observability costs from growing without limit?

</details>

<sub>Christian Gallon · Proposed design · example AWS platform · sizes and costs are illustrative. Nothing shown here has been deployed or measured.</sub>
