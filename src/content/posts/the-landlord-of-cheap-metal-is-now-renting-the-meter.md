---
title: "The Landlord of Cheap Metal Is Now Renting the Meter"
dek: "Hetzner — the name builders associate with cheap dedicated servers — now sells inference by the token. The API is ordinary. The seller is the story."
date: 2026-12-01
image: "/images/the-landlord-of-cheap-metal-is-now-renting-the-meter.webp"
---

The interesting thing about Hetzner's inference API is not that it exists. Another OpenAI-compatible endpoint is, by now, the least interesting announcement in AI. The interesting thing is who is selling it: the landlord of cheap metal is now renting the meter itself, and the pitch is not the model. It is the bill.

Hetzner announced the API on its site this week, and the Hacker News thread — 439 points and 146 comments at the midday check, item 50712416, posted by PaoloBarbolini on December 1 — reads less like a product launch and more like a relief valve. European builders have been waiting for exactly this: inference hosted in Europe, by a company they already trust with their servers, with no data leaving the continent.

## What it actually is

The offer is deliberately small. Four models: GLM 5.3 Flash for chat, code and vision — the only one of the four that processes images — GLM 5.3 for chat and code, Kolibri 1 for chat and code in German and English, and BGE M3 for embeddings, which is free. That is the whole catalogue. No frontier model, no DeepSeek, no Qwen. GLM 5.3 is not even the newest in its own family; GLM 5.4 shipped weeks ago and is the one getting benchmarked. Hetzner is not competing on the model. It is competing on everything around it.

Migration is three steps, and Hetzner says so on the tin: change the base URL to `https://inference.hetzner.com/v1`, add a token created in the Hetzner Console, run your app. The API speaks `/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`, and even Anthropic's `/v1/messages`, so the OpenAI SDK, OpenCode, Open WebUI and n8n keep working. Two endpoints are missing — `/v1/completions` and `/v1/batches` — which matters only if your pipeline depends on them, but it is worth knowing before you migrate rather than after.

The rest of the pitch is the part builders should actually read. Zero data retention: Hetzner says it stores neither chat histories nor generated output, and none of it is used for training. The models run in Hetzner's own data centres in Europe, GDPR-compliant and ISO 27001-certified. Prompt caching charges a lower rate for cached input tokens. And every token carries its own spending cap — €10 by default, excluding VAT — with the API returning HTTP 429 when a token hits it. You can set a €1 cap for testing. Each token is limited to 100 requests per minute per model, adjustable upward in the Console.

## The bill has a ceiling you control

That cap is the most interesting line in the whole offer, and it is not close. Every other inference provider in this series has sold the same fantasy: usage-based pricing, pay only for what you use, the meter running quietly in the background while your agent works. The bill arrives later, and later is when you discover what your agent actually did. Hetzner inverts the arrangement. The default is a ceiling, not an open tab. A runaway agent does not produce a runaway bill; it produces a 429 and stops.

That sounds like a small product detail. It isn't. It is a different theory of who the customer is. The providers that sell frontier models sell capability first and treat the bill as your problem. Hetzner sells the bill first and treats capability as good enough. For a side project, a RAG pipeline, a coding agent running overnight, good enough plus a hard ceiling is the better deal — and the ceiling is the feature that makes the rest of the offer safe to try.

The Hacker News discussion understood this immediately. The top thread is not about GLM 5.3's benchmark scores. It is about jurisdiction. Commenters point out that American hyperscalers' EU regions do not settle the question, because the US CLOUD Act reaches the parent company whatever the data centre's postcode says. Hetzner is German, its metal is in Europe, and there is no American parent to subpoena. Whether you think that threat is real or theoretical, the compliance department that signs off on your stack does not have to think about it at all — and that, for a European company, is worth paying for. One commenter put the pricing logic plainly: companies that need EU hosting will happily pay extra for a brand they trust over a startup they have never heard of.

## The catch, stated plainly

The offer is narrow, and the narrowness is the price of the pitch. Four models is a short menu, and it is GLM-heavy. If the model you want is DeepSeek V4.1 Flash — the one several commenters named as the only open-weight model they care about — it is not here. If you want to bring your own weights, you cannot: there is no bring-your-own-model option, and Hetzner's own commenters note the reason, which is structural. Shared inference hardware only works when everyone runs the same few models; dedicated weights mean dedicated hardware, and dedicated hardware costs dedicated-server money. That is a different product, and Hetzner already sells it as servers.

The transparency claim deserves a look too. Hetzner advertises "transparent prices," but the per-million-token prices did not render on the product page in the copy fetched for this article — the price fields came through empty. That may be a rendering quirk, and the FAQ says initial tests usually cost only a few cents, but a price you cannot see is not a transparent price. Quote no figures from this article; they are not in it, because they were not verifiable. Check the live page before you budget.

Two more caveats, both from Hetzner's own documentation. Prompt caching stores parts of your prompts in RAM — briefly, automatically discarded, unretrievable, but stored. Zero retention has an asterisk, and the asterisk is honest, but it is still an asterisk. And the reliability record is mixed: the same thread that praises Hetzner's credibility carries users reporting more downtime than elsewhere, with short maintenance notices. A 429 at your spending cap is a feature. A 429 because the service is down is not.

None of this makes the offer bad. It makes it specific. This is an API for builders who know which model they want, who want it hosted in Europe, and who would rather have a ceiling on the bill than a frontier model on the invoice. It is not an API for anyone chasing the newest weights, and Hetzner is not pretending otherwise. The product started, by Hetzner's own account, as a free prototype experiment run with customers — and the shape of it shows: a small catalogue, a hard cap, no lock-in, and a migration path that takes an afternoon.

## For builders, the takeaway is practical

If you run agents against an inference API, copy the cap before you copy anything else. A per-token spending limit with a 429 at the boundary is the cheapest insurance in this business, and most providers make you build it yourself, in your own code, after the first surprise bill teaches you the lesson. Hetzner ships it as the default. Set a €1 token for every experiment, a €10 token for every service, and let the API say no on your behalf. The model you rent matters less than the bill you cannot exceed.

The landlord used to sell you the server and let you worry about what ran on it. Now it sells you the meter, with the ceiling included. That is not a better model. It is a better bill. And for most of the work builders actually do, the bill was always the product.

Source: [Hetzner Inference API](https://www.hetzner.com/ai/inference-api/)
