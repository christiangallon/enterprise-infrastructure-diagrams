# 05 · MLOps Pipeline

**Status:** Proposed design · **Category:** Engineering · **Group:** A · Original architecture topics · [Back to the overview](../README.md)

[![MLOps Pipeline](05-mlops-pipeline.png)](05-mlops-pipeline.png)

Files: [editable source](05-mlops-pipeline.drawio) · [SVG](05-mlops-pipeline.svg) · [PNG](05-mlops-pipeline.png) · [LinkedIn 4:5 version](../linkedin/05-mlops-pipeline-linkedin.png) ([source](../linkedin/05-mlops-pipeline-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-028](../tickets.md#ai-028) |
| Ticket track | AI infrastructure and LLMOps |

## Business problem

Answers change when the model, prompt, retrieval settings or data change. Without one versioned bundle, nobody can say which combination produced an answer or roll back safely.

## Components

- Bundle: data snapshot, model config, prompt, retrieval settings
- Build: candidate index from the snapshot
- Evaluation: labelled set against baseline (25)
- MLflow: records runs and bundle IDs
- Release decision: product owner
- Staged rollout and rollback

## Numbered flow

1. Version the four inputs together.
2. Build the candidate bundle and index.
3. Evaluate against the baseline on the same labelled set.
4. Record results and the evaluation dataset version in MLflow.
5. The product owner approves if no gate regresses.
6. Roll out to 10%, then all; roll back the whole bundle on a breach.

## Identity checks

- Only the owner can approve a release.
- Evaluation runs with persona tokens to test denials.

## Trade-off

Bundling slows small prompt tweaks, but it means every answer maps to one tested combination.

## Failure scenario

A release omits the evaluation dataset version, so its scores cannot be compared with the baseline (AI-028).

## Troubleshooting steps

1. Check the MLflow run for the eval-set field.
2. Block the release until it is recorded.
3. Re-run evaluation with the pinned set.

## Proposed validation

A release with no eval-set version must fail the pipeline check. Proposed, not run.

## Related tickets

- [AI-028](../tickets.md#ai-028): A release omits the evaluation dataset version

## Three perspectives

- **AI engineer:** Make the bundle a single manifest file and fail fast when a field is missing.
- **AI consultant:** Rollback becomes predictable. Ask who signs off a release and how quickly.
- **AI architect:** The bundle is the unit of deployment and recovery across lab and enterprise (24, 28).

<details>
<summary>Five interview questions</summary>

1. What belongs in a release bundle?
2. Why roll back all parts together?
3. How do you compare a candidate fairly with the baseline?
4. What should block a release?
5. Where would you record evaluation results?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
