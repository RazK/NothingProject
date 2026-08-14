# Errand — an autonomous AI shopping agent

*Product & architecture design package — August 2026*

**Errand** turns a one-sentence request — *"USB charger for my Android, under $30"* — into a ready-to-pay checkout: it searches across stores, asks at most two quick questions, compares true landed cost (price + shipping + tax) and delivery speed, hands you **one best pick** (plus one backup — never a wall of options), fills the checkout from your saved profile, and stops at the Pay button for you to confirm (autonomous payment arrives later, behind hard spending caps). If it gets blocked, it raises its hand immediately with a link instead of wasting your time.

## Design documents

| Doc | Contents |
|---|---|
| [00 — Executive Summary](docs/00-executive-summary.md) | Assumptions, strategic recommendation, decision TL;DR |
| [01 — Market Research & Competitive Analysis](docs/01-market-research.md) | Landscape (platform agents, startups, OSS frameworks, commerce protocols), architectural approach comparison |
| [02 — Buy vs. Build Analysis](docs/02-buy-vs-build.md) | Layer-by-layer buy/build matrix and strategic recommendation |
| [03 — MVP Scope & System Architecture](docs/03-mvp-scope-and-architecture.md) | Hyper-focused MVP definition, user flow, full system architecture, safety design, success metrics |
| [04 — Roadmap & Implementation Plan](docs/04-roadmap-and-implementation-plan.md) | MVP → v1.0 → v2.0 roadmap; Sprint 1–2 task breakdown, repo structure, dependencies, risks |

## The strategy in one paragraph

Platform giants build agentic shopping *inside their own funnels* (Google Universal Cart, Amazon Alexa-for-Shopping/Buy-for-Me, Microsoft Copilot Checkout, Perplexity Instant Buy) — and 2026's retreats (OpenAI's Instant Checkout, Google's Project Mariner) showed that neither forced in-funnel checkout nor vision-based browser-driving survives contact with reality. The defensible position for a new entrant is the **buyer-side agent**: loyal to the buyer's context and budget, comparing honestly *across* funnels — especially the independent long tail those funnels under-serve. We build thin and buy deep: own the errand orchestration, commerce logic, and trust UX; adopt structured commerce surfaces first (Shopify's default-on Agentic Storefronts and MCP servers, ACP/UCP as adoption arrives), open-source browser automation (Stagehand) as fallback, hosted browsers (Browserbase), and search APIs (SerpAPI). MVP wedge: Shopify storefronts × electronics accessories × guest checkout × stop-before-payment — one perfect errand, eight weeks.
