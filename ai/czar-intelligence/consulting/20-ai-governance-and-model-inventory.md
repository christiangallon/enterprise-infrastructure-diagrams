# 20 · AI Governance and Model Inventory

**Status:** Proposed design · **Category:** Consulting · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![AI Governance and Model Inventory](20-ai-governance-and-model-inventory.png)](20-ai-governance-and-model-inventory.png)

Files: [editable source](20-ai-governance-and-model-inventory.drawio) · [SVG](20-ai-governance-and-model-inventory.svg) · [PNG](20-ai-governance-and-model-inventory.png) · [LinkedIn 4:5 version](../linkedin/20-ai-governance-and-model-inventory-linkedin.png) ([source](../linkedin/20-ai-governance-and-model-inventory-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-027](../tickets.md#ai-027) |
| Ticket track | AI security and governance |

## Business problem

Teams want to use new models quickly; risk owners need to know which models handle which data.

## Components

- Proposal
- Risk review
- Evaluation evidence
- Approval board
- Model inventory
- Model gateway allowlist
- Evaluation monitor

## Numbered flow

1. An owner proposes a model and use case.
2. Risk review checks data classes, terms, region and retention.
3. Evaluation evidence is attached.
4. A named approver approves or grants a time-bound exception.
5. The inventory entry pins the version and review date.
6. The gateway routes only to approved pairs; reviews and retirement follow.

## Identity checks

- The gateway reads the allowlist from the inventory.

## Trade-off

Review adds weeks for new models, but exceptions with expiry allow urgent cases.

## Failure scenario

A newly selected model lacks a recorded governance review (AI-027).

## Troubleshooting steps

1. Check the gateway's allowlist source.
2. Confirm the model's inventory status.
3. Refuse the route until reviewed.

## Proposed validation

Point a test feature at an unregistered model; the gateway must refuse. Proposed, not run.

## Related tickets

- [AI-027](../tickets.md#ai-027): A newly selected model lacks a recorded governance review

## Three perspectives

- **AI engineer:** Generate the gateway config from the inventory, never by hand.
- **AI consultant:** Clear rules let teams move fast safely. Ask who sits on the review board.
- **AI architect:** The inventory is the single source for routing (27) and recovery (28).

<details>
<summary>Five interview questions</summary>

1. What belongs in a model inventory?
2. Why pin versions?
3. How do exceptions work?
4. What triggers an early review?
5. How is a model retired?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
