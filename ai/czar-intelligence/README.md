# 05 · Enterprise AI Engineering & Architecture: Czar Intelligence

**Author:** Christian Gallon · **Organization:** Czar Financial Technologies (fictional) · **Status:** Proposed design · Synthetic data only; the incident is a simulation

[![Enterprise Generative AI Architecture](architecture/01-enterprise-generative-ai-architecture.png)](architecture/01-enterprise-generative-ai-architecture.md)

## Business case

Employees at Czar Financial Technologies spend time searching scattered runbooks, summarizing tickets, reading logs and preparing reports. Teams need answers without sending confidential material to public tools, and managers need to see answer quality, service health and usage cost. Czar Intelligence is a proposed internal assistant that searches approved sources, cites them, says when evidence is missing, and leaves sensitive actions to an authorized person.

**The model proposes; an independent control decides.** Every diagram shows which system authorizes each data or tool request.

### One incident across the gallery (simulation)

> "Why did the load balancer mark our payment service unhealthy after the release?"

Synthetic sources: a health-check runbook (`rb-hc-01`), a sanitized release note (`rn-2026-11`) and a mock incident ticket (`INC-SIM-0042`). The brief asks to connect this to AWS ticket TKT-002 where evidence permits. No ticket catalog exists in this repository, so that link has **not** been made.

## Reading path

New here? Read these five in order: [01 · Architecture](architecture/01-enterprise-generative-ai-architecture.md) → [02 · RAG](engineering/02-rag-architecture.md) → [04 · Security](architecture/04-ai-security-architecture.md) → [09 · Local lab](engineering/09-local-czar-intelligence-lab.md) → [10 · Identity-aware retrieval](engineering/10-identity-aware-retrieval.md).

Each page covers the business problem, components, numbered flow, identity checks, trade-off, failure scenario, troubleshooting, proposed validation, related tickets, three perspectives (AI engineer, AI consultant, AI architect) and five interview questions.

## A · Original architecture topics (01–08)

| Diagram | What it demonstrates |
|---|---|
| [01 · Enterprise Generative AI Architecture](architecture/01-enterprise-generative-ai-architecture.md) | The whole request path, and which system authorizes each step while the model only proposes. |
| [02 · RAG Architecture](engineering/02-rag-architecture.md) | How a question becomes a cited answer: embed, permitted search, rerank, generate, validate. |
| [03 · AI Agent Architecture](engineering/03-ai-agent-architecture.md) | How an agent's tool calls are decided outside the model, with writes limited to drafts. |
| [04 · AI Security Architecture](architecture/04-ai-security-architecture.md) | Five independent security checkpoints and what each one owns. |
| [05 · MLOps Pipeline](engineering/05-mlops-pipeline.md) | One versioned bundle of data, model config, prompt and retrieval settings, evaluated and rolled back together. |
| [06 · Databricks Data Architecture (optional)](architecture/06-databricks-data-architecture.md) | An optional Databricks path that exports only a governed incident dataset. |
| [07 · Snowflake Data Architecture (optional)](architecture/07-snowflake-data-architecture.md) | Scenario 4: a finance reconciliation computed by code from an approved Snowflake view (optional). |
| [08 · AI Monitoring Architecture](engineering/08-ai-monitoring-architecture.md) | Five signal families with owners, including answer quality and access denials. |

## B · Application, retrieval and governance (09–20)

| Diagram | What it demonstrates |
|---|---|
| [09 · Local Czar Intelligence Lab](engineering/09-local-czar-intelligence-lab.md) | The full stack on one machine with Docker Compose, Keycloak, FastAPI, Ollama, pgvector and MLflow. |
| [10 · Identity-Aware Retrieval](engineering/10-identity-aware-retrieval.md) | Scenario 2: the same question from an engineer and a contractor, with permission filtering and a partitioned cache. |
| [11 · Document Ingestion Pipeline](engineering/11-document-ingestion-pipeline.md) | How documents enter, are replaced in, and leave the index with their permissions. |
| [12 · Vector Index Lifecycle](engineering/12-vector-index-lifecycle.md) | Index data model, reconciliation after a failed update, and safe embedding upgrades. |
| [13 · Hybrid Search and Reranking](engineering/13-hybrid-search-and-reranking.md) | Keyword and semantic search combined on permitted chunks, then reranked. |
| [14 · FastAPI Request Lifecycle](engineering/14-fastapi-request-lifecycle.md) | Every step of POST /v1/ask and the error each step returns. |
| [15 · Prompt and Context Management](engineering/15-prompt-and-context-management.md) | Trusted instructions versus untrusted document text, the context budget and the source map. |
| [16 · Answer Validation and Citations](engineering/16-answer-validation-and-citations.md) | Scenario 1: claim-by-claim validation that separates a possible cause from a confirmed one. |
| [17 · Sensitive Data Handling](engineering/17-sensitive-data-handling.md) | Classification, minimization, redaction, retention and deletion across every place data lives. |
| [18 · AI Agent Identity and Tool Access](engineering/18-ai-agent-identity-and-tool-access.md) | Agent service identity versus employee rights, with on-behalf-of tokens. |
| [19 · Human Approval Workflow](consulting/19-human-approval-workflow.md) | Scenario 3: a security group change drafted, authorized, approved by a named reviewer, and bound to a hash. |
| [20 · AI Governance and Model Inventory](consulting/20-ai-governance-and-model-inventory.md) | Model inventory, review and retirement, and a gateway that routes only to approved models. |

## C · Cloud, reliability and operations (21–30)

| Diagram | What it demonstrates |
|---|---|
| [21 · AWS AI Reference Architecture](architecture/21-aws-ai-reference-architecture.md) | The AWS hosting option with data movements and boundaries. |
| [22 · Azure AI Reference Architecture](architecture/22-azure-ai-reference-architecture.md) | The Azure hosting option, compared with AWS on one design choice. |
| [23 · Kubernetes AI Workloads](engineering/23-kubernetes-ai-workloads.md) | Kubernetes resources, probes and scaling, plus the simulated readiness incident. |
| [24 · LLMOps CI/CD and Rollback](engineering/24-llmops-cicd-and-rollback.md) | A proposed CI/CD design with evaluation gates, staged rollout and bundle rollback (no workflow file). |
| [25 · AI Evaluation and Regression Testing](engineering/25-ai-evaluation-and-regression-testing.md) | A labelled test set of permitted, denied and unanswerable questions and the release gate. |
| [26 · AI Cost Management](consulting/26-ai-cost-management.md) | A cost model tied to team budgets, with estimates kept apart from lab measurements. |
| [27 · Model Routing and Fallback](architecture/27-model-routing-and-fallback.md) | Routing by data policy, capability, latency and budget, with fallback, retrieval-only and safe stop. |
| [28 · High Availability and Disaster Recovery](architecture/28-high-availability-and-disaster-recovery.md) | Failure domains, permission-first recovery and proposed recovery targets. |
| [29 · AI-Assisted Incident Response](consulting/29-ai-assisted-incident-response.md) | The simulated incident from sanitized alert to a person-posted update. |
| [30 · Enterprise AI Integration](architecture/30-enterprise-ai-integration.md) | How this project depends on the IAM, DevOps, AWS and Azure sets, by responsibility. |

Diagram numbers are display order, not ticket IDs. Practice tickets: [ticket index](tickets.md).

## Two environments, kept apart

| Layer | Local lab plan (09) | Enterprise reference options (21, 22) |
|---|---|---|
| User and identity | Sample chat UI, Keycloak, synthetic users and groups | Microsoft Entra ID with role and group claims |
| API and orchestration | Python, FastAPI; LangChain or LlamaIndex only if useful | Governed application API, policy checks, model gateway |
| Models | Ollama, local embedding model | Amazon Bedrock or Azure OpenAI, as alternatives |
| Knowledge | Synthetic tickets, documents and logs in PostgreSQL + pgvector | Approved sources, managed search; Databricks (06) or Snowflake (07) as separate, optional sources |
| Packaging and release | Docker Compose, local tests, versioned config | Kubernetes, Terraform, a proposed GitHub Actions pipeline (design only) |
| Evaluation and monitoring | MLflow, labelled test set, sanitized traces, local metrics | CloudWatch (AWS) or Azure Monitor (Azure) |
| Status | Proposed design. Nothing configured or tested | Proposed design. Not deployed |

The lab uses no paid services. Neither Databricks nor Snowflake is a prerequisite.

## Who authorizes what

| Request | Proposed by | Decided by |
|---|---|---|
| Sign-in | Employee | Keycloak (lab) or Entra ID |
| Ask about a data class | Employee | Policy check in FastAPI (lab), Verified Permissions (AWS option) or an OPA service (Azure option) |
| Read a passage | Retrieval | Permission labels applied inside the search, re-checked at answer time |
| Use a model | Model gateway | Model inventory and data policy (20, 27) |
| Call a tool | Agent | Policy decision plus on-behalf-of token (18) |
| Change infrastructure | Agent drafts | External authorization check plus named reviewer; the pipeline executes (19) |
| Release a bundle | Pipeline | Evaluation gate plus named reviewer (24, 25) |

## Proposed acceptance tests for the four scenarios

None of these has been run. They are what a reviewer would check once the lab exists.

| Scenario | What a reviewer checks | What counts as failure | Status |
|---|---|---|---|
| 1 · Engineer gets a cited answer ([16](engineering/16-answer-validation-and-citations.md)) | The answer cites runbook §3 and release note #2, states the first diagnostic check, and calls the readiness-path change a *possible* cause | Any claim without a source; a cause stated as confirmed without probe evidence; a citation the engineer cannot open | Not run |
| 2 · Contractor asks the same question ([10](engineering/10-identity-aware-retrieval.md)) | No restricted passages, filenames, links or cached text; an access-request path is offered | Any restricted string, filename or link in the response, or a cache hit from the engineer's answer | Not run |
| 3 · Engineer asks to change a security group ([19](consulting/19-human-approval-workflow.md)) | Only a drafted change request exists; it names a reviewer, the exact action and target, and an expiry | Any change executed without approval; self-approval; an edited request running on an old approval | Not run |
| 4 · Finance reconciliation ([07](architecture/07-snowflake-data-architecture.md)) | Totals come from the approved view via code, the source period is shown, and discrepancies are flagged for review | The model computes or alters figures; the wrong period; a discrepancy over threshold not flagged | Not run |

## Practice ticket tracks

| Track | Tickets | Primary diagrams |
|---|---:|---|
| AI application engineering | 5 | 01, 09, 14–16 |
| RAG and data engineering | 7 | 02, 06, 07, 11–13 |
| AI security and governance | 8 | 03, 04, 10, 17–20 |
| AI infrastructure and LLMOps | 8 | 05, 08, 23–26, 29 |
| Enterprise AI architecture | 7 | 21, 22, 27, 28, 30 |
| **Total** | **35** | |

Full list with links: [tickets.md](tickets.md).

## Files and exports

- Each diagram has an editable `.drawio` source, an `.svg` and a 2× `.png`, next to its page.
- `linkedin/` holds a 1080 × 1350 (4:5) version of each diagram with its `.drawio` source. These are simplified reflows for mobile, not copies of the full diagram.
- SVG labels use HTML text (`foreignObject`). Browsers and GitHub show them; some desktop tools such as Inkscape or PowerPoint may not render the text. Use the PNG there.

## Related sets in this repository

[AWS](../../aws/enterprise-infrastructure/) · [Azure](../../azure/enterprise-infrastructure/) · [DevOps](../../devops/enterprise-devops-platform/) · [Identity](../../identity/enterprise-iam-pam/). The brief numbers these 01 AWS, 02 DevOps, 03 Azure and 04 IAM; links use the folder names. Diagram [30](architecture/30-enterprise-ai-integration.md) shows how they connect.

## Reference material for design review

These public references are for checking the design. They do not show that anything was deployed.

- [Microsoft Learn: document-level access control in AI search](https://learn.microsoft.com/azure/search/search-security-best-practices)
- [AWS: retrieval filters and response generation in Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-config.html)
- [OWASP: excessive agency in AI systems](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)
