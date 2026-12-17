---
title: "Ninety-Five Billion Parameters, Seven Billion Awake"
dek: "Mistral's new Nano is a 95B model that wakes only 7B parameters per token. The interesting bill is not the size on the label. It is how little of it has to be awake to do the work."
date: 2026-12-17
image: "/images/ninety-five-billion-parameters-seven-billion-awake.webp"
---

The interesting thing about Mistral 5 is not that Europe shipped another open model. It is the ratio.

Mistral announced the preview on December 17: two open-weight models, Nano and Flash, developed with NVIDIA and the Nemotron Coalition and post-trained by Mistral. In Mistral's own numbers, Nano is 95 billion parameters with 7 billion active per token. Flash is 422 billion with 24 billion active. Both are mixture-of-experts designs, which means the full weight file is large and the part doing arithmetic on any given token is not.

That distinction used to be a footnote. It is now the product.

## The denominator changed

For years the headline number was total parameters, because total parameters were what you paid for in memory. A trillion-parameter model needed a rack. Mistral's pitch, in its announcement, is that the current general-intelligence leaders sit above one trillion parameters, while Nano delivers what it calls frontier-class intelligence at about one tenth that size, and Flash matches the latest DeepSeek, GLM, and Qwen models at a significantly smaller size.

Read that carefully. "Smaller" here does not mean small. A 422B weight file is still a serious object to store, move, and serve. What shrank is the active slice: 24B awake out of 422B stored for Flash, 7B awake out of 95B for Nano. Inference cost follows the awake part more than the stored part. Memory cost follows the stored part. Mistral is betting builders care more about the first bill than the second, and for anyone serving tokens all day, that bet is usually right.

The score Mistral leads with is 40.4 for Flash on the Artificial Analysis Intelligence Index, a composite spanning knowledge work, coding, science, and general intelligence, where Mistral says Flash and Nano take two of the top five spots among open-weight models. That is Mistral quoting Artificial Analysis, not an independent verdict delivered here, and these are preview releases. Mistral says so itself: more improvement coming soon.

Preview is doing real work in that sentence.

## One GPU is a claim about a class of machine

Nano, Mistral says, runs on a single NVIDIA Hopper GPU. That is the sentence builders will repeat, and it deserves translation. A Hopper GPU is datacenter hardware, not the card in a gaming PC. "Single GPU" is a genuine threshold — it moves a model from cluster scheduling to one box you can own, rent, or put in a VPC — but it is not the same threshold as "runs on your laptop."

The Hacker News discussion, 447 points and 167 comments when the front page was fetched, immediately pushed the claim down-market: commenters argued a quantized Nano should fit comfortably on DGX Spark or Strix Halo-class hardware with room for context, the same 64GB-plus home machines that have become the local-inference sweet spot. That is commenter arithmetic, not a Mistral promise, and quantization costs some intelligence. But it points at the real question. If a 95B-A7B model holds most of its quality at five or six bits, the hardware bill for near-frontier open intelligence stops being a cluster and starts being a desk.

That sounds like local AI won. It hasn't, yet. It means the frontier of what fits keeps moving toward the desk, one active-parameter ratio at a time.

## The price list is the argument

Mistral priced the preview plainly. Flash is $0.21 per million input tokens, $0.025 cached, and $0.60 per million output. Nano is exactly half: $0.105 input, $0.0125 cached, $0.30 output. Those are Mistral's published API prices at announcement.

Half price for the smaller model is not a law of nature. It is a signal about where Mistral thinks the volume is. Nano is not positioned as the cheap, dumb sibling. It is positioned as the efficiency flagship — in Mistral's words, more intelligence per dollar than any open model today. That is a vendor claim, unverified here. But the structure of the claim matters more than its superlative: the selling point is no longer raw capability. It is capability divided by dollars, with the division printed on the pricing page.

For builders, the takeaway is practical: evaluate these models on cost per completed task, not on the index score alone. A model that is five points weaker and half the price wins every workload where the weaker answer is still correct. Most production workloads are exactly that.

## The cyber angle is the sovereignty angle

The strangest part of the announcement is also the most revealing. Mistral leads hard on cyber defense: Nano, it says, ties for the highest score among open models on the defensive tasks in the Artificial Analysis Cyber Index, matching a model 28 times its size, while preliminary refusal rates for malicious cyber requests run from 97.7% to 100% across several benchmarks, at or above Kimi K3.1 Pro and DeepSeek V4.1 Flash 1214 by Mistral's account.

Strip the benchmark framing and the argument is about custody. The most capable cyber models, Mistral notes, sit behind hosted APIs that can change pricing, restrict access, or suspend service. An open-weight defender running on your own infrastructure cannot be taken away. That is not a benchmark claim. It is a property-rights claim, and it is the same argument that runs through every open-weight fight this year, from registration desks to permission slips.

The catch is in the license and the guardrails. Both models ship under the Mistral Ecosystem Open-Weight 5 license, a modified MIT that Mistral summarizes as free to use unless you are making a lot of money from them, with model hosters and big companies as the examples. On Mistral's own API they run behind its moderation guardrail, and vetted Know Your Customer partners can access versions where dual-use safeguards are removed for legitimate work. Open weights, conditional freedom. The weights you download are yours to run; the terms around commercial scale and the hosted version still have a gatekeeper.

## What to watch

Three things decide whether Mistral 5 matters beyond launch day. First, independent numbers: the index scores are Mistral citing Artificial Analysis, the cyber claims are preliminary, and external red teaming is, by Mistral's own account, still ongoing with more safety results due in early January. Second, engine support: a model nobody's serving stack runs well is a weight file, not a tool, and the Hacker News thread was already asking which local engines pick Nano up. Third, the preview label: if the final checkpoints move the scores, today's ratios are a draft.

None of that diminishes the direction. The open frontier is no longer a contest to build the biggest model. It is a contest to wake the fewest parameters per correct answer, price the result in cents, and hand you the weights so the meter is yours to run.

Ninety-five billion stored. Seven billion awake. That ratio is the product.

Source: [Mistral 5. Nano and Flash](https://mistral.ai/news/mistral-5/)
