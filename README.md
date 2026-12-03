# GoHighLevel Conversation AI Pricing: Per Message or Per Token, $50 or $97, and What 1,000 Replies Cost (Full Plan Table)

GoHighLevel bills Conversation AI two ways. Pay-per-use carries no monthly fee and charges the language model's token rate, where a short reply costs well under one cent. The flat option is $50 per sub-account for 1,000 agent responses a month, or $97 for unlimited responses under a fair-use clause. Both flat tiers stack on top of the $97, $297 or $497 platform subscription, and SMS segments and phone minutes bill separately on every tier.

What follows: the current tier table, why the three per-message figures circulating online ($0.02, $0.50, $0.02–0.05) contradict each other, a worked monthly bill, the crossover points where a flat tier starts winning, and how the math changes if you'd rather run the bot on CloseBot.

> **Quick verdict.** Handling under about a thousand AI replies a month with no voice volume, stay on pay-per-use. Growth ($50) earns its keep when the same sub-account also needs unlimited Reviews AI, 100 Voice AI minutes and 500 Prompt Optimizer messages. Unlimited ($97) wins once Voice minutes pass roughly 450 to 1,600 a month, or when you're reselling seats to clients.
>
> 👉 [Compare CloseBot's free and paid plans](https://closebot.com/plans?fpr=li87)

## The current GoHighLevel tiers, priced per sub-account

| Plan | Price / sub-account / month | Conversation AI included | Other allowances |
| --- | --- | --- | --- |
| Pay-per-use | $0 | None; billed per token by the model you pick | Nothing bundled; each AI agent metered separately |
| AI Employee Starter | $20 | None, pay-per-use applies | Content AI unlimited, standard use of Ask AI / AI Studio / Creator Studio; no Voice AI, Reviews AI or Managed Agents |
| AI Employee Growth | $50 | 1,000 agent responses | Voice AI 100 min, Prompt Optimizer 500 messages, Reviews AI unlimited, Managed Agents 100 runs |
| AI Employee Unlimited | $97 | Unlimited, subject to fair use | Voice AI unlimited (fair use), Prompt Optimizer unlimited, Managed Agents 1,000 runs |

Three things about that table matter more than the numbers.

Starter is sold only to agencies on the $497 Founder plan, and it includes no Conversation AI allowance at all. If your question is "how much does the chat bot cost," Starter is not an answer.

Every tier is priced per sub-account. Ten client locations on Unlimited cost $970 a month before you've sent a single text.

Agent Studio, AI Studio and Ask AI are excluded from all three tiers and stay billed per token regardless of what you buy. HighLevel's documentation is explicit that Agent Studio isn't part of any subscription.

The fair-use language attached to the unlimited allowances reads: "If usage is excessive, abusive, or negatively affects platform performance, HighLevel may throttle, limit, require service upgrades, or terminate access with or without notice." Unlimited means unmetered in normal use, not contractually infinite.

## Why every per-message price you find is different

Search for a per-message rate and you'll hit three numbers, all traceable, none of them the current pay-per-use price.

**$0.02 per message** comes from HighLevel's own help article on Conversation AI pricing and rebilling. That article also advertises an upgrade to "unlimited conversation AI messages" at $49 per sub-account per month. It predates the AI Employee tier structure and still sits online. Treat both figures as the older per-message billing unit rather than today's rate card.

**$0.50 per message** appears in HighLevel's article on fixed-rate rebilling for AI products, alongside $0.10 per Voice AI minute. That article labels both as examples. They exist to show agencies how to configure a resale price, and they carry a markup baked in, so they say nothing about what HighLevel charges you.

**$0.02–0.05 per message** is what third-party guides estimate, including one from May 2026 that prices 500 monthly messages at $10–25. Those estimates inherit the resale framing above.

Pay-per-use actually runs on tokens, and the rate depends on which model the sub-account selects. HighLevel lists input at $0.10–$5.00 per million tokens and output at $0.50–$30.00 per million, with an example band of $0.20–$2.00 input and $1.25–$8.00 output per million. A short SMS-length reply is a few hundred tokens. Do that arithmetic and you land well under a cent per message, sometimes a fraction of one.

The practical consequence: you can't budget Conversation AI by multiplying message count by a per-message rate, because no such rate exists on the meter. You budget by choosing a cheap model for routine replies and reading one real billing cycle before committing to a flat tier.

## The bill at 1,000 AI replies a month

Take one sub-account on the $97 platform plan, sending 1,000 AI replies over SMS, one segment each, on a low-cost model.

- Platform subscription: **$97**
- Conversation AI on pay-per-use: **under $10** at token rates for short replies
- SMS delivery: 1,000 segments × $0.00747 = **$7.47**, plus carrier fees around $0.004 per message, roughly **$4.00**
- Total: **about $118 a month**

Swap in Growth and the same account pays $97 + $50 + $11.47, or **about $158**. The flat tier costs $40 more here and buys 100 Voice minutes, 500 Prompt Optimizer messages, 100 Managed Agent runs and unlimited Reviews AI that this account may never touch.

Add voice and the shape changes. Voice AI bills a $0.045 per minute engine rate, live since 20 May 2026, plus the voice provider: $0.015 per minute on OpenAI TTS-1, GPT-4o Mini TTS or Cartesia Sonic 3, up to $0.170 on ElevenLabs V3 and V4. Layer on LC Phone at $0.01165 inbound and $0.0166 outbound per minute, rounded up to full minutes. That puts the floor near $0.060 and the ceiling near $0.215 per minute before tokens and telephony. A ten-minute call on the cheapest voice runs about $0.60 in engine and voice costs alone.

## Growth's $50 buys a bundle, not messages

Price out what Growth's allowances would cost on the meter and the logic becomes visible.

1,000 responses at token rates: a few dollars. 100 Voice AI minutes at the $0.060 floor: about $6. 500 Prompt Optimizer messages and 100 Managed Agent runs: cents. Reviews AI at $0.01 per sent reply: 200 review requests a month costs $2.

Add it up for a chat-only account and you're comparing $50 against maybe $10 of metered usage. Growth is a poor purchase for pure Conversation AI volume.

The tier makes sense when the sub-account runs review campaigns at volume, takes a meaningful number of voice calls, and wants a predictable line on the invoice instead of a meter that spikes. That's a bundling decision, and it's worth making deliberately rather than assuming the middle plan is the safe middle ground.

👉 [See how CloseBot's free tier and per-message billing compare](https://closebot.com/plans?fpr=li87)

## Where Unlimited's $97 breaks even: count minutes, not messages

Divide $97 by the per-minute rate and you get the voice crossover. At the $0.060 floor, $97 buys about **1,617 Voice AI minutes**. On a premium ElevenLabs V3 voice at roughly $0.215 per minute, the crossover drops to about **451 minutes**.

Message-only accounts have a different crossover, and it's usually quoted badly. One third-party estimate puts Unlimited ahead at 2,000–3,000 AI messages a month, but that estimate assumes $0.02–0.05 per message. At genuine token rates the message crossover sits higher, which means more accounts than the estimate suggests should stay on pay-per-use. The two break-evens use different units, so don't blend them into a single threshold.

## The $49 unlimited line you may still find

HighLevel's older Conversation AI article offers unlimited messages at $49 per sub-account. Current documentation, the pricing page and the plan comparison all show $20, $50 and $97. The $49 figure reflects a retired structure. If a sales page or a 2024 blog post quotes it, check the number inside the account before you build a budget on it.

## Reselling Conversation AI: $497 plan, and the $0.50 is a sample

Agencies reselling AI Employee need to be on the $497 plan. HighLevel's AI Employee access article, modified 27 October 2026, and the pricing guide, modified 29 October 2026, both restrict rebilling to that plan. The older Conversation AI rebilling article mentions $297 with lower markup room; the newer documentation supersedes it.

The default resale prices are published. AI Growth resells at $100 against a $50 cost. AI Employee Unlimited resells at $147 against $97. Both leave $50 per client per month at default settings, so twenty clients on Unlimited produce $1,000 in monthly margin, roughly twice the $497 platform fee.

Fixed-rate rebilling is configured under Agency View > AI Suite > Plans & Limits, or per client through Manage Client > Rebilling Settings. The $0.50 per Conversation AI message and $0.10 per Voice AI minute in HighLevel's documentation are examples, not list prices. Set them too low and the margin evaporates once you add token costs; set them too high and clients notice the retail price of a direct subscription. Reconcile monthly against Agency View > AI Suite > Usage Dashboard.

👉 [Look at CloseBot's agency plan and white-label client portal](https://closebot.com/plans?fpr=li87)

## What decides whether the native bot is enough

Configuration quality moves the cost more than plan choice does, because a bot that mishandles conversations generates more messages, more escalations and more cleanup.

Working practice, from a practitioner guide updated in 2026: keep the prompt under 500 words, and include an explicit list of services you do **not** offer, which the guide calls the most important line in the whole prompt. Without it the AI agrees to work you can't deliver. Add 10–15 FAQ pairs, tone instructions and explicit handoff rules. Route to a human on keywords like complaint, refund or emergency, on low confidence, and after 5–8 exchanges without resolution. Build the knowledge base from structured PDFs such as service-and-price sheets and policy documents rather than pointing the bot at your website, since URL scraping pulls in navigation, footers and blog posts. In B2B, keep the agent in Suggestive mode, where it drafts and a human approves, rather than Auto.

Channels supported: SMS, website live chat, Facebook Messenger, Instagram DMs and WhatsApp, all landing in one inbox with full history and human takeover. Language detection is automatic for Spanish, French, Portuguese and German, so multilingual replies need no setup.

That stack handles FAQ answering, qualification and booking on one or two channels well. It gets thin when you want multi-step job flows with branching logic, custom tool calls that write back to the CRM, tags that trigger workflows, or a white-label agent you resell under your own brand across many client accounts.

## CloseBot's plans, and what's actually published

CloseBot connects to a GoHighLevel sub-account over OAuth as a conversation source, then runs its own agents against those conversations and writes results back to the CRM. Its published plan structure:

| Plan | Price | Message allowance | Notable inclusions |
| --- | --- | --- | --- |
| Free | $0 | 100 AI replies/month, then $0.08 per message | Unlimited AI agents, unlimited account connections, unlimited uploads, 1 team seat, custom dashboards |
| Business | Quoted in-app | 500 messages included, ceiling can be raised, overage at 2x drawn from a wallet | Built for single businesses; ceilings advertised up to 100,000 AI replies |
| Agency | Per message, re-billable at your markup | Wallet-funded | White-label client portal, unlimited team seats, re-bill all costs, 50+ extra templates |
| Growth | Custom | High volume | SLAs, compliance, quarterly audits |

Two details worth confirming before you budget. The plans page lists agency message billing at a flat $0.012 per message that agencies can re-bill, while the older documentation still shows $0.006 per message; the number you're actually charged is the one in your account, and it matters if you're quoting a client a markup. And CloseBot's policy is no refunds, with a 7-day trial on any paid plan instead, so the trial is the risk-free window rather than a money-back guarantee.

Dollar pricing for the Business and Agency tiers isn't published on the plans page, so treat any figure you see elsewhere as unverified until it appears in your own subscription screen.

## Which one to buy

Running one location, mostly SMS and web chat, under a thousand AI replies a month: pay-per-use on the $97 plan, and skip the flat tiers entirely.

Running voice alongside chat, or sending review requests at volume: Growth at $50 per sub-account, because the bundle covers what you'd otherwise meter.

Taking 450+ calls a month on a premium voice, or 1,600+ on a cheap one: Unlimited at $97 per sub-account.

Reselling to clients: $497 platform plan, AI Employee Unlimited at $97 cost resold at $147, reconciled monthly against the usage dashboard.

Before you order, confirm two things inside the account: the current quoted price for the tier you want, since HighLevel has restructured these tiers more than once and older figures stay indexed, and the fair-use wording attached to whichever unlimited allowance you're relying on.

If your setup needs branching job flows, CRM write-back tools or a white-label agent per client, the native bot's metered pricing isn't the constraint; its configuration ceiling is.

👉 [Start on CloseBot's free plan and connect a HighLevel sub-account](https://app.closebot.com/a?fpr=li87)
