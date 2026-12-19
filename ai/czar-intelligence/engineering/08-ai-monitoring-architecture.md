# 08 · AI Monitoring Architecture

**Status:** Proposed design · **Category:** Engineering · **Group:** A · Original architecture topics · [Back to the overview](../README.md)

[![AI Monitoring Architecture](08-ai-monitoring-architecture.png)](08-ai-monitoring-architecture.png)

Files: [editable source](08-ai-monitoring-architecture.drawio) · [SVG](08-ai-monitoring-architecture.svg) · [PNG](08-ai-monitoring-architecture.png) · [LinkedIn 4:5 version](../linkedin/08-ai-monitoring-architecture-linkedin.png) ([source](../linkedin/08-ai-monitoring-architecture-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-010](../tickets.md#ai-010), [AI-030](../tickets.md#ai-030) |
| Ticket track | AI infrastructure and LLMOps |

## Business problem

A service can be fast and available while giving unsupported answers or probing for restricted data. Monitoring must cover quality and security, not just uptime.

## Components

- Spans: API, retrieval, inference, validation
- Telemetry collector: prompts and answers redacted
- Metrics, traces and logs: local metrics and MLflow, or CloudWatch or Azure Monitor
- Five signal families with owners

## Numbered flow

1. Each request creates spans with one trace ID.
2. The collector exports metadata, not text.
3. Availability and latency alert the SRE on-call.
4. Answer quality alerts the AI product owner.
5. Access denials alert security operations.
6. Estimated cost per team alerts the budget owner.

## Identity checks

- Logs carry user and group IDs, not prompt text (17).
- Denial spikes per user are a security signal.

## Trade-off

Leaving text out of logs makes some debugging harder; time-boxed approved exceptions cover that (17).

## Failure scenario

Monitoring misses a spike in unsupported answers because only errors are alerted (AI-030); see also the availability incident (AI-010).

## Troubleshooting steps

1. Check that validation emits supported/unsupported counts.
2. Confirm an alert rule exists for the unsupported rate.
3. Replay the period's metrics against the rule.

## Proposed validation

Inject synthetic unsupported answers in the lab; the alert must fire. Proposed, not run.

## Related tickets

- [AI-010](../tickets.md#ai-010): AI service availability incident
- [AI-030](../tickets.md#ai-030): Monitoring misses a spike in unsupported answers

## Three perspectives

- **AI engineer:** Emit one metric per validation outcome and test alert rules with injected data.
- **AI consultant:** Each signal has an owner who acts on it. Ask who is paged for quality problems.
- **AI architect:** Signals map to owners, so the stack can be local, CloudWatch or Azure Monitor.

<details>
<summary>Five interview questions</summary>

1. Why monitor answer quality separately?
2. What should never be logged?
3. Who owns each signal?
4. How do you test an alert?
5. How would you trace a slow answer?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
