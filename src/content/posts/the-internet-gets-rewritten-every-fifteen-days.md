---
title: "The Internet Gets Rewritten Every Fifteen Days. Almost None of It Is Published."
dek: "SID estimates LLMs produced an indexed public web's worth of output tokens every 15 days in 2026. The interesting number is not the flood. It is the 93 percent that is not output at all."
date: 2026-12-13
image: "/images/the-internet-gets-rewritten-every-fifteen-days.webp"
---
The interesting thing about AI outwriting humans is not the crossover. It is where the writing goes.

SID Research, in a November 2026 paper that reached the top of Hacker News on Sunday with 159 points and 136 comments at fetch time, tries to measure a claim that usually travels as a chart with no sources: that AI content will vastly exceed all human content. SID's answer is that it already has. By SID's estimates, LLM output tokens generated in 2026 alone surpassed the text on the indexed public web by early February 2026, and surpassed the entire accumulated stock of private human digital text — messages, email, documents, enterprise software — by late summer or early fall.

That sounds like a publishing story. It isn't. It is a meter story, and the meter is mostly not writing.

## Fifteen quadrillion tokens of output, two hundred quadrillion processed

Start with the scale, because the units do the work. SID triangulates three ways and lands on 200 to 230 quadrillion total tokens processed by LLMs in 2026, of which roughly 6.5 percent are output tokens — about 15 quadrillion, with SID's table putting 2026 output at 14.65 quadrillion. The top-down route divides an estimated $90 billion of global token spend, derived from Anthropic's S-1 revenue and Ramp's token-spend share, by a $0.40 blended price per million tokens taken from OpenRouter. The bottom-up route annualizes disclosures from ten providers and gets 206 quadrillion as a deliberate lower bound. The third route, correcting TokensPerDay with China's official disclosures, gets about 225 quadrillion.

Against that, SID estimates the indexed public web at about 602 trillion text tokens, built from Common Crawl's 104 billion unique pages and Villalobos et al.'s earlier estimate that Common Crawl covers roughly a quarter of the indexed web. Private human digital text is larger: about 8.1 quadrillion tokens by SID's scaling of Villalobos et al.'s deep-web estimates, for a total human stock near 8.7 quadrillion.

Divide 14.65 quadrillion output tokens by 0.602 quadrillion public-web tokens and you get the headline: a public web's worth of output roughly every 15 days. If growth merely slows from this year's roughly 5x to 3x annually, SID projects 44 quadrillion output tokens in 2027 and 130 quadrillion in 2028 — a public web every five days, then every two.

## The output is the small part of the bill

Here is the number builders should sit with. Output is only about 6.5 to 7 percent of processed tokens in SID's 2026 estimate, down from an estimated 15 percent in 2021 in SID's table. The rest is input and cached tokens: prompts, tool results, retrieved documents, and above all agents re-reading their own work.

That is the same shape OpenRouter reported for its own platform earlier this month, where agentic traffic dominated token volume and most agentic input came from cache. SID's global estimate says the pattern is not a platform quirk. The customer stopped being a person typing a prompt and became a loop that reads far more than it writes. When people say AI is writing the internet every fifteen days, the accurate version is less quotable: AI is reading, re-reading, and discarding the equivalent of many internets, and writing one as a by-product.

For builders, the takeaway is practical: optimizing output length is optimizing the small slice. The bill lives in context — what you put in, how often the loop re-reads it, and whether the cache stays warm. A model that writes half as much but re-reads the same transcript twice as often is not cheaper. It just looks cheaper in the demo.

## Where does fifteen quadrillion tokens of writing go?

SID's most interesting observation is that most of this output is not landing where human text lands. The indexed public web's growth rate has fallen, by SID's Common Crawl figures, from 13 percent in 2024 to 11 percent in 2025 to about 8 percent annualized in 2026 — the lowest in a decade — even as LLM output grew 6x, then 15x, then 5x over the same years, per SID. If models made web content easier to write and sites easier to build, the public web should be accelerating. It is decelerating.

SID offers two readings, and is honest that both may be true. The first is boring: web growth naturally tapers as internet adoption approaches equilibrium. The second is the one worth watching: LLM output may be substituting for human text rather than adding to it. People ask a model instead of visiting a site, so fewer sites, articles, posts, and emails get created. The writing still happens. It just happens inside a session, for an audience of one, and then it is stored — or not — as a trace.

SID expects most output tokens will in fact be stored, for two reasons it states plainly: storing tokens for a year is, by its estimate, three to four orders of magnitude cheaper than generating them, and storage is how agents avoid duplicating work and re-litigating human decisions. That is the quiet infrastructure consequence. The scarce resource stops being generation and becomes retrieval: which of the fifteen quadrillion tokens were worth keeping, and can the next loop find them before it pays to regenerate them?

## The error bars are the honest part

None of these numbers is measured. All of them are estimated, and SID says so. The public-web figure inherits Villalobos et al.'s confidence interval of 130 trillion to 2.1 quadrillion tokens; at the upper bound, SID notes, the interval stretches from 15 days to 62 days. China's reported 500 trillion tokens per day as of June 2026, per Chinese government disclosures cited by SID, is roughly two-thirds of the global total and, in SID's own words, near impossible to verify; if China is really at its March level of 140 trillion per day, the interval becomes 19 days instead of 15. Doubling the assumed writing rate of the world's one billion knowledge workers delays the private-text crossover by only about four and a half months, per SID's sensitivity analysis.

That robustness cuts both ways. The exact day count is soft. The direction is not. Even stacking conservative assumptions moves the crossover by months, not years, because the two sides obey different constraints: human text scales with population and literacy, which are flattening, while LLM output scales with inference capacity, which Emberson and Sevilla estimate is growing about 3.4x per year before efficiency gains.

The Hacker News discussion, predictably, fought over whether output tokens count as writing at all when so much of them are reasoning traces, tool calls, and code that never reaches a reader. That objection is correct and also the point. The crossover was never about literature. It is about which process produces the text that other processes consume.

Humans wrote for thirty years to accumulate the stock. The machines now produce that stock as overhead, every couple of weeks, mostly for each other. The public internet is no longer the main place text happens. It is the small, slow, indexed residue of a much larger conversation nobody publishes.

Source: [AI is writing the equivalent of the public internet every 15 days](https://www.sid.ai/research/llm-output-vs-human-text)
