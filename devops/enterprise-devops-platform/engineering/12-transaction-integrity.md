# 12 · Transaction Integrity

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Does the amount a customer submits come back exactly the same when it is read?

[![Transaction Integrity](12-transaction-integrity.png)](12-transaction-integrity.png)

Files: [editable source](12-transaction-integrity.drawio) · [SVG](12-transaction-integrity.svg) · [PNG](12-transaction-integrity.png) · [LinkedIn 1080 × 1350](../linkedin/12-transaction-integrity-linkedin.png)

## Business impact

A transaction API that returns the wrong amount, even once, damages customer trust and creates reconciliation work. This is the defect at the centre of DEV-006, and it passes every health check.

## Components

| Component | Role in this view |
|---|---|
| POST /transactions | amount 12500, USD (illustrative) |
| Validation | integer, positive, ISO currency |
| FastAPI service | no float conversion |
| PostgreSQL | amount_minor BIGINT, currency CHAR(3) |
| GET /transactions/{id} | returns 12500 USD |
| 422 rejected | e.g. 125.00 as a float |
| Unit conversion bug | divides by 10 in candidate |
| Reads back 1250 | HTTP 200, wrong amount |
| Read-back comparison | submitted = retrieved? |
| Stop promotion | see DEV-006 |

## Numbered flow

1. The client posts a transaction of 12,500 minor units in USD (illustrative; 125.00 dollars).
2. Validation accepts only a positive integer and an ISO 4217 currency code.
3. The FastAPI service never converts the amount to a floating-point number.
4. PostgreSQL stores amount_minor as BIGINT and currency as CHAR(3).
5. GET /transactions/{id} returns exactly what was stored.
6. Invalid input, such as a float amount, is rejected with 422.
7. A candidate with a unit-conversion bug returns 1,250 with HTTP 200.
8. A read-back comparison catches the mismatch and stops promotion.

## Failure symptom and next observation

- **Failure symptom:** Customers (synthetic) see amounts ten times smaller than they submitted; every endpoint reports healthy.
- **Next diagnostic observation:** Submit a known synthetic transaction and compare the stored row, the API response and the submitted value. Which one differs first locates the bug.

## Proposed validation

Proposed: a contract test that posts a set of illustrative amounts and asserts identical read-back, run against both control and candidate. Not run.

## Rollback condition

If any read-back differs from the submitted amount, stop promotion and return to the last digest that passed the comparison.

## Design trade-off

Integer minor units avoid rounding errors but require knowing each currency's exponent. The design accepts a small currency table over floating-point risk.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-006 | A bad release reaches simulated production |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: submitted amount, stored amount_minor and returned amount for one synthetic transaction. |
| **Consultant:** impact, cost or continuity | Correct money handling is the product. A wrong amount is a trust and regulatory issue, not just a bug. |
| **Architect:** alternative and deciding constraint | An alternative is a NUMERIC(19,4) column with decimal types end to end. It handles fractional units but every language layer must avoid floats. The number of services touching the amount decides. |

<details>
<summary>Five interview questions</summary>

1. Why store money as integer minor units?
2. Why does a health check not catch a wrong amount?
3. Where would you test read-back equality in the pipeline?
4. How do currencies with no minor unit change the design?
5. What would you log about a transaction, and what would you never log?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
