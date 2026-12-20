---
title: "The Price per Token Is the Wrong Price"
dek: "Claude and its rivals can charge the same rate per token and still produce wildly different bills. The difference is how many tokens the model spends getting to done."
date: 2026-12-20
image: "/images/the-price-per-token-is-the-wrong-price.webp"
---
The interesting thing about Claude's API pricing is not that it is expensive. It is that the price list hides where the expense lives.

Compare the rate cards and Anthropic looks ordinary. In Lukas Schwab's December 15 analysis, Claude Fable and OpenAI's Astra both sit at $8 per million input tokens and $40 per million output tokens, figures he links to OpenRouter's listings. Same shelf, same sticker. A builder comparing providers on that basis would call it a tie and move on to benchmarks.

Then the invoice arrives, and the tie is gone.

## The denominator moved

Schwab's argument starts with a chart most builders have seen: Artificial Analysis plots its Intelligence Index against the cost of running its full evaluation panel, with cost on a logarithmic axis. Log scales are honest mathematics and terrible shopping. They compress the expensive end of the market until a model that costs several times more looks like it costs a little more, because on a log axis equal distances mean equal ratios, not equal dollars.

So he replotted it the way a buyer actually experiences it: cost per task, on a linear scale, with bands showing which provider leads at each budget. The picture changes character. In his reading of the Artificial Analysis data, if you want to spend anywhere between $0.25 and $25.00 on an Intelligence-Index-shaped task, OpenAI's models offer the most intelligence for the money across that whole range. Only Claude Fable 5.2 sits on the cost-intelligence frontier at all, and only because it holds the highest index score. Past the OpenAI band, Fable 5.2 buys you +0.74 index points over GPT-6.3 Astra, per Schwab's calculation from the same data, for 4.3 times the price.

Every other Claude model, in his plot, is beaten on cost and intelligence at the same time by something else. His worked example: instead of reaching for Sonnet 5.5 at high effort through the API, his table suggests GPT-6.2 Sol at max effort, which he calculates as +20 index points and 38% cheaper per task.

That sounds like a pricing scandal. It isn't, quite. It is a units problem.

## Same rate, more tokens

The mechanism is sitting in plain sight in Schwab's own numbers. If Fable and Astra charge the same $8 and $40 per million tokens, a 4.3x cost-per-task gap cannot come from the rate card. It comes from volume. Claude models, as he puts it, use many, many more tokens to complete the same work, and Artificial Analysis publishes the tokens-per-task figures that drive his cost numbers.

This is the part of model pricing that rate cards are designed to make you ignore. A token price is a price for a unit the seller controls the consumption of. The model decides how long to think, how much to re-read, how many tool calls to make, how verbose to be on the way to an answer. Two models at identical per-token prices can be different products economically, the way two taxis at the same per-kilometre rate are different products if one of them takes the scenic route every time.

Effort settings make this worse, because they turn the scenic route into a dial. The Hacker News discussion of Schwab's post surfaced the sharpest version of the point: one commenter noted that even at low effort, Fable runs about 40% more expensive per task than Astra at extra-high effort in the Artificial Analysis data, and that Opus 5.5 on low costs more per task than Sol on max. Read that again. The cheapest setting on one side of the market costs more than the most expensive setting on the other, for roughly comparable work. The effort dial and the provider choice are the same decision, priced in the same currency, and almost nobody budgets them together.

## The caveats are real, and they cut both ways

None of this should be read as settled measurement, and Schwab does not pretend otherwise. He calls benchmarks a notoriously sloppy way to discuss capability, notes that the Vals Index ranks Claude more competitively than Artificial Analysis does, and labels his own conclusions dubious. A cost-per-task figure built on a benchmark panel inherits every flaw of that panel: the tasks are not your tasks, the harness is not your harness, and a model that behaves differently when it smells a benchmark will spend differently in production.

The Hacker News thread pushed exactly there. One commenter cited agentduel.com leaderboard data from real coding-harness work where Opus came in at $2.08 per task, against $1.54 for Neon and $2.65 for Astra — a much narrower gap, and in Astra's case a reversal. That is one commenter's cited dataset, not an audit, but it makes the honest point: change the task distribution and the ranking moves. Cost per task is not a property of a model. It is a property of a model, a harness, an effort setting, and a workload, measured together.

The subscription side of the market muddies it further. Several Hacker News commenters described burning through subscription quotas whose API-equivalent value dwarfed the flat monthly fee — one put a $200 monthly plan's usage at $7,000 to $8,000 a month by the product's own usage meter. Those are anecdotes, not verified figures, but the direction is consistent with Schwab's own footnote: he guesses the subscription plans are the real loss leaders, and that competitors may be artificially cheapened by subsidies rather than Anthropic being uniquely greedy. Both can be true. The API price can be the honest price of inference while the subscription is a land grab, which would make "don't pay API rates" less an accusation than a description of where the subsidy sits.

## What to measure instead

For builders, the takeaway is practical: stop comparing models on dollars per million tokens. That number tells you the rate of the taxi meter and nothing about the route. Measure cost per completed task in your own harness, at the effort setting you actually ship, on tasks that look like your production traffic, and include the retries. A model that finishes in one pass at a higher rate can be cheaper than a frugal model that needs three attempts and a human review.

The same logic applies to routing. If a cheaper model handles the routine 80% of tasks and the expensive one is reserved for the cases where its extra tokens buy a measurably better outcome, the blended cost per task is a design decision, not a market fate. Schwab's table of cheaper substitutes for each Claude configuration is really a routing table wearing a price comparison's clothes.

And treat effort as a budget line. Every step up the effort dial is a decision to buy more tokens per task. Sometimes that purchase is worth it. It should never be invisible.

The rate card is not lying. It is just answering a question nobody should have asked.

Source: [Don't Pay Claude API Rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html)
