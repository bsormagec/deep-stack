---
title: "The 95B Model That Never Fully Arrives"
dek: "Inferrax runs a 95-billion-parameter MoE in about 23 GiB by refusing to load most of it. The interesting number is not the speed. It is how much of the model never leaves the SSD."
date: 2026-12-23
image: "/images/the-95b-model-that-never-fully-arrives.webp"
---
The interesting thing about Inferrax is not that it is fast. Local inference engines are always fast in their own README. It is that it treats memory as a cache with a hard ceiling, not as a room the whole model has to fit into before the first token.

Inferrax is a new open-source inference engine, written from scratch in Rust and Metal 4.1 for Apple Silicon, that reached the Hacker News front page on December 23 with 205 points and 46 comments at the time of this writing. Per its repository, it reads MLX SafeTensors checkpoints directly through read-only memory mapping — no Python, no MLX runtime, no llama.cpp — and serves them behind OpenAI- and Anthropic-compatible HTTP endpoints, so a tool like Claude Code can be pointed at a local address. The repository is young: created December 22, 2026, with 10 commits and 190 stars at fetch time, under an MIT license. That youth matters, and it should stay attached to every number below.

## The waste it is built on

The target is a mixture-of-experts model, Mistral 5 95B-A7B: 95 billion parameters in total, about 7 billion active per token, 46.55 GiB on disk, with 512 routed experts per layer, per the project's own description. Loaded the conventional way in Apple MLX, the project reports a peak physical footprint of 42.62 GiB, plus 5.20 GiB of added macOS swap, even on a 64 GiB M5 Max. On a 32 or 36 GiB MacBook Pro, that model simply does not fit.

Yet each token activates only 10 of those 512 experts — 1.95%, by the project's arithmetic. And real sessions, the author argues, follow a skewed working set in which more than half the checkpoint never needs to leave the SSD at all. That second claim is the load-bearing one. If it is true for your workload, most of the 42.6 GiB is rent paid for weights that sit idle. If it is false — if your prompts wander across the whole expert space — the cache thrashes and the trick collapses into storage latency.

That is the honest frame for every expert-caching engine, and Inferrax is not the first to try it. What it adds is a hard bound. Instead of letting the operating system page experts in and out through swap, it keeps hot experts in a fixed-size pool of Metal slabs, evicting with an SLRU policy, and reports zero bytes of swap across its runs. The router runs first — a roughly 0.8 millisecond Metal dispatch, per the README — so the engine knows which experts a token needs and can start reading the missing ones from storage while attention and the shared layers compute in parallel. Shared, non-routed weights are requantized on load to MXFP4, shrinking from 4.31 GiB to 2.27 GiB by the project's table.

## The bill, itemized

With a 19 GiB expert cache, the project reports a total peak footprint of 23.19 GiB — 2.27 GiB of shared weights, 19.00 GiB of expert pool, 1.92 GiB of KV cache and arenas — and 91.1 tokens per second of warm decode, which it calls 1.55 times faster than full-RAM MLX at 58.8 tokens per second. Tighter caps degrade instead of dying: a 16 GiB cache gives 20.32 GiB total at 52.8 tokens per second, and a 12 GiB cache gives 16.08 GiB at 25.5 tokens per second, all per the author's benchmarks on an M5 Max with 64 GiB, greedy decoding, 128 output tokens, warm weights.

Read that table as a price list, because that is what it is. Memory is no longer a yes-or-no gate — fits or does not fit — it is a dial, and the currency you pay in is tokens per second and time to first token. At the 12 GiB cap, first token takes 572 milliseconds by the project's numbers, against 72 to 82 milliseconds for full-load MLX. The model fits on a smaller machine. It just makes you wait at the door.

The second model in the table makes the same point from the other direction. Qwen4-35B-A3B, a 35-billion-parameter MoE with 3 billion active, decodes at 182.8 tokens per second in Inferrax against 81.5 in MLX on the author's setup, in 11.0 to 12.5 GiB against MLX's 19.72 GiB, and reaches 274.9 tokens per second with DFlash2 speculative decoding. Those are vendor numbers from a one-day-old repository, measured over 128 greedy tokens. They are a reason to test, not a reason to believe.

## What the compression costs

There is a quieter table in the README, and it is the one builders should read first. Requantizing the shared weights to MXFP4 is not free. Measured over 245 steps against the unmodified native weights, the project reports a mean KL divergence of 0.07791 and top-1 agreement of 86.5%, with top-5 agreement at 100%. In plain terms: roughly one token in seven, the compressed model would have picked a different first choice than the original, though the original's pick stays in its top five. Whether that shows up as worse answers depends on the task, and the README does not claim otherwise. But it means the 23 GiB figure and the 42.6 GiB figure are not the same model at two sizes. One of them has been squeezed, and the squeeze has a measurable cost that a tokens-per-second chart does not show.

The other limits are stated plainly enough. It is Apple Silicon and macOS only, text only — multimodal attachments are normalized to placeholders to keep prefix caching intact, per the README. The M5 Pro framing is arithmetic, not a test: the benchmarks ran on a 64 GiB M5 Max, and the claim that 23.19 GiB sits comfortably under a 36 GiB Pro's roughly 27 GiB GPU wired ceiling is the author's extrapolation. There is no llama.cpp comparison for the Mistral model, because, as the README notes, llama.cpp does not yet support that architecture and needs GGUF rather than MLX SafeTensors. And nobody independent has reproduced any of this yet. Ten commits is a beginning, not a track record.

## Why it still matters

None of that makes the idea small. The direction of local inference has been set by a simple fact: MoE models keep getting bigger in total parameters while the active slice stays modest, and consumer memory does not keep pace. Every engine that loads the whole checkpoint is charging you for the 98% of experts a given token never touches. The builders who win this round will not be the ones with the fastest kernel. They will be the ones who decide, explicitly and with a hard ceiling, what stays resident and what stays on disk — and who publish what that decision costs in latency and in fidelity, the way this README at least attempts to.

For builders, the takeaway is practical: before you buy memory to fit a model, ask what fraction of it your workload actually touches, and whether your runtime lets you cap the resident set instead of surrendering to swap. If Inferrax's numbers survive independent testing, a 36 GiB laptop stops being a compromise machine for 95B-class models and becomes the intended one. If they do not, the dial it exposes — memory traded openly against speed — is still the right interface, and someone else will build it.

The model never fully arrives. That turns out to be the feature.

Source: [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex)
