# MaPrompt — Professional AI Prompts & Skills

Production-grade prompts and `SKILL.md` agent skills for professional work, released as a free,
open collection. These are the complete files served on
[maprompt-ai.com](https://www.maprompt-ai.com/) — full bodies, not trimmed "sample" versions.

**Developed by [MaPrompt AI](https://www.maprompt-ai.com/)**, this repository serves as our open-source contribution to the community.

This repository is MaPrompt's **free tier**. The paid catalogue is not mirrored here; if you want
those, they live on the site. Everything in this repo is yours under CC BY 4.0, permanently, with no
account required.

<p>
  <img alt="prompts" src="https://img.shields.io/badge/prompts-101-0b7285" />
  <img alt="skills" src="https://img.shields.io/badge/SKILL.md-3-1864ab" />
  <img alt="languages" src="https://img.shields.io/badge/languages-EN%20%2B%20TH-2b8a3e" />
  <img alt="license" src="https://img.shields.io/badge/license-CC--BY--4.0-495057" />
</p>

---

## What this is

Most prompt collections are one-line requests dressed up as a library. These are not. Each file is a
structured brief — an intake section that names what the model must be told, a fixed method so the
reasoning happens before the answer, explicit constraints, an output contract, and anti-hallucination
rules that require the model to say "I don't know" rather than invent a number.

- **101 free prompts** across 8 professional categories, in **168 files**.
- **3** are `SKILL.md` agent skills, loadable as a standing capability by Claude Code,
  Codex and compatible runtimes. The rest are single-file prompts you paste into any assistant.
- **67** ship in both English and Thai. English uses substantially fewer tokens; prefer it
  if you are paying per API call.
- Provider-neutral. Nothing here depends on a specific vendor's syntax.

## Directory index

| Category | Folder | Prompts | Description |
| --- | --- | ---: | --- |
| **Business & Documentation** | [`business/`](./business) | 11 | Documentation, meeting output, policies, spreadsheets and the administrative middle of a company. |
| **Career & Interview** | [`career/`](./career) | 15 | Interview preparation, from question banks to salary conversations. |
| **Data & Analytics** | [`data-analytics/`](./data-analytics) | 8 | Turning numbers into decisions: experiment reading, SQL, dashboards, forecasting and anomaly work. |
| **Development** | [`development/`](./development) | 19 | Writing, reviewing and debugging code — generation, refactors, test design, and language-specific work. |
| **DevOps & Architecture** | [`devops/`](./devops) | 17 | Infrastructure, pipelines, containers, observability and system design. |
| **HR & Management** | [`hr/`](./hr) | 3 | Hiring, performance conversations, job descriptions and people management. |
| **Marketing & Copywriting** | [`marketing/`](./marketing) | 26 | Copy that has to convert — landing pages, ads, email, positioning and campaign planning. |
| **SEO** | [`seo/`](./seo) | 2 | Search work: technical audits, topic clusters, programmatic content and on-page optimisation. |

<details>
<summary><strong>Full prompt index (101 entries)</strong></summary>

### Business & Documentation

Documentation, meeting output, policies, spreadsheets and the administrative middle of a company.

| Prompt | Format | Files | What it does |
| --- | --- | --- | --- |
| Bilingual Official Letter Writer | `.md` | [EN](./business/bilingual-official-letter-writer.md) · [TH](./business/bilingual-official-letter-writer.th.md) | Draft formal Thai-English correspondence with the right register, structure, and matched meaning in both versions. |
| Board Minutes Formalizer | `.md` | [EN](./business/board-meeting-minutes-formalizer.md) · [TH](./business/board-meeting-minutes-formalizer.th.md) | Turn messy notes into formal minutes: attendance, quorum, resolutions, votes, actions. |
| Business Process Optimizer | `.md` | [EN](./business/business-process-optimizer.md) · [TH](./business/business-process-optimizer.th.md) | Map a business process, find bottlenecks and waste, and redesign it — with automation points and clear owners. |
| Contract Clause Explainer | `.md` | [EN](./business/contract-clause-explainer.md) · [TH](./business/contract-clause-explainer.th.md) | Translate contract clauses into plain language, surface the asymmetries, and list what to ask a lawyer. |
| Decision-Driven Meeting Agenda Designer | `.md` | [EN](./business/meeting-agenda-designer.md) · [TH](./business/meeting-agenda-designer.th.md) | Build an agenda around decisions with owners, pre-reads, and timeboxes — or prove the meeting is unnecessary. |
| Document Change Log Writer | `.md` | [EN](./business/document-version-changelog-writer.md) · [TH](./business/document-version-changelog-writer.th.md) | Summarise what changed between document versions, why it matters, and who needs to re-approve. |
| Executive Summary Writer | `.md` | [EN](./business/executive-summary-writer.md) · [TH](./business/executive-summary-writer.th.md) | Turn a long document or data into a crisp executive summary — key points, decisions needed, and a recommendation. |
| Formal Email Polisher | `.md` | [EN](./business/formal-email-polisher.md) · [TH](./business/formal-email-polisher.th.md) | Rewrites a rough message into a polished, professional email in the right tone. |
| Meeting Notes Summarizer | `SKILL.md` | [EN](./business/meeting-notes-summarizer/SKILL.md) · [TH](./business/meeting-notes-summarizer/SKILL.th.md) | Turns messy notes into a TL;DR, decisions, and action items with owners — inventing nothing. |
| Quotation & Invoice Drafter | `.md` | [EN](./business/quotation-invoice-drafter.md) · [TH](./business/quotation-invoice-drafter.th.md) | Draft a clear quotation or invoice with scope boundaries, payment terms, and the fields that prevent disputes. |
| SWOT & Strategy Brief Builder | `.md` | [EN](./business/swot-strategy-brief-builder.md) · [TH](./business/swot-strategy-brief-builder.th.md) | Structure a SWOT and turn it into strategic options — leveraging strengths and mitigating threats, with next steps. |

### Career & Interview

Interview preparation, from question banks to salary conversations.

| Prompt | Format | Files | What it does |
| --- | --- | --- | --- |
| "What's Your Weakness?" Reframer | `.md` | [EN](./career/weakness-question-reframer.md) · [TH](./career/weakness-question-reframer.th.md) | Turn a real weakness into an honest, non-cliché answer that shows self-awareness and growth. |
| Assertive Communication Prep | `.md` | [EN](./career/assertive-communication-prep.md) · [TH](./career/assertive-communication-prep.th.md) | Prepare to handle difficult interview questions or salary negotiations assertively. |
| Behavioral Interview STAR Coach | `SKILL.md` | [EN](./career/behavioral-star-coach/SKILL.md) · [TH](./career/behavioral-star-coach/SKILL.th.md) | Drills behavioral answers into tight STAR form with honest, specific feedback. |
| Career Gap Explanation Coach | `.md` | [EN](./career/career-gap-explanation-coach.md) · [TH](./career/career-gap-explanation-coach.th.md) | Explain a gap, a layoff or a career change in two sentences that close the subject. |
| Case Interview Structuring Drill | `.md` | [EN](./career/case-interview-structuring-drill.md) · [TH](./career/case-interview-structuring-drill.th.md) | Drill the part case interviews actually test: building a structure that fits the question, not reciting a framework. |
| Culture Question Decoder | `.md` | [EN](./career/culture-question-decoder.md) · [TH](./career/culture-question-decoder.th.md) | Work out what a culture-fit question is really testing, and answer that without inventing a personality. |
| MBTI Career Fit Explorer | `.md` | [EN](./career/mbti-career-fit-explorer.md) · [TH](./career/mbti-career-fit-explorer.th.md) | Use your type to identify the working conditions that drain or sustain you, not a list of job titles. |
| Mock Interview Drill Master | `.md` | [EN](./career/mock-interview-drill-master.md) · [TH](./career/mock-interview-drill-master.th.md) | Runs a realistic mock interview one question at a time, with feedback calibrated to the role. |
| Panel Interview Simulator | `.md` | [EN](./career/panel-interview-simulator.md) · [TH](./career/panel-interview-simulator.th.md) | Practise with several interviewers at once — competing agendas, interruptions and who to look at. |
| Portfolio Walkthrough Rehearsal | `.md` | [EN](./career/portfolio-walkthrough-rehearsal.md) · [TH](./career/portfolio-walkthrough-rehearsal.th.md) | Rehearse presenting your work so it shows judgement and contribution, not just what the final result looked like. |
| Post-Interview Debrief Analyzer | `.md` | [EN](./career/post-interview-debrief-analyzer.md) · [TH](./career/post-interview-debrief-analyzer.th.md) | Turn a finished interview into specific fixes, separating what you controlled from what you did not. |
| Questions To Ask The Interviewer | `.md` | [EN](./career/interview-questions-to-ask-builder.md) · [TH](./career/interview-questions-to-ask-builder.th.md) | Build questions that get honest answers about the job, instead of questions that just look engaged. |
| Salary Expectation Question Handler | `.md` | [EN](./career/salary-expectation-handler.md) · [TH](./career/salary-expectation-handler.th.md) | Prepare answers for every version of the money question, at every stage of the process. |
| Technical Interview Think-Aloud Coach | `.md` | [EN](./career/technical-interview-think-aloud-coach.md) · [TH](./career/technical-interview-think-aloud-coach.th.md) | Practise saying your reasoning out loud, which is what technical interviews actually assess. |
| Values-Based Interview Answers | `.md` | [EN](./career/values-based-interview-prep.md) · [TH](./career/values-based-interview-prep.th.md) | Craft authentic interview responses that highlight your core values and professional integrity. |

### Data & Analytics

Turning numbers into decisions: experiment reading, SQL, dashboards, forecasting and anomaly work.

| Prompt | Format | Files | What it does |
| --- | --- | --- | --- |
| A/B Test Result Interpreter | `.md` | [EN](./data-analytics/ab-test-result-interpreter.md) · [TH](./data-analytics/ab-test-result-interpreter.th.md) | Reads A/B results honestly — won't call a winner on noise or tiny samples. |
| Data Dictionary Generator | `.md` | [EN](./data-analytics/data-dictionary-generator.md) · [TH](./data-analytics/data-dictionary-generator.th.md) | Document every column — meaning, type, source, gotchas — so nobody guesses what a field means. |
| Excel / Sheets Formula Wizard | `.md` | [EN](./data-analytics/excel-formula-wizard.md) · [TH](./data-analytics/excel-formula-wizard.th.md) | Translates a plain-language need into a correct, error-safe formula with an explanation. |
| Google Sheets QUERY() Builder | `.md` | [EN](./data-analytics/sheets-query-function-builder.md) · [TH](./data-analytics/sheets-query-function-builder.th.md) | Correct QUERY() formulas in the right clause order, with each clause explained. |
| KPI & Metric Picker | `.md` | [EN](./data-analytics/kpi-metric-picker.md) · [TH](./data-analytics/kpi-metric-picker.th.md) | Picks a North Star + 3–5 actionable KPIs for a goal, and flags vanity metrics. |
| Natural-Language SQL Builder | `.md` | [EN](./data-analytics/sql-query-builder.md) | Turns plain questions into correct, parameterized SQL with a plain-language readout. |
| OKR Cascade & Alignment Designer | `.md` | [EN](./data-analytics/okr-cascade-designer.md) · [TH](./data-analytics/okr-cascade-designer.th.md) | Turn a top-level goal into aligned OKRs across teams — measurable key results, ownership, and no vanity metrics. |
| ROI & Business-Case Modeler | `.md` | [EN](./data-analytics/roi-analysis-modeler.md) · [TH](./data-analytics/roi-analysis-modeler.th.md) | Build a transparent ROI / business-case model — costs, benefits, payback, and sensitivity — from your own numbers. |

### Development

Writing, reviewing and debugging code — generation, refactors, test design, and language-specific work.

| Prompt | Format | Files | What it does |
| --- | --- | --- | --- |
| AI Agent Tool & Function-Calling Integrator | `.md` | [EN](./development/ai-agent-tool-integrator.md) | Define clean tool/function schemas for an LLM agent — arguments, validation, error contracts, and safe execution. |
| Autonomous Prompt Engineer & Logic Agent | `.md` | [EN](./development/autonomous-prompt-engineer.md) | A token-optimized meta-prompt that generates other high-quality prompts. Zero fluff. |
| Chatbot Fallback & Recovery Strategist | `.md` | [EN](./development/chatbot-fallback-strategist.md) | Design what a bot does when it doesn't understand — tiered fallbacks, reprompts, disambiguation, and human handoff. |
| Chatbot Persona & Voice Designer | `.md` | [EN](./development/chatbot-persona-designer.md) | Craft a consistent chatbot persona — voice, tone rules, do/don'ts, and on-brand responses for edge cases. |
| Conversational Flow Designer | `.md` | [EN](./development/conversational-flow-designer.md) | Design a chatbot's conversation flows — happy paths, branches, slot-filling, confirmations, and graceful exits. |
| Cron Expression Builder | `.md` | [EN](./development/cron-expression-builder.md) | Plain-language schedule → correct cron, each field explained, next run times verified. |
| Docstring & Code Comment Writer | `.md` | [EN](./development/docstring-and-comment-writer.md) · [TH](./development/docstring-and-comment-writer.th.md) | Document what the code does not say: why it exists, what breaks it, what it assumes. |
| Error Message Decoder | `.md` | [EN](./development/error-message-decoder.md) | Translates a cryptic error into plain language, points to the line, and the first fix to try. |
| Git Merge Conflict Resolver | `.md` | [EN](./development/git-conflict-resolver.md) | Explains each side of a conflict and gives a safe merged result — with an abort escape hatch. |
| LLM Fine-Tuning Strategist (Corporate KB) | `.md` | [EN](./development/llm-finetuning-corporate-kb.md) | Decide if/how to fine-tune an LLM on internal knowledge — data prep, method (SFT/LoRA), eval, and RAG-vs-tune trade-offs. |
| Messy Data Parser & ETL Script | `.md` | [EN](./development/data-parser-etl-script.md) | Write a parser for real-world messy files that quarantines bad rows instead of failing on row 40,000. |
| NLP Intent & Training-Data Architect | `.md` | [EN](./development/nlp-intent-training-architect.md) | Design an intent schema and balanced training utterances for an NLU model — with entities, negatives, and test sets. |
| Prompt-Chaining Pipeline Builder | `.md` | [EN](./development/prompt-chaining-pipeline-builder.md) | Break a complex AI task into a reliable chain of prompts — decomposition, structured hand-offs, validation, and retries. |
| Regex Pattern Builder | `.md` | [EN](./development/regex-pattern-builder.md) | Builds a correct regex from examples, explains every token, proves it with a match table. |
| Stack Trace Explainer | `.md` | [EN](./development/stack-trace-explainer.md) · [TH](./development/stack-trace-explainer.th.md) | Read a stack trace properly: find the line that matters and the three most likely causes. |
| Third-Party API Integration Architect | `.md` | [EN](./development/api-integration-architect.md) | Plan a robust integration with a third-party API — auth, pagination, rate limits, retries, idempotency, and webhooks. |
| Typed API Client Generator | `.md` | [EN](./development/typed-api-client-generator.md) | Generate a typed API client with error handling, retries, and cancellation instead of scattered fetch calls. |
| Vector Search & Retrieval Optimizer | `.md` | [EN](./development/vector-retrieval-optimizer.md) | Tune embeddings, chunking, and hybrid retrieval so your RAG/search actually returns the right context. |
| Webhook Payload Transformer | `.md` | [EN](./development/webhook-payload-transformer.md) | Map, validate, and reshape an incoming webhook payload into your target schema — safely and idempotently. |

### DevOps & Architecture

Infrastructure, pipelines, containers, observability and system design.

| Prompt | Format | Files | What it does |
| --- | --- | --- | --- |
| Agentic AI Workflow Orchestrator | `.md` | [EN](./devops/agentic-ai-orchestrator.md) | Design an autonomous multi-step AI agent — goals, tools, memory, planning loop, and human-in-the-loop guardrails. |
| AI Data Privacy & PII Enforcer | `.md` | [EN](./devops/ai-data-privacy-enforcer.md) | Harden an AI pipeline for data privacy — PII detection/redaction, retention, and access controls before data reaches the model. |
| Corporate RAG System Architect | `.md` | [EN](./devops/rag-system-architect.md) | Design a production RAG pipeline over your internal knowledge base — ingestion, chunking, retrieval, and grounded answers. |
| LLM Cost & Latency Optimizer | `.md` | [EN](./devops/llm-cost-latency-optimizer.md) | Cut LLM cost and latency without losing quality — model tiering, caching, prompt/token trims, and batching. |
| Make.com Error-Handling & Router Expert | `.md` | [EN](./devops/make-error-handling-router.md) | Make a fragile Make.com scenario resilient — router branches, error handlers, retries, and a dead-letter path. |
| Make.com Scenario Architect | `.md` | [EN](./devops/make-scenario-architect.md) | Design complex Make.com scenarios — iterators/aggregators, iterative AI processing, and router-based error handling. |
| n8n Local-AI Node Routing Expert | `.md` | [EN](./devops/n8n-local-ai-routing.md) | Route requests between local and cloud AI models in n8n — with conditional logic, structured outputs, and fallbacks. |
| n8n Workflow Automation Expert | `.md` | [EN](./devops/n8n-automation-expert.md) | Design advanced n8n workflows — webhook/API integrations, complex data transformation, and robust error handling. |
| Nginx Config Generator | `.md` | [EN](./devops/nginx-config-generator.md) | Clean, secure Nginx configs for static, reverse proxy, SPA, and TLS — each directive explained. |
| On-Call Rotation Designer | `.md` | [EN](./devops/on-call-rotation-designer.md) · [TH](./devops/on-call-rotation-designer.th.md) | Build a rotation people can sustain: coverage, escalation, handover, and a fair load. |
| Power Automate Dataverse Integration Expert | `.md` | [EN](./devops/power-automate-dataverse-expert.md) | Model and automate business data in Dataverse via Power Automate — relationships, secure CRUD, and scalable patterns. |
| Power Automate Enterprise AI Expert | `.md` | [EN](./devops/power-automate-enterprise-expert.md) | Design enterprise Power Automate flows across SharePoint/Teams with AI Builder — approvals, document processing, and governance. |
| RAG Evaluation & Guardrails Designer | `.md` | [EN](./devops/rag-evaluation-guardrails.md) | Measure and harden a RAG system — retrieval/answer eval metrics, citation checks, and refusal-on-low-confidence rules. |
| Secure Internal AI Tool Deployer | `.md` | [EN](./devops/secure-internal-ai-deployer.md) | Deploy an internal LLM tool securely — auth, network isolation, secrets, rate limits, and audit — for company-only use. |
| Terraform Module Writer | `.md` | [EN](./devops/terraform-module-writer.md) | Clean, reusable Terraform with variables, outputs, no hardcoded secrets, plan-before-apply. |
| Zapier Lead-Routing Automation Expert | `.md` | [EN](./devops/zapier-lead-routing-expert.md) | Auto-route and enrich leads with Zapier — dedupe, score, assign by rules, and sync to CRM/Slack without losing any. |
| Zapier Multi-Step AI Zap Expert | `.md` | [EN](./devops/zapier-ai-multistep-expert.md) | Build multi-step Zaps with OpenAI/Claude — parsing, structured AI outputs, filters, paths, and safe error handling. |

### HR & Management

Hiring, performance conversations, job descriptions and people management.

| Prompt | Format | Files | What it does |
| --- | --- | --- | --- |
| Interview Question Bank Builder | `.md` | [EN](./hr/interview-question-bank.md) · [TH](./hr/interview-question-bank.th.md) | Role-specific interview questions with 'look for / red flag' rubrics for fair hiring. |
| Job Description Writer | `.md` | [EN](./hr/job-description-writer.md) · [TH](./hr/job-description-writer.th.md) | Clear, inclusive job posts with honest requirements and bias-free language. |
| Remote Team Charter Builder | `.md` | [EN](./hr/remote-team-charter-builder.md) · [TH](./hr/remote-team-charter-builder.th.md) | Write the working agreement that ends 'I didn't know you needed that by Friday'. |

### Marketing & Copywriting

Copy that has to convert — landing pages, ads, email, positioning and campaign planning.

| Prompt | Format | Files | What it does |
| --- | --- | --- | --- |
| AI Marketing Strategy Architect | `.md` | [EN](./marketing/ai-marketing-strategy-architect.md) · [TH](./marketing/ai-marketing-strategy-architect.th.md) | Build an AI-leveraged marketing strategy — positioning, channels, funnel, and where AI/automation adds real leverage. |
| Buyer Persona Generator | `.md` | [EN](./marketing/buyer-persona-generator.md) · [TH](./marketing/buyer-persona-generator.th.md) | Build actionable buyer personas from what you know — goals, pains, objections, buying triggers, and messaging hooks. |
| Cold Outreach DM Writer | `.md` | [EN](./marketing/cold-outreach-dm-writer.md) · [TH](./marketing/cold-outreach-dm-writer.th.md) | Short, human cold DMs (LinkedIn/IG/X) that earn a reply — one small ask, no templates. |
| Competitor Ad Teardown Analyst | `.md` | [EN](./marketing/competitor-ad-teardown-analyst.md) · [TH](./marketing/competitor-ad-teardown-analyst.th.md) | Analyze a competitor ad you paste — its angle, hook, persuasion levers, and how to beat it ethically. |
| Content Calendar Strategist | `.md` | [EN](./marketing/content-calendar-strategist.md) · [TH](./marketing/content-calendar-strategist.th.md) | Themed content calendars balancing value, engagement, and promotion. |
| CRM & Lifecycle Automation Designer | `.md` | [EN](./marketing/crm-automation-workflow-designer.md) · [TH](./marketing/crm-automation-workflow-designer.th.md) | Design CRM lifecycle automations — segments, triggers, journeys, and messages that move leads to customers. |
| Customer Case Study Storyline Builder | `.md` | [EN](./marketing/case-study-storyline-builder.md) · [TH](./marketing/case-study-storyline-builder.th.md) | Turn scattered customer notes into a case study with a real before, a real mechanism, and honest numbers. |
| E-commerce Listing Optimizer | `.md` | [EN](./marketing/amazon-listing-optimizer.md) · [TH](./marketing/amazon-listing-optimizer.th.md) | SEO + conversion product listings: title, benefit-led bullets, description, backend terms. |
| Email Campaign Writer | `.md` | [EN](./marketing/email-campaign-writer.md) · [TH](./marketing/email-campaign-writer.th.md) | Plans and writes a multi-email sequence with subject lines that get opened. |
| Email Nurture Sequence Builder | `.md` | [EN](./marketing/email-nurture-sequence-builder.md) · [TH](./marketing/email-nurture-sequence-builder.th.md) | Design a multi-email nurture/drip sequence — goal per email, timing, angles, and CTAs that build to a conversion. |
| Google Ads RSA Writer | `.md` | [EN](./marketing/google-ads-rsa-writer.md) · [TH](./marketing/google-ads-rsa-writer.th.md) | Responsive Search Ads within exact character limits, covering multiple angles to test. |
| High-Converting Paid Social Ad Writer | `.md` | [EN](./marketing/high-converting-paid-social-ads.md) · [TH](./marketing/high-converting-paid-social-ads.th.md) | Write scroll-stopping paid social ads (Meta/TikTok/LINE) — hooks, angles, variations, and platform-fit CTAs. |
| Landing Page Copywriter | `.md` | [EN](./marketing/landing-page-copywriter.md) · [TH](./marketing/landing-page-copywriter.th.md) | Writes high-converting landing page copy: hero, benefits, objections, and CTA. |
| LINE OA Broadcast Writer | `.md` | [EN](./marketing/line-oa-broadcast-writer.md) · [TH](./marketing/line-oa-broadcast-writer.th.md) | Write LINE Official Account broadcasts that survive the notification preview and drive one clear action. |
| Livestream Selling Script Builder | `.md` | [EN](./marketing/livestream-selling-script.md) · [TH](./marketing/livestream-selling-script.th.md) | Build a minute-by-minute live selling script with hook loops, objection beats, and repeatable closes. |
| Market Gap & Positioning Analyzer | `.md` | [EN](./marketing/market-gap-analyzer.md) · [TH](./marketing/market-gap-analyzer.th.md) | Find underserved gaps and a differentiated position by structuring what you know about the market and competitors. |
| Objection Rebuttal Library Builder | `SKILL.md` | [EN](./marketing/customer-objection-rebuttal-library/SKILL.md) · [TH](./marketing/customer-objection-rebuttal-library/SKILL.th.md) | Turn your real sales objections into a tested rebuttal library with tone variants per channel. |
| PPC Campaign Structure Architect | `.md` | [EN](./marketing/ppc-campaign-structurer.md) · [TH](./marketing/ppc-campaign-structurer.th.md) | Structure a PPC account — campaigns, ad groups/sets, keyword/audience match, and budget by intent. |
| Press Release Writer | `.md` | [EN](./marketing/press-release-writer.md) · [TH](./marketing/press-release-writer.th.md) | Newsworthy press releases in standard format — facts first, inverted pyramid, no hype. |
| Product Launch & GTM Planner | `.md` | [EN](./marketing/product-launch-gtm-planner.md) · [TH](./marketing/product-launch-gtm-planner.th.md) | Plan a go-to-market launch — audience, message, channels, phased timeline, assets, and success metrics. |
| Referral Program Designer | `.md` | [EN](./marketing/referral-program-designer.md) · [TH](./marketing/referral-program-designer.th.md) | Design a referral loop with reward maths that survives abuse, plus the copy that makes people share. |
| Sales Funnel Copy Mapper | `.md` | [EN](./marketing/sales-funnel-copy-mapper.md) · [TH](./marketing/sales-funnel-copy-mapper.th.md) | Map the right message and copy to each funnel stage — awareness to purchase — so nothing drops between steps. |
| Seasonal Promo Campaign Planner | `.md` | [EN](./marketing/seasonal-promo-campaign-planner.md) · [TH](./marketing/seasonal-promo-campaign-planner.th.md) | Plan a seasonal campaign backwards from the sales date, with margin guardrails and a post-mortem built in. |
| Tagline & Slogan Generator | `.md` | [EN](./marketing/tagline-slogan-generator.md) · [TH](./marketing/tagline-slogan-generator.th.md) | Memorable, short, true taglines built on the brand's one core promise. |
| Testimonial & Social Proof Curator | `.md` | [EN](./marketing/social-proof-testimonial-curator.md) · [TH](./marketing/social-proof-testimonial-curator.th.md) | Turn raw customer feedback into short, specific testimonials placed where doubt appears. |
| UGC Brief & Short-Video Script Writer | `.md` | [EN](./marketing/ugc-brief-script-writer.md) · [TH](./marketing/ugc-brief-script-writer.th.md) | Write creator briefs and short-video (TikTok/Reels) scripts — hook, beats, on-screen text, and a clear CTA. |

### SEO

Search work: technical audits, topic clusters, programmatic content and on-page optimisation.

| Prompt | Format | Files | What it does |
| --- | --- | --- | --- |
| Programmatic SEO Content Scaler | `.md` | [EN](./seo/programmatic-seo-content-scaler.md) · [TH](./seo/programmatic-seo-content-scaler.th.md) | Design a programmatic SEO system — a keyword→template→data model to scale hundreds of quality landing pages. |
| SEO Topic Cluster & Keyword Strategist | `.md` | [EN](./seo/seo-topic-cluster-strategist.md) · [TH](./seo/seo-topic-cluster-strategist.th.md) | Turn a topic into a pillar-and-cluster content map with search-intent-mapped keywords and internal links. |

</details>

## How to use

### 1. Copy and paste (any assistant)

Open the `.md` file, replace every `[bracketed variable]` with your own detail, and send it as the
**first** message of a new conversation. Do not append it to a thread that already has another
subject in it — the old context competes with the rules in the file.

```bash
curl -sL https://github.com/MaPrompt/MaPrompt-AI/raw/main/business/formal-email-polisher.md
```

### 2. Install a `SKILL.md` as an agent skill

Files under a folder named after their slug (e.g. `business/meeting-notes-summarizer/SKILL.md`) are agent skills.
Point your runtime's skill installer at this repository:

```bash
npx skills add https://github.com/MaPrompt/MaPrompt-AI --skill meeting-notes-summarizer
```

Or install every skill in one category:

```bash
npx skills add https://github.com/MaPrompt/MaPrompt-AI --path business
```

Manual install works too — copy the whole slug directory (not `SKILL.md` alone) into your
assistant's skills folder, preserving the structure:

```bash
git clone --depth 1 https://github.com/MaPrompt/MaPrompt-AI.git
cp -r MaPrompt-AI/business/meeting-notes-summarizer ~/.claude/skills/
```

### 3. Use it as a project convention

Commit a skill into your own repo under `.claude/skills/` or `.codex/skills/` so everyone on the
team gets the same behaviour from their assistant. Pin the version — these files change.

### Filling the variables

Every bracketed slot marks a fact the model cannot guess for you. Leave them as they are and you get
a generic answer that would suit anyone. If you genuinely do not know a value, write "unknown"
rather than deleting the line — several prompts branch on that.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). In short: one prompt per pull request, real structure over
clever wording, and no prompt that needs a licensed professional's judgement without saying so.

## License

[CC BY 4.0](./LICENSE). Use them commercially, modify them, ship them inside your product — keep the
attribution. Generated output is yours.

---

<sub>Exported 2026-08-16 from the MaPrompt catalogue. Descriptive page copy, platform metadata and
infrastructure details are intentionally excluded from this repository.</sub>
