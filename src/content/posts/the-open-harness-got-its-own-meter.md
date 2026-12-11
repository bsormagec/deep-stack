---
title: "The Open Harness Got Its Own Meter"
dek: "Earendil's Pi stays open. Radius, its new paid inference layer, is where the bill now lives — memberships, pooled demand, and a 20 percent bonus for buying through the house."
date: 2026-12-11
image: "/images/the-open-harness-got-its-own-meter.webp"
---
The interesting thing about Radius is not that an open-source agent harness found a way to charge money. It is where Earendil decided to put the meter.

Pi, Earendil's agent harness, is built on a promise the company repeats in its Radius announcement: users are free to choose and shape their inference providers, their models, their tools, their context and their extensions. That freedom is the product. Radius, which Earendil moved out of alpha today alongside new memberships, does not take it away. It sits next to it, as an optional paid layer, and sells the one thing the open harness cannot give away: inference itself.

That sounds like a contradiction. It isn't. It is a business model with the seam left visible.

## What Radius actually sells

Radius Inference is the first product. Select Radius as your provider inside Pi and you get a curated list of language, image and decision models, served by providers Earendil says it handpicked, with OpenRouter as the inference partner underneath. The announcement is explicit that Radius is powered with OpenRouter's help, so this is not Earendil running its own GPUs and undercutting the market on hardware. It is a routing and packaging layer with a Pi-native interface.

The Pi-native part is the real feature. Because Radius speaks Pi's own format, users can create virtual models, routing rules, analytics and budgets from inside Pi. A team can give everyone a model called "default" and swap what runs behind it — Earendil's example names Opus 5.5, Gemini 4 Neon or GPT 5.6 Sol — without anyone touching their setup. Rewrite rules can trim a conversation before the model reads it; Earendil's example is a git diff returning thousands of lines the model does not need, cut down so it reads less and you pay for less. Budgets cap what a person, a group or a service account can spend. Earendil's own internal triage agent, Triagent, runs on a daily budget so that a flood of GitHub issues stops the spend instead of running it up.

None of that is a model. All of it is control over the bill. That is the point Earendil itself makes: Pi is known for being cost-efficient, and the stated goal is to keep driving down cost per successful task. Not cost per token. Cost per task that actually finishes.

## The membership math

The pricing is where the meter shows. Radius memberships run from $15 to $195 per month, per Earendil's announcement and its documentation. Each tier buys the same amount of membership credit as its price, plus $1 of free credit for every $5 spent. Light is $15 for $15 of credit plus $3 free, $18 total. Pro is $35 plus $7 free. Heavy is $95 plus $19 free. Max is $195 plus $39 free. The free credit only becomes available after the paid credit is used, unused credit does not carry over to the next month, and Earendil says the amount and terms may change.

Do the arithmetic and the bonus is 20 percent more usage for the same money — if you use all of it, every month, before it resets. That last condition is doing quiet work. A membership is a bet on your own consumption. Use the full $18 on the Light tier and your effective discount is real. Use $12 and let the rest expire, and you paid $15 for $12 of inference. The labs' own subscriptions work the same way, and Earendil acknowledges that many users get great mileage from those; it shipped a Google AI Ultra integration into Pi just yesterday, by its own account. Radius is pitched as a different kind of subscription: maximum choice across frontier and open models, with, in Earendil's words, material effective savings.

Pay-as-you-go is the other door, and it is priced differently. PAYG credit pays list price for every model in the catalog, but each purchase carries a processing fee of 4.5 percent plus $0.30, per the Radius documentation — a $50 credit purchase costs $52.68. In return, an organization gets $100 of free credit for every $1,000 of purchased credit it actually uses, capped at $1,000 of free credit in any 30 days, with purchased credit taking up to 30 days to count. So PAYG's bonus is 10 percent, half the membership rate, and you pay a processing fee on the way in that memberships do not carry. The structure is not subtle: the house prefers you subscribed.

## What the catalog prices say

Earendil publishes per-million-token prices in its model catalog, which makes Radius unusually checkable. A few examples from that catalog: Claude Opus 5.5 at $4 input and $20 output per million tokens, Claude Sonnet 5.5 at $2 and $10, GPT 6.2 Sol at $2 and $10, Gemini 4 Neon at $3 and $15. On the open-weight side, DeepSeek V4.1 Flash is $0.15 input and $0.60 output, GLM-5.3 Flash is $0.15 and $0.50, and Kimi K3.1 Pro is $2 and $10. Cache reads are priced separately and much cheaper — $0.20 per million for Opus 5.5, $0.003 for DeepSeek V4.1 Flash, per the same catalog.

Whether those list prices beat going direct to each lab, or to OpenRouter itself, is not something the announcement establishes, and I could not verify a per-token saving against direct providers from the published material. Earendil's claim is about pooling: by aggregating Pi users' demand across products, it says it can get better prices and pass the savings on. That is a plausible mechanism and an unproven number. What is proven, because it is printed, is the bonus structure and the fee structure. The discount you can verify is the one for buying through Radius, on Radius's terms, expiring on Radius's schedule.

Tier gating is the other quiet term. Light includes open-weight models plus Claude Sonnet 5.5 and GPT 6.2 Sol, per the membership documentation. Opus 5.5 and Gemini 4 Neon arrive at Pro, $35. GPT 6.2 Astra and Claude Fable 5.2 are Max-only, at $195. So the cheapest door into Radius does not include the most expensive models, and the full catalog costs thirteen times the entry tier. Choice is the pitch; the tiers decide how much choice you bought.

There is also a free model, Flint, which the catalog says trains on your data and is free for a limited time. That trade is at least labeled in plain language, which is more than most free tiers manage.

## The catch, and why it might still be worth it

The Hacker News discussion, where the announcement sat near the top of the front page today, focused on the obvious tension: an open harness now has a house provider, and house providers have a way of becoming defaults. That concern is fair. Defaults are where freedom goes to be theoretical. If Radius becomes the path of least resistance inside Pi, then Earendil's routing choices, its curated list and its tier gates become the effective choice architecture, whatever the license says.

But the counterpoint is in the announcement too, and it is structural. Some extensions, like codemode and MCP, Earendil says belong inside open-source Pi. Others — inference, artifact storage, remote device management — cost money to run, so they are sold through Radius. That is an honest split. Inference is not free to provide, and a harness that pretends otherwise is subsidized by someone whose interests will eventually show up in the defaults anyway.

For builders, the takeaway is practical: price Radius on the control layer, not on the token discount. Virtual models, routing rules, context trimming and hard budgets are worth money if they cut cost per successful task, which is the metric Earendil says it optimizes. The 20 percent membership bonus is worth money only if your usage reliably clears the tier every month; otherwise the expiring credit eats it. And keep one provider configured outside Radius, because the freedom Pi promises is only real while leaving is easy.

The open harness did not close. It just admitted which part was never free.

Source: [Radius](https://earendil.com/posts/radius/)
