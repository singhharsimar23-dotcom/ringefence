# Ringfence vision: twelve kits, one primitive

Written for: YC partners, and the fintech people you pitch after them. Only Kit 06 is built. Where a section says "reuse", it means code already in this repo (README, ARCHITECTURE), not a finished product for that kit.

## The idea

AI is good at deciding and bad at being accountable. Fintech runs on accountability: regulators, auditors, insurers and risk owners all ask who authorised this, within what limits, and can you prove it happened once. Today an agent gets a bank API key and a hope. Ringfence gives an agent authority the way a company gives it to an employee: a mandate, limits, a second signature and an audit trail, except enforced by code the agent cannot reach.

The position: do not try to make agents never wrong. Make them unable to commit a wrong action. Detection fails after the money moves. Construction holds before it does.

## The primitive: Mandate, Gate, Receipt

| Piece | What it is | Already built for payroll |
|---|---|---|
| Mandate | Signed, scoped, expiring authority: who, how much, which currencies, rate band, which approver | `mandate.py`, HMAC, per employer |
| Gate | A pure function with no I/O and no model: allow or refuse with a reason | `gate.py`, 25 refusal codes |
| Commit | Exactly-once execution that re-reads reality just before sending | `executor.py`, request ID fixed before first try |
| Receipt | Evidence a third party can check offline | hash-chained ledger, Ed25519 certificate |

Every agent finance problem asks the same three questions about an irreversible action:
1. **Binding:** is this exactly what the human approved (not a label that now points somewhere else)?
2. **Once:** will it happen exactly one time, even with retries, timeouts and parallel calls?
3. **Inside:** is it within the limits, and from the right tenant's money?

Plus one more for the world around it: **Proof:** can someone who doesn't trust us verify it?

## The twelve kits through that lens

| Kit | The irreversible action | Binds on | Repo reuse today |
|---|---|---|---|
| 01 Adaptive Treasury | Fund, convert, defer | Inside (FX band, own funds only) | Partial: funding requests, FX in band, act-by. Decision policy is new. |
| 02 Intent-Bound Purchase | Card authorisation | Binding (intent becomes the card's limits) | Concept only: mandate maps to card controls. Cards are new. |
| 03 Payment Ops Incident | Re-send a delayed transfer | Once | High: timeout means look up by request ID, never resend, adopt only if it matches, else hold. |
| 04 Dispute Response | Accept (refund) or challenge | Inside (cost cap, evidence) | Low: gate and receipt fit, rail and evidence logic are new. |
| 05 Platform Spend Controller | Issue cards, ration bridge funding | Inside, per tenant | Partial: per-tenant tokens, deposit matching. Cards are new. |
| 06 Multi-Employer Payroll | Pay contractors | All three | Built and live on the sandbox. |
| 07 Portfolio Lending | Advance funds | Inside (reserve floor is a gate invariant) | Gate and TLA+ pattern fit. Collections and sizing are new. |
| 08 Marketplace Settlement | Pay net proceeds per seller | Inside, per tenant | Partial: per-tenant isolation, payouts, fee meter. Reserves are new. |
| 09 Approval-Bound Shopping | Complete checkout | Binding ("ask again if approved terms change") | Pattern built: hash the approved terms, re-read before commit. Merchant adapter is new. |
| 10 Merchant-Enabled Checkout | Accept an agent's order | Proof (merchant verifies the mandate) | Concept: certificates verifiable offline. Merchant side is new. |
| 11 x402 Business Agents | Micropayments by three agents | Inside (a mandate per agent, rebalanced) | Partial: on-chain mandate code in `metal.py`, per-agent caps are new. |
| 12 Inference Sourcing | Spend on compute | Inside (budget, speed) | Concept: budget as a mandate. New adapter. |

The honest pitch line: "The hackathon gave me twelve problems. They are one problem. I built the hardest one, and Kits 03 and 09 are already the same machinery pointed at different words." Say "already" only for 03 and 09. For the rest say "same primitive."

## The ultimate track: three horizons

**Horizon 1: the payout gate (now, 0 to 12 months).** Wedge: teams building finance agents, and multi-tenant payout platforms (see "Where to sell"). Payroll is the proof case, not the market. Deliverable: MCP server plus SDK, per-caller keys, a second rail, a hosted control plane. Goal: ten design partners, one published number (attempts versus money moved wrongly).

**Horizon 2: the agent finance control plane (1 to 3 years).** Extend the same mandate across actions: cards (Kit 02, 05), treasury moves (Kit 01), disputes (Kit 04), lending (Kit 07), purchases (Kit 09, 12). The customer buys one place to say what each agent may do, one approval surface, one audit export. Rails stay swappable.

**Horizon 3: the standard (3 years and up).** A signed mandate format that counterparties verify before they accept an agent's payment (Kit 10), and certificates that auditors and insurers accept as evidence. This is the part a single rail cannot own, and it is the network effect. Label it as a bet, not a plan.

## Payroll is the proof, not the wedge

Payroll is narrow as a market. It was chosen as the proof because it is the hardest case (several tenants, deadlines, money that can't be recalled), so "it works there" implies it works on easier payouts. Do not pitch payroll as the market. Pitch the buyer's pain: **a company wants an agent to start outbound money, and its risk owner says no.** That pain is in every segment below, and the payroll build is the evidence that the answer holds.

## Where to sell, in order

| # | Buyer | Why they buy | Motion | Size of first deal |
|---|---|---|---|---|
| 1 | **Teams building finance agents** (AP clerk, procurement, collections, expense, treasury agents) | Every deal they run ends at the customer's risk owner: "what if it pays the wrong account?" Ringfence is the answer they ship inside the product. | Developer-led. One-line MCP, SDK, free red-team report, then paid gate. | Small, fast, many |
| 2 | **Multi-tenant money platforms** (payroll, EOR, contractor, marketplaces, vertical SaaS with payouts, expense and AP platforms) | They hold many customers' money and are adding agents. Tenant isolation, exactly-once and bank-change control are their exact failure modes. | Design partners, then annual contract with a per-payout meter. | Medium |
| 3 | **Rails and banks launching agent APIs** (Airwallex, others) | They are shipping MCP and agent access and need a safe reference layer for their customers. It lifts adoption and de-risks their liability. | Partnership and marketplace listing. Airwallex is the natural first design partner. | Channel, not revenue at first |
| 4 | **Finance teams directly** (mid-market CFO, controller, treasury) | They want an agent doing payments and need to show auditors it is controlled. | Later, through the platforms above. | Large, slow |
| 5 | **Insurers and auditors** | Certified flows are underwritable evidence. | Later. A bet. | Strategic |

Recommendation: start at #1 and #2 together. #1 gets volume and the attack corpus, #2 gets revenue and proof on real money. Use #3 for credibility and distribution.

## The entry product that makes selling easy: the scanner, then the gate

Selling a security control cold is hard. Selling a result is easy. So the first product is **Ringfence Bench**: point it at your agent and your payment flow, and it replays the attack set (approval swap, bank-change email, retry after a lost response, batch, one shared login, 36 hostile documents). You get a report with the transfer IDs of what paid wrongly. Then the pitch is "turn on the gate and rerun it." This is the same motion Snyk and Wiz used: scan to land, enforce to expand. It needs `bench/` and `scripts/breakit.py` packaged for someone else's rail, which is real work, not a script.

## The ultimate product

One control plane that sits between any agent and any money rail.

1. **Mandates as code.** Policy files (payees, caps, currencies, rate bands, time windows, approvers, escalation) with tests, versioned like code. An agent or a person can draft them in plain words, and the compiled rules are shown for a human to approve. Templates per use: payroll, AP, procurement, card spend, treasury, inference budget.
2. **A credential vault.** The agent never holds a rail key. Ringfence holds scoped credentials and signs only what passed the gate. Even a fully compromised agent has nothing to steal.
3. **The gate and commit engine, rail-agnostic.** Adapters for Airwallex, Stripe, Wise, bank APIs, cards, on-chain. Two-phase commit: save the intent, re-read reality, send, reconcile.
4. **Approvals.** Passkeys, tiers by risk, step-up for anything unusual, delegation, and a hosted approver page.
5. **Payee intelligence.** A payee graph per customer: first-seen, bank-change quarantine, name match, callback. Across customers, an opt-in shared signal for accounts that agents were tricked into paying. Many agents sharing one fraud signal is the data network effect nobody else has.
6. **Progressive autonomy.** Trust is earned from certified history. An agent that has run clean for N runs gets higher limits and fewer approvals automatically, and one anomaly drops it back. This is how stage 2 (sign the mandate, not each payment) becomes safe.
7. **Circuit breaker.** One switch that freezes every agent, plus anomaly rules (velocity, new payee clusters, off-hours).
8. **Evidence.** Hash-chained ledger, signed certificates, audit export in the form an auditor accepts, and a feed an insurer can underwrite from.
9. **Continuous red team.** Bench runs on every change to the customer's agent, as a gate in their CI. A regression in how the agent pays fails the build.
10. **Counterparty verification.** A signed mandate a merchant or bank can verify before accepting an agent's payment (Kit 10, x402, agent-to-agent).

Items 1, 3 (one rail), 4 (passkey) and 8 exist in the repo. Items 2, 5, 6, 7, 9 and 10 do not.

## The moves that make it very large

- **Be the default for agent payments in MCP.** One line to connect, listed in every MCP directory, with the free scanner as the front door.
- **Speak the mandate standard, don't invent one.** AP2 already defines signed Intent, Cart and Payment mandates. Map Ringfence's mandate to them and publish the TLA+ spec as the proof of the checking side ([COMPARABLES.md](COMPARABLES.md)).
- **Credit and insurance for agents.** Certified history becomes a track record. A track record becomes a credit line or an insurance premium. That is a financial product built on top of the control plane, and the long-term revenue.

## How to answer "isn't this narrow?" tomorrow

"Payroll is the proof, not the market. I picked the hardest case: several employers, deadlines, money that can't be recalled. The buyer is anyone letting an agent start outbound money while a risk owner says no, which is every finance agent, every payout platform and every rail launching agent access. I'd start with teams building those agents, because every deal they run dies at the same question, and I can answer it with a scan, then a gate."

## Why now

- Agents are being given tools that move money (MCP, agent payment protocols from the card networks and large platforms). Nobody owns the layer between the agent and the rail.
- Instant rails remove the recall window, so a wrong send is final. Verify the exact regulation references before quoting them.
- Regulators already require the idea. EU payment rules (PSD2 strong authentication) require the authentication to be dynamically linked to the amount and the payee. Ringfence's signature over the exact batch is that principle applied to agents. Ask a compliance person to confirm the wording before you cite the article.
- Risk teams are the blocker, not engineers. This is what gives them a yes they can defend.

## What is hard to copy

- The proofs: TLA+ model (479,088 states), 435 of 435 mutants caught on the money code, fuzzing, 36 hostile documents.
- The attack corpus: every attempt on the public endpoint is a labelled attack on an agent payment flow.
- Neutrality: one gate across rails, which no rail has the incentive to build.

## The 30 seconds to add to tomorrow's pitch

"Airwallex gave twelve starter kits: treasury, cards, disputes, lending, marketplaces, shopping, inference. They look different, but every one is an agent making a decision, then something irreversible happening. Three questions decide whether that is safe: is it what the human approved, will it happen once, and is it inside the limits. I answered them for payroll, the hardest case, and proved it. Kit 03, the delayed transfer, is the same exactly-once path that already runs here, and Kit 09, approval-bound shopping, is the same approval binding. The company is that layer, for every action an agent can take with money."

## What is not claimed

- No second rail yet. No customers. Sandbox only.
- Kits other than 06 are not built. Kit 03 and 09 are the same mechanisms, not demos.
- Market size is not sourced. Use the bottom-up form with partner numbers.
- PSD2 and instant-payment references must be checked before you say them as fact.
