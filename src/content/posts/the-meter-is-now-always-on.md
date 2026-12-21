---
title: "The Meter Is Now Always On"
dek: "Anthropic launched Opus 5.6 and Sonnet 5.6 at exactly their predecessors' prices. That sounds like the bill stays put. It isn't — one model costs about 10% more per task in Claude Code, thinking can no longer be switched off, and the launch window comes with doubled usage limits that expire on January 3."
date: 2026-12-21
image: "/images/the-meter-is-now-always-on.webp"
---
The interesting thing about Opus 5.6 and Sonnet 5.6 is not that they are smarter than Opus 5.5 and Sonnet 5.5. Every launch says that, and this one arrived at the top of Hacker News on December 21 with the usual benchmark table to prove it. The interesting thing is where the cost moved while the price list stood still.

Anthropic is explicit about the price list. Opus 5.6 costs $4 per million input tokens and $20 per million output tokens on the Claude Platform, the same as Opus 5.5, per Anthropic's launch post. Sonnet 5.6 costs $2 and $10, the same as Sonnet 5.5, and exactly half of Opus per token. If tokens were the product, this would be a free upgrade.

Tokens are not the product. Tasks are. And on tasks, the two models move in opposite directions.

## Same rate, different bill

Anthropic's own cost-per-task graphs, described in the launch post, split the pair. At default effort, Opus 5.6 outperforms Opus 5.5 at a similar or lower cost per task, per Anthropic. That is the good version of a same-price launch: more capability, no larger invoice.

Sonnet 5.6 is the other version. Anthropic says it pulls more tools into its context to be more thorough in coding work, and costs around 10% more at default levels in Claude Code. The per-token price did not change. The number of tokens the model decides to spend on your behalf did. The suggested remedy is also Anthropic's: set effort to Low for cost-sensitive work, which it says still produces stronger results than Sonnet 5.5.

That is a real trade, and it may be worth it. But notice what kind of decision it is. The vendor chose a default that spends more, and the customer who wants the old bill has to find the dial and turn it down. The price cut that never appears on a price list is the one you have to configure yourself.

There is a second dial that no longer exists. For both models, Anthropic says thinking is always on, and requests that turn it off will return an error. If you run Sonnet 5.5 without thinking today, the migration advice is to set effort to Low and raise `max_tokens`. Read that again. A workload that was deliberately configured to skip the expensive part now has to budget room for it. The meter is not just running. It cannot be switched off, only turned down.

## The launch window is subsidized

Then there is the calendar. Anthropic is offering up to twice the usage limits on eligible paid plans from December 21 until January 3 at 4 p.m. PT, for accounts created before December 21 at 10 a.m. PT, with a free banked reset for most existing eligible users, to be used by December 24. Sonnet 5.6 also becomes the default model on the Free plan.

None of that is sinister. Holiday limits are a gift. But they land exactly on the two weeks when everyone evaluates the new models, forms an impression of how far a plan stretches, and wires the defaults into their tools. The evaluation environment is twice as generous as the environment that follows it. Whatever your usage feels like this week, January 4 is the real number.

Fast mode makes the same point from the other direction. For Opus 5.6 on Google Cloud, with the native Claude Platform to follow, Anthropic prices speed at $8 per million input tokens and $40 per million output tokens — double the standard rate for up to 2.5x the speed, per the launch post. Time is now a line item with its own price. That is honest, and it is also an admission that the token price was never the whole bill. The bill is tokens, times effort, times tools pulled into context, times how fast you want the answer.

## What the benchmarks do and do not say

The capability claims are large, and they should be carried as what they are: Anthropic's table, at each model's highest effort setting unless noted. On the AA Intelligence Index v5.1, Anthropic reports Opus 5.6 at 65 and Sonnet 5.6 at 59, against GPT-6.3 Astra at 61, Gemini 4 Neon at 59, and Gemini Helium at 55. On FrontierCode 2.0 Main, it reports 57.6% for Opus 5.6 and 52.1% for Sonnet 5.6 at Xhigh effort, against 44.1% for Astra and 46.2% for Neon. On Terminal-Bench 4.1, 73.0% and 67.9% against Astra's 67.3%. Some rows are Anthropic's own runs or internal evaluations, and the post says so.

Context from the same Hacker News front page is useful here. A post published shortly before the launch, ["There's currently no reason to use Fable 5.2 or Opus 5.5"](https://micjm.com/blog/fable-5-2-and-opus-5-5/), argued from the Agent Duel leaderboard that Opus 5.5 was dominated on quality, cost, and time at once: Gemini 4 Neon scored 11 Elo points higher (1,062 vs. 1,051) at 46% lower cost per typical task ($1.15 vs. $2.14), per that analysis. That is one leaderboard's methodology, not a settled fact. But it names the gap the 5.6 generation has to close, and it is a cost-per-task gap, not a benchmark gap. Anthropic's launch post gives cost-per-task direction — similar or lower for Opus, about 10% higher for Sonnet in Claude Code — without the dollar figures that would let anyone check it against that $2.14.

The Hacker News discussion, which put the launch at the top of the front page within the hour, is treating this as a capability event. For builders, it is a billing event with capability attached.

## The model you pick is not always the model that answers

One more line in the launch post deserves a plain reading, because it changes what a model name means in production. The safeguards on both models cover biology, cybersecurity, cryptography, and, for Opus 5.6, a narrow slice of LLM pretraining research. In most cases, Anthropic says, a classifier redirects the request to an earlier model — Opus 5.6 requests to Opus 5, Sonnet 5.6 requests to Sonnet 5.5 for biology, and both to their 5.5 predecessors for cryptography — and Anthropic concedes the safeguards start conservative and will block some valuable work while false positives are reduced.

That policy was argued about here two days ago, and it does not need re-arguing. The operational point is narrower. A pinned model ID, `claude-opus-5-6` or `claude-sonnet-5-6`, is now a routing decision as well as a model. What you are billed for a redirected request, the launch post does not say. Anyone running these in production should ask, because the answer is part of the price.

## What to actually measure

For builders, the takeaway is practical: ignore the unchanged price list and measure cost per completed task on your own workload, at default effort and at Low, before the holiday limits expire and confuse the baseline. Opus 5.6 may genuinely be the free upgrade Anthropic describes. Sonnet 5.6 at default is a 10% raise in Claude Code, by Anthropic's own number, in exchange for thoroughness you may or may not need. Thinking is always on now, so any pipeline that had it off needs its token budget re-derived, not just its model string swapped. And if latency matters, fast mode doubles the rate — decide whether 2.5x speed is worth 2x price on your tasks, not in general.

The models got better. The price list did not move. Everything else did.

Source: [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)