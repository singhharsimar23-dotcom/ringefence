# Market validation: what works in AI fintech now

Researched 23 Nov 2026 from public pages. Most surveys below were run or paid for by vendors with an interest in AI adoption, so read them as signals, not facts. Nothing was checked with the companies.

## Verdict

The pain is real, the buyers are moving, and the money is early. Governance is the weak spot in buyer spending: the surveys show pressure to deploy fast and little prioritisation of controls. Sell Ringfence as what unblocks deployment and satisfies an auditor, not as security.

## Evidence that the demand exists

| Signal | Number | Source |
|---|---|---|
| Finance teams using AI agents (US enterprises) | 41% in 2026, up from 24% in 2025, the biggest jump of any function tracked | [CFO Dive / Zapier, 17 Nov 2026](https://www.cfodive.com/news/finance-teams-ramp-agentic-ai-adoption-zapier-survey/874855/) |
| Agents finishing more than 60% of tasks without human help | Only 30% of leaders using agents | same |
| Barriers to adopting agents | 27% privacy, security and compliance; 24% accuracy and errors | same |
| Pressure to show ROI from agents | 92% under significant or moderate pressure; 71% say it is about deployment speed | [CFO.com, Jul 2026](https://www.cfo.com/news/cfos-struggle-to-get-a-handle-on-agentic-ai/825814/) (1,505 finance leaders, paid for by Avalara) |
| Organisations that value governance over speed for agents | 7% (4% in the US) | same |
| Organisations that had not updated internal controls for agents in the past year | 3 in 10 | same |
| Leaders only somewhat confident they could explain an agent's actions to an auditor or regulator | 44% | same |
| UK finance leaders who say full traceability is essential to trust an agent with financial tasks | 53.3%; data security is the top barrier at 32.7% | [Embat survey, Nov 2026](https://www.embat.io/blog/ai-in-finance-uk-cfo-survey) (300 respondents) |

## Evidence that agent payments are real but early

- Visa's CEO on the Oct 2026 earnings call: agentic commerce "remains very small in the big scheme of the enormous size of our business." Visa expects B2B invoice payments to be among the first applications to gain commercial traction. [The Stack](https://www.thestack.technology/visa-doubles-down-on-b2b-ai-commerce-despite-limited-agentic-transactions/)
- Visa, BILL and Billtrust launched a first live pilot of trusted AI agent payments between buyer and supplier platforms (20 Oct 2026). [Visa](https://investor.visa.com/news/news-details/2026/Visa-BILL-and-Billtrust-Launch-First-Live-Pilot-for-Trusted-AI-Agent-Payments-Between-Buyer-and-Supplier-Platforms/default.aspx)
- Visa's Agentic Ready program: 175+ issuers across 45 markets, plus 140+ acceptance participants including Stripe, PayPal, Adyen and J.P. Morgan Payments (17 Nov 2026). [Visa](https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-agentic-ready-expansion.html)
- Stripe: agent purchases through Link grew 38 times in transactions and 20 times in volume in September. No absolute numbers were disclosed. [The Decoder](https://the-decoder.com/stripe-says-ai-agent-purchases-are-adding-up-but-it-wont-share-the-numbers/)
- JPMorgan and Hyundai Card ran a proof of concept of agents doing simulated FX with no human intervention (17 Nov 2026). [CNBC](https://www.cnbc.com/2026/11/18/jpmorgan-hyundai-card-ai-agents-payments.html)

## Evidence of what is not working

- **Crypto micropayments for agents:** monthly x402 payment value fell from $29M (Nov 2025) to $1.59M (Oct 2026), down 94.5%, and some of the earlier volume looks speculative. [Coinspress, citing Token Terminal](https://coinspress.com/ai-agent-payments-collapse-exposes-a-market-built-on-hype/)
- A developer who shipped four agent payment APIs on Base mainnet reports $0 in external revenue. [Toldrop](https://www.toldrop.com/en/articles/u_vFMXAaeF5MUJKBQf)
- Indian fintechs (Paytm, Pine Labs, Razorpay, Cashfree, Juspay) are all shipping agents, but "revenue payoff remains elusive" and monetisation is nascent. [Business Standard](https://www.business-standard.com/companies/start-ups/india-fintech-startups-agentic-ai-payments-paytm-pine-labs-razorpay-126090201458_1.html)
- Sapiom's CEO argues most agentic products are "quietly bankrupt" on cost, which is why its headline is cost. [Podcast listing](https://player.captivate.fm/episode/e2ee0d52-8a45-4558-a447-3c381578e8c6)

## The funding climate

- Fintech funding was about $11B in Q3 2026 across 650 deals, down 18% from the prior quarter, the lowest since Q3 2024 and the fewest deals in over four years. [CB Insights](https://www.cbinsights.com/research/report/fintech-trends-q3-2026/)
- Debt was 43% of the $100M+ rounds. Capital that is still flowing goes to infrastructure. [Mike Torro](https://miketorro.substack.com/p/fintechs-100m-club-q3-2026), [Bruce Bendell](https://www.brucebendell.com/fintechs-money-is-moving-to-the-plumbing/)
- The six largest fintech acquisitions in the quarter totalled about $22.3B, roughly double what startups raised. [Fintechbits](https://www.fintechbits.net/state-of-fintech/q3-2026) (a secondary source citing CB Insights)

## What works, going by these sources

- AI placed where money is made, moved and protected: fraud, underwriting and accounts-payable automation are called the most proven uses. These come from vendor blogs and a PYMNTS index, so they are weaker evidence. [Softude](https://www.softude.com/blog/ai-agents-fintech-use-cases/), [PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/ai-leaders-are-twice-likely-report-15percent-revenue-growth-what-is-their-edge/)
- B2B invoice and supplier payments as the first agent payment use that real companies are piloting.
- Products tied to a pain buyers feel now, such as cost (Sapiom) or ROI pressure, with controls attached.

## What this means for Ringfence

1. **Sell traceability to finance, attacks to security.** 53% of UK leaders call traceability essential and 44% can't explain an agent to an auditor. Your signed certificate and ledger answer that. The attack demo gets attention, but the audit evidence is what a CFO can justify buying.
2. **Aim at B2B payouts and accounts payable.** That is where Visa and BILL are piloting. Avoid consumer shopping and crypto micropayments.
3. **Governance is a low priority for buyers.** Only 7% value it over speed. Position the gate as what lets the agent ship, which removes the risk review that blocks it.
4. **Per-payout pricing on agent volume earns almost nothing today.** Visa calls volume very small. Price a platform subscription to payment businesses that already have volume, and keep the per-payout meter as the expansion.
5. **Funding is tight and favours infrastructure.** Acquirers are active. Raise little, show customers sooner.

## What is still not validated

- No survey found asks whether a buyer would pay for a deterministic approval gate.
- Both Avalara and Zapier have reasons to favour the AI-adoption story.
- I did not find revenue figures for Airwallex, Deel, Skalor or Payman.
- The test is 25 conversations. Three questions to ask each: what did your risk team say about letting an agent pay, who signs off, and what would they need to see.
