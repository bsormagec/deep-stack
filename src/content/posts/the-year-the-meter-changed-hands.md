---
title: "The Year the Meter Changed Hands"
dek: "OpenRouter's year in numbers says the customer stopped being the human at the keyboard. The bill now belongs to whoever owns the loop."
date: 2026-12-08
image: "/images/the-year-the-meter-changed-hands.webp"
---
The interesting thing about OpenRouter's State of AI 2026 report is not that usage exploded. It is who is doing the using now. Over twelve months, from December 2025 through November 2026, the platform processed 3.13 quadrillion tokens across 209 billion requests, according to the report itself. Tokens grew 25 times year over year. But the number that matters is the one about the customer: in December 2025, agentic API keys sent 19% of tokens. By November, they sent 79%. February 6 was the first day agents used more tokens than humans, and by the week of November 23 the gap was 8.3 to 1.

The human at the keyboard is no longer the main customer of the model. The agent is. And the agent buys differently.

## The request got 24 times longer

An agent does not ask a question and wait for an answer. It calls the model many times to finish one task, re-reading its own work at every step. In October, the average agentic request carried 86,200 tokens, against about 3,500 for a human key — roughly 24 times. Agentic keys averaged 112 turns per conversation against 6 for human keys, used a tool in 80% of requests against 1%, and waited a median of 8.5 seconds between requests against 47.

That shape of work changes what the bill is made of. Input tokens made up 99% of agentic usage in October, because the agent sends earlier instructions, files, and tool results back to the model at each step. And the price of re-reading your own work turns out to be the whole game: compared with a cached input token, the average uncached input token costs the end user nearly 8 times as much, and the average output token costs 28 times as much. So the industry spent the year doing one thing above all else — keeping the re-read context in the cache. The cached share of agentic input tokens rose from 55% in the week of December 1, 2025 to 91% by the week of November 9. Had cache rates stayed flat, OpenRouter says customers would have paid hundreds of millions more.

That sounds like an engineering detail. It isn't. The cache is now where the money is. The prompt you write is the cheap part. The context you keep warm is the bill.

## The price fell 84%. The bill rose 8.4 times.

From early January to late November, paid tokens on OpenRouter grew 52 times, paid spend grew 8.4 times, and the average price per token fell 84% — from $0.88 per million tokens in the first full week of January to $0.14 by the week of November 23. The report's own decomposition of that fall is the part worth reading slowly, because it is not the story anyone would have guessed. Cheaper successor models shaved just 3 percentage points off the total. Almost all of the fall came from three structural shifts in the traffic itself: prompt caching accounted for 33 points, traffic migrating to open-weight models for 28, and a more input-heavy traffic mix for 16.

In other words, the price did not fall because the labs got generous. It fell because the work changed shape — agents re-reading cached context through cheap open-weight models — and the blended average followed the traffic, not the price list. Labs rarely discount an existing model; they reset the price when they ship a successor, and seven of eleven major families did launch cheaper. But the traffic mix did the heavy lifting.

The Jevons paradox wobbled late in the year: since early October, weekly spend flattened for about six weeks even as paid tokens kept rising from 31 times January to 44 times. OpenRouter offers two readings and picks neither — developers got more disciplined about budgets, or ultra-cheap agentic models temporarily absorbed demand that would otherwise have gone to pricier tiers. A plateau is not a verdict. It is a question the next quarter answers.

## Open-weight won the tokens and lost the money

Open-weight models handled 73% of tokens in the week of November 9, and 78% by the week of November 23, up from 31% a year earlier. But closed-weight models still take nearly three-quarters of every dollar spent on the platform. The split holds across nearly every category of work: from October 1 to November 30, DeepSeek V4.1 Flash 1017 led tokens in 29 of 37 tasks, while Claude Opus 5.5 led spend in 18. In software implementation, the largest task by spend, V4.1 Flash 1017 took 33% of tokens while Opus 5.5 took 3.5% of tokens and 27% of spend.

And open-weight is not automatically cheap. That is the report's sharpest correction to a lazy assumption. Moonshot AI handled 4% of open-weight tokens yet captured 21% of open-weight spend, and in October a million tokens on Kimi K3 averaged $0.66 at blended effective rates — more than OpenAI's GPT-6.1 Sol at $0.53. Seven of the top ten open-weight labs by tokens are based in China, together accounting for 83% of open-weight tokens over the full period. DeepSeek led open-weight volume at 46% of tokens and spend at 31%, and V4.1 Flash 1017 alone handled nearly half of all open-weight tokens in the week of November 9, at a blended $0.02 per million tokens — about 30 times cheaper than Opus 5.5's $0.59.

The benchmark leaderboard and the traffic leaderboard barely agree. Of the ten highest-scoring models on the Artificial Analysis Intelligence Index, only Claude Opus 5.5 and Claude Sonnet 5.5 took more than 1% of OpenRouter tokens in November. DeepSeek V4.1 Flash 1017 ranked 19th, yet together with the original V4.1 Flash it handled more than a third of all tokens. Price explains the gap: models capable enough at a fraction of the cost win share.

There is a second durability lesson hiding in the model race. No model spends a full year at the top; some barely get two weeks. By October, 82% of all tokens went to models less than three months old, and 43% to models less than a month old. But open-weight models have one durability advantage: they can outlive their makers' deprecation schedules. DeepSeek retired V4 Flash from its own API when V4.1 Flash launched in September, yet third-party providers kept serving the weights, and V4 Flash 0731 still handled about 2% of all tokens in mid-November. With a closed-weight model, once the lab turns it off, it is gone. Fifty different providers served V4.1 Flash 1017 in November, with effective prices spanning nearly 17 times, from $0.0064 to $0.107 per million tokens. The same weights, fifty sellers, no single commodity rate — because speed, uptime, cache hit rates, and capacity decide where requests go, not the sticker price.

## The guardrail is the product now

The last part of the report is the one builders should read twice, because it describes what organizations actually do once the meter moves. The average paid account expanded from 3.2 models in January to 4.6 in November, and the top tenth of startups routed across 19 models and 8 labs in a single month. Accounts spending at least $10,000 a month used an average of 44 models, up from 23 in June. Multi-model routing is already the norm, and about 60% of organizations keep the majority of their usage on one daily-driver model with the rest fanning out to specific workloads.

And the control they reach for first is the spend limit, present in nearly half of all guardrails — yet in October, 95% of spend-limited keys stayed below 80% of their ceiling and only 2% hit it. Circuit breakers, not throttles. Zero data retention is the other default: accounts with ZDR enabled now account for 22% of total spend, up from 9% a year earlier.

The Hacker News discussion, at 178 points and 65 comments, focused on the agentic flip and the price decomposition — the two findings that reframe what a token bill actually is. The report's honesty cuts both ways: OpenRouter is one platform, not the whole market, and the report says so itself. The agentic-human split comes from a seven-signal classifier — a behavior label, not an identity. The 84% price fall is a blended average across a shifting model mix, not one model getting cheaper. And the Kimi K3 versus GPT-6.1 Sol comparison is October blended effective rates, one month, not a permanent verdict.

For builders, the takeaway is practical: the year the meter changed hands is the year the bill stopped being about which model you pick and started being about how your loop re-reads its own work. Cache rates, input-output ratios, and spend limits are no longer infrastructure trivia. They are the product decisions. The model is the commodity now. The loop is the customer.

That is the problem the next year has to solve.

Source: [State of AI 2026](https://openrouter.ai/state-of-ai/2026)
