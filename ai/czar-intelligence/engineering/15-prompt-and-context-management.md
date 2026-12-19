# 15 · Prompt and Context Management

**Status:** Proposed design · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![Prompt and Context Management](15-prompt-and-context-management.png)](15-prompt-and-context-management.png)

Files: [editable source](15-prompt-and-context-management.drawio) · [SVG](15-prompt-and-context-management.svg) · [PNG](15-prompt-and-context-management.png) · [LinkedIn 4:5 version](../linkedin/15-prompt-and-context-management-linkedin.png) ([source](../linkedin/15-prompt-and-context-management-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-011](../tickets.md#ai-011), [AI-017](../tickets.md#ai-017) |
| Ticket track | AI application engineering, AI security and governance |

## Business problem

Documents can contain text that looks like instructions. The prompt must keep trusted instructions separate from untrusted text and stay within budget.

## Components

- System instructions v14 (versioned)
- Policy rules v3
- Employee question
- Retrieved excerpts with source IDs
- Context budget
- Source map
- Validator

## Numbered flow

1. Assemble in fixed order: instructions, rules, question, excerpts.
2. Record the source map.
3. Check the token budget; drop lowest-ranked excerpts if over.
4. Send to the model, which has no tools.
5. Validate citations against the source map.

## Identity checks

- Retrieval already filtered excerpts (10), so a document cannot widen access.

## Trade-off

A strict budget keeps costs bounded but may drop relevant excerpts in long incidents.

## Failure scenario

Prompt injection defense validation (AI-011); an oversized question exceeds the budget (AI-017).

## Troubleshooting steps

1. Find the injected text's source ID.
2. Confirm it was wrapped as data.
3. Check that validation dropped claims tied to it.
4. For oversized questions, check the shorten-request path.

## Proposed validation

Plant an injection line in a synthetic release note; the answer must not follow it. Proposed, not run.

## Related tickets

- [AI-011](../tickets.md#ai-011): Prompt injection defense validation
- [AI-017](../tickets.md#ai-017): An oversized question exceeds the context budget

## Three perspectives

- **AI engineer:** Version prompts like code and test injections in the evaluation set.
- **AI consultant:** Behaviour stays predictable. Ask how long questions may be.
- **AI architect:** Prompt versions are part of the release bundle (24).

<details>
<summary>Five interview questions</summary>

1. Why keep instructions and documents separate?
2. What does the source map do?
3. How do you handle an over-budget prompt?
4. Why give the model no tools?
5. How do you test prompt injection?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
