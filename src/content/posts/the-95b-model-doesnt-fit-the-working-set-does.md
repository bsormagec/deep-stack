---
title: "The 95B Model Doesn't Fit on a 3090. The Working Set Does."
dek: "A 49.7 GiB mixture-of-experts model decoding at 108 tokens a second on a 24 GB card is not a memory miracle. It is a caching result — and the bill moved to your RAM and your PCIe bus."
date: 2026-12-19
image: "/images/the-95b-model-doesnt-fit-the-working-set-does.webp"
---
The interesting thing about running a 95-billion-parameter model on an RTX 3090 is not that it fits. It doesn't. The interesting thing is that it doesn't have to.

That distinction is the whole local-inference story of the last year, compressed into one Show HN post. The project is chonk.cpp, a set of CUDA extensions for llama.cpp by the developer V3sr, built for sparse mixture-of-experts models whose weights exceed GPU memory. On an RTX 3090 with 24 GB of VRAM, the project reports decoding the 95B-total, 7B-active Nano weights — 49.7 GiB on disk in the repository's Q8_0-MXFP4 build — at 108.2 tokens per second on diverse 4,096-token prose prompts, and 119.3 tokens per second on warm short-code prompts. Those are the project's own measurements, published in its README with receipts linked per run.

A dense 95B model would need every weight, every token. A sparse MoE model needs only the experts the router picks. So the question stops being "how much VRAM do you own" and becomes "how often is the expert you need already there."

## The cache is the product

chonk.cpp's mechanism, as the README describes it, has three moving parts. It caches frequently used experts in VRAM. It overlaps PCIe expert transfers with computation, so fetching the next expert happens while the current one is still working — router-ahead prefetch, in the project's words, overlapped with mixer and shared-FFN computation. And it uses speculative decoding (MTP-2, a draft model proposing tokens the main model verifies) with a compact 24 MiB recurrent-state rollback, per the implementation notes.

None of that is magic. It is the oldest trick in computing — a cache hierarchy — applied to the one resource local inference actually runs out of. VRAM is L1. System RAM is L2. The PCIe bus is the penalty for guessing wrong.

The controlled numbers are what make this more than a demo. On the same Windows 11 machine, with the same weights, three-run medians from the project's release matrix: stock llama.cpp decoded at 37.2 tokens per second at 4K context; chonk.cpp v1.1 decoded at 91.3. At 32K context, stock managed 35.1; chonk.cpp managed 79.3. That is a 2.45x and 2.26x decode speedup respectively, measured against the baseline everyone actually uses, on hardware a lot of builders already own.

Prefill tells the same story louder. At 32K, the project's matrix puts stock llama.cpp prefill at 852.2 tokens per second and chonk.cpp v1.1 at 1,625.4 — and the author noted on Hacker News that v1.1 took 32K prefill from 412.51 to 1,625.37 tokens per second against its own previous version. Anyone who has waited for a long prompt to ingest on an offloaded model knows prefill, not decode, is where the experience dies. A fresh 4K prefill still takes about 7 seconds, by the author's own Hacker News comment. Faster is not instant.

## Capacity beats generation, until it doesn't

The scaling table in the README is the most honest part of the post, because it shows where the trick stops working. Diverse-4K decode, all on the same 95B weights, all project-measured: an RTX 3060 with 12 GB manages 18.3 tokens per second. A 16 GB RTX A4000 manages 54.4. The 24 GB RTX 3090 manages 108.2. The 24 GB RTX 4090 — a generation newer, far more compute — manages 112.2. A 32 GB RTX 5090 manages 122.0. A 48 GB RTX A6000 manages 132.1.

Read that again. Going from a 3090 to a 4090 buys you almost nothing here, because the bottleneck is not arithmetic. It is how much of the working set stays resident. VRAM capacity is the spec that matters; the GPU's generation is nearly decoration — until the model fits entirely, at which point the project's 96 GB RTX PRO 6000 result jumps to 266.3 tokens per second on warm short code. Residency is still king. Caching is how you fake it.

The concurrent-serving numbers make the mechanism visible. On one 3090, the project reports aggregate throughput rising from 51.7 tokens per second for a single request to 209.1 for eight concurrent requests, while PCIe traffic falls from 161.5 MiB per token to 47.8 MiB per token and the cache hit rate climbs from 80.4% to 87.8%. Batching amortizes the expert fetches: eight requests share the same trip across the bus. That is a serving result, not a chat result, but it proves the bottleneck is transfer, not compute.

## The bill moved, it did not disappear

Here is the catch, and the author states it plainly on Hacker News: give it a shot if you have 64 GB of RAM. The native MXFP4 experts take 44.6 GiB of pinned system RAM, per the author's comment, and the README's hardware table recommends 64 GB or more of host RAM for every tier from 12 GB to 48 GB of VRAM. At 32 GB of system RAM, you would need smaller expert quants.

So the honest spec sheet for "95B on a 3090" is: a 24 GB card, 64 GB of system RAM, a 49.7 GiB weight file plus a 1.80 GiB draft model, and a workload whose expert locality cooperates. The author got 93 tokens per second cold on Python and 108 after a repeated passage, by their Hacker News comment — cold versus warm is not a footnote, it is the difference between the cache knowing your workload and not. Diverse prompts are the hard case, which is why the 108.2 diverse-prose number matters more than the 121.2 repeated-prose number in the same table.

There is a second catch, and it is the encouraging kind. On a 16 GB RTX A4000 with Qwen4-35B-A3B, the project's own A/B receipt shows stock llama.cpp with its newer `--moe-cache-fit` option decoding at 125.4 tokens per second warm, against chonk.cpp's 131.9 — a 5.2% edge, with exact token parity on 6 of 6 checks. Upstream is absorbing the idea. The fork's moat is measured in months, and the project publishes the number that says so. After a week in which benchmark audits found graders rejecting correct answers over unstated keywords, a README that ships receipts and prints the comparison that shrinks its own claim is doing something rarer than going fast.

Quality claims deserve the same discount as always. The project reports 89.1% on LiveCodeBench v6 and 82.3% on GPQA Diamond, run on a PRO 6000 — its own harness, its own numbers, no independent re-run yet. The fidelity numbers are more useful: against a BF16-MXFP4 reference, the Q8_0 build's WikiText-2 perplexity moves from 5.736 to 5.746, a 0.17% shift, with 98.1% same top-1 tokens, per the project's dual-KLD receipt. The quantization is not eating the model. That, at least, is checkable.

## For builders, the takeaway is practical

If you are speccing a local-inference machine in December 2026, the order of purchases has inverted. System RAM capacity and VRAM capacity come first; GPU generation comes second. A used 3090 with 64 GB of RAM behind it now runs a class of model that, on paper, belongs on a datacenter card — slowly at 12 GB, usefully at 24 GB, and honestly at neither if your prompts have no locality.

And if you are building the software, the lesson is that the expert cache is a first-class component, not an offload flag. Router-ahead prefetch, overlap with compute, speculative decoding that survives rollback — that stack is worth 2.3x on hardware people already own, which is worth more than any single model release.

The model doesn't fit. It never did. The working set fits, the cache learns it, and the bus pays for the misses. That is not a workaround. That is the architecture.

Source: [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp)
