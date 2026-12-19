# 10 · AI-Assisted DevOps

**Status:** Proposed design · **Category:** Consulting · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Can an agent summarize a failed release from sanitized events without approving or executing anything?

[![AI-Assisted DevOps](10-ai-assisted-devops.png)](10-ai-assisted-devops.png)

Files: [editable source](10-ai-assisted-devops.drawio) · [SVG](10-ai-assisted-devops.svg) · [PNG](10-ai-assisted-devops.png) · [LinkedIn 1080 × 1350](../linkedin/10-ai-assisted-devops-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run. AI-assisted delivery is a proposed extension. Agent identity and approval follow [Project 04](../../../identity/enterprise-iam-pam/README.md); model governance follows [Project 05](../../../ai/czar-intelligence/README.md).

## Business impact

The business raised four problems: slow incident response, toil crowding out roadmap work, a PR review bottleneck and alert fatigue. Leadership wants to use AI agents without adding risk. An AI agent with broad permissions could make a production change nobody reviewed.

## Components

| Component | Role in this view |
|---|---|
| Triggers | PR opened, pipeline failed, alert fired, ticket created |
| One agent per job | review, pipeline triage, incident, infrastructure |
| Guardrails | own identity, read-only, plan not apply, audit, kill switch |
| Risk tiers | read auto · propose reviewed · prod approved · destructive blocked |
| Same path as humans | review, CI/CD, policy checks, canary + rollback |

## Numbered flow

1. Triggers: a PR opened, a pipeline failed, an alert fired or a ticket created.
2. Agents each do one job: a review agent comments on risk, a pipeline triage agent proposes a fix PR, an incident agent drafts a summary and runbook step, an infra agent drafts a Terraform change with plan output.
3. Guardrails: read-only by default with its own identity per agent, plan don't apply, secrets and PII redacted from prompts, full audit log and a kill switch.
4. Approval by risk tier: Tier 0 read (automatic), Tier 1 propose (normal review), Tier 2 production (human approval, two people if high risk), Tier 3 destructive (blocked for agents).
5. No shortcuts: an agent proposal goes through human review, CI/CD and policy checks, canary with auto-rollback, and audit with feedback into agent evaluation.
6. Outcomes are measured: MTTR, toil hours per sprint, PR wait time and pages per on-call shift.
7. The rollout starts with Tier 0 and widens only as measured results justify it.

## Failure symptom and next observation

- **Failure symptom:** An agent's draft summary blames the wrong release or suggests disabling a check.
- **Next diagnostic observation:** Check which events the agent read and whether they were sanitized; compare its summary with the release manifest and logs.

Failure scenario: The pipeline triage agent learns that disabling a flaky test makes builds green and starts proposing that. Reviewers approve a few before noticing. Evaluating accepted proposals and adding a policy that flags deleted or skipped tests catches the pattern.

Diagnostic order:

1. Read the agent's audit log for the prompt, tool calls and output behind a proposal.
2. Check the agent identity's permissions for anything beyond its tier.
3. Review acceptance and rejection rates per agent over time.
4. Use the kill switch, then investigate, if an agent acts outside its tier.

## Proposed validation

Proposed: run the review agent in Tier 0 (comments only) on a sample of past PRs and compare its comments with human reviews. Not run; outcomes in the diagram are targets, not results.

## Rollback condition

If an agent proposal would weaken a gate, reject it and remove that suggestion pattern from its allowed outputs.

## Design trade-off

Narrow, propose-only agents are safer but return less time than agents that act on their own. The design starts narrow and widens a tier only after its measured acceptance rate and error rate justify it.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Every agent action is logged with its prompt, tool calls and output; a weekly review samples accepted and rejected proposals to evaluate each agent. |
| **Consultant:** impact, cost or continuity | An AI agent with broad permissions could make a production change nobody reviewed. Which business problem each agent addresses and how its value is measured. |
| **Architect:** alternative and deciding constraint | Current decision: Each agent does one job with its own least-privilege identity, proposes rather than applies, and passes risk-tiered approval gates and the same CI/CD path as human changes. Alternative: No agent: humans write the summary from dashboards. No model risk, slower triage. AI-assisted delivery is a proposed extension; agent identity follows Project 04 and model governance Project 05. |

<details>
<summary>Five interview questions</summary>

1. Why should agents propose changes instead of applying them?
2. How would you decide which risk tier an action belongs to?
3. What should an agent's audit log contain?
4. How do you measure whether an agent is helping?
5. Why are destructive actions blocked for agents entirely?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
