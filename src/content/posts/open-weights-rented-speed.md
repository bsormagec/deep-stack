---
title: "Open Weights, Rented Speed"
dek: "Amazon just gave away a frontier model and kept the part that makes it fast. The weights are yours. The speed is still rented by the token."
date: 2026-12-01
image: "/images/open-weights-rented-speed.webp"
---

The interesting thing about Amazon Ergo is not that Amazon built a frontier model. Amazon has been building models quietly for years, and the market barely noticed. The interesting thing is who is giving the weights away, and what they kept for themselves.

Ergo is a 1.1-trillion-parameter mixture-of-experts model that activates 55 billion parameters per token, built by Amazon Frontier Model Research and released today, December 1, 2026, as a fully open-weights model. You can run it, fine-tune it, modify it, and build it into commercial products under Amazon's own Ergo Open-Weights License, free of charge. On Amazon Bedrock it costs $1 per million input tokens and $3 per million output tokens, and it runs at over 400 output tokens per second on AWS Trainium3. A Turbo mode running on Trainium3SR — Trainium3 paired with a specialized SRAM chip that takes over token generation — reaches 2,200 output tokens per second, nearly five times the standard speed.

That is the pitch. The pitch is the bill.

## The meter is the product

On Amazon's own numbers, Ergo averages 14.3 minutes and $1.41 per task on AI SWE, the agentic coding benchmark the company reports. That is 50 percent faster than Kimi K3.1 Pro, at about 10 percent lower cost. Amazon says Ergo ranks first among US open-weights models on all seven coding benchmarks it reports, and first or second among all open-weights models it compared against. On a held-out set of real tasks drawn from across Amazon's businesses — retail to chip design, data kept out of training — Ergo outperforms every open-weights model tested, and also the previous generation of proprietary models, GPT-5.5 and Opus 4.8.

For builders, the takeaway is practical: if those numbers hold up outside Amazon's lab, the cheapest way to run a serious coding agent just got cheaper, and the model doing the work is one you can inspect and fine-tune instead of renting blind. That is a real change. The last year of open-weights releases has been a parade of models that were open in name and expensive in practice — weights you could download, then pay someone else a fortune to serve. Ergo attacks the serving cost directly, and it does so with hardware Amazon owns: the speed comes from co-designing the model, the Trainium3 chip, and the serving software together.

Amazon's efficiency claim is the boldest number in the announcement, and the one to read most carefully. The company says Ergo's base model is 19.6 times as efficient as Kimi K2 Base on code and 5.9 times on documents, where efficiency means the compute needed to reach a fixed loss. Those figures come from Amazon's own held-out datasets, which are not public and were deduplicated against Ergo's training data by Amazon itself. The loss numbers underneath — 0.1559 nats per byte on code against Kimi K3.1 Pro's 0.1564 — are close enough that the 19.6x headline is doing a lot of work for a 0.0005 gap. A benchmark you cannot reproduce is a claim, not a measurement. The public coding benchmarks are checkable, and independent evaluators will run them within days. The efficiency ratio is not.

## Open does not mean yours to run

Here is the catch, and it is the whole story. The weights are open. The model is 1.1 trillion parameters.

Nobody is running that on a laptop. The Hacker News discussion grasped this immediately: one commenter joked about running it locally in 2028 on a 128GB PC, another asked when it would land in OpenCode, a third called it a strong signal for open models while noting the benchmarks beat GLM 5.3 nearly everywhere. The enthusiasm is real, and so is the gap between the announcement and a home server. The Hugging Face collection lists the 1.1T model in three variants — standard, bf16, and mxfp8 — plus a separate 3-billion-parameter embedding model that is not the chat model at all. There is no small Ergo to experiment with locally. Open weights at this scale mean control for the people who already have the hardware: fine-tune it on your data, self-host it in your own data centre, audit what it does. That control is genuine, and for an enterprise it is worth more than a download link. But the speed Amazon advertises — 400 tokens a second, 2,200 in Turbo — is a Bedrock number, measured on Trainium3 silicon you rent from Amazon. Take the weights home and the speed stays behind.

That sounds like a contradiction. It isn't. It is the business model, stated plainly for once. Amazon is the landlord of cheap compute, and it just put a frontier tenant in the building for free. The rent is the inference bill, and the bill is low enough to be interesting: a dollar per million input tokens undercuts most models with similar capabilities, and the zero-data-retention promise on Bedrock — prompts and outputs never stored, never used for training, running on Nitro with zero operator access — answers the objection that has kept regulated companies away from hosted models. The open weights are the reason to trust the tenant. The meter is still Amazon's.

Turbo mode sharpens the point. The 2,200 tokens per second figure is the fastest inference number attached to a frontier-class model this year, and one commenter immediately compared it to Cerebras and Etched — the dedicated-inference-chip companies whose whole pitch is speed. But Turbo is in limited preview, and its pricing will be announced later. A speed without a price is a demo. Until Amazon publishes what Turbo costs per token, the only number builders can budget on is the standard $1 and $3.

## What to watch

There are three things to verify before this becomes the default coding-agent model rather than the announcement of the week. First, independent benchmarks: Amazon's own tables put Ergo first among US open-weights models, but the company chose the tables. Second, the license: it is Amazon's own open-weights license, not Apache or MIT, with an acceptable use policy attached — read it before building a product on top. Third, the serving story outside Bedrock: the weights are open, but the co-designed speed is not portable, so the real test is what third parties can squeeze out of the model on other hardware.

Amazon built the infrastructure behind Ergo from scratch in 11 months, with 96 percent goodput through pretraining and, by its own account, no loss spikes from start to finish. That is an engineering achievement whatever the benchmarks say. A model trained that cleanly, at that scale, by a company that owns the silicon it runs on, is not a press release. It is a price cut with a research paper attached.

The weights are open. The meter is rented. Both of those things can be true, and the interesting question is which one builders end up paying for.

Source: [Introducing Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo)
