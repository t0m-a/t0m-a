# Thomas Simon | Systems Architect · NOC & AI Context Engineer

[![Website](https://img.shields.io/badge/Portfolio-tsimon.me-0A66C2?style=flat-square&logo=google-chrome&logoColor=white)](https://tsimon.me)
[![MinkaLab](https://img.shields.io/badge/Initiative-minkalab.net-10B981?style=flat-square&logo=cloudflare&logoColor=white)](https://minkalab.net)
[![Bolivia Remoto](https://img.shields.io/badge/Platform-boliviaremote.work-F59E0B?style=flat-square&logo=cloudflare-workers&logoColor=white)](https://boliviaremote.work)
[![Edge Cognitive Core](https://img.shields.io/badge/MCP_Core-Model--Agnostic_%7C_Private_BYOC-8B5CF6?style=flat-square&logo=cloudflare&logoColor=white)](https://tsimon.me/#contact)
[![Languages](https://img.shields.io/badge/Languages-FR_%7C_EN_%7C_ES-374151?style=flat-square)](#)

> **13+ years of enterprise IT, NOC operations, and cloud infrastructure engineering** evolved into **AI Engineering**, **Edge Zero-Trust architectures**, and **model-agnostic Model Context Protocol (MCP) cognitive systems**.

## Production Systems & Repositories

### 1. Active AI Cognitive Engine (`Private Repository` | BYOC)
A proprietary, **model-agnostic** institutional memory engine and **Model Context Protocol (MCP v2)** server running on **Cloudflare Workers** and **Durable Objects**. Engineered for single-tenant data sovereignty, Bring-Your-Own-Cloudflare (BYOC) enterprise deployments, and zero LLM vendor lock-in.
* **Model-Agnostic Multi-LLM Context Bus:** Speaks standard Streamable HTTP MCP (JSON-RPC 2.0) with OAuth 2.1 + PKCE and Bearer fast-path auth, letting **Claude (Code, Desktop, Web), Gemini, GPT/Codex, Cursor, IDE agents, and CLI tools** share one persistent memory brain with per-client provenance attribution (`X-Brain-Client-Id`).
* **Single-Tenant Sovereign Edge Economics:** Packs **SQLite + FTS5 (BM25)**, **1-to-2-hop Knowledge Graph**, **Cloudflare Vectorize**, **R2 WORM snapshots**, and **30-day Point-in-Time Recovery (PITR)** into an isolated Durable Object per tenant, eliminating \$150 to \$500/month Postgres + Neo4j + Qdrant idle cluster overhead.
* **Active Memory Governance & Auditability:** Prevents silent memory rot with immutable **Architecture Decision Records (ADRs)**, autonomous nocturnal consolidation, semantic contradiction triage (`keep` / `supersede` / `merge`), first-class outcome & evidence validation, before/after mutation diffs with 1-click rollback, and **Cloudflare Zero Trust OIDC** behind a live Cognitive NOC web dashboard.
* **Hybrid Cloud-to-LAN Federation:** Unifies Cloudflare Edge memory, deep D1 archives, and on-premises **ARM64 / Qdrant / Obsidian** nodes over Zero-Trust Tunnels using 4-way **Reciprocal Rank Fusion (RRF)** and Stage-2 cross-encoder neural reranking.
* **Access & BYOC Deployments:** Source code is private to protect IP and operational security. Technical architecture walkthroughs and fixed-scope deployments inside your own Cloudflare account are available via [tsimon.me](https://tsimon.me/#contact).

### 2. AI-Assisted NOC Monitor (`Private Repository`)
A 24/7 Network Operations Center (NOC) observability and diagnostics architecture designed for **Cloudflare Infrastructure & Services**, at the edge **Linux Systems** and **IoT device** behind **Cloudflare Zero-Trust Tunnels**.
* **Full-Spectrum Telemetry:** Audits local system vitals (CPU, thermal headroom, disk I/O, Docker containers), **local LAN endpoints**, and upstream Cloudflare multi-zone edge traffic and compute quotas.
* **Gemma 4 Autonomous Diagnostics:** Pipes anomalous network and host telemetry into **Gemma 4** to generate immediate root-cause assessments and remediation steps.
* **Real-Time Alerting:** Dispatches structured incident summaries, latency spikes, and AI-generated diagnostic reports straight to custom operations channels.

### 3. [`boliviaremote.work`](https://boliviaremote.work): AI-Native Remote Work Intelligence (`Private Repository`)
A free, zero-PII, Spanish-first (`es-BO` / `en`) autonomous platform on **Cloudflare Workers**, **D1**, **Vectorize**, and **Durable Objects** built to help professionals in **Bolivia (UTC-4)** discover, verify, and evaluate **100% remote international roles** across **86+ monitored global and regional sources** without geo-restriction traps, recycled ghost jobs, or payout opacity.
* **3-Layer AI & Cognitive Memory Engine:** Pairs a persistent **Cloudflare D1** FTS5 BM25 job ledger and cross-board ghost-job repost tracker (`job_sightings`) with an isolated **Durable Object Knowledge Graph (`BoliviaCareerBrainDO`)** mapping verified Bolivia payout rails (`AirTM`, `Payoneer`, `Deel`, `Tipalti`, `USDC`), EOR pathways, and 12 bilingual contractor playbooks (`W-8BEN`, UTC-4 overlap, local legal/tax guide at `/guia-legal-fiscal`).
* **Hybrid Semantic Search & Grounded Position Analysis:** Combines 3-channel **Weighted RRF** (`d1_fts` + 1024-dim `@cf/baai/bge-m3` Vectorize + 128-dim typo-tolerant edge vectors) with Stage-2 **`@cf/baai/bge-reranker-base`** cross-encoder reranking, 100-point ES/EN rubric scoring across 27 categories, and **`@cf/meta/llama-3.3-70b-instruct-fp8-fast`** compiling ~1,200-token `<bolivia_context>` packets for grounded role analysis (with automatic deterministic fallbacks).
* **Autonomous ATS Discovery & Nightly Market Pulse:** Runs every 3 hours with an SSRF-allowlisted **Direct ATS Discovery & AI Promotion Gate** across 7 ATS providers (`Greenhouse`, `Lever`, `Ashby`, `Workable`, `SmartRecruiters`, `Recruitee`, `Breezy HR`), plus a nightly `03:00 AM` sleep cycle synthesizing the **Bolivia Remote Market Pulse** (`/pulso`) and a two-stage auto-healing 30d/60d policy watchdog behind a fail-closed MCP server (`/mcp`).

### 4. [`MinkaLab`](https://github.com/t0m-a/minkalab-net-website): Educational Tech Project in La Paz, Bolivia ([`minkalab.net`](https://minkalab.net))
* Applied research and civic-tech initiative delivering workshops in digital hygiene and personal security (ES), digital citizenship trainings, and courses in applied English and Artificial Intelligence. Framework at the root of `boliviaremote.work`.

---

## Connect & Collaborate

* **Portfolio & Advisory:** [tsimon.me](https://tsimon.me) ([`tsimon-me-website`](https://github.com/t0m-a/tsimon-me-website))
* **MinkaLab Initiative:** [minkalab.net](https://minkalab.net) ([`minkalab-net-website`](https://github.com/t0m-a/minkalab-net-website))
* **Bolivia Remote Work Platform:** [boliviaremote.work](https://boliviaremote.work)
