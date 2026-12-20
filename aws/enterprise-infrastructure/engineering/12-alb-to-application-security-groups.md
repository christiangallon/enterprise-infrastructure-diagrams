# 12 · ALB-to-Application Security Groups

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Can the load balancer reach its targets on the application port?

[![ALB-to-Application Security Groups](12-alb-to-application-security-groups.png)](12-alb-to-application-security-groups.png)

Files: [editable source](12-alb-to-application-security-groups.drawio) · [SVG](12-alb-to-application-security-groups.svg) · [PNG](12-alb-to-application-security-groups.png) · [LinkedIn 1080 × 1350](../linkedin/12-alb-to-application-security-groups-linkedin.png)

## Business impact

If the load balancer cannot reach the portal instances on port 8000, every customer request fails with a gateway error even though the instances and database are running. Balances and documents are unavailable until the rule is restored.

## Components

| Component | Role in this view |
|---|---|
| Portal client | HTTPS 443 to the ALB |
| Application Load Balancer | sg alb · listener 443 |
| ALB SG egress | TCP 8000 → sg app |
| App SG ingress | TCP 8000 from sg alb |
| Portal on EC2 | listens on 8000 · /health |
| Ingress rule missing | no rule names sg alb |
| Health checks time out | targets unhealthy · client sees 504 |
| Read reason code | Target.Timeout vs ResponseCodeMismatch |
| Restore source-group rule | security-groups module |
| Targets healthy | two consecutive passing checks |

## Numbered flow

1. A portal client connects to the ALB on HTTPS 443; sg alb admits it from the allowed client ranges.
2. The ALB forwards to the target group on port 8000. sg alb's egress rule allows TCP 8000 to sg app.
3. sg app's ingress rule allows TCP 8000 only from sg alb (a source-group reference, not a CIDR).
4. The portal answers /health with 200 and serves requests; responses return over the same connection.
5. If sg app has no rule naming sg alb, health checks and requests are dropped and time out.
6. The ALB marks targets unhealthy and clients receive 504.
7. Read the target health reason code first: Target.Timeout points to network or security groups, not the health check path.
8. Restore the source-group rule through the security-groups module and wait for two passing checks.

## Failure symptom and next observation

- **Failure symptom:** Targets show unhealthy with reason Target.Timeout and the client sees HTTP 504, while the instances pass a local curl to /health.
- **Next diagnostic observation:** Compare the target health reason code with a local health check on the instance. A timeout with a healthy local check separates a network or security group fault from a bad health-check path (13).

## Proposed validation

Proposed: a Terraform mock test that asserts sg app ingress on app_port references sg alb, and sg alb egress on app_port references sg app. The repository's security-groups module defines both rules; this gallery did not run its tests.

## Rollback condition

If restoring the rule widens access (for example a CIDR instead of the source group), revert it and re-apply the source-group reference only.

## Design trade-off

Source-group references keep the rule correct as ALB nodes change address, but they are harder to read in flow logs than CIDR rules. The design accepts that because CIDR rules would admit anything in the subnet.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-002 | ALB returns 504 because app SG blocks ALB (Security groups / ALB) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Check target health reason codes and VPC Flow Logs for REJECT records on port 8000 from the ALB's subnet addresses. |
| **Consultant:** impact, cost or continuity | Every minute of 504s is a full portal outage; a peer-reviewed security group change avoids a cheap mistake becoming a customer-facing incident. |
| **Architect:** alternative and deciding constraint | An alternative is placing ALB and instances in one security group with a self-referencing rule. It is simpler but lets any instance reach any other on 8000. A requirement for tier isolation is the constraint that keeps two groups. |

## Evidence boundary

The project repository holds the TKT-002 ticket folder. The brief notes a later write-up with a baseline and an intentionally introduced fault, with final repository test output still pending; no TKT-002 evidence file exists in `evidence/`.

<details>
<summary>Five interview questions</summary>

1. Why reference the ALB's security group instead of the public subnet CIDRs?
2. Which target health reason code points to a security group problem?
3. Why can an instance pass a local health check and still be unhealthy in the target group?
4. What does a 504 tell you that a 502 does not?
5. What would you look for in VPC Flow Logs to confirm the drop?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
