---
title: "The 2.6 GB Model That Thinks in Silence"
dek: "Marlin-4B claims a 66.0% six-exam average in a 2.6 GB file at 114.9 tokens per second on an M4 Max. The interesting part is not the score. It is where the reasoning went: into bounded silent slots you never see, instead of visible tokens you have to wait for."
date: 2026-12-29
image: "/images/the-2-6-gb-model-that-thinks-in-silence.webp"
---
The interesting thing about Marlin-4B is not that a small model posted a big number. Small models post big numbers every week now. It is that the number comes with a mechanism for where the work happens, and the mechanism moves the bill rather than removing it.

The Hacker News thread sat at number 2 with 141 points and 43 comments when I checked the front page on December 29. The linked repository, simeronAI/marlin, describes Marlin as parameter-free recurrent KV memory for looped language models, with a paper cited as arXiv:2612.39723 and open weights for the 4B and 9B variants under Apache-2.0, according to the repository README.

That last part matters. This is not a hosted demo with a rate card. It is a download.

## The headline, and the table under it

According to the README, Marlin-4B was trained on Qwen3.5-4B, ships as a 2.6 GB Q4_K_M file, and reached a 66.0% average across six exams at 114.9 tokens per second on an Apple M4 Max. The README says that average beats 11 open models from 3B to 24B, including Mistral Small 3.2 24B, Phi-4 14B, and Gemma 3 12B.

Read the table before repeating the headline. Against Gemma 3 12B, Marlin-4B wins the average 66.0% to 63.9%, driven mostly by GPQA Diamond, where the README reports 54.0% against Gemma's 35.4%. It loses MATH-500, 71.8% to 77.4%. It loses MBPP and IFEval too. "Beating a 24B model" means beating its average on this suite, in this harness. It does not mean winning every exam, and anyone who has debugged a benchmark knows the average is where inconvenient losses go to hide.

The README is also honest about the ceiling, which is rarer than it should be. Stock Qwen3.5-9B still leads Marlin-4B on the same average, 68.8% to 66.0%, and Qwen3-14B sits at 68.1%. The trade is speed and size: the README puts those larger models at 3.6x to 3.8x slower decode, with visible replies 5.1x longer. That is the actual product being sold here. Not a smarter model. A model that answers sooner, from a smaller file, while giving up a few points to the next size up.

For builders, that is a real trade, not a consolation prize. A 2.6 GB file fits in places a 5.3 GB or 7.5 GB file does not — the README lists Gemma 3 12B at 7.5 GB in 4-bit — and on local hardware the wait is the product. A fast answer is nice. A fast loop is what changes the workflow.

## Where the thinking went

The mechanism is the part worth understanding. In a looped language model, the same layers run repeatedly over the same token positions, so intermediate hidden states can drift away from the input embedding manifold and overwrite the same position in place. The reasoning has nowhere durable to live.

Marlin adds, by its authors' account, zero extra parameters. Phase one projects the intermediate loop state back onto the input embedding table using top-k soft decoding with RMS matching. Phase two writes those projected slots into dedicated KV memory right after the beginning-of-sequence token. The model's intermediate work gets committed to memory slots instead of evaporating between loops.

The consequence shows up in the output shape. The README's architecture diagram describes bounded silent reasoning of at most 512 slots, followed by a direct answer of 5 to 8 visible tokens on math and science questions. The evaluation setup matches that shape: zero-shot greedy decoding at temperature 0.0, baselines allowed up to 2,048 tokens, Marlin bounded to 512 slots, across GPQA Diamond (198 questions), MATH-500 (500), HumanEval (164), MBPP (257), IFEval (541), and LiveCodeBench v6 (175), all per the README.

That sounds like free reasoning. It isn't. The compute did not disappear; it moved off the visible token stream and into silent slots. If you pay per output token, that distinction is money. If you run locally, it is wall-clock time and heat, and the honest question is total time to a correct answer, not tokens per second of the part you can see. The README's own size table estimates decode time at an assumed 100 GB/s — 11.2 seconds for Marlin-4B against 40.8 for stock Qwen3.5-9B — and an estimate labeled as an estimate is fine, as long as nobody quotes it later as a measurement.

## The self-distillation result is the tell

The second variant, Marlin-4B-Dory, trained on NVIDIA Dory 2.0-4B with what the README calls 100% pure self-distillation and zero external teacher, is where the trade becomes impossible to ignore. In fast K=2 mode, MATH-500 jumps from 21.4% to 70.0% and the six-exam average from 51.8% to 61.1%, per the README table. Mean total tokens rise from 256.2 to 442.4 in the same table. IFEval and LiveCodeBench slip slightly.

That is the whole story in one row. The model got much better at math by spending more silent compute per answer. Nothing about that is cheating — test-time compute is a legitimate axis, and every frontier lab is climbing it. But it means the comparison that matters is never parameters alone. It is parameters times loops times slots, against the clock, on your hardware. A 4B model that thinks in 512 silent slots is not competing with a 4B model that answers immediately. It is competing with whatever else could spend those same seconds.

The 9B variant makes the same point from the other direction. Marlin-9B, a 5.3 GB Q4_K_M file trained on Qwen3.5-9B, reaches 62.1% on GPQA Diamond — 12.6 points above its base, per the README — with 90.8% HumanEval and 93.2% GSM8K at a claimed 2.6x faster decode. If those numbers hold up, the technique is not a small-model trick. It is a way to buy accuracy with memory slots instead of parameters, at every size.

## What would make me believe it

Every number above is the authors' own. The README says raw JSON outputs for every table are committed under eval_results/, which is the right instinct and more than most model releases offer. But the repository was created on December 24, 2026, and shows a single commit and 60 stars at fetch time. There is no independent replication yet. The harness is theirs, the bounded-slot configuration is theirs, and the 114.9 tokens per second figure is tied to an M4 Max — serious hardware, not a phone — under a quick-start recipe that stacks Flash Attention, 8-bit KV cache, a 512-token reasoning budget, and n-gram speculative drafting in llama.cpp. Which of those flags were active for the headline speed number is not stated in the README text I read. That gap is exactly where local-inference claims usually inflate.

None of that makes Marlin fake. It makes it unverified, which is the normal state of a five-day-old repository with a paper attached. The weights are downloadable, the Ollama command is one line, and the eval logs are in the repo. The claim is checkable in an afternoon on the right machine, and that checkability is worth more than another decimal point.

For builders, the takeaway is practical: when a small model claims to beat a big one, ask where the thinking went and what it cost in seconds. If the answer is silent slots, the file size is only half the bill. The other half is compute you cannot see on the token counter — which, on your own hardware, you are still paying for.

The model did not get bigger. Its thinking just stopped showing up in the output.

Source: [Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s](https://github.com/simeronAI/marlin)
