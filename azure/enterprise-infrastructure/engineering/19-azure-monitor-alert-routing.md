# 19 · Azure Monitor Alert Routing

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Why did a condition that clearly happened not reach anyone?

[![Azure Monitor Alert Routing](19-azure-monitor-alert-routing.png)](19-azure-monitor-alert-routing.png)

Files: [editable source](19-azure-monitor-alert-routing.drawio) · [SVG](19-azure-monitor-alert-routing.svg) · [PNG](19-azure-monitor-alert-routing.png) · [LinkedIn 1080 × 1350](../linkedin/19-azure-monitor-alert-routing-linkedin.png)

> **Note:** Lab 04 · Monitoring & Cost Control.

## Business impact

AZ-022: an outage happens and nobody is told. The fault can be in four different places.

## Components

| Component | Role in this view |
|---|---|
| Condition | 5xx > threshold (illustrative) |
| Evaluation window | frequency and look-back |
| Alert instance | fired |
| Action group | email, webhook |
| Notification (simulated) | on-call channel |
| Spike shorter than window | averaged away |
| Rule disabled or scope wrong |  |
| No receivers | fires, reaches nobody |

## Numbered flow

1. A metric or log condition is defined (threshold illustrative).
2. It is evaluated at a frequency over a look-back window.
3. When met, an alert instance fires.
4. The alert triggers an action group.
5. The action group notifies a destination (simulated here).
6. A short spike can be averaged away by a long window.
7. A disabled rule or wrong scope never fires.
8. An action group without receivers fires and reaches nobody.

## Failure symptom and next observation

- **Failure symptom:** The incident happened, but no notification arrived.
- **Next diagnostic observation:** Check the alert history: no instance means condition, window or rule; an instance without a notification means the action group.

## Proposed validation

Proposed: fire a test notification from the action group and replay a synthetic condition against the rule. Not run.

## Rollback condition

If a tuning change silences a needed alert, restore the previous window and threshold.

## Design trade-off

Short windows catch brief spikes but create noise; long windows are calm but miss spikes. The design matches the window to the impact duration that matters.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-022 | Azure Monitor fails to trigger an alert |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: alert history for instances, then action group delivery status. |
| **Consultant:** impact, cost or continuity | Alerts that reliably reach the right person turn outages into minutes, not hours. |
| **Architect:** alternative and deciding constraint | An alternative is routing alerts to an incident management tool that handles escalation. Better on-call, more cost. Team size and on-call maturity decide. |

<details>
<summary>Five interview questions</summary>

1. Where can an alert fail between condition and person?
2. How can an evaluation window hide a spike?
3. How do you test an action group safely?
4. What does an alert instance without a notification tell you?
5. When would you add an incident management tool?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
