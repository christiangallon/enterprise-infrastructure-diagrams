# 29 · AI-Assisted Incident Response

**Status:** Proposed design · **Category:** Consulting · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![AI-Assisted Incident Response](29-ai-assisted-incident-response.png)](29-ai-assisted-incident-response.png)

Files: [editable source](29-ai-assisted-incident-response.drawio) · [SVG](29-ai-assisted-incident-response.svg) · [PNG](29-ai-assisted-incident-response.png) · [LinkedIn 4:5 version](../linkedin/29-ai-assisted-incident-response-linkedin.png) ([source](../linkedin/29-ai-assisted-incident-response-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | None mapped to this diagram |
| Ticket track | n/a |

## Business problem

Simulation: why did the load balancer mark the payment service unhealthy after the release? The assistant helps the on-call engineer find evidence, but people decide.

## Components

- Sanitizer
- Sanitized alert
- Correlation of changes and logs
- Runbook lookup
- Cited suggestion
- Engineer review
- Draft incident update

## Numbered flow

1. The sanitizer strips customer data from the alert.
2. Changes and logs are correlated.
3. Runbooks are searched as the engineer.
4. A cited suggestion labels the cause as possible.
5. The engineer confirms with probe events or rejects.
6. A draft update is posted by a person.

## Identity checks

- Lookup uses the engineer's token; fixes go through 19.

## Trade-off

Engineer review takes time but stops a plausible wrong cause from spreading.

## Failure scenario

The suggestion cites a runbook the engineer cannot open, which is a permission leak.

## Troubleshooting steps

1. Stop and check the retrieval filter (10).
2. Purge caches.
3. Add the case to evaluation (25).

## Proposed validation

Run the simulation end to end in the lab. Proposed, not run. Sources: synthetic health-check runbook, sanitized release note, mock incident ticket.

## Related tickets

None mapped to this diagram.

## Three perspectives

- **AI engineer:** Keep the sanitizer before any AI step and test it.
- **AI consultant:** Faster triage without losing human judgement. Ask who posts incident updates.
- **AI architect:** Monitoring, AI and people are separate boundaries.

<details>
<summary>Five interview questions</summary>

1. Why sanitize alerts?
2. What makes a cause confirmed?
3. Who posts the update?
4. How do fixes get approved?
5. What would count as a failure here?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
