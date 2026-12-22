# Payment exceptions make your strongest Java-GenAI project

**Bottom line:** of the problems the research found, the strongest fit for you is **cross-border payment and FX settlement exception investigation**. It is the bank back-office work of answering "where is my payment / why did this break" queries. Swift, which runs the network, says each investigation takes about **200 hours end to end**, and **over 72% of the data fields are free-format** ([Swift, Apr 2025](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)). That free text is real work for an LLM, and the matching, deadlines, approvals and audit around it give you deep Spring Boot work. It also continues your forex-treasury story. The other four, in order, are SMB cash application from messy remittances, chargeback evidence assembly, AML alert triage with investigation narratives, and India GST ITC mismatch resolution. Each one is real but weaker on at least one of your constraints: chargebacks and AML are crowded with GenAI products already, cash application has a small GenAI share, and GST data would be 100% invented. I also checked healthcare (claim denials, prior authorization). It has *better* pain evidence but is not clearly stronger *for you*, because you are targeting Java fintech and bank roles. One caution applies to every option: no public dataset contains the messy text GenAI is needed for. You would write a data generator that creates that text with **deliberately injected errors**, so you have ground truth to score the model against. Plan for that generator as part of the project.

How to read this report: **Fact** statements carry a source link. **Opinion** marks my own judgment. "[vendor]" means the source sells a product that solves the problem it describes.

## Five problems survived the rejection filters

I applied your four rejection rules to about a dozen candidates. Three failed outright. **AP invoice exceptions** have the best numbers: an 18.4% exception rate, $9.84 per invoice, and 21.9% of AP staff time spent on supplier queries ([Ardent Partners, Jan 2026](https://payablesplace.ardentpartners.com/2026/01/state-of-epayables-part-nine-ap-benchmarks-and-best-in-class-performance/), report sponsored by AP vendors). But invoice extraction is already sold with AI by BILL, Stampli, Tipalti and Ramp ([G2](https://www.g2.com/articles/best-accounts-payable-software-with-ai-features)), and the dataset search turned up invoice images such as FATURA ([Zenodo](https://zenodo.org/records/10371464)) but no public PO or goods-receipt data to match them against. **KYC** is crowded: India has 227+ KYC startups, and in June 2025 the government's IT ministry (MeitY) opened an investigation into vendors over possible unauthorised access to Aadhaar, PAN and GST records ([ThePrint](https://theprint.in/ground-reports/india-billion-dollar-kyc-industry-identity-is-big-business/2753115)). Generating fake Indian ID images would also look bad in a portfolio (opinion). **Regulatory change management** had no usable pain data and drifts toward PDF Q&A.

### 1. Cross-border payment and FX settlement exception investigation

**Problem.** Fact: about **1–3% of cross-border payments trigger an enquiry**. A typical case takes **5–10 days** to resolve (about 14 days for complex cross-border cases), with **5–10 manual touchpoints**, and banks can wait 1–5+ days just to see status. Swift's business case assumes $15–$30 of staff cost per investigation, and some of the largest banks cite **up to $20M+ a year in delay costs** ([Swift, Apr 2025](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)). The people affected are payment-operations and correspondent-banking teams, and the corporate treasury teams waiting on them. On the FX and securities side, after North America moved to T+1 settlement in May 2024, many buy-side firms missed affirmation deadlines because monitoring and chasing were manual. Analysts "start cold" on each exception, and queues are not prioritised by settlement urgency ([FinTech Futures, Smartstream-sponsored](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows)).

**Evidence.** The strongest source is Swift itself. It sells a Case Management service, so treat it as quasi-vendor, but it also operates the network, so its operating data is close to primary. Its $602M industry-benefit figure is a *projection*, not a measured cost ([Swift](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)). The post-trade evidence is vendor-sponsored, and its claim that investigations fall from 30–45 minutes to under 2 minutes is unverified ([FinTech Futures](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows)). The timing helps your pitch. Fedwire moved to ISO 20022 in July 2025, MT/ISO 20022 coexistence for cross-border payments ended in November 2025, and CHAPS starts rejecting incorrect messages in November 2026 ([Swift](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)). UK, EU and Swiss markets move to T+1 on 11 October 2027 ([FinTech Futures](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows)).

**Existing products and gap.** Fact: Swift offers Case Management, and Smartstream is only now pitching agents for post-trade exceptions ([FinTech Futures](https://www.fintechfutures.com/ai-in-fintech/post-trade-is-the-place-for-agentic-ai-workflows)). Oracle's banking treasury product treats manual FX-confirmation matching as a standard queue ([Oracle docs](https://docs.oracle.com/en/industries/financial-services/banking-treasury-management/14.8.2.0.0/trpre/fx-confirmation-matching---auto-manual-matching-process.html)). Modern Treasury uses an LLM to pull messy originating-bank details out of incoming SWIFT wires ([Modern Treasury, vendor](https://www.moderntreasury.com/journal/adding-ai-to-modern-treasury-reconciliation)). Opinion: GenAI here is early and sold only to enterprises, and I found almost nothing aimed at mid-size banks or corporate treasuries. The research did not verify Kyriba, FIS or Finastra, so treat the gap as likely rather than proven.

**Why GenAI, and what stays in Java.** Fact: Swift says over 72% of exception data fields are free-format (MT199/MT299) and that messages are passed along chains of intermediary banks ("daisy-chaining") ([Swift](https://www.swift.com/sites/default/files/files/its-time-to-transform-exceptions-and-investigations-april2025.pdf)). Opinion: rules cannot reliably classify "beneficiary says funds not received, pls advise value date and charges" in its hundred phrasings, extract the references it cites, or draft a reply. Those are the LLM's jobs: classification into a fixed taxonomy with structured output, field extraction, a tool-calling agent that looks up the original payment or trade, and drafting the reply. Java must own everything else. That means parsing and validating messages, linking each query to its payment or trade by reference and amount, comparing amounts, value dates and standard settlement instructions (SSIs), the case state machine, SLA timers, maker-checker approval, building outbound messages, and audit. Any decision that moves money stays in deterministic code.

**Why it fits you.** It is the forex-treasury platform's back office, rebuilt with GenAI. Your Quartz scheduler work maps to SLA timers and chasers, your audit service to an immutable case trail, Keycloak and custom RBAC to maker-checker roles, and WebSocket notifications to a live exception queue. Resume gap it fills: Java and Spring Boot work dated 2026 instead of July 2024, and proof of tool calling, structured outputs and RAG in a domain where JPMorgan postings require "knowledge of financial services IT systems" ([JPMorgan P4](https://www.themuse.com/jobs/jpmorganchase/lead-software-engineer-java-aws-agentic-ai)).

**Why it might NOT fit.** Domain modelling is the biggest risk. You would need to design credible break scenarios (wrong value date, SSI mismatch, rate break, missing beneficiary details) and learn enough MT and ISO 20022 to make the messages look real. That could eat weeks 1–2 of an 8-week budget. The buyers are banks, so nobody can "try" your product, and an interviewer from payment operations will spot fake-looking messages. If the free text you generate is too clean, the GenAI part will look trivial (opinion).

**Data.** Fact: Prowide Core is an Apache-2.0 Java library that parses and builds every ISO 15022 MT category ([prowide-core](https://www.github.com/prowide/prowide-core)). The licence of its ISO 20022 sibling was not confirmed ([prowide-iso20022-examples](https://github.com/prowide/prowide-iso20022-examples)). MT300/MT320 field structures are documented by Oracle ([Oracle MT300](https://docs.oracle.com/en/industries/financial-services/banking-treasury-management/14.7.0.0.0/trmsg/mt-300-foreign-exchange-confirmation.html)). ISO 20022 pacs, camt and fxtr schemas can be downloaded ([iso20022.org](https://www.iso20022.org/iso-20022-message-definitions)). SWIFT MyStandards has a free tier for individuals ([Swift](https://www.swift.com/products/mystandards)). No public dataset of FX trades or exception cases exists. You would generate a trade and payment blotter, then messages from it, then free-text queries and ops email threads with seeded errors.

**First version.**
- Generate synthetic payments and FX trades with Prowide, inject labelled breaks, and emit free-text MT199-style enquiries plus counterparty emails.
- A Spring Boot case service ingests them, links each one to its payment or trade with deterministic matching, and runs a state machine with Quartz SLA timers, maker-checker approval and an audit trail.
- A GenAI service classifies each enquiry and extracts its fields with structured output, runs a tool-calling agent against the payment and trade services to propose a root cause with cited evidence, and drafts a reply for analyst approval.
- An eval harness scores classification and root-cause accuracy against the injected ground truth, and a Next.js queue shows cases live over WebSocket.

### 2. SMB cash application from messy remittances

**Problem.** Accounts-receivable teams receive payments whose remittance advice (which invoices a payment covers) arrives by email, PDF, spreadsheet or not at all, or whose bank reference is truncated or carries a parent company's name. Unmatched cash then sits in suspense and distorts DSO ([Cashbook, vendor](https://www.cashbook.com/problems-with-cash-application/)). Fact: in a Nacha/Credit Research Foundation survey, more than half of very large corporations said only **0–20% of payments were applied automatically**, against 80%+ for high performers ([Nacha, 2021](https://www.nacha.org/news/goofus-and-gallant-cash-application)). The figure is from 2021.

**Evidence.** Versapay reports that 51% of 400 finance leaders called payment application and reconciliation a significant challenge, and that one 60+ page remittance took a full day to apply ([Versapay, vendor](https://www.versapay.com/resources/cash-application-challenges-costs-of-ignoring-them)). Fact that cuts against the problem: Modern Treasury says its deterministic engine "matches 99% of transactions" and uses a model only to suggest candidates for the rest ([Modern Treasury, vendor](https://www.moderntreasury.com/journal/adding-ai-to-modern-treasury-reconciliation)). The pain is in the long tail. Overall evidence is moderate, old or vendor-heavy.

**Existing products and gap.** HighRadius sells AI-assisted cash application to large ERP-centred teams. Reviewers say implementation can take months and that it fits small businesses poorly ([The CFO Club](https://thecfoclub.com/pt/tools/analise-da-highradius-2026-vantagens-desvantagens-funcionalidades-e-precos/)). Numeric matches cash with a rules engine that learns from corrections ([Ramp blog, competitor-written](https://ramp.com/blog/numeric-alternatives)). Opinion: the gap is mid-market firms between enterprise tools and ledger bank-feed matching in Zoho or Tally, especially for Indian UPI and NEFT narrations. I found no direct evidence about India, so that part is unproven.

**Why GenAI, and what stays in Java.** The LLM reads remittance emails and PDFs into structured invoice references and amounts, resolves payer identity from truncated narrations (embeddings plus a tool call to the customer master), and explains each proposed match. Java owns statement parsing, exact and tolerance matching, partial payments and short-pays, posting, and audit. Vendors split the work the same way ([Ramp blog](https://ramp.com/blog/numeric-alternatives)).

**Why it fits you.** It builds on your Stripe and EventBridge payment flows from the childcare marketplace and on the scheduled batch jobs from treasury. Resume gap: Java statement processing and an event-driven matching pipeline, plus RAG and embeddings used for entity resolution rather than Q&A.

**Why it might NOT fit.** The 99% deterministic match rate means an interviewer can fairly ask whether GenAI is doing much. You would have to show measurable lift on the tail. It is also a generic AR problem, so it uses your treasury background less than problem 1.

**Data.** ING publishes camt.053 sample entries with unstructured remittance such as "fact. 41234275" ([ING](https://assets.ing.com/m/19ba05999348c5c7/original/Sample-Files-CAMT.pdf)). Westpac documents where NPP payments put their narrative ([Westpac](https://bankrec.westpac.com.au/docs/statements/iso/cash-management)). Prowide parses MT940 ([prowide-core](https://www.github.com/prowide/prowide-core)). No public remittance-email corpus exists, so customers, open invoices and messy remittances must be generated. Opinion: write new files that follow the schemas rather than copying the bank samples into a public repo.

**First version.**
- Generate customers, open invoices, and camt.053/MT940 statements with matching remittance emails and PDFs, seeded with truncations, short-pays and missing references.
- A Spring Boot matcher handles exact and tolerance rules and routes the unmatched tail to a review queue.
- A GenAI service extracts remittance lines with structured output, ranks candidate invoices using pgvector and tool calls, and explains every suggestion.
- An eval compares auto-application rate and precision with and without the LLM stage.

### 3. Chargeback evidence assembly for small merchants

**Problem.** Merchants without dispute teams lose chargebacks they could win because they submit the wrong evidence for the reason code. Fact (secondary, via a vendor summary of Mastercard's 2025 report): **261M chargebacks worth $33.8B** in 2025. Merchants win **20%** of the disputes they take to representment. 16% of merchants write off low-value disputes, and only 36% of mid-market firms report win rates above 50%, against 52% of large enterprises. Small merchants were not surveyed ([Chargeback Gurus summary](https://www.chargebackgurus.com/blog/chargeback-stats-and-insights-from-mastercards-state-of-chargebacks-report)).

**Evidence.** One Shopify merchant said their win rate rose from about 28% to about 60% once they matched evidence to each reason code: "Wrong evidence = automatic loss." The thread is partly vendor-seeded ([Shopify Community, Jun 2026](https://community.shopify.com/t/tracked-our-chargeback-win-rate-for-6-months-the-results-genuinely-surprised-me/630792)). The original Mastercard report was not read, so treat the evidence as medium.

**Existing products and gap.** This space is crowded. Chargeflow markets an "LLM-powered evidence engine that adapts by reason code and issuer" and charges 25% of what it recovers ([Chargeflow, vendor](https://www.chargeflow.io/pricing.md)). Justt and Chargeflow both sell Shopify apps ([Chargeflow](https://apps.shopify.com/chargeflow), [Justt](https://apps.shopify.com/justt-lite)). Stripe auto-fills many Visa Compelling Evidence 3.0 fields ([Stripe](https://support.stripe.com/questions/how-does-stripe-support-visa-compelling-evidence-3-0?locale=en-GB)). The visible gap is Indian gateways. Razorpay's dispute docs describe reason-code-specific evidence with no AI help, and Chargeflow's page does not mention Razorpay ([Razorpay docs](https://razorpay.com/docs/payments/disputes/submit-evidence.md)). Indian SMB chargeback volume is unproven, though, since India is UPI-heavy (opinion).

**Why GenAI, and what stays in Java.** Eligibility checks are pure rules. For example, CE 3.0 needs two prior undisputed transactions 120–365 days old that share specific data elements ([Stripe](https://support.stripe.com/questions/how-does-stripe-support-visa-compelling-evidence-3-0?locale=en-GB)). The LLM's job is retrieval over network rulebooks, plus writing a reason-code-specific rebuttal from messy order, shipping and support-ticket text. Java owns webhooks, deadlines, eligibility rules, mapping evidence to fields, and submission.

**Why it fits you.** You already use Stripe and event-driven flows in the childcare marketplace. Resume gap: RAG with citations and structured outputs against a real payment API.

**Why it might NOT fit.** It is crowded, so it scores low on uniqueness. The Spring Boot side can shrink to webhook handling plus CRUD, which breaks one of your rejection rules unless you deliberately build the rules engine and deadline workflow. Stripe test mode *simulates* outcomes, so you cannot show real win-rate lift.

**Data.** Stripe test cards create real Dispute objects with network reason codes, and setting `uncategorized_text` to `winning_evidence` or `losing_evidence` sets the outcome ([Stripe testing](https://docs.stripe.com/testing)). Stripe publishes its reason-code categories and recommended evidence fields ([Stripe](https://docs.stripe.com/disputes/categories)). Orders, shipping records and customer emails must be generated.

**First version.**
- Stripe test-mode disputes arrive by webhook into a Spring Boot dispute service with deadline tracking and a CE 3.0 eligibility rules engine.
- A GenAI service retrieves the evidence rules for the reason code from pgvector and assembles a cited rebuttal from synthetic order, shipping and ticket data.
- The merchant approves the draft, and the system maps it to Stripe evidence fields and submits it.
- An eval checks evidence completeness per reason code against a hand-built checklist.

### 4. AML alert triage and investigation narratives

**Problem.** Level 1 and 2 AML analysts at banks and fintechs clear large volumes of false-positive alerts and spend hours writing suspicious activity reports (SARs). Fact: a survey by BPI, a US bank lobby, of 15 large US banks found **21.41 hours per SAR**, against FinCEN's estimate of 1.98 hours. A separate BPI study found law enforcement followed up on about 4% of SARs filed in 2017 ([BPI, Apr 2024](https://bpi.com/bpi-survey-finds-fincen-significantly-underestimates-sar-filing-demands/)). BPI is an interested party.

**Evidence.** The well-known "up to 95% false positives" figure reached this research through a vendor citing FATF and BPI, and the originals were not checked ([Flagright, vendor](https://www.flagright.com/post/understanding-false-positives-in-transaction-monitoring)). Other vendor figures, such as about 30 minutes per false alert, have no source ([Sayari, vendor](https://sayari.com/wp-content/uploads/2026/05/Sayari_Alert_Adjudication_AMLA_Intelligence_Brief.pdf)). The evidence is weak to medium, and it all concerns large US banks. Nothing was found for India's suspicious transaction reports (STRs).

**Existing products and gap.** This is the most saturated of the five. Unit21 shipped "SAR Agents" in July 2026 with versioned drafts and analyst review ([Unit21, vendor](https://www.unit21.ai/blog/sar-agents-wider-payments-screening-and-everything-else-we-shipped-in-july)). Hummingbird drafts SARs and e-files them ([Hummingbird, vendor](https://hummingbird.co/ai)). Academic agentic-SAR work exists ([arXiv 2509.08380](https://arxiv.org/abs/2509.08380)). Tookitaki entered India in 2024, but its LLM copilot's launch there is unconfirmed ([Tookitaki](https://tookitaki.com/blog/tookitaki-expands-financial-crime-prevention-platform-to-india)). Opinion: copy these vendors' design patterns (versioned drafts, approval, audit). Do not try to compete with them.

**Why GenAI, and what stays in Java.** The LLM runs a multi-step investigation (counterparty expansion, typology explanation) and writes a cited narrative. Java owns the monitoring scenarios that generate alerts, case management, maker-checker, and versioned audit.

**Why it fits you.** It connects to your banking compliance controls (RBAC, audit). Resume gap: the deepest agentic LangGraph work of the five.

**Why it might NOT fit.** You have no AML experience to talk about in interviews. Opinion: it is also probably the most common "fintech GenAI" portfolio idea, so it will not stand out.

**Data.** This problem has the best data of the five. IBM AML-Data offers 5M to 180M synthetic transactions with laundering labels under CDLA-Sharing-1.0, which requires share-alike if you redistribute it ([IBM](https://github.com/IBM/AML-Data); [arXiv 2306.16424](https://arxiv.org/html/2306.16424v1)). SynthAML has about 20,000 alerts with dismissed/reported outcomes under CC BY 4.0, co-built with Spar Nord bank ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10539331)). Its outcomes let you score triage honestly.

**First version.**
- Load SynthAML or IBM AML, and have Spring Boot scenario rules raise alerts into a case service.
- A LangGraph agent investigates each alert through tool calls (transaction history, counterparties) and recommends dismiss or escalate.
- Escalated cases get a cited narrative draft, versioned and approved under maker-checker.
- An eval measures triage agreement with SynthAML outcomes.

### 5. India GST ITC mismatch resolution

**Problem.** Indian SMEs and their CA firms reconcile each month's purchase register against GSTR-2B and the Invoice Management System (IMS). Fact: input tax credit (ITC) claimed but missing from GSTR-2B must be reversed with **18% interest**. Excess ITC triggers Form DRC-01C, which must be answered **within 7 days** under Rule 88D. Mismatch causes include late supplier filing, GSTIN typos and timing differences ([Tally, vendor](https://tallysolutions.com/gst/gstr-2b-reconciliation-mismatches-how-to-fix/)).

**Evidence.** The Karnataka State Chartered Accountants Association (KSCAA) wrote to CBIC in June 2025. It said taxpayers with more than 500 invoices "are unable to view a complete list" in IMS, must act invoice by invoice, and are pushed toward third-party tools ([TaxGuru](https://taxguru.in/goods-and-service-tax/representation-issues-faced-gst-payers-respect-ims.html)). That is good non-vendor evidence, but there is **no national figure** for ITC lost or notices issued. The evidence is weak on scale.

**Existing products and gap.** Many cheap tools already do the matching: Zoho from ₹899/month, TallyPrime ₹750/month, ClearTax, GSTZen and others. Only GSTHero and GSTZen describe vendor follow-up, and the tools list mismatch categories without explaining *why* each one happened ([AI Accountant, vendor](https://www.aiaccountant.com/blog/gstr-2b-reconciliation-tools-overview-9837c)). Tally says contacting vendors remains the buyer's job ([Tally](https://tallysolutions.com/gst/gstr-2b-reconciliation-mismatches-how-to-fix/)).

**Why GenAI, and what stays in Java.** Matching across date, value, GSTIN, amendments and document types is rules and fuzzy logic ([Ginesys, vendor](https://www.ginesys.in/blog/real-challenges-taxpayers-face-itc-reconciliation-across-2a-2b-ims-8a-gstr-3b)). The LLM would only classify why each mismatch happened, draft supplier follow-ups (possibly in Hindi or Marathi), and parse the replies. Opinion: that is the thinnest GenAI case of the five and close to your "rules would solve it" rejection rule.

**Why it fits you.** It is a Pune and India story with heavy reconciliation logic in Java and Quartz-style monthly jobs. Resume gap: Java depth, but little GenAI proof.

**Why it might NOT fit.** The data would be 100% invented. GSTR-2B's structure is documented ([GST tutorial](https://tutorial.gst.gov.in/userguide/returns/Manual_gstr2b.htm)), but no official sample file was found, and API access goes through GST Suvidha Providers (GSPs), licensed intermediaries, rather than an open sandbox. That last point is inferred from vendor pages ([ClearTax GSP docs](https://docs.cleartax.in/cleartax-docs/gst-gsp-api/getting-started-with-gst-gsp-api)). The rules also change often (IMS is recent). Opinion: it signals little to global bank GCCs.

**Data.** Generate a purchase register, GSTR-2B JSON and fake but checksum-valid GSTINs, plus supplier email threads with injected causes.

**First version.**
- A Java matcher reconciles the purchase register against GSTR-2B with tolerances and flags ITC at risk and DRC-01C deadlines.
- An LLM classifies the cause of each mismatch with structured output.
- It drafts supplier follow-ups and parses their replies into status updates.
- A tracker shows each item through to amendment or reversal.

## Healthcare has better evidence but a worse fit

Fact: HealthCare.gov marketplace insurers denied **19% of in-network claims** in 2024, about 85M claims ([KFF](https://www.kff.org/affordable-care-act/claims-denials-and-appeals-in-aca-marketplace-plans-in-2024/)). Physicians report 39 prior authorizations and about 13 hours of staff time per week ([AJMC/AMA](https://www.ajmc.com/view/ama-survey-highlights-growing-burden-of-prior-authorization-on-physicians-patients)). CMS requires a FHIR prior-authorization API by 1 January 2027 ([CMS](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f)). Synthea provides public-domain synthetic patients and claims ([Synthea](https://github.com/synthetichealth/synthea/wiki/DPG)). This evidence is more independent than anything on the fintech side.

Appeal drafting, though, already exists from Waystar ([NBC/CNBC](https://www.nbcbayarea.com/news/business/money-report/new-ai-tool-for-fighting-health-insurance-denials-could-save-hospitals-billions-and-help-patients/3758895/)) and from a free tool built by one developer ([ZenML](https://www.zenml.io/llmops-database/using-llms-to-combat-health-insurance-claim-denials)). X12 copyrights its standards ([X12](https://x12.org/examples/005010x221/example-01-dollars-and-data-sent-separately)). Opinion: learning X12 and FHIR would cost about 1–2 of your 8 weeks. A US hospital project would also sit uncomfortably close to your current healthcare-analytics employer, and it would point you toward healthtech rather than the bank and fintech Java roles you want. For your goals it is not *clearly* stronger, so I left it out of the five. Reconsider only if you would happily take healthtech Java roles.

## Scores: payment exceptions lead on fit and uniqueness

All scores are opinion, based on the evidence above. 5 is best.

| Problem | Evidence | Fit | Java depth | GenAI depth | Feasibility | Uniqueness | **Total /30** |
|---|---|---|---|---|---|---|---|
| 1. Payment/FX exception investigation | 4 | 5 | 5 | 4 | 3 | 4 | **25** |
| 2. SMB cash application | 3 | 4 | 4 | 4 | 4 | 3 | **22** |
| 3. Chargeback evidence assembly | 3 | 4 | 3 | 4 | 5 | 2 | **21** |
| 4. AML alert triage + narratives | 3 | 3 | 4 | 5 | 4 | 2 | **21** |
| 5. GST ITC mismatch resolution | 2 | 3 | 4 | 3 | 3 | 4 | **19** |

The totals hide one trade-off. Problem 1 is the only one that scores high on both fit and uniqueness, but it is the riskiest to finish. Problems 3 and 4 are the easiest to finish and the most common. In a portfolio, being common costs more than being hard (opinion).

## Job posts reward Spring AI inside Spring Boot

These counts come from a **convenience sample of 12 postings**: 11 in India, 4 of them in Pune, dated August 2025 to December 2026. The search terms included "GenAI", so GenAI skills are over-represented. LinkedIn and Naukri pages did not load. Read the counts as directional, not as market share. Fact: **RAG appears in 8/12** and **agents or tool calling in 7/12**. Spring AI and LangChain4j each appear in 4/12, always together and always in 2026 postings. Python LangChain/LangGraph also appears in 4/12, and Python as a second language in 5/12. Citi Pune requires "LangChain4j or Spring AI" ([Citi](https://freehire.me/jobs/software-engineer-java-developer-citi-nkgsoxhk)). Coforge lists Spring AI, LangChain4j or the MCP Java SDK ([Coforge](https://freehire.me/jobs/java-ai-senior-developer-coforge-lw5ar5lv)). Mphasis makes LangChain and LangGraph mandatory alongside Java ([Mphasis](https://getmereferred.com/in/job-listing/java-genrative-ai-engineer-mphasis-inkabengaluru-2-to-5-years-experience-25326cc9-4183-4817-82cf-8296914faf27)).

On the backend side, microservices and Spring Boot each appear in 9/12, Docker/Kubernetes and CI/CD in 7/12, and Kafka (or another queue), AWS and PostgreSQL in 5/12 each. A vector database is named in 5/12, but pgvector in only 1/12. MCP appears in 2/12, both from December 2026. Evals and guardrails appear in **0/12**, and **Next.js in 0/12**. Citi even lists "a basic RAG app or chatbot, even a personal project" as a *preferred* baseline ([Citi](https://freehire.me/jobs/software-engineer-java-developer-citi-nkgsoxhk)). One caution on job-board keyword counts: an Indeed India search for "java spring ai" claimed about 34,874 matches, yet none of the 15 first-page results mentioned Spring AI, LangChain4j or RAG ([Indeed India](https://in.indeed.com/q-java-spring-ai-jobs.html)).

Opinion on how this should shape your build, whichever problem you pick:

- Do at least one real LLM task *inside* a Spring Boot service with Spring AI or LangChain4j, such as structured-output classification with tool calling. Keep the multi-step agent in a separate Python LangGraph service. That covers both kinds of posting.
- Put pgvector behind Spring AI's `VectorStore` abstraction, so you can truthfully say it could be swapped for Pinecone.
- Use Kafka or SQS/SNS between services, Keycloak with Spring Security, Docker on ECS with CI/CD, and OpenTelemetry metrics.
- On your resume, describe the frontend as "React (Next.js) + TypeScript".
- Build an eval harness and guardrails even though no posting asks for them. They are what separate you from the "basic RAG app" baseline.
- Exposing your Spring services as MCP tools is a cheap optional extra.

Feasibility warning (opinion): Next.js, several microservices, a GenAI service and AWS in 80 hours is tight. Limit it to two or three Spring Boot services, one GenAI service, and a single small AWS deployment.

## Recommendation: build the payment-exception investigator unless the domain scares you

**Top pick: cross-border payment and FX settlement exception investigation.** Opinion: it is the only candidate where your strongest work history (forex treasury: Quartz, audit, Keycloak/RBAC, WebSocket) is the natural architecture of the product. The free text comes from the network operator's own numbers rather than a vendor survey. And the competing products are enterprise-only, so a solo build does not look like a clone of a Shopify app. It also targets the bank GCCs (JPMorgan, Citi) where the sampled postings most clearly ask for Java, GenAI and financial-services knowledge together. Its weakness is real: if your synthetic messages and break scenarios look fake, the whole project looks fake. Spend week 1 on the data generator and taxonomy before you write any service code.

**Runner-up: SMB cash application.** It uses much of the same machinery (Prowide parsing, a deterministic matcher plus an LLM for the long tail, pgvector entity resolution), with simpler domain modelling and bank-published sample formats to copy. Choose it instead if, after a few hours with MT199/MT300 specs and Prowide, you cannot sketch ten believable break scenarios. Choose it too if you want to aim at product fintechs and SaaS finance tools rather than bank operations, or if finishing within 8 weeks matters more to you than standing out. If you choose it, be ready to defend the GenAI share against the "rules already match 99%" objection with a measured before-and-after eval.

Which one do you want to build?
