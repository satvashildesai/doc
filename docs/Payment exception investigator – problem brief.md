# Payment exception investigator – problem brief

Dec 23, 2026 · @Liam

A GenAI-assisted investigator for cross-border payment and FX settlement exceptions: it reads free-text bank enquiries, links them to the original payment or trade, proposes a root cause with evidence and drafts a reply for an analyst to approve. This brief is the starting point for designing and building it as an 8-week solo portfolio project.

## Problem

When a cross-border payment or an FX trade breaks, operations teams spend days chasing it through free-text messages between banks. About **1–3% of cross-border payments trigger an enquiry**, and each investigation takes about **200 hours end to end**, with **5–10 manual touchpoints** and **5–10 days** to resolve ([Swift, Apr 2025](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)).

**Who has it**

- Payment-operations and correspondent-banking teams at banks.
- Corporate treasury teams waiting on a payment or confirmation.
- Post-trade operations teams for FX and securities, especially after the move to T+1 settlement.

**What goes wrong**

- A beneficiary says funds never arrived, a value date is wrong, charges were deducted, or beneficiary details are missing.
- The enquiry arrives as free text (MT199 / MT299 or email) and is passed along a chain of intermediary banks.
- The analyst starts “cold”: finding the original payment or trade, comparing amounts, dates and settlement instructions, then writing a reply.
- Queues are not prioritised by settlement urgency ([FinTech Futures, Smartstream-sponsored](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows)).

**What it costs**

- Swift’s business case assumes $15–$30 of staff cost per investigation.
- Some of the largest banks cite up to **$20M+ a year** in delay costs ([Swift](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)).
- Customer frustration: banks can wait 1–5+ days just to see a payment’s status.

## Evidence and timing

The strongest evidence comes from Swift, the network operator, so it is close to primary data. Swift also sells a Case Management service, so treat its benefit projections with care.

| Fact | Source | Strength |
| --- | --- | --- |
| Over **72% of exception data fields are free-format** (MT199/MT299) | [Swift, Apr 2025](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf) | Strong (network operator) |
| \~200 hours per investigation end to end, unchanged 2019–2024 | [Swift, Apr 2025](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf) | Strong |
| $602M industry benefit from better case handling | [Swift, Apr 2025](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf) | Projection, not measured |
| After T+1 (May 2024), many buy-side firms missed affirmation deadlines because chasing was manual | [FinTech Futures](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows) | Vendor-sponsored |
| Investigations fall from 30–45 minutes to under 2 with AI | [FinTech Futures](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows) | Vendor claim, unverified |
| Modern Treasury uses an LLM to extract messy bank details from SWIFT wires | [Modern Treasury](https://www.moderntreasury.com/journal/adding-ai-to-modern-treasury-reconciliation) | Vendor |

**Why now**

- Fedwire moved to ISO 20022 in July 2025, and MT/ISO 20022 coexistence for cross-border payments ended in November 2025 ([Swift](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)).
- CHAPS starts rejecting incorrect messages in November 2026 ([Swift](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)).
- UK, EU and Swiss markets move to T+1 settlement on 11 October 2027 ([FinTech Futures](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows)).

## Existing products and the gap

GenAI for payment and settlement exceptions is early and sold only to large institutions.

| Product | What it does | Source |
| --- | --- | --- |
| Swift Case Management | Network-level case handling for payment investigations | [Swift](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf) |
| Smartstream | Starting to pitch agents for post-trade exceptions | [FinTech Futures](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows) |
| Oracle Banking Treasury | Treats manual FX-confirmation matching as a standard queue | [Oracle docs](https://docs.oracle.com/en/industries/financial-services/banking-treasury-management/14.8.2.0.0/trpre/fx-confirmation-matching---auto-manual-matching-process.html) |
| Modern Treasury | LLM extraction of originating-bank details from wires | [Modern Treasury](https://www.moderntreasury.com/journal/adding-ai-to-modern-treasury-reconciliation) |

**The gap (opinion):** almost nothing found is aimed at mid-size banks or corporate treasuries. Kyriba, FIS and Finastra were not checked, so treat the gap as likely rather than proven. For a portfolio, the point is different: no solo project in this space looks like a copy of a popular app, unlike chargebacks or AML.

## What GenAI does vs what stays in Java

Rule of thumb: the LLM reads and writes language; Java decides and moves money.

| GenAI service (LLM) | Java / Spring Boot (deterministic) |
| --- | --- |
| Classify each free-text enquiry into a fixed taxonomy with structured output | Parse and validate MT / ISO 20022 messages (Prowide) |
| Extract references, amounts, dates and parties from messy text | Link each enquiry to its payment or trade by reference and amount |
| Tool-calling agent that looks up the original payment, trade and settlement instructions | Compare amounts, value dates and SSIs; detect the break deterministically where possible |
| Propose a root cause with cited evidence | Case state machine (new → investigating → awaiting approval → resolved) |
| Draft the reply to the counterparty or client | SLA timers and chasers (Quartz), maker-checker approval, outbound message building, immutable audit trail |
| Retrieve similar past cases and playbooks (RAG over pgvector) | RBAC per role, idempotent intake, notifications over WebSocket |

No LLM output changes money or case status without passing Java validation and, where needed, human approval.

## Why it fits me

It is the back office of the forex treasury platform I built (Sep 2023 – Jul 2024), rebuilt with GenAI.

| Treasury platform experience | Becomes in this project |
| --- | --- |
| Quartz scheduler microservice | SLA timers, chasers and escalation per case |
| Auditing service | Immutable case trail of every human and AI action |
| Keycloak + custom RBAC | Analyst / approver / admin roles and maker-checker |
| WebSocket notifications | Live exception queue in the Next.js UI |
| Deal confirmations, external integrations | Linking enquiries to trades and payments, outbound messages |

**Resume gaps it fills**

- **Recent Java:** Spring Boot work dated 2026 instead of July 2024.
- **Provable GenAI:** tool calling, structured outputs, RAG and an evaluation harness, replacing the dropped OpsIQ project.
- **Domain plus AI:** JPMorgan postings require “knowledge of financial services IT systems” ([JPMorgan](https://www.themuse.com/jobs/jpmorganchase/lead-software-engineer-java-aws-agentic-ai)); few candidates show that together with GenAI.

## Risks and how to handle them

| Risk | Mitigation |
| --- | --- |
| Synthetic SWIFT messages and breaks look fake to a payments interviewer | Week-1 domain test (below); base messages on Prowide and Oracle field specs; seed realistic break types |
| Learning MT / ISO 20022 eats the 8-week budget | Limit v1 to a few message types (e.g., MT103, MT202, MT300, MT199) |
| Generated free text is too clean, so the GenAI looks trivial | Generator injects typos, abbreviations, missing references, chained forwards and mixed issues |
| Scope creep across Next.js + microservices + GenAI + AWS | 2–3 Spring Boot services, 1 GenAI service, 1 small AWS deployment |
| Nobody can “try” a bank product | Public demo with seeded cases, a short video and eval results in the README |

If the week-1 test fails, switch to the fallback: public grievance triage, routing and SLA escalation (scored 24/30 vs 25/30 for this project).

## Data

No public dataset of FX trades or exception cases exists, so the project includes a synthetic data generator. The formats are public; the content is generated.

| Resource | Use | Licence / access |
| --- | --- | --- |
| [Prowide Core](https://www.github.com/prowide/prowide-core) | Java library to parse and build every ISO 15022 MT message | Apache-2.0 |
| [Prowide ISO 20022 examples](https://github.com/prowide/prowide-iso20022-examples) | ISO 20022 (pacs, camt) handling | Licence not confirmed |
| [Oracle MT300 spec](https://docs.oracle.com/en/industries/financial-services/banking-treasury-management/14.7.0.0.0/trmsg/mt-300-foreign-exchange-confirmation.html) | FX confirmation field structure | Public docs |
| [ISO 20022 message definitions](https://www.iso20022.org/iso-20022-message-definitions) | XSD schemas for pacs, camt, fxtr | Free download; terms not checked |
| [SWIFT MyStandards](https://www.swift.com/products/mystandards) | Official message usage guidelines | Free tier, needs swift.com account |

**Synthetic generator (build first)**

1. Generate a blotter of payments and FX trades (counterparties, currencies, amounts, value dates, SSIs).
2. Emit valid messages from it with Prowide (e.g., MT103, MT202, MT300).
3. Inject labelled breaks: wrong value date, SSI mismatch, rate break, missing beneficiary details, duplicate payment, charges dispute.
4. Generate free-text MT199-style enquiries and counterparty emails with an LLM, with deliberate noise (typos, abbreviations, missing or wrong references, forwarded chains).
5. Store the injected break as ground truth so classification and root-cause accuracy can be measured.

## First version scope

- **Ingest and link:** a Spring Boot case service ingests messages and enquiries, links each to its payment or trade with deterministic matching, and opens a case.
- **Investigate:** a GenAI service classifies and extracts fields with structured output, runs a tool-calling agent against the payment/trade services, and proposes a root cause with cited evidence.
- **Approve and reply:** the analyst reviews the proposal and drafted reply in a Next.js queue (live over WebSocket); maker-checker approval, SLA timers and audit run in Java.
- **Measure:** an eval harness scores classification and root-cause accuracy against the generator’s ground truth and reports it in the README.

**Out of scope for v1:** real bank connectivity, real SWIFT network access, sending money, multi-tenant onboarding, and full ISO 20022 coverage.

## Stack, constraints and job-market alignment

**Constraints:** solo, about 8 weeks at 10 hours a week (\~80 hours), low cost.

**Required stack:** Next.js frontend, Spring Boot microservices, a separate GenAI service, PostgreSQL, AWS.

**What Java + GenAI job posts ask for** (convenience sample of 12 postings, Aug 2025 – Dec 2026, mostly India; directional only):

| Skill | Postings (of 12) |
| --- | --- |
| Java | 12 |
| Spring Boot, Microservices | 9 each |
| RAG | 8 |
| Agents / tool calling | 7 |
| Docker/Kubernetes, CI/CD | 7 each |
| AWS, PostgreSQL, Kafka/queue, Vector DB | 5 each |
| Spring AI, LangChain4j, Python LangChain/LangGraph | 4 each |
| MCP | 2 |
| Evals / guardrails, Next.js | 0 |

Examples: Citi Pune requires “LangChain4j or Spring AI” ([Citi](https://freehire.me/jobs/software-engineer-java-developer-citi-nkgsoxhk)); Coforge lists Spring AI, LangChain4j or the MCP Java SDK ([Coforge](https://freehire.me/jobs/java-ai-senior-developer-coforge-lw5ar5lv)); Mphasis pairs Java with LangChain/LangGraph ([Mphasis](https://getmereferred.com/in/job-listing/java-genrative-ai-engineer-mphasis-inkabengaluru-2-to-5-years-experience-25326cc9-4183-4817-82cf-8296914faf27)).

**How this shapes the build (opinion)**

- Run at least one LLM task **inside Spring Boot with Spring AI or LangChain4j** (e.g., enquiry classification with structured output). Keep the multi-step investigation agent in the separate GenAI service (Python LangGraph or Java), so both posting types are covered.
- Put pgvector behind Spring AI’s `VectorStore` abstraction.
- Use Kafka or SQS/SNS between services, Keycloak with Spring Security, Docker on ECS with CI/CD, and OpenTelemetry.
- Build an eval harness and guardrails even though postings rarely name them; they separate this from a “basic RAG app”.
- Optional: expose the payment/trade lookup services as MCP tools.

## Week-1 domain test and rough plan

**Domain test (4–6 hours, before any service code)**

- [ ] Read the MT103, MT202, MT300 and MT199 field specs
- [ ] Build and parse a few messages with Prowide Core
- [ ] Write about 10 believable break scenarios, each with the message evidence that reveals it
- [ ] Draft the break taxonomy (fixed categories the LLM must classify into)
- [ ] Decide: go ahead, or switch to the grievance-triage fallback

**Rough 8-week plan (about 10 hours a week; to be refined in the design chat)**

1. Week 1: domain test, break taxonomy, synthetic data generator v1.
2. Week 2: high-level design, repo setup, PostgreSQL schema, Keycloak, CI pipeline.
3. Week 3: Spring Boot ingestion and deterministic linking of enquiries to payments/trades.
4. Week 4: case state machine, Quartz SLA timers, maker-checker, audit trail.
5. Week 5: GenAI service — classification and extraction with structured output; Spring AI task inside Spring Boot.
6. Week 6: investigation agent with tool calls and cited root cause; reply drafting; RAG over past cases.
7. Week 7: Next.js queue with WebSocket updates; eval harness and guardrails.
8. Week 8: AWS deployment, observability, README with eval results, demo video, resume bullets.

**Open questions for the design chat**

- Which message types and break categories make v1?
- GenAI service in Python (LangGraph) or Java (Spring AI / LangChain4j), or a mix?
- Kafka or SQS/SNS between services, given cost?
- Which AWS setup stays cheapest (ECS Fargate vs a single EC2, RDS vs self-hosted PostgreSQL)?
- Which LLM provider, and how to keep evaluation runs within budget?
- Project name and how it will be described on the resume.

## Sources

- [Swift — It’s time to transform exceptions and investigations (Apr 2025)](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)
- [FinTech Futures — Post-trade is the place for agentic AI workflows (Smartstream-sponsored)](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows)
- [Modern Treasury — Adding AI to reconciliation](https://www.moderntreasury.com/journal/adding-ai-to-modern-treasury-reconciliation)
- [Oracle — FX confirmation matching](https://docs.oracle.com/en/industries/financial-services/banking-treasury-management/14.8.2.0.0/trpre/fx-confirmation-matching---auto-manual-matching-process.html)
- [Oracle — MT300 foreign exchange confirmation](https://docs.oracle.com/en/industries/financial-services/banking-treasury-management/14.7.0.0.0/trmsg/mt-300-foreign-exchange-confirmation.html)
- [Prowide Core](https://www.github.com/prowide/prowide-core) and [Prowide ISO 20022 examples](https://github.com/prowide/prowide-iso20022-examples)
- [ISO 20022 message definitions](https://www.iso20022.org/iso-20022-message-definitions)
- [SWIFT MyStandards](https://www.swift.com/products/mystandards)
- Job posts: [JPMorgan](https://www.themuse.com/jobs/jpmorganchase/lead-software-engineer-java-aws-agentic-ai), [Citi](https://freehire.me/jobs/software-engineer-java-developer-citi-nkgsoxhk), [Coforge](https://freehire.me/jobs/java-ai-senior-developer-coforge-lw5ar5lv), [Mphasis](https://getmereferred.com/in/job-listing/java-genrative-ai-engineer-mphasis-inkabengaluru-2-to-5-years-experience-25326cc9-4183-4817-82cf-8296914faf27)
