# 16 · VM Scale Set Autoscaling

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** When CPU stays high, how many VMs are added, when do they go away, and what stops the set from flapping?

[![VM Scale Set Autoscaling](16-vm-scale-set-autoscaling.png)](16-vm-scale-set-autoscaling.png)

Files: [editable source](16-vm-scale-set-autoscaling.drawio) · [SVG](16-vm-scale-set-autoscaling.svg) · [PNG](16-vm-scale-set-autoscaling.png) · [LinkedIn 1080 × 1350](../linkedin/16-vm-scale-set-autoscaling-linkedin.png)

> **Note:** Lab 03 · Highly Available Web App.

## Business impact

Without clear rules the web tier either runs too few VMs during a peak or flaps between sizes, wasting money and dropping connections.

## Components

| Component | Role in this view |
|---|---|
| Average CPU | sustained over the window |
| > 70%: add 2 | up to 10 |
| Cooldown | no new action |
| < 30%: remove 1 | down to 3 |
| Stable | between 3 and 10 |
| Exactly 70% or 30% | no action: strict comparison |
| Zone lost | instances drop below 3 |
| Repair to minimum | new instances in healthy zones |

## Numbered flow

1. Autoscale reads average CPU sustained over a window.
2. Above 70%, it adds two instances, never exceeding 10.
3. A cooldown blocks further action while new instances warm up.
4. Below 30%, it removes one instance, never going below 3.
5. Between the thresholds the set is stable.
6. At exactly 70% or 30% nothing happens, because the comparison is strict.
7. If a zone is lost, the instance count drops; the set repairs to the minimum in healthy zones.
8. The hybrid example in Lab 08 uses separate bounds (2–10) and is not shown here.

## Failure symptom and next observation

- **Failure symptom:** The scale set adds and removes instances repeatedly.
- **Next diagnostic observation:** Compare the scale-out and scale-in thresholds and the cooldown: thresholds too close or a short cooldown cause flapping.

## Proposed validation

Proposed: an offline simulation of a 500-user trace against these rules, reporting instance count over time. It is a model, not a live load test; nothing was run.

## Rollback condition

If new rules cause flapping or a cost spike, restore the previous autoscale profile.

## Design trade-off

Adding two at a time reacts faster to peaks but can overshoot; removing one at a time is slow but safe. The asymmetry is deliberate.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: autoscale run history with the metric value at each action. |
| **Consultant:** impact, cost or continuity | Predictable scaling keeps the application responsive and the bill explainable. |
| **Architect:** alternative and deciding constraint | An alternative is scheduled scaling for known business hours plus a smaller reactive range. Cheaper for predictable traffic. How predictable the traffic is decides. |

## Evidence boundary

Network 10.20.0.0/16 is illustrative and must be checked for overlap before use. The 500-user trace is a proposed offline simulation; no live load testing is implied.

<details>
<summary>Five interview questions</summary>

1. Why add two but remove one?
2. What happens at exactly 70% CPU?
3. What does the cooldown prevent?
4. How does the set behave when a zone is lost?
5. When would scheduled scaling be better?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
