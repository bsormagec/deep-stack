---
title: "The Frontier Is 51 Megabytes. It Scores 19 Percent."
dek: "Superintelligence 1 is a 72.9-million-parameter reasoning model whose Q4_K_M file is 50.8 MB, according to its Hugging Face card. It beats GPT-3 on GSM8K, also according to its card. Both statements are true, and neither means what the name wants you to think."
date: 2026-12-26
image: "/images/the-frontier-is-51-megabytes-it-scores-19-percent.webp"
---
The interesting thing about Superintelligence 1 is not that it is small. It is that "frontier" has quietly become a word you can attach to any size class, as long as you say the size class out loud.

The model sat at number 29 on Hacker News at fetch time, with 178 points and 111 comments. The title does the provocation: "72.9M SOTA frontier reasoning language model." The card is more careful than the title. It claims the state of the art for sub-100M reasoning, and on its own reported numbers, that claim has a shape. The question for builders is what that shape costs, and what it buys.

## The honest numbers are the absolute ones

Start where the card starts, then read past the comparisons. On GSM8K grade-school math, Superintelligence 1 scores 19.0% single-try, per its Hugging Face card. With eight-try voting it reaches 23.6%, per the same card. On MATH-500 it scores 4.0% single-try and 7.2% with voting, again per the card.

Those are not frontier numbers in any absolute sense. They are numbers that would fail a classroom.

The relative numbers are the interesting part. The card lists GPT-3 at 175 billion parameters scoring 15.6% on GSM8K, LaMDA at 137 billion scoring 14.3%, Llama-2 7B at 14.6%, and LLaMA-1 13B at 17.8%. A 72.9-million-parameter model beating all four is a real result about training efficiency, if the scores hold up. It is also a result about how weak those museum pieces were at arithmetic. GPT-3 was never a reasoning model. Beating it at GSM8K in 2026 is like beating a 2020 phone at a benchmark the phone was never built for.

The rest of the card tells the same story in quieter rows. ARC-Challenge is 27.3% per the card, barely above the 25% you would expect from guessing among four options. WinoGrande is 50.9% per the card, which on a two-choice task is a coin flip with a press release. HellaSwag is 31.8% per the card. SciQ, at 79.4% per the card, is the one row that looks like knowledge rather than luck.

That is not a criticism of the work. It is the correct reading of it. The model is a reasoning specialist squeezed into a file smaller than most phone apps, and the squeeze shows exactly where you would expect: narrow math gains, general capability near chance.

## Where the bill actually went

This morning's piece was about the other end of the same curve. Epoch AI measured laptop-sized open models under 40 billion parameters reaching the frontier trend about 11.2 months late, on Epoch's December 21, 2026 refit. That hardware bill was a $3,299 MacBook Pro, per Epoch.

Shrink another roughly 500 times, from 40 billion parameters to 72.9 million, and the hardware bill vanishes. The Q4_K_M GGUF is 50.8 MB and the Q8_0 is 78.3 MB, per the GGUF card. That fits anywhere. It fits in a browser tab's memory budget. It fits on hardware that could never run the laptop models Epoch tracked.

But the bill did not disappear. It moved.

The card says the model was trained from scratch on 20 billion tokens, followed by chain-of-thought and chat fine-tuning and two rounds of math and science reinforcement learning. Twenty billion tokens for 72.9 million parameters is an enormous amount of training per parameter. That is the trade: spend compute once, heavily, in training, so that inference costs almost nothing forever. The meter moved from your desk to the trainer's cluster.

It moved again at inference time. The headline GSM8K number improves from 19.0% to 23.6% with eight-try voting, per the card. Eight samples is eight times the inference compute for a 4.6-point gain. On a 51 MB model that is still cheap in absolute terms. But notice the pattern, because it is the same pattern as every reasoning model this year: when the model is too small or too weak to answer once, you pay in samples, in effort levels, in tokens. The card even exposes reasoning effort as a system-prompt setting — none, low, medium, high. Effort is a dial, and dials are meters with better branding.

## The catch is the tooling, not the size

There is a second catch, and it is the one builders will actually hit. The card's quickstart requires trust_remote_code=True. Serving through vLLM requires installing a custom fork, superintelligence-vllm, per the card. llama.cpp and Ollama support lives on custom branches named superintelligence, per the GGUF card, not in the stock tools.

That sounds like a footnote. It isn't. The entire promise of a 51 MB model is that it runs anywhere, embedded, offline, inside something else. Custom code and forked runtimes are the opposite of anywhere. Every fork is a maintenance debt and a security review. trust_remote_code means running the author's Python on your machine, which for a model whose whole pitch is "small enough to embed" is a strange first step.

None of this is unusual for a first release, and the license helps: the Hugging Face tags list Apache 2.0. But the distance between "50.8 MB file" and "runs in your product" is measured in forks, and right now that distance is three custom branches wide.

The context window tells a similar story. The architecture is 20 layers with a model dimension of 512 and a 2,048-token context, per the card. Two thousand tokens is a short prompt and a short answer. For a math specialist that may be enough. For anything that reads documents, it is a hard wall, and no amount of voting climbs it.

## What to actually take from this

For builders, the takeaway is practical: read small-model claims in absolute numbers first, relative numbers second, and tooling third. The absolute numbers here — 19.0% GSM8K, 4.0% MATH-500, 27.3% ARC-Challenge, all per the card — say this is not a general assistant and was never going to be. The relative numbers say training recipes have improved enough that a model 2,400 times smaller than GPT-3 can beat it at grade-school math. That second fact is genuinely important, and it is about the recipe, not the deployment.

It also completes a picture. At 40 billion parameters, the frontier arrives eleven months late on an expensive laptop. At 72.9 million, the frontier is a size-class word, the hardware is free, and the capability is a coin flip outside its specialty. Somewhere between those two points is the model your product actually needs, and neither headline will tell you where. Your workload will.

One more caveat, stated plainly because the card states it plainly if you look: every score here is self-reported. The reproduction command on the card covers the lm-eval tasks — ARC, HellaSwag, PIQA, WinoGrande, SciQ — and not GSM8K or MATH-500, which are the headline rows. There is no independent replication yet. That does not make the numbers false. It makes them a claim, and claims are priced differently from measurements.

The name is the joke and the tell. Superintelligence, at 51 megabytes, scoring 19 percent, is what happens when every size class gets its own frontier. The model is real work. The word is doing the marketing.

Source: [Superintelligence 1: 72.9M SOTA frontier reasoning language model](https://huggingface.co/plasmova/Superintelligence-1)
