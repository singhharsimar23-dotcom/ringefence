# How to sell Ringfence

Written for: you, the founder, running the first 90 days of sales alone. Pricing and conversion numbers are hypotheses to test, not facts.

## 0. The status to say out loud

Technically validated: the attacks reproduce on a live sandbox, the fixes hold, and the proofs are in the repo. Commercially not validated yet: no customer, no pilot, no one has paid. Say it that way to YC and to buyers. "Technically proven, here's how I get commercial proof in 30 days" is stronger than "validated," and it won't survive the first question if you say the second.

The job of sales in the first 90 days is to produce validation, in three steps:
1. **Problem:** three risk or payments owners say "this blocks us" in their own words.
2. **Solution:** three teams run Bench on their own flow and see a result.
3. **Payment:** one signed letter of intent or paid pilot.

## 1. Who to sell to first

Two buyer types, one message.

**A. Teams building finance agents.** AP and procurement agents, expense and collections agents, treasury copilots, agentic-banking startups. Title: founder, head of product, head of eng. They lose deals at the customer's risk review.

**B. Multi-tenant payout platforms adding agents.** Payroll and EOR, contractor payments, marketplaces, vertical SaaS with payouts, AP and expense platforms. Title: head of payments, head of risk or fraud, VP eng, CISO. They hold many customers' money and are shipping agent features.

Add **C. Rails and banks with agent APIs** as a channel only (Airwallex first).

Rule for picking accounts: a company that has already announced or shipped an agent feature that touches payments. They have the pain now. Skip anyone who says "we're exploring AI."

Build a list of 50 in one evening: 25 of type A, 25 of type B. For each, one line: what agent feature they shipped, and who owns payment risk. I can build this list with a research agent if you want.

## 2. The offer ladder

| Step | Offer | Price | Goal |
|---|---|---|---|
| 1 | **Bench scan:** 30 minutes, you run the attack set against their agent and payment flow on a sandbox | Free | A report with transfer IDs of what paid wrongly |
| 2 | **Design partner:** the gate in front of one real flow for 4 to 6 weeks | Free or token, in exchange for weekly feedback, a logo and a written case study | Real usage, a quote, intent to pay |
| 3 | **Paid:** platform fee plus the per-payout meter already in the code (each landed payout metered, a return credited) | Hypothesis: a monthly platform minimum plus a few pence per payout. Test it with partners before you quote it | Revenue |
| 4 | **Enterprise:** SSO, audit export, self-hosted gate, support | Annual | Larger accounts |

Do not give step 2 to anyone who skipped step 1. The scan is the qualifier: if they won't spend 30 minutes, they won't spend a pilot.

Honest gap: Bench as a packaged product for another team's rail doesn't exist yet. For the first five scans you do it by hand from `bench/` and `scripts/breakit.py` on a call. That is fine, and it teaches you what to package.

## 3. The first message

Short, with a result in the first line, one ask.

> Subject: Your agent paid the wrong account in 3 of 3 runs on my test
>
> Hi [name], I built a payment agent the standard way on a bank sandbox. After a person approved a payout, I changed the payee's bank account and the money went to the new one. Three times out of three. I built a gate that holds the whole run instead, and I'd like to run the same attack against [company]'s [feature they shipped] on a sandbox. 30 minutes, you keep the report. Would [day] work? Here is the live demo: [link]

Rules: no "we're revolutionizing," no deck, no attachment. The live link and the video are the proof. Follow up on day 3 and day 7 with one new fact each time (a number, a fix, a new attack), not "just checking in."

## 4. The 30 minute call

| Min | What |
|---|---|
| 0 to 5 | Run the attack live on the MCP. Show the swap, the hold, the second release sending nothing. |
| 5 to 15 | Their flow. Ask: where does the agent start money, who approves, what changes between approval and send, how do you handle a bank-detail change, what happens on a timeout? |
| 15 to 25 | Map their answers to the five failures (swap, bank-change email, one shared login, retry pays twice, batch). Say which ones apply to them. |
| 25 to 30 | Next step, by date: they give you a sandbox flow and you return a report in 5 days. |

Questions that get the truth: "What did your risk team say when you showed them the agent?" "What would have to be true for you to let it pay without a human on every payment?" "Who signs off on that, and what do they need to see?" "What did you try already?"

## 5. Objections

| They say | Answer |
|---|---|
| "We'll build it ourselves." | Fair, and the proof is a TLA+ model, mutation testing and fuzzing, which took weeks. Offer to run Bench against what they built. If it holds, you've both learned something. |
| "The rail will add this." | It will protect its own rail. You pay through several, and your risk team wants one control that is neutral. |
| "We have a human approving." | That is the first demo: the approver saw the right label, and the money followed the label. |
| "We're not using agents for payments yet." | Where will the first agent touch money, and who will say no? Be there before that conversation. If nothing is planned in a year, move on. |
| "Do you have SOC 2?" | No. Say so. Offer the open gate to self-host and review, the OpenSSF score, the formal model, and a roadmap date. |
| "It's only a sandbox." | Yes. A design partner is how it stops being one, on one flow, at a size you choose. |
| "How is this different from a rules engine?" | A rules engine checks amount and limits. These failures are the destination changing after approval, a retry paying twice, and an email editing a payee. |

## 6. Channels, ranked by effort per lead

1. **Direct outreach** to the 50 above. The only channel that gives paid pilots.
2. **Airwallex.** You're in their hackathon. Ask for an intro to their platform and agentic banking team, and a listing in their partner or MCP materials. Follow your own `docs/DISCLOSURE_AIRWALLEX.md`: agree what you publish about their product before you publish it.
3. **A public challenge.** "Connect your agent to the Ringfence MCP and make it pay the wrong person." Keep a visible tally of attempts versus money moved wrongly. It makes leads, content and a corpus at once.
4. **One strong post.** "We let a standard agent pay. It paid the attacker." Findings, numbers, the repro script. Post it where agent builders read (Hacker News, X, MCP communities).
5. **MCP directories and agent framework communities.** Cheap, slow, long tail.
6. **Conferences and meetups** for payments and fintech. Only if you already have a customer to stand next to.

## 7. What to build to make selling easier (in order)

1. Per-caller API keys on `/mcp` and runs bound to the caller. Without it, any partner will notice the first gap.
2. Bench packaged to run against a team's own sandbox with one command, and a one-page report.
3. A second rail adapter, so "Airwallex plugin" becomes "control plane."
4. A booking link, a one-page leave-behind, and a status page that shows the demo is up.

## 8. 90 days

| Weeks | Do | Measure |
|---|---|---|
| 1 | Fix `/mcp` keys, build the 50 list, send 25 messages | Messages sent, replies |
| 2 to 3 | Run 8 scans by hand, send the rest, post the findings | Calls held, scans run, problem quotes |
| 4 to 6 | Package Bench, pick 2 or 3 design partners, start one flow | Design partners signed |
| 7 to 10 | Run the pilots, collect usage and a written quote, ship a second rail adapter | Runs through the gate, money moved wrongly (target zero) |
| 11 to 13 | Convert one pilot to paid, publish a case study, raise or keep going | One LOI or paid pilot |

If after 25 well-targeted messages you have fewer than 3 calls, the message or the list is wrong, and you change it before sending more. If after 8 scans nobody says "this blocks us," the problem isn't painful enough in that segment, and you move to the other one. A kill signal is useful information, not a failure.

## 9. What you tell YC

"Technically proven, commercially not. In the next 30 days I'll run 8 scans with teams building or shipping finance agents, sign 2 design partners, and have one letter of intent. Here are the 50 names and the message." Having the list and the message is the evidence you will do it.
