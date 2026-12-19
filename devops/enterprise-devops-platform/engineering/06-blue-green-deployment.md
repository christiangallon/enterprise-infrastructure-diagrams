# 06 · Blue-Green Deployment

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** If we switch all traffic to a new environment, can we switch back without breaking data?

[![Blue-Green Deployment](06-blue-green-deployment.png)](06-blue-green-deployment.png)

Files: [editable source](06-blue-green-deployment.drawio) · [SVG](06-blue-green-deployment.svg) · [PNG](06-blue-green-deployment.png) · [LinkedIn 1080 × 1350](../linkedin/06-blue-green-deployment-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run. Blue-green deployment is a proposed extension, not part of the case study's implementation.

## Business impact

payments/api deploys take the service down for minutes and rollbacks mean redeploying the old version, which takes longer than the original deploy. An in-place deploy that fails leaves customers on a broken version while the team rebuilds the old one.

## Components

| Component | Role in this view |
|---|---|
| Blue v1.8 serving | 100% of traffic, untouched during the release |
| Deploy green v1.9 | same artifact, size and infrastructure code |
| Test green privately | smoke, integration, replayed traffic on :8443 |
| Switch | one listener change · all new requests to green |
| Watch, then retire blue | ~1 h warm · errors rise → switch back |

## Numbered flow

1. Blue (v1.8) serves 100% of traffic across zones a, b and c.
2. Deploy green (v1.9) from the same artifact, same size and same infrastructure code.
3. Test green with smoke, integration and replayed traffic on the private test listener (:8443).
4. Switch: one listener rule change sends all new requests to green within seconds.
5. Watch: keep blue warm for about an hour; if the error rate rises, switch back.
6. Retire blue once green is stable.
7. Database changes follow expand and contract: add columns or tables both versions can use, switch, then remove old ones in a later release.
8. Sessions live in Redis, not in instance memory; queue consumers in green start only after the switch.

## Failure symptom and next observation

- **Failure symptom:** After a switch, errors rise and switching back does not help.
- **Next diagnostic observation:** Check whether the new release changed the schema in a way the old release cannot read (view 26).

Failure scenario: v1.9 includes a migration that renames a column. After the switch, error rates rise and the team switches back, but v1.8 cannot read the renamed column. Expand and contract would have kept both versions working.

Diagnostic order:

1. Check which target group the listener rule points to.
2. Compare error rate and latency for blue and green target groups.
3. Check the migration history to confirm the schema works for both versions.
4. Confirm green's queue consumers are not running before the switch.

## Proposed validation

Proposed: in staging, switch to green and back and confirm no failed requests during either switch. Not run; versions and timings are illustrative.

## Rollback condition

Switch back only when the old environment is confirmed compatible with the current schema; otherwise repair forward.

## Design trade-off

Blue-green gives near-zero downtime and instant rollback, but doubles infrastructure during each release and needs a database both versions can share.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Before the switch, the pipeline confirms green passes smoke and integration tests on the private listener and that the database schema works for both versions. |
| **Consultant:** impact, cost or continuity | An in-place deploy that fails leaves customers on a broken version while the team rebuilds the old one. Downtime avoided and the extra infrastructure cost per release. |
| **Architect:** alternative and deciding constraint | Current decision: Two identical environments behind one load balancer listener; deploy and test green while blue serves, switch in one change, keep blue warm for rollback. Alternative: Rolling updates (view 20), which the case study uses. No duplicate environment, but slower rollback. Blue-green is a proposed extension; release risk and capacity budget decide. |

<details>
<summary>Five interview questions</summary>

1. Why is rollback in blue-green faster than redeploying?
2. What is the expand and contract pattern?
3. How do you handle sessions during the switch?
4. Why should green's queue consumers wait until after the switch?
5. When would you choose canary over blue-green?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
