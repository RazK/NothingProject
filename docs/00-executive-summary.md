# Executive Summary — Errand, an Autonomous AI Shopping Agent

*Prepared August 14, 2026 · Product design package v1.0*

## Clarification step: questions I would have asked, and the assumptions taken

Per the brief's autonomous operating mode, I proceeded on explicit assumptions rather than blocking. Each is cheap to reverse at the document level if wrong:

| # | Question I'd have asked | Assumption taken |
|---|---|---|
| 1 | Who is the customer — consumers (B2C product) or developers/platforms (B2B checkout API)? | **B2C consumer product**, US-only at MVP, tech-savvy early adopters via invite-only beta. |
| 2 | What risk posture toward merchant ToS and anti-bot systems? | **Strictly sanctioned**: declared, signed agent identity (Web Bot Auth); prefer opted-in surfaces (Shopify Agentic Storefronts, commerce protocols); a blocked site means human handoff, never evasion. No CAPTCHA solving, ever. |
| 3 | Should the agent complete payment autonomously? | **Not in MVP** — agent stops at the final review/Pay step. Autonomous payment ships in v1.0 behind explicit per-errand opt-in and single-use virtual cards with hard caps. |
| 4 | Team and stack constraints? | Small team (2–3 engineers), **TypeScript end-to-end**, Claude API for all model calls, buy all non-differentiating infrastructure. |
| 5 | Business model expectations? | **Affiliate commission on the long tail + premium subscription** for autonomy features. Ranking integrity is inviolable — we never sell placement; the agent's loyalty to the buyer *is* the product. |

## The strategic picture (from Phase 1 research)

2026 reshaped this market. OpenAI launched and then **killed Instant Checkout** (merchant adoption ~12–30 stores vs. 1M+ promised) and shut down its agent mode and Atlas browser; Google **killed Project Mariner**, conceding that vision-based browser-driving is too brittle, and pivoted to protocols (UCP, AP2) and its own Universal Cart. What accelerated instead: **sanctioned rails** — Shopify switched on Agentic Storefronts *by default* for ~5.6M US stores with official MCP servers (Storefront, Checkout-preview); agent payment tokens went live at Visa, Mastercard, and Stripe; the Ninth Circuit ruled (Amazon v. Perplexity, Aug 2026) that user-directed agents act as the user's hand.

Every major player builds **funnel-side** — optimizing within its own distribution and merchant deals. **Nobody ships the buyer-side agent**: one loyal to the user's budget and preferences, comparing honestly across funnels, strongest in the independent long tail the big funnels under-serve. That seat is empty. That is the product.

## Decisions at a glance

| Dimension | Decision |
|---|---|
| Strategy | **Buyer-side agent**; build thin, buy deep (see Phase 2 matrix) |
| Build | Errand orchestration (typed state machine + Claude tool loop), commerce logic (landed-cost, ranking), trust UX (live session view, approvals, audit) |
| Buy/adopt | Stagehand (browser engine) · Browserbase (browser infra) · SerpAPI (discovery) · Shopify Storefront MCP (catalog/cart) · Claude API (reasoning) |
| Execution hierarchy | **Protocol/API first** (Shopify MCP, ACP/UCP as adoption arrives) → DOM automation fallback → vision as last-resort technique. Blocked ≠ bypass; blocked = handoff. |
| MVP wedge | Shopify storefronts × consumer-electronics accessories × guest checkout × **stop before Pay** × US-only — 8 weeks to beta |
| UX contract | **One pick + one backup** (never a list) · ≤2 quick questions · user fills zero forms · agent raises its hand immediately when blocked |
| v1.0 | Opt-in autonomous payment via capped single-use virtual cards; WooCommerce/BigCommerce/ACP adapters; price-watching |
| v2.0 | Protocol-native (ACP/AP2/UCP), proactive replenishment, returns/aftercare, mobile + extension; marketplaces via partnership only |
| North-star metric | Errand success rate (user-approved, correct-total checkout reached); trust proxy = 14-day repeat usage |

## Document map

1. **[Market Research & Competitive Analysis](./01-market-research.md)** — landscape, frameworks, protocols, legal climate, architecture comparison
2. **[Buy vs. Build](./02-buy-vs-build.md)** — five-layer decomposition, scored matrix, recommendation
3. **[MVP Scope & System Architecture](./03-mvp-scope-and-architecture.md)** — wedge definition, user flow, components, safety design, metrics
4. **[Roadmap & Implementation Plan](./04-roadmap-and-implementation-plan.md)** — MVP→v1.0→v2.0; Sprint 1–2 tasks, repo structure, dependencies, risks
