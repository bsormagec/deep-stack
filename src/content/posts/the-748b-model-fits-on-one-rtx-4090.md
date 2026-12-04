---
title: "The 748B Model Fits on One RTX 4090. The Bill Moved to the RAM."
dek: "Axel Labs ran DeepSeek's full 748-billion-parameter model on a single consumer GPU — at its original precision, no re-quantization. The headline is real. The fine print is half a terabyte of server RAM and an engine nobody else can run."
date: 2026-12-04
image: "/images/the-748b-model-fits-on-one-rtx-4090.webp"
---
The interesting thing about this demo is not that a 748-billion-parameter model fits on one RTX 4090. It is that the bill didn't disappear. It moved — from VRAM to host RAM, and from a GPU you can buy to an engine you can't download.

## What actually ran

Axel Labs, a small outfit building a private agent called Axel, published the demo on December 3, 2026. The model is DeepSeek-V4.1-Flash-1017, all 748 billion parameters of it, in the official release: 510.3 GB of FP8 and MXFP4 weights, all 52 files SHA-256 verified, no re-quantization. That last part matters. The usual trick for squeezing a giant model onto consumer hardware is to crush the weights down to 2-bit or 1-bit precision and hope nobody notices the quality drop. Axel didn't. The weights are exactly the ones DeepSeek shipped.

The machine: one active GeForce RTX 4090 with 22.7 of its 24 GB of VRAM in use, and one AMD EPYC 9534 server CPU socket holding 468.1 GiB of resident host memory, zero swap. Three other GPUs were installed in the box and did nothing — 1 MiB each, zero utilization, per the filmed dashboard. The 4090 is the headline. The EPYC socket and its half-terabyte of RAM are the machine.

The filmed run asked the model to draw an animated SVG of a pelican riding a bicycle, with an RTX 4090 strapped to its back. It generated 6,862 tokens in 91.61 seconds: 78.76 tokens per second during decode, 74.91 end to end, with a 4.50-second wait for the first token. Thinking was off. The model stopped naturally at the closing `</svg>` tag.

That sounds like a consumer GPU serving a frontier-class model at interactive speed. It isn't — not quite.

## The number that matters, and the one that doesn't

78.76 tokens per second is a real number, measured on a filmed run, with a receipt and checksums published alongside it. It is also the friendliest number in the post. A long, repetitive SVG generation is the best possible case for speculative decoding, and Axel's founder Joel confirmed in the Hacker News thread that DSpark speculative decoding was enabled and the reported rates count committed tokens delivered to the client.

The same machine, on a separate benchmark of 18 shorter prose and coding requests capped at 256 output tokens each, averaged 42.81 tokens per second. That is the number that looks like actual use: short prompts, short answers, no long repetitive tail for the drafter to predict. It is still respectable for a 748B model on one GPU. It is also nearly half the headline.

Then there is the wait. A second test fed the model a synthetic 128,000-token engineering log and asked it to retrieve three exact values. It got all three right, each under the correct JSON key. But the first token took 196.90 seconds to arrive — over three minutes of silence before the answer started. The whole request took 199.95 seconds. For a retrieval task, the model is fast once it starts talking. Getting it to start is the expensive part, because the first token means reading the context, and the context lives in host RAM, not on the GPU.

None of this makes the demo a fraud. Axel published the receipt, the exact prompt, the raw SVG, and the checksums, and Joel showed up in the thread to volunteer the caveats himself — the RAM, the speculative decoding, the 197-second wait. That is more honesty than most vendor demos manage. But it does make the headline a different claim than it first appears: not "a 748B model runs on a 4090" but "a 748B model runs on a 4090 plus half a terabyte of server RAM, at 43 tokens a second on ordinary prompts, if you can wait three minutes for the first token on long context."

## The bill moved

The Hacker News thread did the arithmetic the headline skipped. Twelve channels of DDR5 ECC registered RAM at current market prices runs around $26,000, by one commenter's estimate; with the CPU, the board, the GPU and storage, the whole machine lands at $30,000 to $35,000. Another commenter priced a 512 GB Mac Studio with an M5 Ultra at $22,290 and asked how it would compare. The point is the same either way: the money that used to go to Nvidia now goes to Samsung and Hynix. The bill didn't shrink. It changed vendors.

This is the second time in a month the same shape has shown up on the front page. On November 8, the llama-modchip project squeezed a 284B DeepSeek onto 64 GB of RAM with no GPU at all — but only by re-quantizing to roughly 2-bit precision, with the quality questions that come with it. Axel is the next data point in that family, and the honest one: full precision, real speed, and a bill that says so plainly. The direction of travel is consistent. The weights are getting cheaper to hold. The memory to hold them in is getting more expensive to buy.

Axel's own next step admits as much. The post ends by saying the team plans to test the same checkpoint on lower-cost DDR4 systems and measure how much of it needs to stay in fast memory — because the question that decides whether this is a product or a demo is what the whole machine costs, not what the GPU costs.

## The part you can't buy

There is a second catch, and it is the one that decides whether any of this is reproducible. The Axel Engine is closed-source. Joel said so directly in the thread: "The engine is closed-source right now since it's part of what we're building at Axel Labs." The recordings, the prompt, the SVG and the receipt are public. The software that moved the weights fast enough to hit those numbers is not.

That matters because the engine is doing the actual work here. The 4090 holds about 3 percent of the model. The rest streams in from host RAM over a PCIe link, and the only reason the stream keeps up is the engine's scheduling — what to preload, what to speculate, what to keep hot. A commenter running a quantized DeepSeek on a 5090 with 64 GB of RAM reported 65 to 85 tokens a second on a different setup; another got 40 on a single 7900XTX with scrap Tesla cards. The hardware recipes vary. The software is the moat, and in this case the moat is private.

So the demo proves something real and something limited at the same time. It proves a full-precision 748B model can be served interactively from one machine with a consumer GPU in it. It does not prove you can do it, because the machine costs as much as a car and the engine isn't yours. The open-weight model is the part that's free. The thing that makes it run is the part that isn't.

## For builders, the takeaway is practical

If you are pricing a local deployment, price the whole machine, not the GPU. The 4090 is about $3,000 of a $30,000-plus box, and the RAM is the line item that moves with the memory market — the same market that just put DRAM prices in front of a federal judge in a price-fixing case. A demo that runs on one GPU and half a terabyte of server RAM is a server with a consumer GPU in it, not a desktop that happens to run a giant model.

And if you are evaluating an engine, ask what you can reproduce. A filmed run with a receipt is good evidence that the vendor's machine did what they said. It is not evidence that yours will. The numbers that travel are the ones with open code behind them. Axel's next test — the same checkpoint on cheaper DDR4 — is the one worth watching, because it asks the question the headline dodges: how little can the machine cost before the trick stops working?

The pelican, for the record, looks great. It rides the bicycle, the 4090 strapped to its back, fans spinning, at 78.76 tokens a second. The interesting thing is not the pelican. It is the half-terabyte of RAM underneath it, and the engine you can't download that keeps it fed.

Source: [Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090)