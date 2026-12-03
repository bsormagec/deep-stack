---
title: "Europe's €37 Million Model Is a Receipt, Not a Chatbot"
dek: "Prelude 9B is the most open model ever released — data, code, checkpoints, logs, all Apache 2.0. It is also a base model that its own authors say you should not deploy. Both facts are the story."
date: 2026-12-03
image: "/images/europes-37-million-model-is-a-receipt-not-a-chatbot.webp"
---
The interesting thing about Prelude 9B is not that Europe built a 9-billion-parameter model. It is what the money bought. OpenEuroLLM, the EU-backed consortium of around 20 research institutions, companies and supercomputing centres, announced its first official model on December 3, 2026. The model is dense, text-only, trained on roughly 10 trillion tokens across 35 languages on 1,024 GPUs of the Leonardo supercomputer in Italy. It is, by the consortium's own description, a base model: no instruction tuning, no alignment, no safety filtering, no refusal behaviour, no conversational ability. The announcement says so plainly, and then adds that a post-trained version is coming in the next few weeks.

That sounds like a launch. It isn't. It is a receipt.

## What "fully open" actually means here

The release is genuinely unusual, and the Hacker News discussion — where the story reached number one with 473 points and 101 comments within hours — noticed the right thing. Prelude ships with the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, the training data, the training configuration and code, the Weights & Biases training logs, and the evaluation results. All of it under Apache 2.0.

That is not how "open" usually works. The standard open-weight release gives you the weights and a model card and keeps the rest. The training data is almost never included, for reasons that range from copyright exposure to competitive advantage to the sheer awkwardness of distributing 55 terabytes — the project's own data repository puts the total data volume at around 55 terabytes, a figure that surfaced in the HN thread. One commenter put it simply: the data is the most important part, because a model is a compression of what it was fed. Another noted that this is what EU funding buys: the grant agreement, No 101195233 under the Digital Europe Programme, carries transparency obligations, and the consortium met them in full.

The architecture is familiar on purpose. Prelude closely follows the Qwen3 design: 36 layers, dense decoder-only, untied embeddings, RoPE, WSD scheduling. The tokenizer is its own, a 256,000-entry SentencePiece BPE trained for European languages, with a 128,000-entry variant also available. Training ran on 256 nodes of Leonardo at about 8.39 million tokens per iteration, with a 4,096-token context length later extended to support 256,000 tokens. It works out of the box with Transformers, vLLM and SGLang, which is the part builders will actually care about first.

## The catch is in the mix

The consortium's pitch is multilinguality: 36 target languages covering every official and co-official EU language plus neighbours such as Norwegian, Icelandic, Turkish, Ukrainian and Georgian. The training mix, as the announcement describes it, spans 35 languages drawn from DCLM, Nemotron-CC, FinePDFs, HPLT 3.0, MultiSynt, Starcoder, the Olmo mix, MegaMath and FineMath. But the top-level split is 80 percent English, maths and code, with the remaining 20 percent spread across all the other languages.

That is the honest number, and it is also the awkward one. A model sold as Europe's multilingual answer is four-fifths English, maths and code — the same diet every other model eats. The European flavour is real but thin, concentrated in a fifth of the tokens. The announcement reports in-depth evaluations for German, Norwegian and Finnish, and on multilingual benchmarks including Belebele, Global MMLU, INCLUDE, MultiBLiMP and xHellaSwag it says Prelude "ranks consistently among the strongest of the open models evaluated." On decontaminated English benchmarks it is "broadly competitive with other fully open models at similar scale."

Read those sentences carefully. They contain no numbers. The model card's benchmarks are presented as charts without numeric values, and the announcement gives no scores to check. "Among the strongest" is a claim you cannot verify from the announcement itself; the evaluation dashboards and scores are linked, but the headline is an adjective, not a table. For a project whose entire argument is transparency, the one place it gets vague is the place that matters most to anyone choosing a model: how good is it, exactly, and on what?

## The Quaero ghost

The HN thread's sceptics reached for the same precedent, and it is worth naming: Quaero, the European search-engine project that consumed a reported €400 million and delivered nothing. One commenter called the suspicion out directly — that the motive is access to European funding rather than impact — and another answered that learning to build the thing, in the open, is itself a valid use of the money. Both are half right, and the split is the whole argument about Prelude.

The comparison is unfair in one direction and exact in another. Quaero delivered nothing. Prelude delivered a model, its data, its code and its logs, and a 32-billion-parameter successor is already training, with intermediate checkpoints public since September 2026. That is a deliverable. But the suspicion is exact about the economics: the project is a €37.4 million effort, per press reports, running from February 2025 to January 2028, with more than 10 million GPU-hours granted by EuroHPC. What it has produced after nearly two years is a 9-billion-parameter base model that its own authors say should not be deployed as a chatbot, should not be used for high-stakes decisions, and whose fluency "should not be mistaken for accuracy." Its knowledge cutoff is end-2025 and it has no tool use and no real-time access.

Put that next to what the same money buys elsewhere and the gap is the story. Europe's other open-model effort, EuroLLM, shipped a 22-billion-parameter model in December 2025. Mistral, a single company, ships frontier-class models. Prelude is not competing with those. It is competing with the idea that openness itself is the product.

## For builders, the takeaway is practical

Here is what you can actually do with Prelude today. You can download it, run it in vLLM or SGLang, fine-tune it, and study a complete training run — data, configuration, loss curves, checkpoints before and after annealing — in a way no frontier lab will ever let you. That is real, and for researchers and for anyone building European-language tooling it is genuinely useful. A base model is also, as one HN commenter noted, a rare thing nowadays: most releases arrive already instruction-tuned, and a clean base is a better starting point for specialised fine-tuning.

What you cannot do is ship it. There is no hosted API and no pricing; self-hosting is the only route. There is no instruction-tuned version yet, no safety behaviour, and no published numeric benchmark to compare against the 9-billion-parameter models you already run. The post-trained version is promised "in the next few weeks," and the project's own deadline for its first finished models is December 31, 2026. Until then, the honest description of Prelude is a research foundation with a public ledger attached.

That ledger is the point, and it is also the problem. The frontier labs treat training as a trade secret; OpenEuroLLM treated it as a deliverable and published everything except a reason to choose this model over the alternatives. Transparency is not a benchmark score. It is a property of the process, and a process is not a product.

Europe spent €37.4 million and more than 10 million GPU-hours to prove that a model can be built entirely in the open. It proved it. The model itself is still waiting for its second act.

Source: [Prelude 9B: the first open model from OpenEuroLLM](https://openeurollm.eu/blog/prelude-announcement)
