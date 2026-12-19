# 05 · DevSecOps Pipeline

**Status:** Proposed design · **Category:** Architecture · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Does a release stop when a required SonarQube or Trivy report fails, is missing or is malformed?

[![DevSecOps Pipeline](05-devsecops-pipeline.png)](05-devsecops-pipeline.png)

Files: [editable source](05-devsecops-pipeline.drawio) · [SVG](05-devsecops-pipeline.svg) · [PNG](05-devsecops-pipeline.png) · [LinkedIn 1080 × 1350](../linkedin/05-devsecops-pipeline-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run.

## Business impact

Security reviewed payments/api once before each release. Findings arrived late, blocked releases and were often not exploitable, while real issues in dependencies went unnoticed. A security review at the end delays releases and still misses issues that a scanner would have caught on the first commit.

## Components

| Component | Role in this view |
|---|---|
| Plan + code | threat model · secret scanning · secure review |
| Build + test | SAST, SCA + SBOM, DAST, IaC and image scans |
| Release | signed with provenance · OPA policy check |
| Deploy | admission control: signed, non-root images only |
| Operate + monitor | runtime protection, WAF, SIEM, pen tests |
| One findings loop | dedupe, prioritize by real risk, ticket, verify |

## Numbered flow

1. Plan: STRIDE threat model per feature and security stories with abuse cases.
2. Code: secret scanning in the IDE and pre-commit, secure review with CODEOWNERS.
3. Build: SAST and SCA with an SBOM; a secret or critical SAST finding fails the build.
4. Test: DAST against the ephemeral environment, IaC and image scans; high risk blocks the PR.
5. Release: signing and SLSA provenance, an OPA policy check; unsigned or critical CVE means no release.
6. Deploy: admission control allows only signed, non-root images; runtime secrets come from the vault.
7. Operate and monitor: runtime protection, WAF and cloud posture, SIEM detections, pen tests and bug bounty.
8. All findings go to vulnerability management, which dedupes, enriches and prioritizes them, creates tickets with due dates (critical 7 days, high 30, medium 90) and verifies fixes with the same pipeline.

## Failure symptom and next observation

- **Failure symptom:** A critical vulnerability is found in an image already promoted (DEV-002).
- **Next diagnostic observation:** Check whether the scan report for that digest exists and parsed correctly; a missing or malformed report that did not block promotion is the defect.

Failure scenario: A scanner is upgraded and starts reporting hundreds of new medium findings. Teams ignore the queue, and a real critical is missed. Prioritizing by exploitability (KEV, EPSS) and reachability keeps the queue usable.

Diagnostic order:

1. Find which gate failed and open its report in the pipeline run.
2. Check whether the finding is reachable in this service or only present in an unused dependency.
3. Look for the same finding across scanners in the vulnerability management tool.
4. For admission denials, read the policy decision and the image's signature status.

## Proposed validation

Proposed: plant a test secret and a known vulnerable dependency in a sample repo and confirm the right gates fail. Not run; SLAs are illustrative.

## Rollback condition

Reject the affected digest and return to the last digest with a clean, valid report.

## Design trade-off

Blocking gates stop risky releases but frustrate teams when findings are false positives. The design blocks only on secrets, critical issues and unsigned artifacts, and tracks the rest as tickets.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-002 | Critical vulnerability in a container image |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Every finding from every scanner lands in one vulnerability management queue, and overdue criticals (past 7 days) are reported weekly. |
| **Consultant:** impact, cost or continuity | A security review at the end delays releases and still misses issues that a scanner would have caught on the first commit. Remediation SLAs and the few metrics leadership needs on security risk. |
| **Architect:** alternative and deciding constraint | Current decision: A security control and an automated gate in every stage, one findings loop for all scanners, and prioritization by real risk. Alternative: Scan only in the registry after push, not in the pipeline. Less pipeline time, but promotion can happen before a result exists. Whether promotion can wait for registry scans decides. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between SAST, DAST and SCA?
2. Why prioritize findings by exploitability instead of severity alone?
3. What does SLSA provenance prove?
4. What should admission control enforce?
5. How do you avoid scanner fatigue?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
