---
title: "The Model Did Not Get 18 Times Faster. It Remembered."
dek: "zLLM claims document questions on a laptop CPU in 0.27 seconds instead of 5.03, according to its own README benchmarks. That is not a faster model. It is a model that stopped re-reading the document every time you ask."
date: 2026-12-27
image: "/images/the-model-did-not-get-18-times-faster-it-remembered.webp"
---
The interesting thing about zLLM is not the speedup. It is where the speedup comes from.

zLLM is a new open-source project for local inference, Apache-2.0 licensed according to its repository, created on December 26, 2026 per GitHub, with 28 stars and 37 commits at fetch time. It reached Hacker News with a title about CPU, GPU and NVMe acceleration primitives for local LLMs, at 16 points and no comments in the December 27 digest snapshot. Small numbers. The mechanism is the story, not the traction.

The pitch, in the README's own words, is fast local AI on everyday laptops, servers and GPUs with minimal setup. The way it gets there is the part worth reading slowly.

## The bill was re-reading

Most local document chat works like this. You point a model at a folder of files. Every question, the model processes the relevant text again from the start — the prefill — building the key-value cache that represents what it has read, then generates an answer. Ask ten questions about the same document and you pay the reading cost ten times. The model is not slow at answering. It is slow at starting over.

zLLM indexes the folder once and saves the compressed document memory directly on the SSD. Later questions load that memory instead of re-reading the source text. The README claims answering questions over long files 15 to 21 times faster this way, without re-reading them.

That framing matters, because it tells you what kind of claim the headline number is. This is not a kernel that makes arithmetic 18 times faster. It is a cache that makes repeated work disappear. Avoided work and faster work look identical on a stopwatch. They are not identical when you change the workload.

## What the numbers actually say

All of the figures below are the project's own measurements, reported in its README, using Qwen2.5-1.5B-Instruct. No independent reproduction was in the Hacker News thread at fetch time, because there was no thread to speak of yet.

On an Intel i5 laptop CPU, the README reports document QA at 0.27 seconds with zLLM against 5.03 seconds for llama.cpp re-prefill with a Q4_K_M model. That is the 18.4x figure. On an RTX 4050 laptop GPU with 6 GB of VRAM, it reports 0.51 seconds against 7.82 seconds for llama.cpp CUDA, or 15.5x. On a Tesla T4, it reports a long document loaded from disk in 0.215 seconds and 30 MiB, against 1.59 seconds for PyTorch, 8.99 seconds for a cold vLLM start, and 199 MiB for the FP16 disk format — 6.6 times smaller, by its own table.

Read those baselines carefully. The comparison is against re-prefill and cold starts. That is a fair comparison for the workflow zLLM targets — ask many questions over the same documents, on hardware you already own — and it is also the comparison most flattering to a cache. The first question still has to build the index. A document you ask about once saves you nothing. A document that changes often makes you pay to rebuild the memory you saved.

Then there is the standalone engine, zllm-run, a zero-dependency C11 runtime with its own single-file model format. Here the README's numbers get much quieter, and the quiet is informative. On the same Intel i5, it reports 49.31 tokens per second against 39.49 for llama.cpp Q4_K_M, a 24.9% improvement, in 775 MiB instead of 1,065 MiB. On the RTX 4050, it reports 151.1 tokens per second against 144.6 for llama.cpp CUDA, a 4.5% improvement, using 294 MiB less VRAM.

That is the honest shape of the thing. When zLLM has to actually generate, token by token, it is a bit faster and a bit smaller than a mature baseline, on one small model, by its author's measurement. When it can remember instead of re-reading, it is an order of magnitude faster. The 18x is real arithmetic about a real cost. It is just not arithmetic about the model.

## The catch is in the calibration

There is a second bill, and the README states it plainly enough that it deserves credit. The standalone engine runs dense 3-bit weights produced by quantization-aware training, QAT. After 1,000 QAT steps, the README reports perplexity falling from 1,550 to 30.06, with 66.7% on its RAG test and 50.0% on its math test, generating what it calls coherent English and exact RAG answers. Longer QAT runs to match full FP16 quality are, in its own words, in progress.

Translate that into builder terms. A perplexity of 30 is not a finished model; it is a pilot that proves the format can hold a model at all. The document-memory path, which can run on top of a normal GGUF model through a llama.cpp backend, does not depend on that pilot. The standalone 3-bit engine does. Those are two different products sharing one repository and one headline, and only one of them is ready to be judged as a tool today.

The scope limit is just as plain. Every benchmark in the README uses Qwen2.5-1.5B-Instruct, a 1.5-billion-parameter model. Nothing in the repository at fetch time shows what happens at 7B, 32B, or with a mixture-of-experts model, where the cache is bigger, the prefill is longer, and the SSD stops being obviously faster than the memory hierarchy it is substituting for. The idea scales in principle. The evidence, so far, is one small model on one laptop and one older datacenter card.

## Why this still matters

For builders, the takeaway is practical: on local hardware, the meter is often not generation. It is repetition.

That has been the pattern all week. Yesterday's midday piece was about frontier capability arriving on a laptop 11 months late. The afternoon piece was a 72.9-million-parameter model whose file is smaller than a phone photo library. Both were about the size of the model. zLLM is about the size of the work you keep redoing around the model. A local agent that re-reads the same repository, the same contract folder, the same log directory on every turn is paying a reading bill that has nothing to do with intelligence. Putting compressed KV memory on the SSD you already bought is a direct attack on that bill, and it needs no new GPU.

It also moves the cost rather than deleting it, which is the part to keep. The bill moves to storage, to index freshness, and to the question of what happens when the cached memory and the document disagree. A cache that answers from yesterday's version of a file is not fast. It is confidently stale. Any production use has to solve invalidation before it celebrates the stopwatch, and that problem is older than LLMs.

None of that makes the project less interesting. It makes it legible. zLLM is a one-day-old repository with author-run benchmarks on a single small model, a document cache that attacks a real and underpriced cost, and a standalone engine whose quality work is openly unfinished. Judge the cache by whether your workload repeats itself. Judge the engine later, when the calibration is done and someone else has run the numbers.

The model did not get 18 times faster. It remembered, and remembering turned out to be most of the job.

Source: [zLLM: CPU, GPU and NVMe acceleration primitives for local LLMs](https://github.com/MuhammadSadiyev/zllm)