# 16 · Answer Validation and Citations

**Status:** Proposed design · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![Answer Validation and Citations](16-answer-validation-and-citations.png)](16-answer-validation-and-citations.png)

Files: [editable source](16-answer-validation-and-citations.drawio) · [SVG](16-answer-validation-and-citations.svg) · [PNG](16-answer-validation-and-citations.png) · [LinkedIn 4:5 version](../linkedin/16-answer-validation-and-citations-linkedin.png) ([source](../linkedin/16-answer-validation-and-citations-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-001](../tickets.md#ai-001), [AI-016](../tickets.md#ai-016) |
| Ticket track | AI application engineering |

## Business problem

Scenario 1: an engineer needs a cited answer that separates a possible cause from a confirmed one. The model's draft may overstate what the sources say.

## Components

- Draft answer with source markers
- Claim splitter
- Evidence mapper
- Support check (entailment)
- Assembler
- Human review for uncertain cases

## Numbered flow

1. Split the draft into claims.
2. Map each claim to a cited excerpt the user may see.
3. Check the excerpt supports the claim.
4. Remove or reword unsupported claims as possible causes.
5. Assemble the answer with evidence_status.
6. Send uncertain or high-risk cases to the on-call engineer.

## Identity checks

- Cited excerpts must still be permitted for the user.

## Trade-off

Sentence-by-sentence streaming after validation is slower to start but keeps citations attached.

## Failure scenario

Inaccurate AI-generated answers (AI-001); citations disappear from a streamed response (AI-016).

## Troubleshooting steps

1. Find which claim passed that should not have.
2. Check the excerpt it mapped to.
3. Review the support check threshold.
4. For streaming, confirm citations attach per sentence.

## Proposed validation

The incident question must return "possible cause" wording for the readiness-path change and no claim that a rollback fixed it. Proposed acceptance test for scenario 1, not run.

## Related tickets

- [AI-001](../tickets.md#ai-001): Inaccurate AI-generated answers
- [AI-016](../tickets.md#ai-016): Citations disappear from a streamed response

## Three perspectives

- **AI engineer:** Log claim-level results so you can see exactly which check passed or failed.
- **AI consultant:** Engineers can trust what is labelled confirmed. Ask which topics always need a person.
- **AI architect:** Validation runs the same way whichever model answered (27).

<details>
<summary>Five interview questions</summary>

1. How do you separate possible from confirmed causes?
2. What is a support check?
3. Why validate before streaming?
4. When should a person review?
5. How do you debug an inaccurate answer?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
