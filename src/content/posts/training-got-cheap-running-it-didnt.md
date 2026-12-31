---
title: "Training Got Cheap. Running It Didn't."
dek: "Four people trained a 2.66-trillion-parameter open model in about 60 days for roughly $7.5 million, by River's own accounting. Downloading it is free. Housing it is another matter: 5.32 TB on disk, about 1.71 TiB of GPU memory packed down, and a base model that still needs post-training before it talks like a product."
date: 2026-12-31
image: "/images/training-got-cheap-running-it-didnt.webp"
---
The interesting thing about River-1-Base is not the parameter count. Parameter counts have been marketing for years. It is that the two bills everyone assumed moved together have come apart. Training a frontier-scale open model, on River's numbers, got dramatically cheaper. Running the result did not.

River released River-1-Base on December 31, and the Hacker News thread picked it up the same day. The headline figures, all from River's release post, are these: 2.66 trillion total parameters, 52.8 billion active per token, a native 1,048,576-token context, trained on 15.42 trillion tokens across 2,304 NVIDIA GB300 GPUs. A four-person team built the whole project in roughly 60 days, River says, including writing its Rust and CUDA training engine from scratch.

The run consumed roughly 1.38 million GB300 GPU-hours, which River values at about $7.5 million all-in at an example market rate of $5.45 per GPU-hour, or about $6 million at steady-state speed. That dollar figure rides on a rate River chose, and it should be read that way. But even with that caveat, the shape of the claim matters: frontier pretraining as a two-month project for a small team, not a multi-year program for a large lab.

## Sparsity separates capacity from compute

The mechanism is sparsity pushed further than public models usually go. Every one of the 62 layers routes each token to 16 of 1,536 fine-grained experts, plus two shared experts, with no dense layers at all. That gives a 50.4× ratio of total to active parameters, which River says is the highest sparsity of any public autoregressive foundation model. Its comparison table, built from released config files and technical reports, puts DeepSeek-V4.1 Flash at 46.8× and Kimi K3.1 Pro at 26.9×.

On top of that sit 235 billion parameters of Engram conditional memory: lookup tables at layers 1 and 30, indexed by hashed n-grams, designed to improve lexical and API recall without adding active FLOPs. This is the same Engram idea that has been circulating as a way to move memory out of the compute path and into a table. River has shipped it at a scale where the table alone is larger than most open models.

The systems claim is the other half. River says its stack sustained 57.3% BF16-equivalent MFU and 97.7% median rolling 24-hour goodput across those 2,304 GB300s, which it describes as more than double the MFU of prior open MoE runs on Blackwell racks. High sparsity normally kills utilization — smaller expert matrices, more all-to-all traffic — so holding 57% at 50× sparsity, if it holds up, is the engineering result underneath the model result.

## The warehouse is the bill

Here is where the two bills split. Sparsity separates capacity from per-token compute. It does not separate capacity from storage.

The Hugging Face model card lists the checkpoint at 254 safetensors shards, 4,957.64 GiB — 5.32 TB — in BF16. Packed down into NVFP4 and MXFP8 for serving, the GPU-resident weights still come to about 1.71 TiB across 16-way expert parallelism, per the card's serving notes, and that is after moving the two Engram tables, 437.1 GiB combined, into host CPU memory to stream over NVLink-C2C. Individual routed-expert projections are single tensors of about 24 GiB each. The card warns, in plain language, against relying on a single node's automatic device placement.

So the honest summary is this: you may download the weights for free, under a permissive license, and then you need a small data center to hold them. Open is a download permission. It is not a hardware promise. River-1-Base makes that sentence more literal than any release this year — the permission is genuinely broad, and the hardware requirement is genuinely enormous.

The license deserves its own line. The River Open Model License allows unrestricted commercial use, research, fine-tuning, RL, distillation, and redistribution for organizations of any size, River says, with one condition: any distributed derivative must clearly carry "River" in its name. You own what you train. River keeps the brand. That is a business model written into a license, and it connects directly to the second half of the release: River sells post-training on this base through its API, on its cloud or inside your cluster.

Because this is a base model. The model card says so plainly: not instruction-tuned, not a chat model, use raw completion prompts. The distance between "open weights" and "usable assistant" is post-training, and River would like to sell you that distance. That is not a criticism. It is the actual product.

## What the scores do and do not show

Every performance number here is River's own, run on River's harness, and the centerpiece evaluation is River's private set: 2,000 post-cutoff open-source code files and arXiv papers, scored in bits per byte. On that set River-1-Base had the lowest loss in all 12 programming languages at 4K, River reports, and the best aggregate across nine longer-window comparisons, narrowly losing recovered-Kimi math. Part of the comparison runs against a privately recovered Kimi checkpoint rather than a public release, which River discloses. Nothing was independently reproduced on release day.

The base-to-base downstream table is more legible: SWE-bench Verified Func at 59.91% against DeepSeek-V4-Pro-Base's 44.40%, MATH at 82.18% against 71.24%, GPQA Diamond at 57.07% against 51.52%, all under identical harnesses by River's account, with River trained on 15.42 trillion tokens against DeepSeek's 33 trillion. If those gaps survive independent replication, the sample-efficiency claim is real. Until then they are vendor numbers with unusually detailed methodology attached, which is better than vendor numbers without it, and still not the same as verification.

River also discloses two flaws, which counts in its favor. Live neuron revival cut dormant FFN capacity from 18.0% to 8.8% overall, but 25.5% of SwiGLU units in the first twenty layers stayed dormant. And the training mix, focused on code, STEM, and long documents, trades away closed-book trivia and broad non-English recall — it trails DeepSeek-V4-Pro-Base on SimpleQA and TriviaQA by River's own admission. A quarter of the early layers asleep and a model that is weaker on trivia than on hard reasoning: that is what a 15.4-trillion-token budget aimed at code actually buys.

For builders, the takeaway is practical: watch the serving footprint, not the training headline. A $7.5 million training run that produces a 5.32 TB checkpoint does not put frontier capacity on your hardware. It puts frontier capacity within reach of whoever already rents GB300-class racks, and it makes the post-training API the natural way in for everyone else. The exit option opened. Its price is a warehouse.

That may still be the right trade. Cheaper training means more bases, more specialization, more models owned by the teams that trained them. But the meter did not disappear. It moved from the training run to the serving rack, and it is denominated in terabytes now.

Source: [Introducing River-1-Base: Beyond Frontier Efficiency](https://river.ai/river-1-base)
