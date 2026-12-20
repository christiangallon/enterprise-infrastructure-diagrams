# 25 · Pipeline Performance

**Status:** Proposed design · **Category:** Consulting · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Which stages can run in parallel without dropping a required gate?

[![Pipeline Performance](25-pipeline-performance.png)](25-pipeline-performance.png)

Files: [editable source](25-pipeline-performance.drawio) · [SVG](25-pipeline-performance.svg) · [PNG](25-pipeline-performance.png) · [LinkedIn 1080 × 1350](../linkedin/25-pipeline-performance-linkedin.png)

## Business impact

A slow pipeline delays fixes during an incident (DEV-020). Cutting time by skipping tests or scans trades a delay for a risk the business did not agree to.

## Components

| Component | Role in this view |
|---|---|
| Same commit | fixed input |
| Unit tests |  |
| Lint + SonarQube |  |
| Image build | cached layers |
| Trivy scan | needs the image |
| Required gate | all reports present |
| Publish digest |  |
| Skip a gate to save time | not allowed |

## Numbered flow

1. Every comparison uses the same commit and workload.
2. Unit tests, lint and SonarQube and the image build do not depend on each other and can run in parallel.
3. The Trivy scan must wait for the image.
4. A required gate waits for every report.
5. Only then is the digest published.
6. Skipping a required gate to save time is not an option in this design.

## Failure symptom and next observation

- **Failure symptom:** The pipeline takes much longer than usual for a small change.
- **Next diagnostic observation:** Compare stage durations with the previous run on the same input; the stage that grew is the target, not the whole pipeline.

## Proposed validation

Proposed: run the pipeline twice on the same commit, sequential then parallel, and compare stage durations with every gate still enabled. No timings are measured here; CI is inactive.

## Rollback condition

If parallelization causes flaky results, return those stages to sequential and investigate shared state.

## Design trade-off

Parallel stages need more agents at once. The design spends agent capacity rather than removing checks.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-020 | CI/CD pipeline takes too long |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: per-stage duration for the same input, and the gate's list of required reports. |
| **Consultant:** impact, cost or continuity | A faster pipeline with the same gates shortens the time to ship a fix without raising risk. |
| **Architect:** alternative and deciding constraint | An alternative is splitting the test suite by risk and running the slow suite after merge. Faster feedback, but some defects are found later. The team's tolerance for post-merge failures decides. |

<details>
<summary>Five interview questions</summary>

1. Which stages here are independent?
2. Why compare timings on the same input?
3. Why must the scan wait for the build?
4. What would you never remove to save time?
5. How does layer caching help, and when does it hurt?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
