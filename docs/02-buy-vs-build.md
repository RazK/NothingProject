# Phase 2 — Buy vs. Build Analysis

## 1. Framing: this is not one decision

"Buy vs. build" for an AI shopping agent decomposes into **five layers**, each with its own answer. Bundling them into a single verdict is how teams end up either rebuilding Playwright or renting their entire differentiation.

| Layer | What it is | Differentiating? |
|---|---|---|
| L1. Browser automation engine | Driving real web pages: navigation, DOM actions, extraction | No — commodity, excellent OSS exists |
| L2. Browser infrastructure | Headless sessions at scale, live view, recording, egress | No — commodity SaaS |
| L3. Search & catalog aggregation | Finding candidate products across the web with prices | No — commodity APIs |
| L4. Agent orchestration + commerce logic | Errand state machine, landed-cost math, ranking, merchant adapters, failure policy | **Yes — this is the product** |
| L5. Trust & user layer | Context store, approval UX, live visibility, spending controls, audit | **Yes — this is why users let an agent shop** |

## 2. Buy vs. Build Matrix

Scoring 1–5 per criterion (5 = strongly favors that option). "Buy/adopt" means using an existing framework/service, possibly extending it.

| Layer | Option evaluated | Time-to-market | Reliability today | Control/differentiation | Cost @ MVP scale | Lock-in risk | Verdict |
|---|---|---|---|---|---|---|---|
| L1 Browser engine | **Adopt Stagehand (OSS, TS/Playwright)** | 5 | 4 | 4 (open code, we own adapters on top) | 5 | 2 (OSS, Playwright underneath) | **ADOPT + EXTEND** |
| L1 alt | Adopt browser-use (OSS, Python) | 4 | 4 | 3 (forces Python split-stack vs TS product) | 5 | 2 | Runner-up |
| L1 alt | Build own Playwright agent layer | 2 | 2 (months to reach parity) | 5 | 3 | 1 | Reject |
| L1 alt | Vision-first computer use (raw screenshots+coords) | 3 | 2 (slowest, costliest per step) | 3 | 1 | 3 | Reject as primary; keep as fallback technique |
| L2 Browser infra | **Buy Browserbase** (or Steel.dev as fallback vendor) | 5 | 4 | 2 (fine — not differentiating) | 4 | 3 (mitigate: Playwright-compatible, swappable) | **BUY** |
| L2 alt | Self-host browser fleet | 1 | 2 | 4 | 2 | 1 | Reject for MVP; revisit at scale for cost |
| L3 Search | **Buy SerpAPI (Google Shopping)** + Shopify Storefront MCP + store-side public JSON | 5 | 4 | 2 | 4 | 3 (secondary vendor wired in; MCP is free/sanctioned) | **BUY/ADOPT** |
| L3 alt | Build own shopping crawler/index | 1 | 1 | 4 | 1 | 1 | Reject — this is a company, not a feature |
| L4 Orchestration + commerce logic | **Build** (thin state machine + tools on Claude API) | 4 (it's thin by design) | n/a | 5 | 5 | 1 | **BUILD** |
| L4 alt | Adopt heavy agent framework (LangGraph etc.) as the core | 4 | 3 | 2 (framework's opinions become product's) | 4 | 4 | Reject as core; steal patterns freely |
| L4 alt | White-label an agentic-checkout vendor (Bold, Firmly, Rye-class) | 4 | 3 | 1 (they own merchant relations *and* the checkout moment) | 3 | 5 | Reject as foundation; integrate opportunistically as *channels* |
| L5 Trust & user layer | **Build** | n/a | n/a | 5 | 5 | 1 | **BUILD** — non-negotiable |

## 3. The strategic argument

**Why not build L1–L3:** Browser automation frameworks, hosted browser infra, and shopping-search APIs are all healthy, competitive, multi-vendor markets in 2026. Rebuilding any of them buys zero user-visible value and costs the exact months an MVP needs. Every one is wrapped behind our own interface (`BrowserRunner`, `SearchProvider`), so vendors are swappable — lock-in stays a pricing conversation, not an architecture crisis.

**Why we must build L4–L5:** Every big platform builds *inside its own funnel, over its own merchant deals* — Google's Universal Cart and UCP, Amazon's Alexa-for-Shopping and Buy-for-Me, Microsoft's Copilot Checkout, Perplexity's Instant Buy. OpenAI's 2026 retreat from Instant Checkout showed even the biggest distribution can't force funnel-side checkout (Walmart saw ~3× worse conversion in-chat than on-site) — but none of them retreated from the funnel itself. A startup does not out-distribute them there. The defensible position is the **buyer-side agent**: it works from *your* context (preferences, budgets, history), compares *across* funnels including the independent long tail, shows its work, and answers only to the buyer. That loyalty inversion — an agent that optimizes for the shopper, not the merchant or the platform — lives entirely in L4/L5. Renting it means having no product.

**The protocol hedge (why "build" doesn't mean "bet against APIs"):** ACP, UCP, and Shopify's MCP servers are turning search/cart/checkout into APIs where merchants opt in — and Shopify opted ~5.6M stores in *by default*. Our architecture treats *how a purchase executes* as an adapter detail: structured/protocol calls wherever they exist, browser automation where they don't. Teams that hard-coupled to browser automation will rewrite (Mariner's fate); teams that hard-coupled to one protocol will wait on adoption (Instant Checkout's fate). The merchant-adapter interface is the hedge.

## 4. Final recommendation

> **Build thin, buy deep:** build the errand orchestration, commerce logic, and trust/UX layers on the Claude API; adopt Stagehand as the browser-automation engine and extend it with a deterministic Shopify adapter; buy browser infrastructure (Browserbase) and product search (SerpAPI); adopt commerce protocols (ACP/AP2) as checkout adapters as merchant adoption arrives.

Estimated effect vs. full-build: **~4–6 months faster to MVP**, at ~$300–600/mo vendor cost during beta, with no differentiation surrendered — everything users would pay for remains ours.
