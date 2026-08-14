# Phase 1 — Competitive Analysis & Market Research

*Snapshot date: August 14, 2026. Sources linked inline; GitHub stars pulled live at snapshot.*

## 1. The headline: 2026 is the year autonomous checkout retreated — and restructured

The single most important market fact for this product is that **the giants tried agent-driven checkout at scale in 2025 and pulled back in 2026**:

- **OpenAI** launched Instant Checkout with Stripe (Sept 2025, co-authoring the Agentic Commerce Protocol), promised "1M+ Shopify merchants," landed [only ~12–30 live merchants](https://www.digitalapplied.com/blog/ai-agentic-commerce-discover-in-ai-buy-on-site-2026), and [sunset it in March 2026](https://www.forbes.com/sites/jasongoldberg/2026/03/10/why-openais-checkout-retreat-spells-trouble-for-its-commerce-strategy/) in favor of "discover in AI, buy on site." Its standalone agent products followed: Operator (Aug 2025), ChatGPT agent mode (Aug 2026), and the Atlas browser ([shut down Aug 9, 2026](https://tooldirectory.ai/blog/chatgpt-atlas-shutdown-ai-browsers-2026)). A telling datum: [Walmart measured in-ChatGPT checkout converting ~3× worse](https://www.digitalapplied.com/blog/ai-agentic-commerce-discover-in-ai-buy-on-site-2026) than click-through to its own site.
- **Google** [shut down Project Mariner in May 2026](https://www.androidheadlines.com/2026/05/google-shuts-down-project-mariner-ai-agent.html) after 17 months — widely read as an admission that raw visual browser-driving is too brittle for production — and redirected the effort into protocol + funnel plays: **UCP** (Universal Commerce Protocol, co-developed with Shopify/Target/Walmart, [announced NRF Jan 2026](https://askphill.com/blogs/blog/agentic-commerce-for-shopify-protocols-platforms-and-what-to-prioritize-in-2026)), **AP2** payments ([v0.2 added fully-autonomous "human not present" payments, then donated to the FIDO Alliance](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/)), and **Universal Cart** across Search/Gemini/YouTube ([May 2026](https://blog.google/products-and-platforms/products/shopping/google-shopping-cart/)).

**What did *not* retreat — what accelerated — is the infrastructure:** commerce protocols (ACP, UCP, MCP storefronts), payment tokenization for agents (Stripe Shared Payment Tokens, Visa Intelligent Commerce with [30 European issuers live](https://theindustryspread.com/visa-agentic-payments-live-30-european-issuers/), Mastercard Agent Pay rolled out to all US cardholders), and agent identity (Web Bot Auth). The market's lesson: **discovery and comparison belong to agents; execution is moving to sanctioned rails; unsanctioned browser-driving of hostile sites is a dead end.** That lesson is load-bearing for our architecture (see §5).

## 2. Competitive landscape

### 2.1 Platform agents

| Player | Product (Aug 2026) | Checkout posture | Notes |
|---|---|---|---|
| OpenAI | ChatGPT Shopping (discovery), ACP | Retreated — merchant's own checkout | ~7 major ACP retailers live; ACP continues with Stripe & PayPal |
| Google | Shopping AI Mode, Universal Cart, UCP + AP2 | Cross-merchant cart in Google surfaces; protocol-mediated | Partners: Nike, Sephora, Target, Ulta, Walmart, Wayfair, Shopify brands |
| Amazon | ["Alexa for Shopping"](https://www.aboutamazon.com/news/retail/amazon-rufus-ai-assistant-personalized-shopping-features) (ex-Rufus, May 2026) + **Buy for Me** | Full autonomy *inside* Amazon (auto-buy at target price, scheduled purchases); Buy for Me shops *other* retailers' sites | Simultaneously blocks 47 external AI bots from its own store — runs an agent while excluding everyone else's |
| Perplexity | Comet (free since Mar 2026), Instant Buy w/ PayPal | Native in-chat checkout **powered by Firmly.ai**; merchants via BigCommerce/Wix/Wayfair | Won the Ninth Circuit appeal vs Amazon (Aug 2026, §4) |
| Microsoft | [Copilot Checkout + Brand Agents](https://searchengineland.com/microsoft-launches-copilot-checkout-and-brand-agents-467175) (Jan 2026) | In-conversation purchase; PayPal/Shopify/Stripe rails; retailer stays merchant of record | Shopify merchants **auto-enrolled** (opt-out); ~500k sellers reachable in mobile app |

**Structural observation:** every platform agent is **funnel-side** — it optimizes within its own distribution and merchant deals. Amazon's agent won't compare against Shopify stores; Google's cart features its launch partners; Microsoft's rides Shopify enrollment. **No major player ships a buyer-side agent whose loyalty is to the user's budget across all funnels.** That is the gap this product occupies.

### 2.2 Checkout-execution startups (the choke point)

- **Rye** — pivoted to a Universal Checkout API: product URL + payment token in, completed order + landed costs out; positions as fallback where protocols don't reach.
- **Firmly.ai** — powers Perplexity's native checkout; $5.2M (FJ Labs, ARK, Mastercard Start Path).
- **Bold Commerce** — API-first "Agentic Checkout" letting third-party agents transact with any store.
- **Wildfire** — white-label rewards/cashback layer for AI shopping surfaces; the monetization rail (affiliate at agent scale).
- Agent-payment credential startups: Skyfire, Basis Theory, Nekuda.

Notably, [observers count very few pure-play checkout-execution companies](https://rye.com/blog/agentic-commerce-startups) despite execution being the bottleneck — the space is infrastructure-rich but *product*-poor on the buyer side.

### 2.3 Open-source web-agent frameworks (stars @ Aug 14, 2026)

| Project | Stars | Lang | Approach | Read |
|---|---|---|---|---|
| [browser-use](https://github.com/browser-use/browser-use) | 109k | Python | DOM + LLM agent loop | Gravitational center of OSS; $17M seed; commercial cloud from ~$24/mo |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | 36k | TS | **Accessibility-tree snapshots** (not screenshots) via MCP | Microsoft's agent CLI cuts tokens ~4× vs MCP (~114k→27k/task) |
| [Stagehand](https://github.com/browserbase/stagehand) | 24k | TS | Hybrid: code-first Playwright + `act()/extract()/observe()` AI primitives | ~1.4M downloads/mo; Browserbase raised $40M Series B @ $300M valuation |
| [Skyvern](https://github.com/skyvern-ai/skyvern) | 23k | Python | LLM + computer vision workflows | AGPL-3.0 (copyleft — relevant to commercial use); 64.4% WebBench claim |
| [Magnitude](https://github.com/magnitudedev/browser-agent) | 4k | TS | Vision-first (pixel, not DOM) | 94% WebVoyager claim; niche |
| [Notte](https://github.com/nottelabs/notte) | 2k | Python | Perception layer → structured page maps | $3.4M raised |

Also relevant: **Anthropic's Claude in Chrome** (open beta on paid plans, Aug 2026) proves out the user-supervised side-panel agent UX — and security researchers' prompt-injection findings against browser-agent extensions generally are a warning we design for (§5 of doc 03).

Ecosystem direction: **accessibility-tree / structured-DOM approaches are displacing pure vision** on cost, latency, and reliability; vision survives as a fallback technique and in niches.

### 2.4 Commerce protocols & rails

| Protocol | Sponsor | Status Aug 2026 | Relevance to us |
|---|---|---|---|
| **ACP** (Agentic Commerce Protocol) | OpenAI + Stripe, Apache 2.0 | Spec stable (Apr 2026); 25+ partners (Salesforce, Squarespace, Adobe Commerce); merchant depth still thin | Checkout adapter when merchants light up |
| **UCP** (Universal Commerce Protocol) | Google + Shopify, Target, Walmart, Etsy, Wayfair | Announced Jan 2026; multi-item carts, live catalog, loyalty (Mar 2026) | Watch closely — Shopify abstracts it for merchants |
| **AP2** | Google → FIDO Alliance | v0.2 (autonomous payments); deployment still Google-centric | Payment-mandate model to adopt in v2.0 |
| **Shopify Agentic Storefronts + MCP servers** | Shopify | **Default-ON for eligible US merchants since Mar 24, 2026 (~5.6M stores)**; four official MCP servers: [Storefront](https://shopify.dev/docs/apps/build/storefront-mcp), Customer Account, **Checkout (preview)**, Dev | **The single biggest tailwind for our MVP** — sanctioned, structured search/cart/checkout access to millions of stores |
| **Stripe SPT** (Shared Payment Tokens) | Stripe | Merchant- and cart-total-scoped tokens; interops with Visa IC & Mastercard Agent Pay + BNPL (Mar 2026) | v1.0 autonomous-payment rail candidate |
| **Visa Intelligent Commerce / TAP** | Visa | Live, 30 EU issuers; partners incl. Anthropic, OpenAI, Microsoft, Perplexity | v1.0–v2.0 |
| **Mastercard Agent Pay** | Mastercard | All-US-cardholder rollout done (Nov 2025); HK/Thailand live 2026 | v1.0–v2.0 |
| **Web Bot Auth** | Cloudflare-led, IETF WG chartered 2026 | Ed25519-signed agent identity; already gates traffic at Cloudflare/AWS/Akamai/Vercel; reduces CAPTCHAs for registered agents | **Adopt early** — agent identity is becoming the toll-booth |
| **x402** | → Linux Foundation (Apr 2026) | HTTP-402 machine payments; AWS, Google, Mastercard, Microsoft, Shopify, Visa among founders | Horizon-watch |

### 2.5 Legal & anti-bot climate

- **Amazon v. Perplexity** — the defining case. Preliminary injunction against Comet (Mar 2026: access "with the user's permission, but without authorization by Amazon") was **[overturned by the Ninth Circuit in Aug 2026](https://www.pymnts.com/amazon/2026/appeals-court-overturns-ban-on-perplexity-ai-shopping-agents-on-amazon/)**: on the current record it is the *user* who accesses the site; the agent carries out user instructions. The legal ground shifted **pro-agent**, but litigation continues — not yet a foundation to build an Amazon strategy on.
- **The technical ground shifted pro-gatekeeper**: Cloudflare requires crawler self-classification (search/agent/training) with default blocking from **Sept 15, 2026**, and "Pay Per Use" compensates publishers per AI-answer use. DataDome ships an "Agent Trust" line classifying *legitimate* agents. Cross-vendor blocklist intel now propagates in hours.
- **Net posture for us:** operate as a **declared, signed, user-directed agent** (Web Bot Auth), prefer sanctioned surfaces (Shopify MCP, protocol checkouts), never evade — the market is actively building a fast lane for exactly this kind of agent, and a wall against everything else.

## 3. Architectural approach comparison

| Approach | How it works | Speed / cost per action | Reliability | Coverage | Merchant consent | Verdict |
|---|---|---|---|---|---|---|
| **A. Protocol / API integration** (Shopify MCP, ACP, UCP, product JSON) | Structured requests: search, cart, checkout as API calls | ~100ms / ~free | Very high | Only enrolled merchants — but Shopify default-on = **5.6M stores** | Explicit | **Primary path.** Cheapest, fastest, sanctioned, and suddenly wide thanks to Shopify |
| **B. Headless browser + DOM/accessibility-tree automation** (Stagehand, browser-use, Playwright MCP) | Real browser; actions target DOM/a11y-tree nodes; LLM resolves ambiguity | ~1–5s, ~$0.001–0.01 per step | High on structured sites, self-healing with action caching | Any site that permits it | Implicit (contested) | **Fallback + gap-filler** for stores/steps protocols don't cover |
| **C. Vision-based UI navigation** (screenshot → coordinates) | VLM looks at pixels, emits clicks | ~5–15s, 10–50× token cost of B | Lowest; brittle to layout shifts (Mariner's fate) | Universal in theory | Implicit (contested) | **Last-resort technique only** (canvas widgets, image-heavy pages) — never the engine |

**The 2026 consensus, which we adopt:** A-first where merchants have opted in, B where they haven't but don't object, C only as a tactical fallback inside B — and a hard product rule that blocked ≠ bypass; blocked = hand off to the human.

## 4. Implications driving Phases 2–4

1. **The buyer-side seat is empty.** Every big agent is funnel-side. Build the agent loyal to the user across funnels.
2. **Don't repeat OpenAI's mistake** (scraped data → stale prices → broken trust; forced in-funnel checkout → 3× worse conversion). Our landed-cost numbers must come from live structured sources, and users keep control of the final step.
3. **Don't repeat Mariner's mistake** (vision-first browser-driving as the engine). Deterministic/structured first, AI fallback, vision last.
4. **Shopify's default-on Agentic Storefronts + MCP servers are the MVP unlock** — sanctioned structured access to millions of long-tail merchants, exactly where comparison value is highest.
5. **Adopt agent identity (Web Bot Auth) before the Sept 15, 2026 Cloudflare default-block** makes it mandatory anyway.
6. **Payments rails for autonomous checkout now exist** (SPT, Agent Pay, Visa IC) — autonomous payment in v1.0 can ride tokenized, scoped instruments instead of stored cards.
7. **Amazon remains a partnership question, not an engineering one** — even with the Ninth Circuit win, building a core flow on an actively litigating, actively blocking counterparty is MVP suicide.
