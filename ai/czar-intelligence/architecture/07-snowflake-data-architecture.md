# 07 · Snowflake Data Architecture (optional)

**Status:** Proposed design · optional · **Category:** Architecture · **Group:** A · Original architecture topics · [Back to the overview](../README.md)

[![Snowflake Data Architecture (optional)](07-snowflake-data-architecture.png)](07-snowflake-data-architecture.png)

Files: [editable source](07-snowflake-data-architecture.drawio) · [SVG](07-snowflake-data-architecture.svg) · [PNG](07-snowflake-data-architecture.png) · [LinkedIn 4:5 version](../linkedin/07-snowflake-data-architecture-linkedin.png) ([source](../linkedin/07-snowflake-data-architecture-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design · optional. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-023](../tickets.md#ai-023) |
| Ticket track | RAG and data engineering |

## Business problem

Scenario 4: a finance analyst wants a monthly reconciliation summary. Language models misread figures, so numbers must come from approved data and code.

## Components

- Finance analyst
- Authorization: role may use RECON_MONTHLY_V
- Scoped query template: period is the only input
- Approved reporting view: read-only service role
- Deterministic calculation in Python
- Model: writes the narrative
- Finance lead review

## Numbered flow

1. The analyst asks to reconcile November 2026 (synthetic).
2. Authorization confirms the role may use the view.
3. The fixed query runs with the period as the only parameter.
4. Python computes totals and differences and states the period.
5. The model explains the computed figures.
6. Discrepancies over threshold go to the finance lead.

## Identity checks

- Read-only service role on one view; warehouse tables unreachable.
- The model never sees or writes SQL.

## Trade-off

Fixed templates limit flexible questions but remove a whole class of wrong or unsafe queries.

## Failure scenario

A summary uses the wrong reporting period (AI-023).

## Troubleshooting steps

1. Compare the period in the answer with the query parameter.
2. Check how the period was parsed from the question.
3. Require the period to be shown and confirmed.

## Proposed validation

Ask for "last month" near a month boundary; the stated period must match the computed one. Proposed, not run.

## Related tickets

- [AI-023](../tickets.md#ai-023): A monthly finance summary uses the wrong reporting period

## Three perspectives

- **AI engineer:** Keep the arithmetic in tested code; the model only formats.
- **AI consultant:** Finance gets explainable figures. Ask what discrepancy threshold needs a person.
- **AI architect:** Optional and separate from Databricks (06). The same pattern works with either store.

<details>
<summary>Five interview questions</summary>

1. Why should the model not do arithmetic?
2. Why a fixed query template?
3. How do you show the source period?
4. What goes to human review?
5. How would this change with Databricks?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · optional · synthetic data, simulated events</sub>
