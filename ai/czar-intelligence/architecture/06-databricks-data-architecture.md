# 06 · Databricks Data Architecture (optional)

**Status:** Proposed design · optional · **Category:** Architecture · **Group:** A · Original architecture topics · [Back to the overview](../README.md)

[![Databricks Data Architecture (optional)](06-databricks-data-architecture.png)](06-databricks-data-architecture.png)

Files: [editable source](06-databricks-data-architecture.drawio) · [SVG](06-databricks-data-architecture.svg) · [PNG](06-databricks-data-architecture.png) · [LinkedIn 4:5 version](../linkedin/06-databricks-data-architecture-linkedin.png) ([source](../linkedin/06-databricks-data-architecture-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design · optional. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-022](../tickets.md#ai-022) |
| Ticket track | RAG and data engineering |

## Business problem

If Czar already processes operational logs in Databricks, incident datasets could come from there. This is an optional reference path; the lab reads logs into PostgreSQL directly.

## Components

- Operational logs: synthetic load balancer and app logs
- Raw, cleaned and curated tables
- Governed incident dataset: Unity Catalog grants, SRE owner
- Data owner approval
- Czar ingestion: reads the export only

## Numbered flow

1. Synthetic logs land in a raw table.
2. They are parsed, deduplicated and IPs masked.
3. A curated table holds one row per incident and time window.
4. The governed dataset is published with grants.
5. The data owner approves the export.
6. Czar ingestion reads the export only.

## Identity checks

- Unity Catalog grants control table access.
- Czar never receives workspace credentials.

## Trade-off

Databricks adds a platform to run; it pays off only with high log volume or existing pipelines.

## Failure scenario

Duplicate source records inflate the incident count (AI-022).

## Troubleshooting steps

1. Count events by source event ID in the cleaned table.
2. Check the deduplication key.
3. Recompute the curated table and compare.

## Proposed validation

Inject duplicate synthetic events; the curated count must not change. Proposed, not run.

## Related tickets

- [AI-022](../tickets.md#ai-022): Duplicate source records inflate the incident count

## Three perspectives

- **AI engineer:** Make deduplication keys explicit and test them with planted duplicates.
- **AI consultant:** Reuse existing data investments only if they exist. Ask whether logs are already in Databricks.
- **AI architect:** Optional and separate from Snowflake (07); neither is a prerequisite. The export is the boundary.

<details>
<summary>Five interview questions</summary>

1. Why export a governed dataset rather than grant workspace access?
2. How do you detect duplicate events?
3. When is Databricks worth adding?
4. Who owns the incident dataset?
5. What must Czar never receive?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · optional · synthetic data, simulated events</sub>
