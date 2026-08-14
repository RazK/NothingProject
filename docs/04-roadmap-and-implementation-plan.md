# Phase 4 — Product Roadmap & Phase 1 Implementation Plan

## 1. Phased Roadmap

### MVP — "One perfect errand" (Weeks 0–8)

Everything in [doc 03](./03-mvp-scope-and-architecture.md). Shopify-only, electronics accessories, guest checkout, stop-before-payment, US-only, invite-only beta (~50 users).

**Exit criteria:** ≥70% errand success rate, ≥85% checkout-run reliability, 20+ real user-completed purchases, estimate-accuracy ≥90%.

### v1.0 — "Trusted enough to pay" (Months 3–6)

| Theme | Features |
|---|---|
| Autonomous payment (opt-in) | Single-use virtual cards (Stripe Issuing or Lithic) funded per-errand with a hard cap = approved total + 5% buffer. Agent completes payment only when user has pre-approved *this errand* with *this cap*. Card dies after one authorization — structural spending limit, not a prompt-level promise. |
| Merchant breadth | Add 2–3 more structured surfaces: WooCommerce adapter, BigCommerce adapter, **Shopify Checkout MCP as it exits preview**, and **ACP/UCP-enabled merchants via API checkout** (no browser needed where protocols are live — cheaper, faster, sanctioned). |
| Agent identity | Register **Web Bot Auth** signed-agent identity (Ed25519 keys, JWKS directory) so gatekeepers (Cloudflare, DataDome Agent Trust, AWS/Akamai/Vercel) classify us as a legitimate user-directed agent — table stakes after Cloudflare's Sept 2026 default-block regime. |
| Category breadth | Home goods, pet supplies, packaged CPG — still spec-comparable, still low fit-risk. |
| Preference learning | Post-errand feedback loop ("was this a good pick?") updates structured prefs; brand/store affinity model per user. |
| Price watching | "Buy when it drops under $X" — scheduled re-checks with notification + one-tap execute. |
| Reliability | Self-healing selector cache promoted to a shared cross-user knowledge base (per-domain playbooks with versioned fallbacks). |

**Exit criteria:** ≥85% errand success, ≥30% of active users opt into autonomous payment, <0.5% payment-dispute rate, CAC-viable retention signal (≥40% monthly repeat).

### v2.0 — "The default way to buy online" (Months 6–12)

| Theme | Features |
|---|---|
| Protocol-native commerce | First-class ACP + Google AP2 support: signed agent identity, cryptographic mandates for payment authorization, merchant-side agent APIs preferred over browser automation everywhere available. Browser automation becomes the *fallback*, not the engine. |
| Proactive shopping | Replenishment predictions ("you buy AA batteries every ~9 weeks"), deal alerts scoped to stored intents, calendar-aware gifting. |
| Accounts & loyalty | Vaulted merchant logins (opt-in, hardware-backed secret storage) to capture member pricing and loyalty points; 2FA relay UX. |
| Returns & aftercare | Track deliveries, initiate returns/refunds, warranty claims — the *end* of end-to-end. |
| Surfaces | Mobile apps, browser extension ("send this page to Errand"), voice. |
| Marketplace posture | Amazon/Walmart/Target via official affiliate/API programs or sanctioned agent channels only — by v2.0 the industry's agent-access rails (and the legal landscape) will have matured enough to make this a partnership decision, not a scraping decision. |

**Monetization (validated during v1.0, activated v2.0):** affiliate commission on the long tail (Shopify stores broadly participate in affiliate networks) + premium subscription for autonomous payment/price-watching/replenishment. We do **not** monetize by biasing rankings; ranking integrity is the product.

## 2. Phase 1 Implementation Plan (Sprint 1–2, Weeks 0–4)

### 2.1 Repository structure (pnpm monorepo, TypeScript end-to-end)

```
errand/
├── package.json / pnpm-workspace.yaml / turbo.json
├── apps/
│   ├── web/                    # Next.js 15 — chat UI, comparison cards, live session view
│   └── agent/                  # Node service — API + orchestrator + workers
│       ├── src/api/            # tRPC routers, auth (Clerk or Auth.js)
│       ├── src/orchestrator/   # errand state machine, per-state handlers
│       ├── src/tools/          # intent.parse, products.search, shopify.catalog, rank, checkout
│       ├── src/browser/        # Stagehand session mgmt, Shopify adapter, action cache
│       └── src/workers/        # BullMQ processors (search jobs, checkout runs)
├── packages/
│   ├── core/                   # shared types: ErrandSpec, Candidate, LandedCost, RunEvent
│   ├── merchants/              # merchant adapter interface + shopify/ implementation
│   └── evals/                  # eval harness: recorded fixtures, checkout replay suite
├── infra/                      # IaC later; docker-compose (Postgres, Redis) now
└── docs/                       # these documents
```

### 2.2 Sprint 1 (Weeks 0–2) — "Search → Compare" vertical slice, no browser yet

| # | Task | Detail | Est. |
|---|---|---|---|
| 1.1 | Monorepo scaffold | pnpm workspaces, TS config, ESLint/Prettier, docker-compose (Postgres+Redis), CI (typecheck+test on PR) | 1d |
| 1.2 | Core schemas | `ErrandSpec` (category, constraints, budget, deadline), `Candidate`, `LandedCost` (item, ship, tax-est, total, eta) — Zod schemas shared FE/BE | 1d |
| 1.3 | `intent.parse` tool | Claude structured-output call: NL prompt + stored prefs → `ErrandSpec`; ambiguity detection → clarifying question path | 2d |
| 1.4 | `products.search` tool | SerpAPI Google Shopping integration; Shopify-store detection (headers/asset probe/`/products.json`); result normalization | 3d |
| 1.5 | `shopify.catalog` tool | **Storefront MCP client** for enrolled stores (live price/variants/availability) + product JSON fallback; shipping-policy page fetch + LLM extraction of rates/thresholds | 3d |
| 1.6 | `rank.candidates` | Deterministic scorer (landed cost, ETA vs deadline, spec match, trust heuristics) + Claude-written rationale per finalist | 2d |
| 1.7 | CLI demo | `errand run "usb-c charger under $30"` → printed pick + backup with landed costs. **Sprint-1 demo artifact.** | 1d |
| 1.8 | Eval harness v0 | 25 golden prompts → expected constraint extraction; 10 recorded search fixtures → ranking regression tests | 2d |

**Sprint 1 exit:** prompt → correct, explainable top-3 comparison with landed cost, in <60s, on 25-prompt eval ≥80% constraint accuracy.

### 2.3 Sprint 2 (Weeks 2–4) — Checkout runner spike + thin web UI

| # | Task | Detail | Est. |
|---|---|---|---|
| 2.1 | Stagehand + Browserbase setup | Session lifecycle, live-view URL retrieval, recording storage, local-Playwright dev mode | 2d |
| 2.2 | Shopify checkout adapter (deterministic path) | `cart/add.js` → checkout nav → contact/address fill → shipping-rate select → stop at review; screenshots at each state | 4d |
| 2.3 | AI fallback + action cache | Stagehand `act()` fallback on selector failure; per-domain resolved-action cache table | 3d |
| 2.4 | Orchestrator state machine | Errand states, persistence, resumability; wire tools from Sprint 1 + checkout runner | 3d |
| 2.5 | Web UI v0 | Auth, chat thread, pick card (+collapsed backup), quick-question taps, live-session iframe with take-over button, final-total confirmation screen | 4d |
| 2.6 | Profile store | Shipping profile CRUD with field-level encryption (AES-GCM, KMS-held key); preferences store | 2d |
| 2.7 | Checkout eval suite | Run adapter against 20 diverse live Shopify stores (test/abandoned carts only — no purchases); measure review-page reach rate; triage failures into deterministic-path fixes vs fallback coverage | 3d |
| 2.8 | Audit log + anomaly guards | Event log per run; price-drift pause; CAPTCHA → handoff flow | 2d |

**Sprint 2 exit (= MVP alpha):** one real end-to-end errand — prompt → comparison → user picks → watch live checkout fill → review page with correct total — demoed on 5 different real Shopify stores, ≥80% reach rate on the 20-store eval.

### 2.4 Key dependencies & accounts

| Dependency | Purpose | Cost note |
|---|---|---|
| Anthropic API (Claude Sonnet + Haiku tiers) | Intent parsing, ranking rationale, DOM fallback, extraction | Primary variable cost; budget ~$0.05–0.20/errand at MVP traffic |
| Shopify Storefront MCP | Sanctioned catalog/cart access to enrolled stores | Free |
| Stagehand (OSS) + Playwright | Browser automation core | Free (self-hosted logic) |
| Browserbase | Hosted sessions, live view, recordings | ~$0.10–0.30/checkout run; dev tier initially |
| SerpAPI (Google Shopping engine) | Product search aggregation | ~$75–150/mo dev tier |
| Supabase (Postgres) or RDS | Data + auth-adjacent | Free/dev tier |
| Redis (Upstash or container) | BullMQ job queue | Free/dev tier |
| Vercel | Web app hosting | Free/dev tier |
| Clerk or Auth.js | User auth | Free tier |

### 2.5 Top risks & mitigations (engineering-facing)

1. **Shopify theme variance breaks the deterministic path more than expected.** → Sprint-2 task 2.7 exists precisely to measure this early; the AI-fallback + action-cache design converts each novel failure into a permanent fix. If reach-rate <60% at week 4, pivot adapter to Stagehand-AI-first with deterministic caching (accept higher per-run cost).
2. **Checkout-bot blocking on Shopify (rate limits, bot protection on some stores).** → Low volume + human-paced actions + declared UA where accepted + immediate handoff on friction. We measure block rate as a first-class metric; never escalate to evasion.
3. **Landed-cost estimation accuracy (tax especially).** → MVP states tax as estimate until checkout confirms; checkout total is the source of truth shown before Pay; drift >2% pauses.
4. **LLM cost/latency creep.** → Deterministic-first design keeps LLM calls at parse/rank/fallback only; per-errand token budget alarms in the eval harness from day one.
5. **Scope gravity toward Amazon.** ("Why doesn't it work on Amazon?") → Positioning discipline: MVP messaging is *"the best of the independent web, compared honestly"* — Amazon partnership/API is a v2.0 business-development decision, not an engineering workaround.
