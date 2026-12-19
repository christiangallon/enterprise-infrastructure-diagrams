# 13 · Target Health and Listener Rules

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Why is a target unhealthy, and which layer is at fault?

[![Target Health and Listener Rules](13-target-health-and-listener-rules.png)](13-target-health-and-listener-rules.png)

Files: [editable source](13-target-health-and-listener-rules.drawio) · [SVG](13-target-health-and-listener-rules.svg) · [PNG](13-target-health-and-listener-rules.png) · [LinkedIn 1080 × 1350](../linkedin/13-target-health-and-listener-rules-linkedin.png)

## Business impact

Unhealthy targets mean the load balancer has nowhere to send portal traffic. Diagnosing the wrong layer, such as editing security groups when the health check path is wrong, extends the outage and can create a second problem.

## Components

| Component | Role in this view |
|---|---|
| Client request | HTTPS to the portal |
| Listener 443 | TLS policy TLS 1.3 / 1.2 · cert |
| Target group | port 8000 · check /health · matcher 200 |
| Health check result | interval 15 s · 2 healthy / 3 unhealthy |
| Healthy target | request forwarded |
| Target.Timeout | no answer within 5 s |
| ResponseCodeMismatch | e.g. 404 from wrong path |
| Connection refused | nothing listening on 8000 |
| Check routes and SGs | see views 11 and 12 |
| Compare path and matcher | curl the configured path locally |
| Compare ports | container port vs target port |
| Certificate error | browser fails before any target |
| Change one setting | via Terraform, then re-check |
| Healthy again | 2 consecutive passes |

## Numbered flow

1. A client request reaches listener 443, which terminates TLS (prod requires HTTPS; port 80 redirects).
2. The listener forwards to the target group on port 8000.
3. The target group probes /health every 15 seconds and expects status 200 within 5 seconds.
4. Two passes mark a target healthy; three failures mark it unhealthy.
5. Target.Timeout: no answer. Check routes and security groups (11, 12).
6. ResponseCodeMismatch: the app answered with another code, for example 404 from a wrong path. Compare the configured path and matcher with a local request.
7. Connection refused or 502 at the client: nothing is listening on the target port. Compare the container's published port with the target port.
8. A certificate error fails before any target is chosen; check the listener certificate.
9. Change one setting through Terraform and wait for two consecutive passes.

## Failure symptom and next observation

- **Failure symptom:** The ALB reports UnHealthyHostCount above zero, and clients see 502, 503 or 504 depending on the branch.
- **Next diagnostic observation:** Read the reason code on each unhealthy target before changing anything: Timeout, ResponseCodeMismatch and connection errors lead to different branches.

## Proposed validation

Proposed: Terraform mock tests asserting health_check_path = /health, matcher 200 and target port = app_port. Locally, the repository's port-mismatch simulation could reproduce the 502 branch; not run here.

## Rollback condition

If a health check change makes targets healthy but real requests still fail, revert it: a check that passes while the app is broken is worse than a failing one.

## Design trade-off

A short interval and low unhealthy threshold remove bad targets fast but can flap during slow starts. The design pairs 15-second checks with a 300-second Auto Scaling grace period.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-002 | ALB returns 504 because app SG blocks ALB (Security groups / ALB) |
| TKT-006 | Targets unhealthy due to wrong health check path (ALB) |
| TKT-010 | 502 Bad Gateway from proxy: port mismatch (Application / ALB) |
| TKT-022 | HTTPS listener certificate error (ALB / TLS) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the reason code per target, plus a local curl of the configured path and port on one instance. |
| **Consultant:** impact, cost or continuity | Picking the right branch first shortens the outage and avoids risky changes during an incident. |
| **Architect:** alternative and deciding constraint | An alternative is a deep health check that also tests the database. It catches more, but one slow database can mark every target unhealthy at once. Whether the portal can serve anything useful without the database is the constraint that decides. |

<details>
<summary>Five interview questions</summary>

1. What does each target health reason code tell you?
2. Why can a deep health check take down every target at once?
3. How do you tell a 502 from a port mismatch apart from a 504 from a security group?
4. Why does the listener certificate fail before any health check matters?
5. How do health check timing and the Auto Scaling grace period interact?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
