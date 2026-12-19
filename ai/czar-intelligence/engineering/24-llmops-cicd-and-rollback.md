# 24 · LLMOps CI/CD and Rollback

**Status:** Proposed design · **Category:** Engineering · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![LLMOps CI/CD and Rollback](24-llmops-cicd-and-rollback.png)](24-llmops-cicd-and-rollback.png)

Files: [editable source](24-llmops-cicd-and-rollback.drawio) · [SVG](24-llmops-cicd-and-rollback.svg) · [PNG](24-llmops-cicd-and-rollback.png) · [LinkedIn 4:5 version](../linkedin/24-llmops-cicd-and-rollback-linkedin.png) ([source](../linkedin/24-llmops-cicd-and-rollback-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-009](../tickets.md#ai-009), [AI-029](../tickets.md#ai-029) |
| Ticket track | AI infrastructure and LLMOps |

## Business problem

Code, prompt and index changes all alter answers. They need the same gates and a rollback that restores a compatible set. This is a proposed GitHub Actions design; no workflow file is added.

## Components

- Pull request
- Tests
- Evaluation gate
- Reviewer approval
- Staged rollout
- Rollout watch
- Release bundle

## Numbered flow

1. A change opens a pull request.
2. Unit, contract and permission tests run.
3. The evaluation gate blocks leaks or regressions.
4. A named reviewer approves.
5. Rollout goes 5%, 25%, 100% while metrics are watched.
6. A breach rolls back the whole bundle.

## Identity checks

- Environment protection names the reviewer.
- Evaluation runs with persona tokens.

## Trade-off

Gates slow delivery but catch quality and permission regressions before users do.

## Failure scenario

AI deployment pipeline failure (AI-009); a rollback restores the model but leaves an incompatible prompt (AI-029).

## Troubleshooting steps

1. Compare the evaluation diff per question.
2. Check the bundle manifest for all parts.
3. Roll back the bundle, not one part.

## Proposed validation

Design review only. The account has no GitHub Actions minutes, so the gates could run locally as make targets. Not run.

## Related tickets

- [AI-009](../tickets.md#ai-009): AI deployment pipeline failure
- [AI-029](../tickets.md#ai-029): A rollback restores the model but leaves an incompatible prompt

## Three perspectives

- **AI engineer:** Make rollback redeploy a bundle ID, never a single component.
- **AI consultant:** Releases become boring. Ask how fast a rollback must be.
- **AI architect:** The bundle includes the index alias so rollback never mixes vector versions (12).

<details>
<summary>Five interview questions</summary>

1. Why treat prompts as code?
2. What blocks a release?
3. Why roll back a bundle?
4. How does staged rollout work here?
5. What changes if the embedding model changes?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
