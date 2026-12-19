# 05 · DevSecOps Pipeline

**Status:** Proposed design · **Category:** Architecture · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![DevSecOps Pipeline](05-devsecops-pipeline.png)](05-devsecops-pipeline.png)

Files: [editable source](05-devsecops-pipeline.drawio) · [SVG](05-devsecops-pipeline.svg) · [PNG](05-devsecops-pipeline.png) · [LinkedIn 4:5 version](../linkedin/05-devsecops-pipeline-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Every finding from every scanner lands in one vulnerability management queue, and overdue criticals (past 7 days) are reported weekly. |
| **Business consequence** | A security review at the end delays releases and still misses issues that a scanner would have caught on the first commit. |
| **Architectural decision** | A security control and an automated gate in every stage, one findings loop for all scanners, and prioritization by real risk. |

## Business problem

Security reviewed payments/api once before each release. Findings arrived late, blocked releases and were often not exploitable, while real issues in dependencies went unnoticed.

## Walkthrough

1. Plan: STRIDE threat model per feature and security stories with abuse cases.
2. Code: secret scanning in the IDE and pre-commit, secure review with CODEOWNERS.
3. Build: SAST and SCA with an SBOM; a secret or critical SAST finding fails the build.
4. Test: DAST against the ephemeral environment, IaC and image scans; high risk blocks the PR.
5. Release: signing and SLSA provenance, an OPA policy check; unsigned or critical CVE means no release.
6. Deploy: admission control allows only signed, non-root images; runtime secrets come from the vault.
7. Operate and monitor: runtime protection, WAF and cloud posture, SIEM detections, pen tests and bug bounty.
8. All findings go to vulnerability management, which dedupes, enriches and prioritizes them, creates tickets with due dates (critical 7 days, high 30, medium 90) and verifies fixes with the same pipeline.

## Design trade-off

Blocking gates stop risky releases but frustrate teams when findings are false positives. The design blocks only on secrets, critical issues and unsigned artifacts, and tracks the rest as tickets.

## Realistic failure

A scanner is upgraded and starts reporting hundreds of new medium findings. Teams ignore the queue, and a real critical is missed. Prioritizing by exploitability (KEV, EPSS) and reachability keeps the queue usable.

## Troubleshooting steps

1. Find which gate failed and open its report in the pipeline run.
2. Check whether the finding is reachable in this service or only present in an unused dependency.
3. Look for the same finding across scanners in the vulnerability management tool.
4. For admission denials, read the policy decision and the image's signature status.

## Proposed validation check

Proposed: plant a test secret and a known vulnerable dependency in a sample repo and confirm the right gates fail. Not run; SLAs are illustrative.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Which scanner runs where, gate rules and admission policies. |
| **Consultant** | Remediation SLAs and the few metrics leadership needs on security risk. |
| **Architect** | Shift left and shield right working together, with one findings loop. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between SAST, DAST and SCA?
2. Why prioritize findings by exploitability instead of severity alone?
3. What does SLSA provenance prove?
4. What should admission control enforce?
5. How do you avoid scanner fatigue?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
