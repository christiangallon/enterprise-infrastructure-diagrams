# 19 · Human Approval Workflow

**Status:** Proposed design · **Category:** Consulting · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![Human Approval Workflow](19-human-approval-workflow.png)](19-human-approval-workflow.png)

Files: [editable source](19-human-approval-workflow.drawio) · [SVG](19-human-approval-workflow.svg) · [PNG](19-human-approval-workflow.png) · [LinkedIn 4:5 version](../linkedin/19-human-approval-workflow-linkedin.png) ([source](../linkedin/19-human-approval-workflow-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-026](../tickets.md#ai-026) |
| Ticket track | AI security and governance |

## Business problem

Scenario 3: during the incident, an engineer asks the assistant to change a security group. The assistant may only draft; an external check and a named reviewer decide.

## Components

- Draft change request
- Authorization check
- Named reviewer
- Approval record bound to the request hash
- Change pipeline
- Audit trail

## Numbered flow

1. The engineer asks to allow the new health-check port.
2. The agent drafts the exact action, target, diff and evidence.
3. The authorization check confirms scope and names the reviewer.
4. The reviewer approves or rejects.
5. The approval is bound to the hash, single use, 60 minutes.
6. The pipeline checks the hash and applies; a changed request needs a fresh decision.

## Identity checks

- No self-approval.
- The agent has no change rights.
- Expired or mismatched approvals stop the pipeline.

## Trade-off

A person in the loop adds minutes to an incident; a complete cited diff keeps that short.

## Failure scenario

A change request has an expired approval (AI-026).

## Troubleshooting steps

1. Check approval time against expiry.
2. Check the hash at execution.
3. Require a fresh request.

## Proposed validation

Edit a draft after approval; the pipeline must stop. Proposed acceptance test for scenario 3, not run.

## Related tickets

- [AI-026](../tickets.md#ai-026): A change request has an expired approval

## Three perspectives

- **AI engineer:** Hash the canonical request fields and compare at execution.
- **AI consultant:** Speed with accountability. Ask which change types could be pre-approved.
- **AI architect:** Execution sits in a separate pipeline boundary the agent cannot reach.

<details>
<summary>Five interview questions</summary>

1. Why bind approval to a hash?
2. Why expire approvals?
3. Who can approve?
4. What happens when a request changes?
5. What would you pre-approve?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
