<div align="center">

# Nikhil Raikwar

### Software Engineer · Applied AI & Agent Systems · AI-Native Product Engineering

📍 Sagar, Madhya Pradesh, India &nbsp;|&nbsp; 🚀 Shipping AI products end to end &nbsp;|&nbsp; 🏆 4 hackathon results

[![Portfolio](https://img.shields.io/badge/-nikhilraikwar.me-111111?style=flat-square&logo=vercel&logoColor=white)](https://nikhilraikwar.me)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nikhilraikwar16/)
[![X](https://img.shields.io/badge/-@NikhilRaikwarr-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/NikhilRaikwarr)
[![GitHub](https://img.shields.io/badge/-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/NikhilRaikwar)
[![Email](https://img.shields.io/badge/-Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:raikwarnikhil80@gmail.com)

</div>

---

## About

I build **AI-native products and software systems end to end** — product scope, architecture, APIs, data and state, agent behavior, testing, and deployment.

My strongest work sits at the boundary between **probabilistic models and deterministic software**: structured outputs, tool use, retries, fallbacks, policy gates, idempotency, signed webhooks, evidence grounding, and failure-mode testing.

I use **Claude Code, Codex, and Cursor** as primary development tools for implementation, debugging, refactoring, repository exploration, and test generation. I still own the architecture and manually review the parts that cross trust, state, security, and execution boundaries before shipping.

**Current focus:** applied AI · agent systems · MCP · RAG · evals · AI product engineering · fintech/payments · reliable LLM workflows

> **4 hackathon results** · **BuidlGuidl Batch #23** · Built and deployed products across AI, fintech, EVM, Sui, Solana, Flare, XRPL, Mezo, Somnia, and Uniswap.

---

## Featured AI Projects

### [PlanProof](https://github.com/NikhilRaikwar/PlanProof) · [Live](https://planproof-git-cursor-free-portfo-3a5984-nikhilraikwars-projects.vercel.app)

**Deterministic execution firewall for AI coding agents.**

Checks an engineering plan against repository evidence. The model may suggest what to inspect. Deterministic tools and a gate decide what is true, on a fixed 27-case evaluation set.

- **Model plus gate:** LangGraph runs the check. Gemini 2.5 Flash is the primary model and GPT-4o-mini is the fallback. Deterministic tools retain authority over what counts as evidence. The 27-case set has no published pass rate.
- **Evidence grounding:** Python symbols come from the AST and TypeScript from a lexical scan, with path, line range, and file hash on each evidence row. Tree-sitter symbol graphs are on the roadmap.
- **Runtime:** Next.js on Vercel, FastAPI with an inline worker, and MongoDB Atlas. The earlier Cloud Run, Dramatiq, and Redis deployment is offline.
- **Access controls:** bearer sessions, an origin allowlist, and default run quotas. GitHub App installs stay off until app credentials are set. Secrets stay in the host environment.

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![LangGraph](https://img.shields.io/badge/-LangGraph-111111?style=flat-square)
![Gemini](https://img.shields.io/badge/-Gemini%202.5%20Flash-8E75B2?style=flat-square)
![OpenAI](https://img.shields.io/badge/-GPT--4o--mini-412991?style=flat-square&logo=openai&logoColor=white)
![Vercel](https://img.shields.io/badge/-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![MongoDB Atlas](https://img.shields.io/badge/-MongoDB%20Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Eval set](https://img.shields.io/badge/-27--case%20eval%20set-7C3AED?style=flat-square)
![GitHub App API](https://img.shields.io/badge/-GitHub%20App-181717?style=flat-square&logo=github&logoColor=white)

---

### [Counter](https://github.com/NikhilRaikwar/Counter) · [Live](https://counter.nikhilraikwar.me) · [Demo](https://counter.nikhilraikwar.me/demo)

**AI-native negotiation checkout built around Razorpay.**

A LangGraph negotiation agent handles buyer conversation and proposes commercial moves, while deterministic strategy and financial gates remain the only authority over price, agreement locking, and payment execution.

- Structured model decisions, bounded replanning, and deterministic safe fallbacks
- Server-side agreement revalidation and idempotent Razorpay Test Payment Link execution
- Raw-body HMAC webhook verification and canonical payment-state handling
- **93/93 backend tests** covering negotiation, adversarial model output, prompt injection, concurrency, and payment/webhook safety

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/-LangGraph-111111?style=flat-square)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Pydantic](https://img.shields.io/badge/-Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/-SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![OpenRouter](https://img.shields.io/badge/-OpenRouter-6C47FF?style=flat-square)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Razorpay](https://img.shields.io/badge/-Razorpay-0C2451?style=flat-square)

---

### [Nuvra](https://github.com/NikhilRaikwar/Nuvra) · [Live](https://nuvra.nikhilraikwar.me)

**Proof-first job intelligence agent grounded in live role and candidate evidence.**

Nuvra reads live openings from the Speedrun Talent Network, combines them with explicit public GitHub/portfolio evidence, and produces evidence-backed role matches, proof briefs, and application drafts.

- Bounded server-side search plan with deduplication and current role-detail retrieval
- Deterministic evidence-fit ranking; the LLM explains results but does not own the numeric score
- Zod-validated structured outputs, retries, grounding checks, and deterministic fallbacks
- Public GitHub/portfolio content treated as untrusted reference material with SSRF and CSRF protections

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TanStack](https://img.shields.io/badge/-TanStack%20Start-FF4154?style=flat-square)
![OpenRouter](https://img.shields.io/badge/-OpenRouter-6C47FF?style=flat-square)
![Zod](https://img.shields.io/badge/-Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![REST APIs](https://img.shields.io/badge/-REST%20APIs-0F172A?style=flat-square)
![GitHub API](https://img.shields.io/badge/-GitHub%20API-181717?style=flat-square&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

---

### [BrandBrain](https://github.com/NikhilRaikwar/BrandBrain) · [Live](https://brandbrain-nu.vercel.app)

**Cited company knowledge layer for marketing teams.**

Turns brand documents into reusable structured knowledge cards, then uses retrieved evidence to answer questions and score/rewrite copy.

- Document ingestion and structured knowledge extraction
- Evidence-backed Q&A with source references
- Ogilvy-principle copy scoring and rewrite workflow
- Supabase/PostgreSQL state, authentication, row-level security, and usage/cost tracking
- Hybrid retrieval: chunking, pgvector embeddings in PostgreSQL, vector plus keyword search, and cited answers only. 90.5% Recall@5 on its eval set

![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![OpenRouter](https://img.shields.io/badge/-OpenRouter-6C47FF?style=flat-square)
![GPT-4o-mini](https://img.shields.io/badge/-GPT--4o--mini-412991?style=flat-square&logo=openai&logoColor=white)
![Supabase](https://img.shields.io/badge/-Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

---

## Systems, Fintech & Web3

### [ClearX](https://github.com/NikhilRaikwar/ClearX) · [Live](https://clearx.nikhilraikwar.me)

**Non-custodial payment-versus-payment settlement for native XRP ↔ Flare assets.**

A maker locks USD₮0 on Flare, the taker pays native XRP directly on XRPL, and Flare Data Connector proof is verified before escrow is released.

- Completed a real public-testnet **XRPL → FDC → Coston2** settlement
- Dockerized Express API + async worker with persistent, restart-safe SQLite jobs
- Deduplication, rate limiting, payment preflight validation, replay protection, and recovery paths
- **59 automated checks** across backend, contracts, and responsive browser behavior

![Solidity](https://img.shields.io/badge/-Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Flare](https://img.shields.io/badge/-Flare%20FDC-E62058?style=flat-square)
![XRPL](https://img.shields.io/badge/-XRPL-111111?style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Express](https://img.shields.io/badge/-Express-000000?style=flat-square&logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/-Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

---

### [Morrow](https://github.com/NikhilRaikwar/Morrow) · [Live](https://morrow.nikhilraikwar.me)

**Stablecoin-native receivables credit market on Arc.**

Businesses sell buyer-accepted invoices for immediate USDC liquidity; lenders compete through funding auctions and escrow enforces the repayment waterfall.

![Solidity](https://img.shields.io/badge/-Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![USDC](https://img.shields.io/badge/-USDC-2775CA?style=flat-square)
![Arc / EVM](https://img.shields.io/badge/-Arc%20%2F%20EVM-627EEA?style=flat-square&logo=ethereum&logoColor=white)

---

### [Aegis](https://github.com/NikhilRaikwar/Aegis) · [Live](https://aegis.nikhilraikwar.me)

**Policy-protected AI intent execution on Sui.**

Converts natural-language goals into typed execution plans, reads live DeepBook state, dry-runs transactions, scores risk, and enforces user-owned Move policy limits before execution.

![Sui Move](https://img.shields.io/badge/-Sui%20Move-4DA2FF?style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![DeepBook](https://img.shields.io/badge/-DeepBook-4DA2FF?style=flat-square)

---

### [Gavel](https://github.com/NikhilRaikwar/Gavel) · [Live](https://gavel-nine.vercel.app)

**Autonomous on-chain dispute resolution.**

Research, validation, skeptic, and judge stages operate over public evidence with callback validation, retries, and escrow-backed settlement.

![Solidity](https://img.shields.io/badge/-Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![OpenAI](https://img.shields.io/badge/-OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Somnia](https://img.shields.io/badge/-Somnia-7C3AED?style=flat-square)

---

### More shipped work

- **[SmartOnBoard](https://github.com/NikhilRaikwar/SmartOnBoard)** · [Live](https://smart-on-board.vercel.app) — repository-aware onboarding. A deterministic scan grounds languages, entry points, and config, and a tool-calling agent answers from the codebase with citations.
- **[RiskShield](https://github.com/NikhilRaikwar/riskshield-v4-hook)** — Uniswap v4 impermanent-loss insurance hook built through the Atrium Academy × Uniswap Foundation Hook Incubator, Cohort 9.
- **[MezoPay](https://github.com/NikhilRaikwar/MezoPay)** — username-based MUSD payments on Mezo. 🏆 **2nd place, Mezo Hackathon II**
- **[Aelys](https://github.com/NikhilRaikwar/Aelys)** — AI copilot routing wallet/NFT analytics across bitsCrunch APIs.

---

## How I Build

```text
Ambiguous product problem
        ↓
Define state, trust boundaries, and failure cases
        ↓
Use AI coding agents to implement and iterate quickly
        ↓
Review critical execution paths manually
        ↓
Add structured outputs / validation / retries / fallbacks
        ↓
Test adversarial and failure scenarios
        ↓
Deploy, exercise the real workflow, inspect what breaks
```

I prefer using the LLM for **ambiguity, language, planning, and interpretation**, while deterministic software owns **permissions, state transitions, validation, and high-consequence execution**.

Day to day with Cursor, Codex, and Claude Code: the agent proposes, deterministic checks verify, and I ship what passes.

---

## Technical Stack

### Applied AI & Agent Engineering

![LLM Agents](https://img.shields.io/badge/-LLM%20Agents-5B5BD6?style=flat-square)
![Claude 3.5 Sonnet](https://img.shields.io/badge/-Claude%203.5%20Sonnet-D97757?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/-OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![OpenRouter](https://img.shields.io/badge/-OpenRouter-6C47FF?style=flat-square)
![LangGraph](https://img.shields.io/badge/-LangGraph-111111?style=flat-square)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Pydantic](https://img.shields.io/badge/-Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![Tool Calling](https://img.shields.io/badge/-Tool%20Calling-2563EB?style=flat-square)
![Structured Outputs](https://img.shields.io/badge/-Structured%20Outputs-0F766E?style=flat-square)
![Deterministic Guardrails](https://img.shields.io/badge/-Deterministic%20Guardrails-DC2626?style=flat-square)
![AST Code Verification](https://img.shields.io/badge/-AST%20Code%20Verification-10B981?style=flat-square)
![Failure-Mode Testing](https://img.shields.io/badge/-Failure--Mode%20Testing-92400E?style=flat-square)
![MCP](https://img.shields.io/badge/-MCP-0F766E?style=flat-square)
![RAG](https://img.shields.io/badge/-RAG-1D4ED8?style=flat-square)
![Evals](https://img.shields.io/badge/-Evals-7C3AED?style=flat-square)

### Backend & Distributed Systems

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Dramatiq Workers](https://img.shields.io/badge/-Dramatiq%20Workers-EE4C2C?style=flat-square)
![Redis Memorystore](https://img.shields.io/badge/-Redis%20Memorystore-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB Atlas](https://img.shields.io/badge/-MongoDB%20Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/-Express-000000?style=flat-square&logo=express&logoColor=white)
![REST APIs](https://img.shields.io/badge/-REST%20APIs-0F172A?style=flat-square)
![Signed Webhooks](https://img.shields.io/badge/-Signed%20Webhooks%20%28HMAC%2FRSA%29-475569?style=flat-square)

### Frontend & Product

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/-Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TanStack Start](https://img.shields.io/badge/-TanStack%20Start-FF4154?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/-Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Zod](https://img.shields.io/badge/-Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)

### Cloud, Infrastructure & Observability

![Google Cloud Run](https://img.shields.io/badge/-Google%20Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/-OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![Vercel](https://img.shields.io/badge/-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Railway](https://img.shields.io/badge/-Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions CI](https://img.shields.io/badge/-GitHub%20Actions%20CI-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Testing](https://img.shields.io/badge/-Automated%20%26%20Adversarial%20Testing-16A34A?style=flat-square)

### AI-First Development

![Claude Code](https://img.shields.io/badge/-Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/-Codex-111111?style=flat-square&logo=openai&logoColor=white)
![Cursor](https://img.shields.io/badge/-Cursor-000000?style=flat-square)
![AI Debugging](https://img.shields.io/badge/-AI--Assisted%20Debugging-2563EB?style=flat-square)
![Refactoring](https://img.shields.io/badge/-AI--Assisted%20Refactoring-7C3AED?style=flat-square)
![Test Generation](https://img.shields.io/badge/-AI--Assisted%20Test%20Generation-059669?style=flat-square)

### Web3 & Protocol Engineering

![Solidity](https://img.shields.io/badge/-Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![EVM](https://img.shields.io/badge/-EVM-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)
![Sui Move](https://img.shields.io/badge/-Sui%20Move-4DA2FF?style=flat-square)
![Flare FDC](https://img.shields.io/badge/-Flare%20FDC-E62058?style=flat-square)
![XRPL](https://img.shields.io/badge/-XRPL-111111?style=flat-square)
![Uniswap v4](https://img.shields.io/badge/-Uniswap%20v4-FF007A?style=flat-square&logo=uniswap&logoColor=white)
![The Graph](https://img.shields.io/badge/-The%20Graph-6747ED?style=flat-square&logo=thegraph&logoColor=white)
![USDC](https://img.shields.io/badge/-USDC-2775CA?style=flat-square)

---

## Achievements

| | |
|---|---|
| 🥇 | **4 hackathon results** — 2nd place, Mezo Hackathon II · ENS category, ETH HackMoney 2026 · bitsCrunch × AI Builders (Best AI LLM Integration) · Amazing UX/UI, bitsCrunch Hackathon |
| 🛠️ | Built **RiskShield** through Atrium Academy × Uniswap Foundation Hook Incubator, Cohort 9 |
| 🔐 | Completed the **Rektoff × Solana Foundation Rust Security Bootcamp** |
| 🌍 | **BuidlGuidl Batch #23** graduate — built an on-chain developer directory using The Graph |

---

## Builder Experience

**Independent Applied AI Engineer** · Remote · *Jan 2024 – Present*  
Building and deploying self-directed AI and full-stack products across agent workflows, APIs, SQL-backed state, fintech/payments, and Web3 systems. Available to join immediately. Open to remote Applied AI, full-stack AI, and AI agent roles, and to AI products for clients worldwide.

**Frontend Developer — ByteMakers** · Remote, full-time · *Mar 2023 – Jan 2024*  
Frontend engineering before the move into applied AI.

**B.Tech, Computer Science and Engineering (IoT & Cyber Security)** — Lakshmi Narain College of Technology · *Graduated June 2026*

**BuidlGuidl — Web3 Builder, Batch #23** · Remote · *Dec 2025 – Jan 2026*  
Built an on-chain developer directory using The Graph and worked through deployment/debugging issues across Vercel and Arbitrum.

---

## Open Source

- **[IntelOwl #3232](https://github.com/intelowlproject/IntelOwl/pull/3232)** — replaced DNS0 analyzers with DNS4EU. Merged.
- **[IntelOwl #3247](https://github.com/intelowlproject/IntelOwl/pull/3247)** — updated the PhishStats base URL. Merged.
- **[IntelOwl #3275](https://github.com/intelowlproject/IntelOwl/pull/3275)** and **[#3292](https://github.com/intelowlproject/IntelOwl/pull/3292)** — PostgreSQL 16 to 18 upgrade with an isolated `postgres_data_v18` volume and a [12-step migration guide](https://github.com/intelowlproject/docs/pull/51), closing [#3272](https://github.com/intelowlproject/IntelOwl/issues/3272). Both code pull requests were merged and later reverted. The upgrade is not part of a published IntelOwl release.
- **[HiperHealth #134](https://github.com/opencarestack/hiperhealth/pull/134)** — refactored the patient-view dashboard into tabs and fixed a data mismatch. Merged.

---

## GitHub Activity

![GitHub Contribution Graph](https://ghchart.rshah.org/NikhilRaikwar)

---

<div align="center">

### Open to Applied AI · AI Product · Agent Engineering · AI-Native Software · Forward Deployed AI · Full-stack AI · AI Agent roles

I like roles where I can own a real outcome, use AI tools aggressively, and still be accountable for the system that ships. Available to join immediately, including AI products for clients worldwide.

[**Portfolio**](https://nikhilraikwar.me) · [**GitHub**](https://github.com/NikhilRaikwar) · [**LinkedIn**](https://www.linkedin.com/in/nikhilraikwar16/) · [**Email**](mailto:raikwarnikhil80@gmail.com)

</div>
