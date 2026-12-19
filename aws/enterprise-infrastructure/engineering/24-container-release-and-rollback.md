# 24 · Container Release and Rollback

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** If a new portal release fails to start, how do we get back to a compatible version?

[![Container Release and Rollback](24-container-release-and-rollback.png)](24-container-release-and-rollback.png)

Files: [editable source](24-container-release-and-rollback.drawio) · [SVG](24-container-release-and-rollback.svg) · [PNG](24-container-release-and-rollback.png) · [LinkedIn 1080 × 1350](../linkedin/24-container-release-and-rollback-linkedin.png)

## Business impact

A release that cannot start leaves the portal running on fewer instances while the refresh retries. Rolling back to an image that cannot read the current schema would turn a failed release into data errors.

## Components

| Component | Role in this view |
|---|---|
| Select image | czar-fintech-portal:1.1.0 (fictional) |
| Launch template v2 | app_version + user data |
| Instance refresh | replace a share at a time |
| docker run | env, secret ARN, port 8000 |
| Readiness | curl /health, then ALB check |
| Serving traffic | new release healthy |
| Start command fails | container exits and restarts |
| Never healthy | refresh stops at its threshold |
| Schema compatible? | previous version vs current DB |
| Launch template v1 | restore 1.0.0 |
| Escalate | forward fix if schema changed |

## Numbered flow

1. A release selects a new image tag in ECR (fictional names).
2. The launch template's new version carries app_version and the user data that starts it.
3. An instance refresh replaces instances a share at a time.
4. User data runs docker run with environment values, the secret ARN and port 8000.
5. Readiness is a local curl of /health, then the ALB health check.
6. If the start command is wrong, the container exits and restarts.
7. New instances never become healthy, and the refresh stops at its health threshold.
8. Before restoring the previous launch template version, confirm the old image still works with the current schema.
9. If it does, restore version 1; if the schema changed, escalate for a forward fix.

## Failure symptom and next observation

- **Failure symptom:** New instances fail health checks after a release; container logs show the process exiting right after start.
- **Next diagnostic observation:** Read the bootstrap log group for the new instance: a failing start command and a failing image pull leave different lines.

## Proposed validation

Proposed: in Docker Compose, use the repository's bad-command simulation to reproduce the crash, then confirm the previous image starts with the same database. Not run here.

## Rollback condition

Restore the previous launch template version when new instances fail readiness and the previous image is compatible with the current schema; otherwise stop the refresh and escalate.

## Design trade-off

Instance refresh with a minimum healthy percentage keeps capacity during a bad release but leaves mixed versions running for a while. The design accepts that because both versions must already share the schema.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-024 | Container/instance crash loop from bad start command (Application) |
| TKT-025 | User data script failure (EC2) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: bootstrap log lines and container exit codes on one new instance. |
| **Consultant:** impact, cost or continuity | A fast, safe rollback keeps a bad release from becoming a customer-facing outage. |
| **Architect:** alternative and deciding constraint | An alternative is blue-green with a second Auto Scaling group behind the same ALB. It gives instant rollback but doubles capacity during releases. Release frequency and cost tolerance decide. |

<details>
<summary>Five interview questions</summary>

1. Why check schema compatibility before rolling back an image?
2. How does instance refresh limit the damage of a bad release?
3. What is the difference between a failed pull and a failed start in the logs?
4. When would blue-green be worth the extra capacity?
5. How do you choose the minimum healthy percentage?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
