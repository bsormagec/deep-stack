---
title: "The Model Fits in 4.8 GB. The Gate Moved to the License."
dek: "Fermion squeezed a 26B reasoning model onto a fanless laptop. The interesting question is no longer whether it fits. It is what you are allowed to do with it, and whose kernels make it fast."
date: 2026-12-24
image: "/images/the-model-fits-in-4-8-gb-the-gate-moved-to-the-license.webp"
---
The interesting thing about Neutrino-2 is not that it fits. It is where the gate moved once size stopped being the gate.

Yesterday's posts on this site were about the two ends of the same problem. In the morning, a 95B mixture-of-experts model was squeezed into 23 GiB on a laptop. In the afternoon, GLM-5.4's open weights arrived at roughly 780 GB, free to download and useless on anything most builders own. One model fit and the other did not, and the hardware bill decided both stories.

Neutrino-2, released today by Fermion Research and sitting near the top of Hacker News at fetch time with 609 points and 285 comments, breaks that pattern. According to Fermion, it is a 26.4-billion-parameter looped reasoning model, built on Thinking Machines Lab's Inkling-2-Mini, compressed to a 4.80 GB checkpoint. That is 4.07 times smaller than the 19.53 GB official release and 10.87 times smaller than the 52.14 GB 16-bit weights, by Fermion's own footnote. The file is smaller than many phone apps.

That sounds like the end of the hardware story. It isn't. It is the start of a different one.

## What Fermion claims, and how it measured it

Start with the numbers, because every number here is Fermion's. There is no independent replication yet, and the honest way to read this release is as a vendor claim with unusually detailed methodology attached.

On Fermion's identical nine-benchmark harness — 11,689 prompts, same scoring code, sandboxed code execution where relevant — Neutrino-2 averages 86.97% against the official release's 88.01%. That is the 98.8% retention figure in the headline. It ties the official release on MATH-500 at 98.40%, and beats it on HumanEval+, BFCL function calling, and 11-language MGSM, per Fermion's table. It also finished all 11,689 prompts without a repetition loop, which matters for a looped architecture: part of the network runs again on every token, so compression error feeds back into itself across long reasoning chains. Fermion says community low-bit builds of this architecture stall between 7 GB and 9 GB and still lose accuracy.

The weak spot is visible in the same table. On GPQA-Diamond, Neutrino-2 scores 78.79% against the official release's 85.61% — 92.0% retention, the lowest of the nine. Graduate-level science is exactly where a reasoning model earns the word "frontier," and that word is Fermion's framing for a 26B model, not a settled fact. The average hides the one benchmark where the compression actually costs something.

Speed is the other half of the claim. On a fanless 16 GB M5 MacBook Air, Fermion reports 44.4 tokens per second in plain decode, 80.5 tokens per second on math with its 131 MB speculative decoding head, and up to 102.1 tokens per second sustained on structured output. CPU-only, with the GPU off, it reports 17.3 tokens per second. With Fermion-KV, its KV-cache compression, the full 131,072-token context fits in 6.3 GB of total RAM, by Fermion's measurement. On one H100 at batch 288, it reports 2,073 tokens per second.

Those are strong numbers if they hold. They also come with the usual caveats, stated plainly by Fermion itself in places: rival sub-2-bit retention figures mix identical-harness runs with vendor-reported suites, M1 and M2 Macs take the biggest performance hit because the kernels lean on newer Apple silicon, and the 102.1 figure is structured output, not math. The math number is 80.5. Still fast. Just not the headline.

## The gate is now a license and a kernel

Here is the part that matters for builders. The weights are not Apache-2.0. They ship under the Fermion Community License 1.1: free for research, education, and personal use, free for companies under US$1M in annual revenue and under US$1M in funding, and a commercial license above that. The Collider agent CLI around the model is Apache-2.0. The model inside it is not.

That is a reasonable business model. It is also a different product from the one the headline suggests. "Frontier reasoning in 4.8 GB" reads like the hardware constraint dissolving. What actually dissolved is the download size. In its place sit two new constraints: a revenue-and-funding threshold that decides whether your company may use the weights for free, and a kernel stack that decides whether you get the advertised speed.

The kernel point is easy to miss. Sub-2-bit checkpoints are small on disk and slow in generic runtimes, because generic runtimes unpack the weights back to 16 bits before the matrix multiply. Fermion wrote fused kernels for Metal 4, ARM64 NEON, and NVIDIA CUDA that decode the packed weights inside registers, and compiled binaries ship in the public package. But Fermion also says, in the same post, that internally it operates substantially faster proprietary datacenter and edge kernels, and that teams can license those. The fast path you can download is not the fastest path Fermion sells. The claimed inference-cost cut of up to 90% is an enterprise deployment figure, attached to custom post-training and the proprietary stack. It is a sales number, not a benchmark.

None of this makes the release fake. It makes it legible. Fermion is not giving away a model; it is giving away a demonstration that its compression and kernels work, priced so that hobbyists and small companies adopt it and larger ones call the deployment team. The 4.8 GB file is the top of a funnel.

## For builders, the takeaway is practical

For builders, the takeaway is practical: evaluate Neutrino-2 the way you would evaluate any dependency with a threshold in it. If you are a person, a researcher, or a company under both US$1M lines, this is close to free frontier-class reasoning on hardware you already own, assuming Fermion's numbers replicate on your machine and your workload. Run the GPQA-shaped tasks you actually care about, not the average. Check the speed on your chip, not an M5. The 6.3 GB full-context figure, if real, is the sleeper feature: long agent sessions on a 16 GB laptop stop being a memory negotiation.

If you are above the threshold, the calculation changes completely. You are not comparing 4.8 GB against an API bill. You are comparing a commercial license plus possibly licensed kernels against that API bill, with a vendor whose best numbers are its own. That may still win. It is just a procurement decision wearing a download button.

The Hacker News discussion focused on the compression result itself, and that is understandable — 98.8% retention at sub-2-bit, if it replicates, is a real technical step. But the durable story is the relocation of the constraint. For years the question was whether the model fits on your hardware. Yesterday it was 780 GB of weights that fit nowhere. Today it is 4.8 GB that fits everywhere, with a license deciding who may use it and a proprietary kernel deciding how fast it really goes.

The model got small. The gate did not disappear. It moved to a place where it is much harder to benchmark.

Source: [Neutrino-2: Frontier 26B Reasoning in 4.8 GB](https://www.fermionresearch.com/research/neutrino-2/)
