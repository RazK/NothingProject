# Phase 3 — MVP Scope & System Architecture

## 1. MVP Thesis

**Working product name:** *Errand* — an AI agent that runs your shopping errand from a single sentence.

The fastest path to a working, demoable, learnable product is **not** "shop anywhere on the internet." It is a hyper-constrained wedge where:

1. The merchant surface is **structurally uniform** (one platform, not the whole web).
2. The category is **low-risk and comparison-friendly** (no sizing/fit ambiguity, modest cart values).
3. The agent **stops before money moves** (human confirms; agent does everything up to the payment click).

### MVP one-liner

> *"Tell Errand what you need — 'a USB charger for my Android, under $30' — and it searches across independent online stores, asks at most a couple of quick questions, compares true landed cost (price + shipping + tax) and delivery speed, hands you **one best pick** (with one backup), and fills the checkout to the final review page. You press Pay."*

### Product principles — the copilot contract

These four rules define the UX and override any feature that conflicts with them:

1. **One pick, one backup — never a salad bar.** The agent decides; the user approves. Ranked lists of options are a failure of the product's job, not a feature. The full candidate set stays available behind a "show your work" disclosure for the curious, but the default surface is a single recommendation.
2. **At most two quick questions, only when the answer changes the outcome.** ("USB-C or micro-USB?" changes the outcome. "Any brand preference?" does not — preferences come from the profile.) Multiple-choice taps, never open-ended forms.
3. **The user never fills a form.** Address, contact, sizes, defaults live in the profile; the agent fills every field. If the agent needs data it doesn't have, that's a one-time profile question, stored forever after.
4. **When stuck, raise a hand immediately.** Blocked store, weird checkout, ambiguous total — the agent says "I can't finish this one" and hands over a link + summary within seconds, rather than burning the user's time. Honest failure is a feature; silent flailing is the firing offense.

### Scope decisions (and why)

| Decision | Choice | Rationale |
|---|---|---|
| Merchant surface | **Shopify-powered storefronts only** | Millions of merchants share one structural template: predictable product pages, public product JSON on most stores, a uniform `/cart/add` mechanism, and a near-identical checkout flow. One adapter covers an enormous long tail. Decisively: Shopify turned **Agentic Storefronts on by default for eligible US merchants (Mar 2026, ~5.6M stores)** and ships official MCP servers (Storefront, Customer Account, Checkout-preview) — sanctioned, structured agent access. We build with the grain of the platform, not against it. |
| Category | **Consumer-electronics accessories** (chargers, cables, hubs, cases, mounts, stands) | Commodity-like and spec-comparable (wattage, ports, length, compatibility) — the agent's cost/speed comparison is genuinely valuable. No fit/size/taste risk. AOV $15–$80 keeps failure cost low. |
| Checkout depth | **Fill everything, stop at final payment/review step** | Highest-trust default; sidesteps card storage, PCI scope, and payment liability for MVP. Autonomous payment is a v1.0 feature behind explicit opt-in + spending caps. |
| Accounts on merchant sites | **Guest checkout only** | No credential vaulting, no login automation, no 2FA handling in MVP. |
| Geography | **US only** (shipping, tax, currency) | Simplifies landed-cost math and address handling. |
| Users | Tech-savvy early adopters (personal use), invite-only beta | Tolerant of rough edges; high-signal feedback. |
| Explicit non-goals (MVP) | Amazon/Walmart/Target automation, price negotiation, returns handling, subscriptions, mobile app, CAPTCHA solving of any kind | Amazon's ToS prohibits unauthorized automation and its anti-bot posture makes it an adversarial, fragile target — wrong fight for an MVP. We never build or ship anti-bot evasion; where a site blocks agents, we surface a handoff to the user instead. |

### What the user gets that Google/Amazon doesn't give them

- **True landed cost across the long tail.** Independent stores are invisible or poorly compared in mainstream funnels; shipping and tax surprises are the #1 comparison failure. Errand computes *final* cost per candidate before the user ever sees a product page.
- **Time.** The agent does the 25-minute tab-juggling loop (search → open 8 tabs → check shipping → re-check cart) in ~2 minutes of background work.
- **Memory.** Address, preferences ("prefer Anker/Ugreen", "never AliExpress-dropship stores", "$50 default cap") persist across errands.

## 2. MVP User Flow

```mermaid
sequenceDiagram
    actor U as User
    participant W as Web App (chat UI)
    participant A as Agent Orchestrator
    participant S as Search/Catalog Tools
    participant B as Browser Worker (Playwright/Stagehand)
    participant M as Merchant (Shopify store)

    U->>W: "65W USB-C GaN charger under $30, arrive by Friday"
    W->>A: Create errand (prompt + stored profile: address, prefs, budget)
    A->>A: Parse intent → structured ErrandSpec (category, constraints, deadline)
    A->>S: Product search (Google Shopping via API, filtered to Shopify stores)
    S-->>A: 30–50 raw candidates
    A->>S: Fetch product JSON + shipping policy per finalist store
    A->>A: Rank by landed cost, delivery ETA, merchant trust score
    A-->>W: ONE pick + one backup (landed cost, ETA, one-line why)
    U->>W: Taps "Go" (or one quick clarifying answer first)
    A->>B: Execute checkout run (product URL, qty, shipping profile)
    B->>M: Add to cart → open checkout → fill contact + address → select shipping
    M-->>B: Final review page (order total confirmed)
    B-->>W: Live session view + screenshot + itemized final total
    U->>W: Reviews total, presses "Pay" in the live browser view
    W->>A: Mark errand complete, store order record
```

**Interaction contract (trust-critical):**

- The user sees a **live view of the browser session** (embedded remote-browser viewport) during checkout — nothing happens in a black box.
- Before any checkout run starts, the user has approved a **specific product at a specific total-cost estimate**.
- The final "Pay" click is **physically the user's** in MVP (they interact with the live session, or the agent hands off a session URL).
- Every errand produces an **audit log**: every page visited, every field filled, every screenshot at decision points.
- If the site presents a CAPTCHA, an unexpected upsell, or a total that deviates >2% from the estimate, the agent **pauses and asks** — it never guesses through anomalies.

## 3. System Architecture

```mermaid
flowchart TB
    subgraph Client
        UI[Next.js Web App<br/>chat + review cards + live browser view]
    end

    subgraph Backend["Agent Service (Node/TypeScript)"]
        API[API Gateway<br/>tRPC/REST + auth]
        ORCH[Agent Orchestrator<br/>Claude tool-use loop, state machine per errand]
        TOOLS[Tool Layer]
        QUEUE[Job Queue<br/>BullMQ + Redis]
    end

    subgraph Tools["Tool Layer detail"]
        T1[intent.parse]
        T2[products.search<br/>Google Shopping API]
        T3[shopify.catalog<br/>Storefront MCP + product JSON<br/>+ shipping policy fetch]
        T4[rank.candidates]
        T5[checkout.execute<br/>browser worker]
    end

    subgraph Browser["Browser Automation"]
        SH[Stagehand on Playwright<br/>deterministic Shopify adapter first,<br/>AI act/extract fallback]
        BB[Hosted browser sessions<br/>Browserbase — live view URLs]
    end

    subgraph Data
        PG[(Postgres<br/>users, profiles, errands,<br/>candidates, orders, audit log)]
        VAULT[(Encrypted profile fields<br/>address, contact — AES-GCM, KMS key)]
    end

    LLM[Claude API<br/>intent parsing, ranking rationale,<br/>fallback DOM reasoning]

    UI --> API --> ORCH
    ORCH --> TOOLS
    TOOLS --> T1 & T2 & T3 & T4 & T5
    T5 --> QUEUE --> SH --> BB
    ORCH <--> LLM
    SH <--> LLM
    ORCH --> PG
    API --> PG
    T5 --> VAULT
```

### 3.1 Component decisions

**Frontend — Next.js (Vercel).** Chat-first UI with three surfaces: (1) conversation (including the ≤2 quick-question taps), (2) the pick card — one recommendation with landed-cost breakdown, one-line rationale, and a collapsed backup + "show your work" disclosure, (3) live checkout view (Browserbase session iframe) with a prominent pause/take-over control. No mobile app in MVP; responsive web.

**Agent Orchestrator — a thin, explicit state machine, not a free-roaming agent.** Each errand moves through typed states: `PARSING → SEARCHING → RANKING → AWAITING_CHOICE → CHECKOUT_RUNNING → AWAITING_PAYMENT → DONE/FAILED/HANDED_OFF`. Claude is called *inside* states (parse intent, write ranking rationale, resolve ambiguous DOM), but state transitions are deterministic code. This keeps behavior debuggable, resumable, and cheap — the LLM reasons; the state machine governs.

**Execution hierarchy — structured first, browser second, vision last.** Where a store is enrolled in Shopify's agentic surfaces, catalog and cart operations go through the **Storefront MCP server** (sanctioned API calls — fast, free, live prices). Shopify's Checkout MCP is still in preview; as it matures it becomes the primary checkout adapter and the browser path below demotes to fallback. Until then, checkout fill runs in the browser.

**Browser automation — Stagehand (TypeScript, Playwright-based) with a deterministic-first Shopify adapter.**
- *Deterministic path (95% target):* Shopify structure is known — `POST /cart/add.js`, navigate to `/checkout`, fill fields by stable selectors/autocomplete attributes, select cheapest-qualifying shipping rate, land on review page. Fast, cheap, reliable.
- *AI fallback path:* when a themed store deviates (custom checkout apps, variant pickers, popups), Stagehand's `act()`/`extract()` primitives let the LLM resolve the step, and the resolved action is **cached** ("self-healing selectors") so the next run on that store is deterministic again.
- *Vision is a last resort,* not the primary navigation strategy — it's 10–50× slower/costlier per step and only earns its cost on unstructured or canvas-heavy pages.

**Hosted browsers — Browserbase.** Gives us session recording, live view URLs (the trust feature above), residential-quality egress, and zero browser-fleet ops. Dev mode runs local Playwright headful.

**Search/aggregation — API-first, not crawling.** Google Shopping results via SerpAPI (or Exa as secondary) for discovery breadth, filtered/enriched to Shopify-hosted merchants (detectable via response headers / `cdn.shopify.com` assets / `/products.json` probe). Per-finalist enrichment prefers **Storefront MCP** (live price, variants, availability) and falls back to the store's public product JSON plus shipping-policy page. We do **not** scrape search engines or merchants outside documented/public endpoints and normal page loads.

**Agent identity — declared, not disguised.** All agent traffic carries **Web Bot Auth** signed-agent identity (Ed25519 key pair, `Signature-Agent` header) — the IETF-track standard already honored by Cloudflare, AWS, Akamai, and Vercel, which reduces CAPTCHA friction for registered agents and puts us in the "legitimate agent" lane that gatekeepers (Cloudflare's Sept 2026 classification regime, DataDome Agent Trust) are actively building.

**Ranking — deterministic scoring + LLM rationale.** Score = weighted (landed cost, delivery ETA vs deadline, spec match, merchant trust heuristics: domain age, review presence, return policy found, HTTPS/checkout sanity). Claude writes the human-readable "why we picked this" and flags spec mismatches; it does not invent the arithmetic.

**Data — Postgres (Supabase or RDS).**
- `users`, `shipping_profiles` (encrypted address/contact fields, app-layer AES-GCM with KMS-held key), `preferences` (freeform + structured: brand allow/deny, default budget, delivery bias), `errands`, `candidates`, `checkout_runs` (status, session recording URL, screenshots), `audit_events`.
- **No payment card data anywhere in MVP.** The design keeps us out of PCI scope entirely until v1.0.

**LLM — Claude (Sonnet-tier for parse/rank/fallback; Haiku-tier for high-volume extraction).** Model calls are behind an internal interface so tiers can be swapped per-tool by cost/latency evals.

### 3.2 Failure & safety design

| Failure | Behavior |
|---|---|
| Store blocks automation / CAPTCHA | Never bypass. Mark candidate `HANDED_OFF`, give user the deep link + prefilled summary, learn a per-domain "assisted-only" flag. |
| Price/total drift between estimate and checkout | >2% deviation → pause, show diff, ask. |
| Out of stock at cart stage | Auto-fallback to next-ranked candidate, notify user before proceeding. |
| Ambiguous variant (color/plug type) | Ask the user; record answer as a preference. |
| Checkout run crash | Runs are idempotent-by-design (guest checkout, no payment); state machine resumes or restarts cleanly. |
| Rogue-agent risk | Agent cannot complete payment in MVP (capability doesn't exist in the codebase), domain allowlist = Shopify stores only, per-errand step budget + wall-clock timeout. |

### 3.3 MVP success metrics

- **Errand success rate**: % of errands reaching `AWAITING_PAYMENT` with a correct, user-approved total. Target ≥ 70% by end of beta.
- **Checkout-run reliability**: % of checkout runs reaching review page without human takeover. Target ≥ 85% on top-500 Shopify themes.
- **Time to review page**: p50 < 3 min from prompt.
- **Estimate accuracy**: landed-cost estimate within 2% of checkout total ≥ 90% of runs.
- **Trust proxy**: % of users who run a second errand within 14 days.
