# 17 · Sensitive Data Handling

**Status:** Proposed design · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![Sensitive Data Handling](17-sensitive-data-handling.png)](17-sensitive-data-handling.png)

Files: [editable source](17-sensitive-data-handling.drawio) · [SVG](17-sensitive-data-handling.svg) · [PNG](17-sensitive-data-handling.png) · [LinkedIn 4:5 version](../linkedin/17-sensitive-data-handling-linkedin.png) ([source](../linkedin/17-sensitive-data-handling-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-008](../tickets.md#ai-008) |
| Ticket track | AI security and governance |

## Business problem

Financial data passes through ingestion, prompts, answers, logs and backups. Each place needs the same classification rules.

## Components

- Classification at ingestion
- Minimization
- Redaction of model input
- Response filter
- Metadata-only logging
- Retention and deletion
- External model endpoint (enterprise option)

## Numbered flow

1. Label each source at ingestion.
2. Drop fields the answer never needs.
3. Mask sensitive values before the model; restricted never goes external.
4. Scan responses and mask leaks.
5. Log IDs and decisions only.
6. Retain by class and propagate deletions to vectors, cache and backups.

## Identity checks

- Debug text logging needs a named approver and expires after 24 hours.

## Trade-off

Aggressive redaction can remove context an answer needs; minimization at ingestion reduces how much redaction must do.

## Failure scenario

Sensitive information appearing in logs (AI-008).

## Troubleshooting steps

1. Check the source label.
2. Check minimization and redaction for the format.
3. Confirm the output scan ran.
4. Purge the log entry and cached answer; add the format to tests.

## Proposed validation

Plant a synthetic card number in a document; it must not appear in answers or logs. Proposed, not run.

## Related tickets

- [AI-008](../tickets.md#ai-008): Sensitive information appearing in logs

## Three perspectives

- **AI engineer:** Write redaction tests per data format and run them in the evaluation gate.
- **AI consultant:** Compliance gets one policy for every place data lives. Ask the retention periods per class.
- **AI architect:** The provider boundary only ever receives masked text.

<details>
<summary>Five interview questions</summary>

1. What does minimization mean here?
2. Why never send restricted data to an external model?
3. What may logs contain?
4. How does deletion reach vectors and backups?
5. Who approves debug logging?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
