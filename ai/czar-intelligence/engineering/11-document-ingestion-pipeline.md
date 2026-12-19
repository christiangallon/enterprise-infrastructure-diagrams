# 11 · Document Ingestion Pipeline

**Status:** Proposed design · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![Document Ingestion Pipeline](11-document-ingestion-pipeline.png)](11-document-ingestion-pipeline.png)

Files: [editable source](11-document-ingestion-pipeline.drawio) · [SVG](11-document-ingestion-pipeline.svg) · [PNG](11-document-ingestion-pipeline.png) · [LinkedIn 4:5 version](../linkedin/11-document-ingestion-pipeline-linkedin.png) ([source](../linkedin/11-document-ingestion-pipeline-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-019](../tickets.md#ai-019) |
| Ticket track | RAG and data engineering |

## Business problem

If ingestion drops permissions or keeps retired documents, retrieval serves the wrong or forbidden content.

## Components

- Source approval
- Parser
- Chunker
- Permission metadata
- Embedder
- Index
- Ingestion log
- Quarantine

## Numbered flow

1. The owner approves the runbook as a source.
2. It is parsed and chunked with section paths.
3. Permissions are copied from the source ACL.
4. Chunks are embedded and upserted by doc_id and version.
5. A new version replaces the old after it is fully indexed.
6. A retired document is tombstoned and verified gone.

## Identity checks

- Read-only service account on approved sources.
- Missing permissions mean quarantine.

## Trade-off

Replacing after the new version is complete briefly duplicates passages; deleting first would leave a gap.

## Failure scenario

A retired runbook still appears in results (AI-019).

## Troubleshooting steps

1. Search the index for the doc_id.
2. Check the tombstone and delete jobs.
3. Purge cached answers.
4. Verify zero results.

## Proposed validation

Retire a synthetic runbook; a search for it must return nothing within one run. Proposed, not run.

## Related tickets

- [AI-019](../tickets.md#ai-019): A retired runbook still appears in results

## Three perspectives

- **AI engineer:** Key everything by doc_id and version so updates and deletes are exact.
- **AI consultant:** Owners control what the assistant knows. Ask who approves new sources.
- **AI architect:** The ingestion log is the reconciliation record for 12 and 28.

<details>
<summary>Five interview questions</summary>

1. Why copy ACLs onto chunks?
2. How do you retire a document?
3. What does quarantine protect against?
4. Why replace after indexing completes?
5. What goes in the ingestion log?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
