## Hi, I'm Radman 👋

**Full Stack & AI Engineer: AI products, LLM agents & RAG** · Muscat, Oman 🇴🇲

I build software end to end, from React/TypeScript front ends to Python and Node back ends on PostgreSQL. For the last few years most of my work has been putting AI into production for real businesses in the Gulf: tool-calling agents, RAG systems, voice AI, and the ERPs and admin platforms around them. I've shipped EN / AR / FA products, RTL included.

### What I've shipped (client work, mostly private)

| | |
|---|---|
| 🎙️ **Bilingual AI voice call center** | Arabic/English dispatching and support: Whisper STT → LLM decision logic → TTS over Twilio/WebRTC, tuned for sub-second response |
| 🤖 **Agentic admin reporting** | Admins ask questions in plain language and get figures, tables and charts pulled live from a Laravel backend. Gemini tool calling on FastAPI/AWS with guardrails and auth propagation |
| 💬 **Omnichannel conversational AI (SaaS)** | WhatsApp, Instagram and web chat in one inbox, per-tenant RAG, human hand-off, EN/AR/FA admin panel |
| 🌐 **Multi-tenant SaaS engine** | 1,000+ custom domains with automatic TLS (Caddy on-demand) and tenant isolation through PostgreSQL Row-Level Security |
| 📚 **RAG assistants** | Clinical drug-interaction Q&A with cited sources, plus internal policy and logistics assistants |
| 🏭 **Custom ERPs** | Inventory, logistics, finance and B2B ordering for wholesale, retail, pharmacy and fresh-produce businesses |

### Open source

Every flagship below has a free, no-sign-up **live demo** in the browser (a read-only snapshot recorded from its real API).

| Project | What it shows |
|---|---|
| [**rayza-accounting-agent**](https://github.com/RadmanBZ/rayza-accounting-agent)<br>[▶ Live demo](https://radmanbz.github.io/rayza-accounting-agent/) | **RAYZA Books**, an AI accounting agent: double-entry ledger, Oman VAT return, SPF payroll, bank reconciliation, IFRS reports and month-end close. Own agent loop with 28 risk-tiered tools, human approval for every write, injection guardrails, RAG with citations, traces and CI-gated evals. FastAPI, Postgres, pgvector, Gemini, Next.js |
| [**agentguard**](https://github.com/RadmanBZ/agentguard)<br>📦 Python library | Guardrails for LLM agents, as a drop-in library: prompt-injection detection (user input and tool output), human approval for risky tools, token/cost budgets and reversible PII masking. Wraps OpenAI, Anthropic and Gemini clients; zero dependencies, mypy strict, 100 tests, honest holdout benchmark |
| [**rag-crm-agent**](https://github.com/RadmanBZ/rag-crm-agent)<br>[▶ Live demo](https://radmanbz.github.io/rag-crm-agent/overview/) | Multi-tenant EN/AR/FA AI support & sales agent: cited RAG answers, tool calling (orders, tickets, leads), human hand-off inbox, CRM with AI lead scoring. FastAPI, Postgres RLS, pgvector, Gemini, Next.js |
| [**erp-inventory-platform**](https://github.com/RadmanBZ/erp-inventory-platform)<br>[▶ Live demo](https://radmanbz.github.io/erp-inventory-platform/) | **RAYZA**, a multi-warehouse distribution ERP: append-only stock ledger with weighted average cost, purchasing, sales, Oman VAT tax invoices, RBAC with hash-chained audit trail, outbox sync to the CRM, AI assistant over read-only tools. NestJS, Prisma, Postgres, Next.js |
| [**rayza-flow**](https://github.com/RadmanBZ/rayza-flow)<br>[▶ Live demo](https://radmanbz.github.io/rayza-flow/) | **RAYZA Flow**, a durable workflow automation engine: visual drag-and-drop editor, signed webhooks and cron, Postgres-backed queue with leases, checkpointed steps, retries with backoff, idempotency keys and a replayable dead-letter queue, live run logs, HTTP/Gemini/email/CRM/ERP nodes. Fastify, Drizzle, Postgres, React, React Flow |
| [**micro-inventory-sync**](https://github.com/RadmanBZ/micro-inventory-sync) | Instagram DMs → LLM structured extraction → stock reservation. Signed and idempotent webhooks, row locking, tested and CI'd |

*Pinned repos below.*

### Stack I actually use

- **AI / LLM:** OpenAI · Claude · Gemini · tool calling & agents · RAG · LangChain / LangGraph · LlamaIndex · pgvector / Pinecone / FAISS · Whisper STT · TTS
- **Backend:** Python (FastAPI, Django/DRF) · Node.js (NestJS) · PostgreSQL (RLS) · Redis · WebSockets
- **Frontend:** React · Next.js · TypeScript · Redux Toolkit · React Native · Tailwind · Three.js / R3F
- **Infra:** Docker · GitHub Actions · AWS · Vercel · Caddy · Linux

### Contact

[LinkedIn](https://www.linkedin.com/in/radman-bayatzadeh/) · [radmanbayatzadeh@gmail.com](mailto:radmanbayatzadeh@gmail.com) · [rayza.xyz](https://rayza.xyz)
