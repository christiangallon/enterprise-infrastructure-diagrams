# 11 · Local Release Simulator

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Can a learner practise one release ticket without touching the fixtures every other exercise depends on?

[![Local Release Simulator](11-local-release-simulator.png)](11-local-release-simulator.png)

Files: [editable source](11-local-release-simulator.drawio) · [SVG](11-local-release-simulator.svg) · [PNG](11-local-release-simulator.png) · [LinkedIn 1080 × 1350](../linkedin/11-local-release-simulator-linkedin.png)

## Business impact

The simulator lets the team rehearse release incidents such as DEV-006 safely. If exercises share editable fixtures, one learner's change silently breaks everyone else's results and the evidence stops meaning anything.

## Components

| Component | Role in this view |
|---|---|
| Deterministic fixtures | read-only · fixed seed and clock |
| Exercise copy | one ticket, e.g. DEV-006 |
| Simulated release | candidate vs control |
| Behavior checks | status + response content |
| Evidence export | sanitized JSON report |
| Fixture edited by mistake | other exercises now differ |
| Check fails | expected value differs |
| Fixture hash check | detects any change |
| Reset one ticket | re-copy from fixtures |

## Numbered flow

1. Fixtures are deterministic and read-only: fixed seed, fixed clock, synthetic transactions.
2. Each ticket gets its own editable exercise copy.
3. The simulator runs a candidate release beside a control.
4. Behavior checks compare both status code and response content.
5. A sanitized JSON evidence report is exported, with no request bodies.
6. If a fixture is edited, a hash check fails before any exercise runs.
7. Resetting a ticket re-copies its exercise from the fixtures without touching other tickets.

## Failure symptom and next observation

- **Failure symptom:** An exercise that passed yesterday fails today with no change to its own copy.
- **Next diagnostic observation:** Run the fixture hash check. A mismatch means shared data changed; a match means the change is in the exercise copy.

## Proposed validation

Proposed: reset one ticket, run it twice, and confirm identical evidence reports. The simulator is a proposed implementation; it has not been run.

## Rollback condition

If a fixture change is needed, version it and re-baseline every exercise that uses it; never edit fixtures in place.

## Design trade-off

Copying fixtures per exercise uses disk and duplicates data, but isolation is what makes results repeatable.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the fixture hash and two identical evidence reports from consecutive runs. |
| **Consultant:** impact, cost or continuity | Repeatable practice turns incident response into a trained skill, which shortens real incidents. |
| **Architect:** alternative and deciding constraint | An alternative is running every exercise in Docker Compose with fresh volumes. It is closer to production but needs Docker on every learner machine. Whether learners have Docker on Windows decides. |

<details>
<summary>Five interview questions</summary>

1. Why must fixtures be read-only?
2. What makes a simulation deterministic?
3. What belongs in an evidence report, and what must never appear there?
4. How would you reset one exercise without affecting others?
5. When would you move from the Python simulator to Docker Compose?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
