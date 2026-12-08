# Featured Case Studies

← Back to [index](../README.md) · Full catalog: [catalog.md](catalog.md)

---

## Recuperify — Sales Recovery SaaS

**Problem.** Digital-product sellers lose revenue when buyers abandon checkout or fail to pay. Manual follow-up does not scale, and generic reminder tools do not adapt the message to the buyer or the product.

**What I built.** A SaaS platform that recovers abandoned and unpaid sales through automated, AI-assisted outreach across **WhatsApp, email and SMS**, triggered by payment/e-commerce webhooks, with personalized recovery campaigns.

**My role.** Solo, end to end: problem and product conception, architecture, backend, frontend, database modeling, API and channel integrations, infrastructure, deployment, testing and operation.

**Architecture & stack.**

- **Frontend:** Next.js, deployed on Cloudflare Pages
- **Backend:** NestJS / Node.js APIs
- **Data:** PostgreSQL; Redis with BullMQ queues for asynchronous message processing and scheduled follow-ups
- **Storage:** MinIO (S3-compatible object storage)
- **Messaging:** Evolution API for WhatsApp, plus email and SMS channels
- **Infrastructure:** Docker on cloud servers

**Key decisions.**

- Queue-based processing (Redis/BullMQ) instead of synchronous sending, so bursts of checkout events do not block the API and retries are controlled.
- Webhook-first integration with payment/e-commerce platforms, so recovery flows start from real purchase events rather than polling.
- Multi-channel outreach from one campaign model, instead of separate tools per channel.

**Status.** Personal SaaS product, built and operated solo. Source code is private; this case describes the product and architecture only.

---

## TributoIA — Tax Copilot with RAG

**Problem.** Brazil's tax reform (IBS/CBS transition) forces accountants, fiscal BPOs and tax teams to interpret new legislation constantly. Generic chatbots hallucinate legal answers — unacceptable in a regulated domain.

**What I built.** A B2B copilot that provides assisted analysis **based exclusively on official legislation**. The AI does not decide, does not calculate taxes and does not guarantee compliance; it searches, cross-references, explains and evidences official information to support human decisions.

**My role.** Product conception and full-stack development of the MVP.

**Architecture & stack.**

- **Backend:** Python, FastAPI
- **RAG:** LangChain over indexed official legal texts, ChromaDB vector database, OpenAI embeddings and GPT-4o
- **Document processing:** NF-e/NFC-e XML parsing for fiscal data extraction
- **Outputs:** technical notes exported to PDF and DOCX
- **Governance:** mandatory legal citation on every answer, risk classification (low/medium/high), preventive inconsistency alerts and an immutable audit log of operations

**Key decisions.**

- Guardrails by design: answers must cite the legal source, and the product explicitly refuses to act as the decision-maker — the right boundary for AI in a regulated workflow.
- Semantic search over official texts only, instead of open-web retrieval, to keep evidence traceable.
- Audit logging from the MVP stage, because fiscal work needs an evidence trail.

**Status.** MVP (private repository `tributo-ia`). An earlier front-end iteration also exists; the Python service is the core implementation. Source code is private.

---

## IdeaForge — Multi-Agent Idea Validation

**Problem.** Founders validate business ideas with gut feeling or a single generic AI opinion. Structured, multi-perspective evaluation is expensive and slow.

**What I built.** A personal AI pipeline for discovering, validating and scoring business opportunities. A council of **12 virtual mentors** — modeled on real frameworks from primary sources (essays, books, talks) across SaaS building, copy/offers, growth and AI services — evaluates ideas in parallel with a consolidated score, can be queried individually, and can run a **debate mode** (positions, then rebuttals, with debaters auto-selected by topic). The founder's profile is injected as context into every evaluation. A 6-stage pipeline (explore markets → hunt real pain points → analyze → generate solutions → validate and score → launch an MVP landing page) is in development.

**My role.** Solo product and engineering.

**Architecture & stack.**

- **App:** Next.js (App Router), TypeScript, Tailwind CSS
- **LLM:** Anthropic Claude API, using different model tiers for depth vs. speed/cost
- **Data:** Supabase (PostgreSQL with row-level security)
- **Deploy:** Vercel

**Key decisions.**

- Parallel mentor evaluation with a consolidated verdict instead of one blended answer, so disagreement stays visible.
- Debate mode as a second pass to stress-test the first round's positions.
- Founder-profile context in every prompt, because the same idea scores differently for different founders.

**Status.** Working knowledge engine; the 6-stage pipeline phase is in development. Source code is private.

---

## fonteca — Public Business Registry Radar (Open Source)

**Problem.** Finding newly opened companies in Brazil means digging through the Receita Federal public registry manually — slow, and impossible to monitor continuously.

**What I built.** A self-hosted tool that surfaces newly opened companies from the public registry, with a per-state radar and an API for programmatic access.

**My role.** Solo design and development.

**Architecture & stack.** Go backend, PostgreSQL, React front end, Docker-based self-hosting.

**Status.** Public and open source — the one featured case whose code you can read: https://github.com/magoautomacoes/fonteca (6 stars). A private companion project indexes and queries Brazilian public data sources, starting with the same CNPJ registry.

---

## Mago Automações / The Wizard Academy — AI Education Business

**Problem.** Entrepreneurs, freelancers and agencies want to use AI and automation but are blocked by tooling complexity and generic, theory-heavy courses.

**What I built.** An education business teaching applied AI, n8n automation, chatbots and API integrations: the **Formação Mago das Automações** training program (~5,000 students), **The Wizard Academy** school/community, and a large archive of course videos and daily content.

**My role.** Founder: curriculum, teaching, content production, marketing and operations — including managing paid-traffic investment across the projects.

**Channels.**

- YouTube: https://www.youtube.com/@wizardacademy_ia
- Instagram: https://www.instagram.com/magoautomacoes
- https://thewizardacademy.com.br/
- https://site.magoautomacoes.com.br/

**Why it matters for engineering work.** Teaching forces clear explanation of technical decisions to non-technical audiences — the same skill client-facing roles (Solutions Engineer, Forward Deployed Engineer) depend on. It also keeps my automation practice grounded in what small businesses actually pay for.

**Status.** Active business and content community.

---

## Enterprise AI Automation (Confidential Employer — R&D)

**Context.** Internal AI automation work inside a company's research & development team. Employer, projects and internal details are confidential and intentionally omitted.

**What I do.** Design and ship internal automations and AI features for business processes: workflow orchestration, LLM agents, retrieval-augmented generation over internal knowledge, REST API and webhook integrations between systems, and WhatsApp-based automated service flows — including testing, troubleshooting and validation before rollout.

**Stack.** n8n, LLM APIs (OpenAI, Anthropic/Claude), RAG, REST APIs/webhooks, WhatsApp integrations.

**Status.** Ongoing professional work. Described here only in general terms, with no company, project or internal information.
