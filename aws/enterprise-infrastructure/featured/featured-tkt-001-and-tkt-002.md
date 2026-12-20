# Featured walkthrough · TKT-001 and TKT-002

**Status:** Proposed design · **Category:** Featured · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Is this a routing defect, a security group fault or a bad health-check path?

[![Featured walkthrough: TKT-001 and TKT-002](featured-tkt-001-and-tkt-002.png)](featured-tkt-001-and-tkt-002.png)

Files: [editable source](featured-tkt-001-and-tkt-002.drawio) · [SVG](featured-tkt-001-and-tkt-002.svg) · [PNG](featured-tkt-001-and-tkt-002.png)

## Business impact

Both tickets make the Customer Financial Portal unreliable, but for different reasons. TKT-001 stops private instances reaching patches and public endpoints; TKT-002 stops the load balancer reaching the portal at all. Treating one as the other wastes the first hour of an incident.

## Components

| Component | Role in this view |
|---|---|
| Source | app instance, 10.0.11.0/24 |
| Rule | route table app-b: 0.0.0.0/0? |
| Destination | NAT, then internet gateway |
| Observation | no default route in the table |
| Not separated by | a passing mock test alone |
| Different fault | ResponseCodeMismatch = path (13) |
| Live check needed | flow logs, target health |

## Numbered flow

1. TKT-001: the source is an app instance in 10.0.11.0/24. The rule is the subnet's route table. The destination is the NAT gateway and then the internet gateway.
2. Observation for TKT-001: the associated route table has no 0.0.0.0/0 entry, while the other zone's table does.
3. TKT-002: the source is the ALB in sg alb. The rule is sg app's inbound rule on TCP 8000 that must name sg alb. The destination is the portal on port 8000.
4. Observation for TKT-002: target health reason Target.Timeout, with a local /health check that passes.
5. A bad health-check path gives a different observation: ResponseCodeMismatch (view 13, TKT-006).
6. Ask which single observation separates the three: an effective route table, a timeout reason code with flow-log REJECTs on 8000, or a response-code mismatch.
7. A passing configuration assertion proves the code declares the route or rule. It cannot show that packets flow in a live VPC: subnet associations, a NAT outage, or an out-of-band change all sit outside the assertion.

## Failure symptom and next observation

- **Failure symptom:** TKT-001: instances in one zone time out on outbound HTTPS. TKT-002: the portal returns 504 and targets are unhealthy.
- **Next diagnostic observation:** TKT-001: the subnet's effective route table. TKT-002: the target health reason code, then flow logs on port 8000.

## Proposed validation

Proposed: rerun the repository's networking and security-groups mock tests, then (only with authorization) check effective routes and target health in a non-production account. Mock tests alone are configuration assertions.

## Rollback condition

For either ticket, revert the corrective change if it widens access or sends traffic to an unexpected gateway.

## Design trade-off

Mock tests are fast and need no AWS account, but they check what the code says, not what the network does. Live reachability checks need authorization and an environment.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-001 | Private subnet has no route to NAT gateway (VPC) |
| TKT-002 | ALB returns 504 because app SG blocks ALB (Security groups / ALB) |
| TKT-006 | Targets unhealthy due to wrong health check path (ALB) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable checks: route table entries for TKT-001; reason code plus flow-log REJECTs for TKT-002. |
| **Consultant:** impact, cost or continuity | Separating the faults quickly shortens a customer-facing outage (TKT-002) and a patching gap (TKT-001). |
| **Architect:** alternative and deciding constraint | An alternative is VPC Reachability Analyzer for both, which checks configuration paths without sending packets. It still cannot see a NAT gateway outage or an application not listening; that limit decides when a live test is required. |

## Evidence boundary

TKT-001: the saved checklist reports two passing mock tests; the project repository's `evidence/TKT-001.md` describes a local routing model and a fault introduced in a disposable copy. That result was not reproduced for this gallery. TKT-002: a later write-up records a baseline and an intentionally introduced fault, with final repository test output still pending; no TKT-002 evidence file exists in the project repository. These are training scenarios: no traffic, live target health or customer impact was measured.

<details>
<summary>Five interview questions</summary>

1. What single observation would show TKT-001 is a routing defect?
2. Why does a Target.Timeout reason point away from the health-check path?
3. What does a passing mock test prove about reachability, and what does it not prove?
4. How would you show the other zone is unaffected in TKT-001?
5. Which ticket is customer-facing first, and why?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
