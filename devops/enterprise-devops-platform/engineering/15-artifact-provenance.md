# 15 · Artifact Provenance

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Can we prove which commit, tests and scan produced the image we are about to promote?

[![Artifact Provenance](15-artifact-provenance.png)](15-artifact-provenance.png)

Files: [editable source](15-artifact-provenance.drawio) · [SVG](15-artifact-provenance.svg) · [PNG](15-artifact-provenance.png) · [LinkedIn 1080 × 1350](../linkedin/15-artifact-provenance-linkedin.png)

## Business impact

When a bad release reaches production (DEV-006), the first question is which build it was. Without provenance the team cannot say which commit to fix or which digest is safe to restore.

## Components

| Component | Role in this view |
|---|---|
| Commit | a1b2c3d (fictional) |
| Test result | Jenkins JUnit report |
| Scan report | Trivy JSON, no critical |
| Release manifest | commit, reports, digest |
| Registry digest | sha256:… immutable |
| Local image ID | not portable |
| Simulated value | simulator only |
| Report missing | promotion blocked |
| Tag moved | ':latest' now points elsewhere |

## Numbered flow

1. Each build starts from one commit (fictional SHA).
2. Jenkins records the JUnit test result.
3. Trivy writes a JSON scan report for the image.
4. A release manifest records commit, report locations and digest.
5. Promotion pins the registry digest, which is immutable.
6. A local image ID identifies an image on one machine only; it is never promoted.
7. Values produced by the simulator are labelled simulated.
8. A missing report blocks promotion (DEV-002); tags such as latest can move and are never trusted.

## Failure symptom and next observation

- **Failure symptom:** Two environments run 'the same version' but behave differently.
- **Next diagnostic observation:** Compare the running digest in each environment with the release manifest. Different digests under the same tag explain it.

## Proposed validation

Proposed: a promotion step that refuses any image without a manifest entry linking digest, commit, test and scan. Not built.

## Rollback condition

If a digest has no manifest, do not promote it; return to the last digest that has one.

## Design trade-off

Recording a manifest for every build adds pipeline work and storage, but it is what makes a precise rollback (DEV-025) possible.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-002 | Critical vulnerability in a container image |
| DEV-004 | Pod enters ImagePullBackOff |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: running digest versus the manifest's digest for the release ID. |
| **Consultant:** impact, cost or continuity | Precise provenance shortens incidents and answers auditors' 'what exactly was deployed' question. |
| **Architect:** alternative and deciding constraint | An alternative is signing images and attaching attestations in the registry (for example with Sigstore). Stronger, but adds key management. A compliance requirement for signed artifacts decides. |

<details>
<summary>Five interview questions</summary>

1. Why promote a digest rather than a tag?
2. What is the difference between a local image ID and a registry digest?
3. What should a release manifest contain?
4. How does provenance help a rollback?
5. When would you add image signing?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
