# Comparable companies

Researched 23 Nov 2026 from public pages (URLs below). Figures are as reported by those pages; where sources disagree it says so. Nothing here was checked with the companies.

## The short answer

The space is not empty. Agent spend control and payment policy enforcement is being funded now, and one company describes almost the same product as Ringfence. That is good (the problem is real and investors are paying for it) and bad (you must say how you differ).

## Direct competitors: agent payment control

| Company | What it sells | Funding and traction | Source |
|---|---|---|---|
| **Skalor** | "Control layer for agents": checks each payment, transfer or decision against rules before it settles. Limits per day, supplier and transaction, an allow-list of payees, freeze on strange behaviour, an unalterable decision record. Non-custodial, works across rails, ships as a TypeScript SDK. | Backed by Draper Dragon (Jul 2026) and $1.5M from Vanneck Capital (Aug 2026). Vanneck says it is "at an early stage of product and adoption". | [Draper Dragon](https://www.draperdragon.com/insights/skalor-investment), [Vanneck](https://vanneck.xyz/blog/why-we-backed-skalor/) |
| **Sapiom** | Wallets, spend limits and real-time policy for agents, now framed as running agents in production: routes each model, tool or purchase at runtime, enforces budgets before execution, keeps an audit trail. | $15.75M seed (Accel, Feb 2026), $35M Series A (Dragonfly, Aug 2026), $50M total, founded 11 months before the Series A. Investors include Anthropic, Okta Ventures, Coinbase Ventures. | [Sapiom Series A](https://www.sapiom.ai/blog/series-a/), [SiliconANGLE](https://siliconangle.com/2026/02/06/sapiom-reels-15-75m-equip-ai-agents-payment-features/) |
| **Payman** | Banking infrastructure for agents inside real banks: human oversight, spending limits, payee protection. It pivoted from "AI pays humans for tasks" to selling to banks. | Reported seed figures disagree ($13M, $13.8M, $8M). A partnership with Middlesex Federal Savings (Nov 2025) is the main reference. | [WorkAtAI](https://workatai.org/blog/payman), [DeepNewz](https://deepnewz.com/vc/paymanai-co-founded-tyllen-launches-13-million-financial-infrastructure-ai-visa-fb094955) |
| **Skyfire** | Payment and identity network for agents. | One aggregator says $14.5M raised and 21 reference customers, another says $8.5M seed in 2024. Treat as unverified. Akamai published a post on 2.5M agentic transactions with it (Nov 2026). | [Airframe](https://www.airframe.ai/product/skyfire-xyz/analysis), [Akamai](https://www.akamai.com/blog/security/how-skyfire-akamai-enabled-25-million-agentic-transactions) |
| **Catena Labs** | A regulated, AI-native financial institution. | $18M seed led by a16z crypto (May 2025). | [Fortune](https://fortune.com/crypto/2025/05/20/sean-neville-catena-labs-18-million-a16z-breyer-circle-coinbase-tom-brady/) |
| Axiom, FluxA | Mandate-based services built on AP2. | Not researched. | [Axiom](https://www.useaxiom.ai/blog/mandates-for-agent-payments), [FluxA](https://fluxapay.xyz/blog/introducing-fluxa-mandate) |

## Adjacent, validated: agent security and identity

| Company | Fact | Source |
|---|---|---|
| Lakera | Acquired by Check Point in Sep 2025, estimated at $300M (price not disclosed). Known for Gandalf, a public prompt-injection game. | [Calcalist](https://www.calcalistech.com/ctechnews/article/rj5bc1vige), [Venturelab](https://www.venturelab.swiss/Lakera-acquired-by-Checkpoint-in-USD-300-million-deal) |
| Protect AI | Acquired by Palo Alto Networks, closed Jul 2025. Reports range from $500M+ to about $700M. | [Palo Alto](https://www.paloaltonetworks.com/company/press/2025/palo-alto-networks-completes-acquisition-of-protect-ai), [SiliconANGLE](https://siliconangle.com/2025/04/28/palo-alto-networks-buys-protect-ai-reported-500m-debuts-new-cybersecurity-tools/) |
| Keycard | $38M from a16z, boldstart and Acrew (Oct 2025), identity and access for agents. | [GlobeNewswire](https://www.globenewswire.com/news-release/2025/10/21/3170297/0/en/keycard-launches-to-solve-the-ai-agent-identity-and-access-problem-with-38-million-in-funding-from-andreessen-horowitz-boldstart-ventures-and-acrew-capital.html) |
| Oasis Security | $120M Series B (Mar 2026). Its press release says it serves dozens of Fortune 500 companies. | [Newswire](https://www.newswire.com/news/oasis-security-raises-120m-series-b-to-secure-the-rise-of-enterprise-22748198) |
| WhiteMatter, Kindo, Endeem | $20M Series A, $57.6M total, $2.5M pre-seed (all Nov 2026): agent control and identity. | [WhiteMatter](https://whitematter.io/newsroom/series-a), [Kindo](https://www.kindo.ai/resources/press-kindo-raises-57-million-ai-agent-management), [Endeem](https://www.betaboom.com/magazine/article/endeem-pre-seed-ai-agent-security) |
| IDSync report | 28 vendors and 8 acquisitions in 8 months in agent identity (as of Aug 2026). Only the summary line was read. | [IDSync](https://idsync.com/reports/state-of-ai-agent-identity-2026) |

## Standards you must coexist with

- **AP2** (Google, with PayPal and others): signed Intent, Cart and Payment mandates so a merchant or bank can verify the user authorised a specific purchase. [Axiom explainer](https://www.useaxiom.ai/blog/mandates-for-agent-payments), [PayPal](https://developer.paypal.com/community/blog/PayPal-Agent-Payments-Protocol/), [FIDO Alliance](https://fidoalliance.org/building-the-trust-layer-for-agentic-payments-with-ap2-and-verifiable-intent/).
- Banks are moving: JPMorgan and Hyundai Card ran a proof of concept of agents doing simulated FX with no human intervention (17 Nov 2026). [CNBC](https://www.cnbc.com/2026/11/18/jpmorgan-hyundai-card-ai-agents-payments.html)

## What Ringfence has that these pages do not mention

Not proven absent, only absent from the pages read. Check each before you claim it.

- The approval is a signature over the exact batch, and bank details are re-read from the rail just before sending (the approval swap, 3 of 3, held 3 of 3).
- Exactly-once with lookup after a timeout, never a resend.
- A formal model (TLA+), mutation testing (435 of 435) and fuzzing behind the gate.
- Attacks reproduced on a real rail's sandbox, with transfer IDs.
- A bank change from an email is quarantined until a phone callback.

What Skalor and Sapiom have that you don't: money raised, a TypeScript SDK, more than one rail in the pitch (Skalor), and a customer cost pain that sells today (Sapiom).

## Lessons for how to sell

1. **Pair the control with a pain the buyer feels now.** Sapiom's headline is cost (cheapest allowed path, budgets enforced), and the spend control rides along. Sapiom got $35M a year in. Security alone is a harder sale.
2. **A regulated reference customer de-risks the next fifty.** Payman's main proof is one bank partnership. Your equivalent is one rail or one platform as a named design partner.
3. **A public game is lead generation.** Lakera was known for Gandalf, a public prompt-injection game, and sold for an estimated $300M. Your "make it pay the wrong person" challenge is the same move.
4. **Red-teaming and scanning are what incumbents buy.** Check Point and Palo Alto paid for runtime protection and continuous red teaming. That is the scan-then-enforce path, and it also shows who the acquirers are.
5. **Sandbox as the first button.** A third-party write-up of Lithic's go-to-market says its sandbox is the first button. Your public MCP endpoint is already that. [source](https://www.john-soriano.com/fintech-index/embedded-finance/lithic)
6. **Marketing before sales.** The Modern Treasury CEO's a16z episode on its first customers is titled around hiring for marketing before sales. Only the summary was read, not the transcript. Listen to it before your first outreach. [a16z](https://a16z.com/podcast/my-first-16-launching-a-new-category-with-modern-treasurys-dimitri-dadiomov/)

## What this changes in the plan

- Do not say "nobody does this." Say "this layer is just forming, and here is how mine is different and proven."
- Do not try to own the mandate format. AP2 already defines one. Map to it.
- Neutrality across rails is not unique (Skalor claims it). Your edge is that the guarantees are proven and the attacks are live.
- Talk to Skalor's and Sapiom's customers if you can find any, and read both sites before tomorrow.
