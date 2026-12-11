# 🤖 WA-AI Assistant: Multi-Agent WhatsApp AI for Businesses (Case Study)

A multi-tenant **WhatsApp AI assistant SaaS** that sells, supports and bills 24/7 on each business's own WhatsApp number. It answers from the business's own content, looks up live account data, takes payments and hands over to a person when it should.

> The source code is private. This repo documents the system, its architecture and what I built.

---

## 💼 The problem
Small and mid-sized businesses get most customer messages on WhatsApp but can't staff it around the clock. Leads go cold overnight, and support staff answer the same billing and product questions all day.

## 💡 The solution
An assistant that plugs into the **Meta WhatsApp Cloud API**. A brain model reads each turn into structured intent, and an orchestrator hands the conversation to a **Sales**, **Support** or **Billing** agent. The model proposes and code decides: a deterministic action policy picks the next step, then a bounded tool loop runs it against real systems, grounded in that business's own knowledge base.

---

## 🧠 Architecture

![WA-AI Assistant layered architecture: interface, intake guard, LLM reasoning, agent orchestration, tools and external systems, with RAG, guardrails, human takeover, evaluation and identity panels](docs/architecture.png)

Request path, top to bottom:

| # | Layer | What happens |
|---|---|---|
| 01 | **Interface** | WhatsApp Cloud API and a web chat widget feed one pipeline: text, voice notes (transcribed), images (vision), payment proofs and documents |
| 02 | **Intake guard** | Webhook signature check, queued job with retries, tenant resolved by number, credential and PII redaction, per-conversation lock |
| 03 | **LLM / reasoning** | A strong *brain* model reads the turn into strict JSON (intent, confidence, language, sentiment, wants-human); a fast *responder* model writes the reply in the customer's language. Provider-switchable: OpenAI, Anthropic, Gemini |
| 04 | **Agent orchestration** | Sales, Support and Billing agents over a 46-intent catalog, a deterministic action policy, slot filling, a tool loop capped at 4 rounds, a 90-second turn budget and confirm-before-any-write |
| 05 | **Tools** | 34 function-calling tools in a plan-gated registry, each with an identity policy: DNS, SSL, mail and HTTP diagnostics, invoices and services, tickets, payment links; tool output is sanitised |
| 06 | **External systems** | WHMCS (with a custom API addon), PayNow, Meta WhatsApp Cloud API, Firecrawl, Cloudflare, SMTP |

Around the request path:

- **Per-tenant RAG:** website crawl plus PDF and DOCX uploads, heading-aware chunks, `text-embedding-3-small`, hybrid cosine + keyword ranking, a hand-written policy sheet, isolated per tenant.
- **Reply guards:** a grounded-answer guard with a revision pass, retrieved data marked as untrusted, competitor and disclosure guards, a crisis responder.
- **Human in the loop:** code, not the model, decides when a person steps in; claim, release and requeue in a team inbox; a ticket with a handoff brief; WhatsApp 24-hour-window templates. The bot goes quiet once someone owns the chat.
- **Identity:** one-time codes by email or WhatsApp before account data or any write, a billing-vs-support scope gate, a disclosure log, an SSRF guard on the diagnostic tools.
- **Evaluation and observability:** intent, retrieval and behaviour gold sets replayed as a regression gate before a change rolls out, per-turn stage timings, token cost per tenant, flagged rollout by tenant.

---

## ✨ Key features
- Routes each conversation to the right specialist agent; the tenant's plan decides which tools it may call
- Builds a per-tenant knowledge base from website crawls and PDF, DOCX and TXT uploads
- Captures and scores leads, sends hot-lead alerts and hands over to a human in a shared inbox
- Handles voice notes and files, detects language, and caches responses to control LLM cost
- Self-service customer portal and an admin dashboard with KPIs, 7-day trends, tenants, leads and automated weekly and monthly WhatsApp reports

## 🛠️ Tech stack
| Area | Technology |
|---|---|
| Backend | Laravel 11, PHP 8.2, MySQL, queued jobs |
| AI | OpenAI chat completions with tool calling, Prism PHP (multi-provider), RAG, `gpt-4o-transcribe`, vision |
| Knowledge ingestion | Spatie Crawler + Readability or Firecrawl, PDF and DOCX parsers |
| Messaging | Meta WhatsApp Cloud API (webhooks, interactive buttons, templates) |
| Integrations | WHMCS API, PayNow |
| Frontend | Blade, Tailwind CSS, Vite |
| Quality | PHPUnit, behaviour and retrieval evals, Playwright end-to-end and accessibility tests, Larastan, Pint, Gitleaks, GitHub Actions |

## 👨‍💻 What I built
I designed and built the platform end to end: the architecture, multi-tenancy, the webhook and conversation flows, the agent orchestration and tool-calling layer, the RAG ingestion and retrieval pipeline, the guardrails, the billing integrations, the dashboards and the test and evaluation suite.

---
*Author: [Trust Musikiri](https://www.linkedin.com/in/trust-musikiri-a85336183/) · AI Engineer*
