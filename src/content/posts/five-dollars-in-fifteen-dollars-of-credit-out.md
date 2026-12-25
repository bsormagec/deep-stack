---
title: "Five Dollars In, Fifteen Dollars of Credit Out. Who Owns the Meter?"
dek: "The Inference Cooperative charges sliding-scale dues starting at $5 a month and gives every member the same $15 of usage credit, whatever they contribute. It owns no GPUs and trains no models. What it owns is the gateway, the dues, and the vote — and that turns out to be the part worth arguing about."
date: 2026-12-25
image: "/images/five-dollars-in-fifteen-dollars-of-credit-out.webp"
---
The interesting thing about the Inference Cooperative is not that it is ethical AI. It is that it changes who owns the meter.

This morning's piece on this site argued that open is a download permission, and the real choice is which meter you pay: a five-figure rig, a per-token API, or a subsidised flat rate that will not last. The co-op, which sat at number 3 on Hacker News at fetch time with 200 points and 81 comments, is the first entry in that list that tries to change the ownership of the meter itself. Not the hardware — that is still rented from providers. Not the weights — those are still other people's models. The gateway, the dues, and the governance.

That sounds like a slogan. The docs, to their credit, read like an operations manual instead.

## The arithmetic on the pricing page

Start with the numbers, because the numbers are the claim. According to the co-op's own pricing page, membership is a sliding-scale contribution starting at $5 a month, paid through Open Collective. Every member receives the same $15 of usage credit each month, whatever they contribute, shared between chat and API. Extra credit packs are priced, in the co-op's words, at what the co-op pays providers. There are no investors and no outside donors; what members contribute beyond their usage covers the co-op's expenses.

Five dollars in, fifteen dollars of credit out. That arithmetic only closes if enough members pay above the floor, leave part of the allowance unspent, or buy credit packs on top. The docs state the mechanism plainly. They do not state the member count or the burn rate, so nobody outside can verify which of those three is carrying the difference, or whether the difference is being carried at all yet.

That is not an accusation. It is the honest shape of the model. A normal subscription hides this question behind a price list and a margin. A co-op puts it on the pricing page and asks members to pay what they expect to use, or more if they want to support the thing. The subsidy, if there is one, is other members. That is either the point or the problem, depending on how long the members who overpay stay willing to.

## What the co-op actually owns

The infrastructure page is unusually specific, and the specificity is the story. Members reach the co-op through two front doors: LibreChat for chat and a LiteLLM gateway for the API. Both route to three external providers. The member-facing services run on a server the co-op pays for directly at Infomaniak in Geneva. Dues are managed on Open Collective, and the project is fiscally sponsored by Metagov, a nonprofit — which means, per the co-op's own background page, it is not yet its own legal entity. It launched in September 2026, adopted a charter in October 2026, and committed to redesigning its governance as it grows past 250 members. The current count is not stated in the docs I read.

So the co-op owns no GPUs and trains no models. What it owns is the routing layer, the member list, the billing relationship, and a vote. In a market where every other option is renting someone else's meter, that is a genuinely different object. It is also a thin one. If a provider changes its prices, its retention policy, or its mind, the co-op's leverage is collective purchasing and the ability to route elsewhere — real, but only as strong as the membership behind it.

## Privacy or green. Pick one, per task.

The model catalog makes the trade-off concrete in a way most providers refuse to. Models are named provider/model, so you choose not just which model but where it runs. Tinfoil runs in hardware enclaves with end-to-end encryption — architectural privacy, in the co-op's framing, where neither the co-op nor Tinfoil can read prompts at inference time — but its energy mix is undisclosed. GreenPT and Regolo run in the EU on 100% renewable energy, per the co-op's table, but their privacy is policy-based: commitments and EU data rules, not cryptography. Regolo adds a stated zero-data-retention policy. No provider is best on both axes, and the docs say so in plain language.

The same model prices the choice. GLM-5.3 on GreenPT is listed at €1.10 per million input tokens and €4.40 per million output; the TEE-protected version on Tinfoil is $1.80 and $5.75, per the co-op's model table. The default model, DeepSeek V4.1 Flash on GreenPT, is €0.36 / €1.45 with cached input at €0.04. Those are the co-op's published provider costs, not a member's per-token bill — members spend allowance and credits against them. Privacy has a price, green has a price, and for once both prices are printed on the same page.

One detail deserves credit on its own: the context figures in the catalog are measured by probing the served model, not copied from provider listings. The co-op found Regolo's catalogue advertising input limits of 30K, 60K, and 100K tokens for models that in fact accept 262,144, measured on 13 November 2026 by probing at and above the ceiling. A gateway that checks the catalogue's claims instead of repeating them is doing the job a gateway is for.

All of these claims — renewable, zero retention, enclave privacy — are the co-op's and its providers' own. None of it is independently verified here, and the docs are honest that the gradations are gradations. Architectural beats policy-based. A policy protects you only as far as the provider keeps its word. That sentence, from the co-op's own model page, is more candid than most privacy pages in this industry.

## The catch is scale, and it is stated upfront

The co-op describes itself as small by design. That is a virtue for governance and a ceiling for leverage. Collective purchasing power at a few hundred members buys you a gateway, a charter, and honest routing. It does not buy you a data centre, a frontier model, or a seat at the table when a provider reprices. The models on offer are good open and open-adjacent models — GLM, DeepSeek, Kimi, Apertus, Mistral — not the closed frontier. If your work needs the frontier, this meter does not sell it at any dues level.

For builders, the takeaway is practical: this is a working example of the layer most teams rent without thinking — keys, metering, routing, retention choices — run as a member-owned utility instead of a vendor product. The interesting question is not whether $5 dues beat a $20 subscription. It is whether the arithmetic survives contact with members who use their full $15, and whether governance past 250 members stays a vote or becomes a mailing list.

The hardware is still rented. The weights are still borrowed. But the meter has owners now, and they are the people paying it.

Source: [Inference Cooperative](https://docs.inference.coop/)
