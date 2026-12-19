# 22 · Cache Freshness and Release Verification

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** After we publish a change, which layer is still serving the old file?

[![Cache Freshness and Release Verification](22-cache-freshness-and-release-verification.png)](22-cache-freshness-and-release-verification.png)

Files: [editable source](22-cache-freshness-and-release-verification.drawio) · [SVG](22-cache-freshness-and-release-verification.svg) · [PNG](22-cache-freshness-and-release-verification.png) · [LinkedIn 1080 × 1350](../linkedin/22-cache-freshness-and-release-verification-linkedin.png)

> **Note:** Lab 05 · Secure Static Website.

## Business impact

A regulatory notice that changed but still shows the old text (AZ-017) is a compliance problem, not just a cosmetic one.

## Components

| Component | Role in this view |
|---|---|
| Upload release r42 | fictional release ID |
| Origin check | release ID = r42? |
| Front Door cache | purge or versioned name |
| Browser | Cache-Control honoured |
| r42 everywhere |  |
| Origin shows r41 | upload incomplete |
| Edge shows r41 | TTL not expired |
| Browser shows r41 | local cache |
| Purge path or rename asset | then re-check |

## Numbered flow

1. The pipeline uploads release r42 (fictional) including a release ID file.
2. Read the release ID directly from the origin.
3. Read it through Front Door.
4. Read it in a browser.
5. When all three show r42, the release is live.
6. If the origin shows the old ID, the upload did not complete.
7. If only the edge is old, purge the path or use versioned file names.
8. If only the browser is old, the Cache-Control headers allow local caching.

## Failure symptom and next observation

- **Failure symptom:** The site still shows the previous content after a release.
- **Next diagnostic observation:** Compare the release ID at the origin and through Front Door; whichever differs first is the stale layer.

## Proposed validation

Proposed: a release step that reads the release ID from origin and edge and fails if they differ after a purge. Planned exercise AZ-017; not run.

## Rollback condition

If a release published wrong content, re-upload the previous release and purge; versioned names make this instant.

## Design trade-off

Long cache lifetimes reduce origin load and cost but delay updates. Versioned asset names give both, with a short TTL only on HTML.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-017 | Static website serves outdated content |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: release ID at origin, edge and browser. |
| **Consultant:** impact, cost or continuity | Verified releases keep public notices accurate. |
| **Architect:** alternative and deciding constraint | An alternative is disabling edge caching for HTML entirely. Always fresh, more origin load. Traffic volume decides. |

<details>
<summary>Five interview questions</summary>

1. How do you find which layer is stale?
2. Why include a release ID file?
3. Purge or versioned names: which do you prefer, and why?
4. What headers control browser caching?
5. Why does stale content matter for a fintech?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
