# Kian Boon (John) Teng

**AI Solutions Architect · hands-on Python and agentic AI · C-suite business judgment** · Singapore–Indonesia

Boardroom to codebase. I turn business problems into working AI solutions, from the decision and architecture through implementation, testing and release. I am Co-Founder and COO of 180Climate, building with Claude Code, Claude Cowork, Codex and Meta’s Muse Code and owning the delivery decisions.

My edge is the combination: hands-on AI delivery with the commercial and operating judgment to identify the problem, test assumptions and connect the solution to how the business works.

**Proof at a glance:** agent interfaces on both open protocols, MCP (FieldProof) and A2A (Fieldwork A2A: draft and isolation checks passed on production using synthetic clients) · 461 tests passed and 2 skipped in the 180Climate platform CI (1 July 2026) · design decisions recorded as ADRs and held by regression tests.

**Focus:** AI Solutions Architect, senior forward-deployed AI delivery and climate leadership with an AI edge. [Connect on LinkedIn](https://www.linkedin.com/in/kian-boon-teng-7aa84933/).

## Applications built around business decisions

| Application | What I built and why | Explore |
|---|---|---|
| **Carbon Pre-Feasibility Screening — live** | Qualify early development opportunities: turn investment questions into explicit assumptions, traceable calculations and reviewable screening results before further diligence and capital commitment. | [Try Carbon](https://carbon.180climate.net/) · [Architecture and contribution](https://github.com/TengKianBoon/180climate-app) |
| **EUDR Plot Check — live** | Prioritise export due-diligence work: connect geospatial inputs, typed APIs and explicit evidence states to the plots and evidence needing review. | [Try EUDR](https://eudr.180climate.net/) · [Decision logic](https://github.com/TengKianBoon/180climate-app/blob/main/engines/eudr/triage.py) |
| **Fieldwork — native controlled public beta** | Connect project demand with field-service capability: private intake and operator review, SQLite records, consent before contact sharing and recovery procedures. | [Public entry](https://eudr.180climate.net/fieldwork) · [Dated verification](https://github.com/TengKianBoon/180climate-app/blob/main/docs/data-control/controlled-beta-status-2026-09-24.md) |
| **FieldProof — live, built for Meta’s Global AI Developer Hackathon 2026** | A client’s AI agent drafts a field job and collects the evidence through an MCP server; a person publishes the job, chooses the local professional and decides what evidence to accept. Muse Spark reads each photographed label and returns structured fields, leaving an uncertain code blank; FieldProof flags any mismatch. Signed expiring links, a daily model-spend ceiling and 377 automated tests. | [Try FieldProof](https://fieldproof-180climate.netlify.app) · [Code](https://github.com/TengKianBoon/fieldproof) · [3-minute video](https://github.com/TengKianBoon/fieldproof/releases/download/fieldproof-demo-2026-10-30/fieldproof-demo.mp4) |
| **Fieldwork A2A — live invite-only pilot** | Designed and directed the release of an Agent2Agent (A2A 1.0) endpoint where an invited client’s agent can submit and track field-job drafts. Per-client keys isolate tasks. A private operator queue supports human review with the client and publication of approved jobs. Production proof with synthetic clients passed SDK checks (5/5), isolation checks (16/16) and operator lookup by reference. Local verification included 43 unit tests and a separate contract suite against FieldProof validation. | [Agent Card](https://fieldwork-a2a-180climate.netlify.app/.well-known/agent-card.json) · [Code](https://github.com/TengKianBoon/fieldwork-a2a) · [How it works](https://www.180climate.net/fieldwork/) |

## How I build and improve AI applications

- **Translate the problem into a working design.** Map the user’s decision, business purpose and operating responsibilities to data, workflows, APIs and acceptance criteria.
- **Build hands-on with an agent team.** Configure implementation, review, verification and testing roles, scoped context and bounded retries. Inspect code, run browser QA and work through release corrections. For FieldProof I directed two frontier-model agents as planner and critic and Meta’s Muse Code as builder, designed the handoffs between them, and kept a numbered decision log, release gates and a claims audit before release.
- **Make numerical results reproducible.** Python/FastAPI services, typed contracts and deterministic engines connect inputs to calculations and evidence states; models assist where interpretation is useful.
- **Build controls into the workflow.** Operator access, private/public data boundaries, structured SQLite records, consent and human-review points support the operating use. For Fieldwork A2A: per-client access, task ownership checks, a decision register and human approval for production release and job publication ([mapped to ISO/IEC 42001 themes](AI-GOVERNANCE.md)).
- **Keep proof close to the implementation.** Architecture decisions, source, regression tests and dated delivery records make the work inspectable. The documented 1 July 2026 CI result is **461 tests passed and 2 skipped**.
- **Verify a release before it goes live.** I directed the agents that built, reviewed and verified Fieldwork A2A. The v4.2 production rollout used an independent SHIP review, a named commit, a verified SHA-256 and my explicit approval. We verified the production draft and isolation checks, and independently matched the public GitHub tree byte for byte to the approved release archive.
- **Design for AI agents as readers and clients.** Publish machine-readable entry points (an Agent Card, `llms.txt`, JSON-LD generated from one facts file with build checks), version the protocol contract, issue per-client keys, enforce task ownership and keep job publication and evidence review with people. [180climate.net/llms.txt](https://www.180climate.net/llms.txt)

## Hardening AI-generated code: two concrete examples

At 180Climate, I worked through corrections that connect domain judgment to application behaviour:

- **Peat routing:** an independent review identified an unsuitable methodology reference. The route was corrected and golden-case tests prevent that reference returning. [Decision and review context](https://github.com/TengKianBoon/180climate-app/blob/main/docs/adr/ADR-0012-peat-routing-correction.md) · [Regression tests](https://github.com/TengKianBoon/180climate-app/blob/main/tests/test_golden.py).
- **Uncertainty propagation:** density and loss-rate variability were added to the estimate range, with the non-permanence buffer applied separately. I approved the documented change and worked through the release correction. [ADR-0016](https://github.com/TengKianBoon/180climate-app/blob/main/docs/adr/ADR-0016-uncertainty-propagation.md).

This is how I improve AI-generated applications: locate the weak assumption, inspect the data and code path, correct the behaviour and preserve the result in tests.

## Evaluation, knowledge and automation

| Project | Mechanisms and contribution | Evidence |
|---|---|---|
| **LLM Decision Lab** | Browser workspace for supplied model answers: weighted criteria, blind labels, claim comparison, local heuristic scoring, disagreement views and two-pass human review. Exported judge prompts support a separate model-assisted assessment. | [Project](https://github.com/TengKianBoon/llm-decision-lab) · [Evaluation logic](https://github.com/TengKianBoon/llm-decision-lab/blob/main/assets/app-core.js) |
| **Governed Audio Learning Pipeline** | Transcription, synthesis, review and export connected to private source storage, reusable tool contracts, cost/retry controls and reviewed public release. MCP-ready interfaces and runbooks make the stages inspectable. | [Project](https://github.com/TengKianBoon/governed-audio-learning-pipeline) · [Operating controls](https://github.com/TengKianBoon/governed-audio-learning-pipeline/blob/main/docs/enterprise-readiness.md) |
| **AI Vendor Presentation Monitor** | Configuration-driven discovery, trusted-source filtering, deduplication, optional transcript processing and digest preparation. | [Project](https://github.com/TengKianBoon/ai-vendor-presentation-monitor) |
| **APMA multilingual audio workflows** | Regional speech and long-file processing, including Qwen for Hokkien and MERaLiON for Singlish; conversion, chunking, stitching, provider comparison and speaker review. | [Project](https://github.com/TengKianBoon/apma-singapore-asr) |

## The executive edge behind the delivery

- **180Climate — Co-Founder and COO.** Lead four Indonesian REDD+/IFM development opportunities: screening, commercial preparation, fundraising strategy and partner coordination. Built the commercial and financing model for phased capital, landholder/community economics, returns and offtake pathways.
- **Gemalto Indonesia — President Director and Country Manager.** Led country operations, executive customer relationships and multi-vendor consortia for national eID and ePassport tenders. With integration partner Phintraco, brought handheld-terminal and smart-card teams onto one acceptance target: 10,000 test transactions and a two-week pilot reached 99.7% success.
- **Aserra Partners — Vice President of Business Development.** Sustainable-infrastructure opportunity development, waste-to-energy consortium coordination and a heavy-haulage electrification pilot in Indonesia.
- **PT Ocean Metal Indo — Chief Operating and Commercial Officer, 2011–2023.** Took the PT Tuhup coal concession (11,260 ha) from greenfield through production. Led origination, due diligence, acquisition and development, ran operations and led fund structuring through a managed divestiture process, coordinating customers, regulators, communities and delivery partners.

180Climate’s affiliated PT Global Alam Lestari (GAL) project has VCS/CCB certification and Natural Climate Solutions Lighthouse recognition; BeZero recorded an A rating in November 2025.

## Business purpose, architecture and feedback

I begin with the customer or investment decision and its economics. I map responsibilities and delivery dependencies, build the workflow, then use operating feedback to decide what to improve, expand or stop. Executive experience helps me ask the right commercial questions; hands-on AI capability lets me turn them into a working solution.

**Foundations:** enterprise technology business development across digital identity, Oracle E-Business Suite and integration middleware; NTU FlexiMasters in Business AI and Technology (2026), 15 Academic Units, **CGPA 4.80/5.00**; Executive Mentor, Singapore Leaders Network; telecom-security patent co-inventor.

**Let’s discuss the business problem and the AI solution you want delivered.** [LinkedIn](https://www.linkedin.com/in/kian-boon-teng-7aa84933/) · [180Climate](https://www.180climate.net/)
