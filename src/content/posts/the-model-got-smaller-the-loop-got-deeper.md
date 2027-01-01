---
title: "The Model Got Smaller. The Loop Got Deeper."
dek: "SpaceXSI's Grok 5 is a 1.8-trillion-parameter looped transformer — fewer parameters than Grok 4.7, more depth per token, and a price list built to undercut the frontier. The catch is that almost every number that matters is still the vendor's."
date: 2027-01-01
image: "/images/the-model-got-smaller-the-loop-got-deeper.webp"
---
The interesting thing about Grok 5 is not that it is big. Everything at the frontier is big now. It is that SpaceX Super Intelligence made its flagship smaller than its predecessor and is asking you to read that as progress.

SpaceXSI launched Grok 5 in beta on December 31, aimed at coding, engineering, and knowledge work. By the company's own figures, it is a 1.8-trillion-parameter model trained on 100 trillion tokens. The previous flagship, Grok 4.7, was 2.1 trillion parameters on the same chart in the launch post. The parameter count went down. The claim is that capability went up anyway, because of how the parameters are used.

That is a different sales pitch than the industry usually makes, and it is worth taking seriously precisely because it points at the bill.

## Depth instead of width

Grok 5 is what SpaceXSI calls a looped transformer. A conventional transformer pushes each token through its stack of layers once. A looped model runs tokens through a shared block of layers more than once, so the same weights get applied repeatedly to buy effective depth. SpaceXSI says this plainly in its serving section: because a looped model runs more layers per token, microsecond overhead compounds quickly.

Read that as an economics statement. Parameters are memory. Depth is compute. A model that reuses a smaller set of weights across more passes is trading stored capacity for repeated calculation, which is exactly the trade you want if memory bandwidth and fleet size are your binding constraints and arithmetic is comparatively cheap. It is the same instinct behind mixture-of-experts sparsity — decouple how much the model knows from how much hardware each token touches — pushed in the opposite direction. MoE stores more and activates less. Looping stores less and computes more per token.

Whether that trade wins depends entirely on serving efficiency, which is why the most important number in the launch post is not a benchmark. SpaceXSI says its new in-house inference engine, with hot paths in pure CUDA and inline PTX and no external kernel libraries, serves 5x more tokens per GPU than it did with Grok 4.7. That figure is the company's, measured on its own fleet, with no independent check. But it is the load-bearing claim. If a looped model really delivers frontier-adjacent quality at five times the tokens per GPU, the loop is not an architecture curiosity. It is a margin.

## The price list is the argument

The pricing tells the same story. SpaceXSI lists Grok 5 at $2 per million input tokens, $6 per million output, and $0.20 per million cached tokens, with API pricing cut in half during the beta. A 1M-token long-context option arrives after the beta at three times the standard price, per the launch post.

Then there is cost per task, which is where SpaceXSI wants the fight. On CodeBench 4.1, its agentic coding test, the company reports $4.27 per task for Grok 5 Beta against $15.62 for Claude Opus 5.6. On Artificial Analysis Briefcase, a professional knowledge-work test, it reports $7.93 against $17.58 for GPT-6.3 Astra and $22.29 for Opus 5.6 — a 55% lower cost than Astra, by its accounting. On Databricks' OfficeQA Pro V2, it reports $3.13 per task against roughly $5 for Gemini 4 Neon and roughly $8 for Claude Fable 5.2.

Those are vendor-run comparisons, and cost-per-task numbers are easy to flatter by choosing the effort setting, the harness, and the stopping rule. Still, the direction is consistent with the architecture story: a model designed to be cheaper to serve, priced to be cheaper to buy, marketed on the total rather than the token. For builders, the takeaway is practical. The token price is the sticker. The task price — tokens burned, retries, tool calls, the second attempt when the first one fails — is the invoice. A model that is 20% worse per attempt and 60% cheaper per attempt wins a lot of real workloads, and loses the ones where the first attempt has to be right.

## What the independent scoreboard says

The one outside measurement so far is more measured than the launch post. Artificial Analysis scores Grok 5 at 60 on its Intelligence Index, according to reporting on the launch, behind Claude Opus 5.6 at 65 and GPT-6.3 Astra at 61 in SpaceXSI's own table, and ahead of Gemini 4 Neon at 59. That is frontier-adjacent, not frontier-leading. The same reporting notes that Artificial Analysis measured high effort matching max effort's 60 at $2.98 per index task against $6.97 — 57% less for the same score, which is a reminder that the effort knob, not the model name, is often where the money goes.

SpaceXSI's headline claim rests on its own engineering tests. It says Grok 5 exceeds all publicly available models on real-world SpaceX and Tesla engineering benchmarks, sets a record on TeslaBench — embedded vehicle and Optimus software work inside a large production codebase, validated in real-time vehicle simulation — and saturates a guidance, navigation, and control suite built from reusable-rocket design problems. Those may be excellent tests. They are also tests nobody outside the company can run, on codebases nobody outside the company can see, for a model trained with heavy emphasis on exactly those environments, by the company's own description. A home-field benchmark is evidence, but it is evidence of fit to the home field.

The Hacker News thread, which pushed the story past 1,100 points, spent much of its energy on exactly that gap: a strong independent score, a cheaper price list, and a set of internal engineering claims that cannot be checked from outside. That skepticism is well aimed. It is also incomplete, because the cost claims are the part a builder can verify in an afternoon once access opens.

## The training run is a hardware story too

Underneath the model is a systems claim. SpaceXSI says Grok 5 is the first model trained on its new C++ stack, on 220,000 NVIDIA GPUs in 11 days, with the architecture designed around the GB300 NVL72 rack — 72 GPUs per rack, rated at 136 kilowatts each. The median rack ran at 86% of rated power during training, per the company, and its next model is already at 91%.

That number deserves a pause. Running a rack at 86% of its power rating as a median, not a peak, is a statement about utilization most labs do not make in public. It is also, again, self-reported. But it fits the pattern of the whole launch: the moat being advertised is not a secret dataset or a novel attention trick. It is vertical integration — custom kernels, custom parallelism, a custom serving engine, hardware run hot on purpose — converted into a lower price per task.

## What you cannot do yet

Access is the constraint. This is a beta: apply to join, enterprise customers talk to their account team, and the detailed model card is still upcoming, per SpaceXSI. There is no general-availability date in the launch post. The beta price is half the list price, which means the economics that make Grok 5 interesting are, for now, promotional economics. When the beta ends, the list price doubles from the beta rate and the 1M context option costs three times standard. The model you would build on is the list-price model, not the beta one.

That sounds like a reason to wait. It is, for production. It is not a reason to ignore the shape of the thing. A frontier lab just shipped a flagship with fewer parameters than its last one, looped the layers to buy depth, rebuilt its training and serving stacks in C++ and raw CUDA, and led with cost per task instead of a leaderboard. If the serving claim holds even halfway, the competitive pressure lands on everyone's margins, not just on Grok's rivals' benchmark tables.

The frontier used to be measured in parameters. Grok 5 is a bet that it will be measured in dollars per finished task. The loop is how they intend to win that bet. Whether they have is a question only an open API and an outside audit can answer — and neither exists yet.

Source: [Introducing Grok 5](https://spacexsi.com/news/grok-5)