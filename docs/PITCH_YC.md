# Ringfence: YC pitch pack

Written for: YC partners hearing a 2 to 3 minute pitch, then Q&A. Every number below is in the repo (README, FINDINGS, BENCH, TESTING). Nothing here claims production use.

## 0. The one sentence

Ringfence is the control layer that lets an AI agent move money without being able to send it to the wrong place: the agent proposes, code checks, a person signs once.

Say it as: "Agents are about to run payments. Ringfence is what makes a CFO say yes."

## 1. The 2.5 minute script (about 400 words)

**Problem (25 s)**
Every finance team I talk to wants an agent running payouts, and every risk owner says no, for one reason: what if it sends the money to the wrong account? That fear is correct, and the usual answer, "a human approves each payment," doesn't fix it. I'll show you why.

**What I found (35 s)**
I built a payroll agent exactly the way the bank's own docs and SDK suggest, on the Airwallex sandbox, and attacked it. A person approved a payment. Between the approval and the send, I changed that payee's bank account. The approver saw the same name, the same amount and the same payee ID, so the approval was honest, and the money went to the new account. Three times out of three. A plausible "we changed banks" email got the agent to make that change itself, five times out of five on that invoice. The human checks a label, and the money follows whatever the label points to.

**What I built (35 s)**
So I built Ringfence. Claude reads the timesheets and emails and proposes the run. It has ten tools and none of them can move money. Deterministic code prices it, converts currency from that employer's own balance, and checks every bank account. A named person signs the exact batch with a passkey. Right before sending, the bank details are re-read, and if anything changed, the whole run is held. A retry can never pay twice. There is no approve tool for the agent, and no tool that takes bank details.

**Proof (25 s)**
Same attack, same sandbox: Ringfence held the run three times out of three before any money moved. Behind it are 588 tests, mutation testing where all 435 changes to the money code were caught, and a TLA+ model of the release protocol that finds both bugs when I switch the fix off. An agent that obeys every hostile instruction attempted 28 attacks, and the gate blocked 28.

**Why this is a company (30 s)**
Payroll is where I proved it, because it is the hardest case: several employers, deadlines, and money you can't call back. The same gate fits any payout: contractor platforms, marketplaces, accounts payable, treasury. It connects with one line over MCP, so any agent can use it, and we meter every landed payout. Airwallex gets customers who couldn't let an agent near their money before.

**Ask / close (10 s)**
Connect your agent to the Ringfence MCP and try to make it pay the wrong person. I'd like to turn this into the default layer between agents and money, and I'm looking for the first ten payment teams to do it with.

## 2. The 60 second version

"Agents will hold the pen on payments, and the bank can't tell a good instruction from a manipulated one, because both are valid. I attacked a standard agent on the Airwallex sandbox: after a human approved a payment, I changed the payee's bank account and the money went to the new one, three out of three. Ringfence closes that. The agent can only propose, code checks everything that moves money, one person signs the exact batch, and bank details are re-read just before sending. Same attack, held three out of three. It's one line to connect over MCP. Payroll is the first use, and the same gate fits every payout."

## 3. Live demo (90 s), in this order

1. Airwallex dashboard on the left (cash Activity tab), agent on the right.
2. `claude mcp add --transport http ringfence https://ringfence-hs23-eu.indiasouthcentral.cloudapp.azure.com/mcp`
3. Agent runs payroll from the folder. Run pays: three currencies, FX on the employer's own balance, passkey approval, receipt.
4. Show the fake "we changed banks" email: quarantined, never used.
5. Swap Tom's bank account after approval: `release_payroll` sends nothing and holds the WHOLE run (never say "holds Tom, pays the others").
6. Release twice: the second sends nothing.

Before you go on: run `scripts/mcp_smoke.py --swap` an hour early (the endpoint answered on 23 Nov). The public endpoint has no login and any caller can replace the last run, so keep the recorded take ([Video 2](https://youtu.be/QnPQ9EYWWQQ)) ready as the fallback. A finished run holds its slot for about 10 minutes.

## 4. How to sell it (the five moves)

1. **Sell to the risk owner, not the AI team.** The buyer's blocker is "who's accountable if the agent is wrong." Ringfence is the answer that turns a no into a yes.
2. **Lead with the attack, not the architecture.** Judges remember "approved, then the account changed, 3 of 3."
3. **Say why a better model doesn't fix it.** F1 (approval swap), F4 (retry pays twice) and F5 (batch) are not injection problems. They are timing and idempotency problems, and agents make them worse because they act fast and retry. Even a perfect model can't know the bank account changed after it was approved.
4. **Be exact about the status.** Sandbox only, steps labelled [SIMULATED], no customers yet. Saying this first is what makes the rest believable.
5. **End with an action they can do.** The one-line MCP connect.

Don't say: "vulnerability", "undetectable", "Airwallex's docs are wrong", "production", "100% secure". Credit Airwallex: its account isolation held, 12 of 12 cross-account calls refused.

## 5. The vision for fintech people

**The shift.** Today's payment controls are human process: maker-checker, four eyes, limits, callback verification for bank changes, reconciliation. An agent breaks all of them quietly, because the checker sees a label and the agent acts at machine speed. Ringfence turns each control into code the agent cannot reach.

| Control fintech already trusts | What breaks with an agent | What Ringfence makes of it |
|---|---|---|
| Maker-checker, four eyes | Checker approves a label, not the money's destination | Approver signs a hash of the exact batch; destination re-read before send |
| Limits and policy | Agent argues its way around them | Signed mandate per employer: payees, currencies, caps, FX band, expiry; a missing cap is a refusal |
| Callback on bank-detail change | An email can supply the change and the agent performs it | Changes quarantined until a phone callback; whoever edited a payee can't approve its payment |
| Idempotency and reconciliation | Retry with a new request ID pays twice | Request ID fixed before the first try; timeout means look up, never resend |
| Segregation of client funds | One login reaches every client | One token per employer, chosen by code; no pooled funds |
| Audit trail | Logs the agent could shape | Hash-chained ledger plus a signed certificate per employer, verifiable offline |

**The three stages (how the industry moves, and where Ringfence sits in each).**
1. **Now: agent proposes, human signs the batch.** This is what exists and what we proved.
2. **Next: the human signs the mandate, not each payment.** Inside the mandate (known payees, caps, FX band) the agent releases on its own, and anything outside it is held. This is the step that makes agents worth having, and it only works if the gate is deterministic and provable.
3. **Later: agents pay agents.** Counterparties accept a payment only with a verifiable mandate and a certificate. The card networks and big platforms are proposing agent payment protocols; none of them replaces a gate on the sender's side.

**Why it wins as a business.** The gate is neutral across rails, so it can sit across Airwallex, Stripe, Wise, banks and card rails. Rails are making money easy to move, and the layer that makes it safe for an agent to move it is still forming and contested (Skalor, Sapiom and Payman are early in it, see COMPARABLES.md). Say how yours is proven, not that nobody does it.

## 6. Productizing: what to do after tomorrow

Honest state: one rail (Airwallex), sandbox, no login on MCP, SQLite, zero customers.

**This week (makes it a product, not a demo)**
1. Per-caller API keys on `/mcp` and runs bound to the caller. This is the first line of the ROADMAP and the biggest gap a partner will spot.
2. Ten design partners: payroll providers, contractor platforms, EOR and PEO startups, neobanks building agent features. The ask is a 30 minute session where their engineer tries to make the agent pay the wrong person on a copy of their flow.
3. One page, one metric: attempts made versus money moved wrongly. Publish it.

**Next 30 days**
4. A second rail adapter (Stripe or Wise sandbox). The seam is one function (`TenantClient`); one more adapter turns "an Airwallex plugin" into "the control plane."
5. Hosted database and connected accounts, as in the ROADMAP.
6. Policy as code: let a customer write rules in a file, and test them against the 36-document gauntlet.

**The product shape.** Open-source the gate and the TLA+ spec for trust (the OpenSSF 7.6 score and formal model are part of the pitch). Sell the hosted control plane: approvals, mandates, passkeys, certificates, audit export.

**Money.** The meter already charges per landed payout and credits a return, and pricing is a policy on top. Start flat per payout, then add percentage with floor and cap, plus an enterprise tier for audit and SSO. Do not quote a market size you can't source; show the bottom-up form instead: platforms times payouts per month times fee. Fill it in with partner numbers.

**Moat.** The corpus. Every attempt on the public endpoint is a labelled attack on an agent payment flow. That dataset, the formal model, and the certificates that insurers and auditors can verify offline are what a rail can't copy by shipping a feature.

## 7. Hard questions, short answers

- **Why won't Airwallex or Stripe build this?** They can build parts. But a rail's gate protects that rail, and customers pay from several. The risk owner wants one control that works across rails, and that is neutral to the one being paid through.
- **Isn't this a rules engine?** A rules engine checks amount and limits. The failures here are a destination that changes between approval and send, a retry that pays twice, and an email that edits a payee. The guarantees (approval binds the exact bytes, exactly once, isolation) are model-checked.
- **Is 3 of 3 meaningful?** It is not a rate. It shows the mechanism works every time it's tried, and the TLA+ model shows why: switch the fix off and it finds the same bug.
- **What if models stop being fooled?** F1, F4 and F5 don't need a fooled model. And the gate doesn't depend on the model being good.
- **Who is the customer, and do you have any?** None yet, the status is sandbox. First buyers are payroll and payout platforms, because they have the multi-employer, deadline, irreversible-money problem and want to ship agents. This week is design partners.
- **Why you?** [Fill in one line: what you've built and shipped. The repo shows 192 commits in three weeks, formal verification, fuzzing, mutation testing and a supply-chain score of 7.6.]
- **What's still unsafe?** The public MCP endpoint has no login; bank cut-offs are configured assumptions; direct debit is untested because the sandbox has none; Ringfence is not tax or wage software. Say all four before they ask.
- **Why separate accounts, not connected accounts?** The sandbox blocks connected-account onboarding. Isolation rests on code today and the switch changes one function.

## 8. Things to cut if time is short

Cut Metal/Alta entirely (it fit no judging criterion). Cut the Gauntlet numbers to one line. Keep: the attack, the hold, the one-line connect, the ask.
