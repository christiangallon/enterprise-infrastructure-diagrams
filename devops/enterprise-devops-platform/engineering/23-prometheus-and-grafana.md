# 23 · Prometheus and Grafana

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Is the release slow, or is it fast and wrong? Which panel shows each?

[![Prometheus and Grafana](23-prometheus-and-grafana.png)](23-prometheus-and-grafana.png)

Files: [editable source](23-prometheus-and-grafana.drawio) · [SVG](23-prometheus-and-grafana.svg) · [PNG](23-prometheus-and-grafana.png) · [LinkedIn 1080 × 1350](../linkedin/23-prometheus-and-grafana-linkedin.png)

## Business impact

In DEV-006 the latency panel stayed green while the amount was wrong. Without a correctness signal, monitoring confirms the wrong release is healthy.

## Components

| Component | Role in this view |
|---|---|
| API /metrics | label release=2026.12.3 |
| Prometheus scrape job | every 15 s (illustrative) |
| p95 latency + error rate | per release |
| Correctness metric | read-back mismatches |
| Grafana dashboard | control vs candidate |
| Alert rule | mismatch > 0 pages |
| Target down | no data, not zero |
| Fast and wrong | latency fine, mismatches rise |
| Hold promotion | see DEV-006 |

## Numbered flow

1. The API exposes /metrics, labelled with the release version.
2. A Prometheus scrape job collects it (interval illustrative).
3. p95 latency and error rate are computed per release.
4. A correctness metric counts read-back mismatches from synthetic checks.
5. A Grafana dashboard compares control and candidate side by side.
6. An alert rule pages on any mismatch.
7. A down target produces no data, which must not be read as zero.
8. A release that is fast and wrong shows healthy latency and rising mismatches; promotion is held.

## Failure symptom and next observation

- **Failure symptom:** Latency is normal but synthetic checks report wrong amounts.
- **Next diagnostic observation:** Filter the correctness metric by release label: mismatches only on the candidate point at the release.

## Proposed validation

Proposed: in the simulator, run control and candidate under the same workload and compare p95, errors and mismatches (DEV-010). No values are measured here.

## Rollback condition

If the correctness alert fires for a candidate, stop promotion and return traffic to the control release.

## Design trade-off

Synthetic correctness checks add load and code to maintain, but they are the only metric that catches DEV-006. The design keeps them small and continuous.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-010 | Transaction latency increases |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: mismatch count by release label next to p95 latency. |
| **Consultant:** impact, cost or continuity | Measuring correctness, not just uptime, is what protects customers from silent errors. |
| **Architect:** alternative and deciding constraint | An alternative is relying on reconciliation reports run nightly. Cheaper, but detection takes hours. How long a wrong amount may stay visible decides. |

<details>
<summary>Five interview questions</summary>

1. Why label metrics with the release version?
2. Why is 'no data' different from zero?
3. What does a correctness metric measure here?
4. Which alert should page, and which should not?
5. How would you compare two releases fairly?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
