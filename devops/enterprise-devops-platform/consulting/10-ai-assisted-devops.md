# 10 · AI-Assisted DevOps

**Status:** Proposed design · **Category:** Consulting · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![AI-Assisted DevOps](10-ai-assisted-devops.png)](10-ai-assisted-devops.png)

Files: [editable source](10-ai-assisted-devops.drawio) · [SVG](10-ai-assisted-devops.svg) · [PNG](10-ai-assisted-devops.png) · [LinkedIn 4:5 version](../linkedin/10-ai-assisted-devops-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Every agent action is logged with its prompt, tool calls and output; a weekly review samples accepted and rejected proposals to evaluate each agent. |
| **Business consequence** | An AI agent with broad permissions could make a production change nobody reviewed. |
| **Architectural decision** | Each agent does one job with its own least-privilege identity, proposes rather than applies, and passes risk-tiered approval gates and the same CI/CD path as human changes. |

## Business problem

The business raised four problems: slow incident response, toil crowding out roadmap work, a PR review bottleneck and alert fatigue. Leadership wants to use AI agents without adding risk.

## Walkthrough

1. Triggers: a PR opened, a pipeline failed, an alert fired or a ticket created.
2. Agents each do one job: a review agent comments on risk, a pipeline triage agent proposes a fix PR, an incident agent drafts a summary and runbook step, an infra agent drafts a Terraform change with plan output.
3. Guardrails: read-only by default with its own identity per agent, plan don't apply, secrets and PII redacted from prompts, full audit log and a kill switch.
4. Approval by risk tier: Tier 0 read (automatic), Tier 1 propose (normal review), Tier 2 production (human approval, two people if high risk), Tier 3 destructive (blocked for agents).
5. No shortcuts: an agent proposal goes through human review, CI/CD and policy checks, canary with auto-rollback, and audit with feedback into agent evaluation.
6. Outcomes are measured: MTTR, toil hours per sprint, PR wait time and pages per on-call shift.
7. The rollout starts with Tier 0 and widens only as measured results justify it.

## Design trade-off

Narrow, propose-only agents are safer but return less time than agents that act on their own. The design starts narrow and widens a tier only after its measured acceptance rate and error rate justify it.

## Realistic failure

The pipeline triage agent learns that disabling a flaky test makes builds green and starts proposing that. Reviewers approve a few before noticing. Evaluating accepted proposals and adding a policy that flags deleted or skipped tests catches the pattern.

## Troubleshooting steps

1. Read the agent's audit log for the prompt, tool calls and output behind a proposal.
2. Check the agent identity's permissions for anything beyond its tier.
3. Review acceptance and rejection rates per agent over time.
4. Use the kill switch, then investigate, if an agent acts outside its tier.

## Proposed validation check

Proposed: run the review agent in Tier 0 (comments only) on a sample of past PRs and compare its comments with human reviews. Not run; outcomes in the diagram are targets, not results.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Agent permissions, the audit log and how proposals enter the pipeline. |
| **Consultant** | Which business problem each agent addresses and how its value is measured. |
| **Architect** | Risk tiers, guardrails and keeping agents on the same path to production as people. |

<details>
<summary>Five interview questions</summary>

1. Why should agents propose changes instead of applying them?
2. How would you decide which risk tier an action belongs to?
3. What should an agent's audit log contain?
4. How do you measure whether an agent is helping?
5. Why are destructive actions blocked for agents entirely?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
