---
title: "The Price List Didn't Move. The Token Count Did."
dek: "Google's Gemini Helium does not win by cutting the rate. On Google's own numbers, it wins by spending fewer tokens to do the same work. That is the meter most price comparisons never show."
date: 2026-12-18
image: "/images/the-price-list-didnt-move-the-token-count-did.webp"
---
The interesting thing about Gemini Helium is not that Google shipped another fast model. It is where Google says the saving lives.

Not in the price list. In the token count.

Google introduced Helium on December 18 as its model for high-volume workloads, parallel subagents, and complex everyday tasks. The headline rate is $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million-token context window, per Google's announcement. Those numbers are easy to compare. They are also, on Google's own account, the least interesting numbers in the post.

The claim that matters is this: at its default thinking setting, Helium matches Gemini Hydrogen's top intelligence score while using over 40% fewer output tokens, per Google. Read that sentence carefully. Default against top. It is not a like-for-like setting comparison, and Google does not present it as one. But the direction is the story. A model that talks less bills less at the same rate, because output tokens are the expensive side of the meter — five times the input rate on Helium's own price list.

That sounds like a pricing story. It isn't. It is a verbosity story with a price attached.

## The saving is in what the model does not say

Google's internal live coding tests are where the money claim gets specific. At medium thinking, Helium lowers estimated costs by 20% to 30% versus Hydrogen, and at xhigh it completes coding turns up to two times faster, per Google. Those are Google's tests, on Google's workloads, with no independent re-run yet. Treat them as a vendor claim, not a settled result.

The mechanism underneath is more believable than the percentages, because Google describes behavior, not just scores. In its internal evaluations, Helium cuts unrequested actions by more than half and fabricated claims nearly in half versus Hydrogen, flagging unverified details before editing. In live internal coding tests, it reduces repeat file reads by 54%, and developers cancel or revert its edits 40% less often, per Google.

That is the real bill. An agent that re-reads the same files, rewrites code nobody asked it to touch, and gets reverted is not cheap at any per-token rate. It is burning input tokens on context it already had, output tokens on edits that get thrown away, and a human's time on the revert. A model that does less of that is cheaper in a way no rate card captures.

For builders, the takeaway is practical: when you compare two models for agent work, the per-million-token price is the floor of the calculation, not the calculation. Tokens per completed task, re-reads per session, and revert rate are the rest of it. Google is now selling on exactly those numbers, which tells you where the cost actually sits.

## The scores, carried as vendor-reported

This post lands hours after this morning's piece on Hamel Husain's audit of public AI benchmarks — graders rejecting correct work, duplicated documents, answer keys agents download. So every score below gets carried the way that audit says scores should be carried: named, sourced, and not treated as settled.

On Artificial Analysis Intelligence Index v5.1, Helium scores 55 at xhigh thinking, up from 50 for Hydrogen, per Google citing Artificial Analysis. On Arena's Code Arena WebDev leaderboard, it climbs to 1,755 from Hydrogen's 1,699, per Google citing Arena, and Google calls it the fastest model in that top 10. On Arena's Agent Arena Index, Helium at xhigh scores 1,284 against Hydrogen's 1,265, finishing tasks in 43% less median time at a 17% lower median cost per task, per Google citing Arena — roughly half the median cost of larger competing models, $1.25 versus $2.42 per task on Google's figures.

Those are better-sourced than a pure internal claim, because Arena and Artificial Analysis are outside Google. They are still launch-day numbers selected by the vendor for the launch post. The Agent Arena cost figure is the one worth watching, because cost per task is the unit that actually hits a budget. If $1.25 holds up outside Google's selection, it matters more than the 19-point index gap.

Then there is the number Google published that cuts against its own headline. On SWE-sweep, which measures repository-wide bug discovery and fixing, Helium scores 9.1% against Hydrogen's 5.3% with the mini-SWE harness, and 18.9% against 13.5% with the Antigravity CLI harness using parallel subagents, per Google. Better than Hydrogen. Still low in absolute terms. A model that finds and fixes roughly one bug in five on the friendlier harness is a useful subagent. It is not an autonomous engineer, and Google's own table says so.

The same honesty applies to TrustyWebBench v1.8, Google's internal secure-code evaluation, where Helium scores 7.5% against Hydrogen's 1.5%, per Google. Five times better, and still under one in ten. Relative gains on small bases are how launch posts are written. Absolute numbers are how systems behave.

## Built to be the worker, not the planner

The positioning is the other honest part of the announcement. Helium is pitched as the parallel subagent — research, file lookups, scoped edits, bug fixes — while a larger model like Gemini Neon plans and coordinates, per Google. It is also the default model for the Gemini agent Google launched earlier this week, and it rolls out today across the Gemini API, AI Studio, Antigravity, Gemini for business, and the Gemini app, per Google.

That division of labor is where the economics work. Planning is a small number of expensive tokens. Execution is a large number of cheap ones — if the executor is disciplined. Twenty-five parallel Helium testers hunting bugs while Neon triages, in Google's own demo, is a swarm whose bill depends entirely on whether each worker stays scoped. A verbose, re-reading, over-editing worker model makes the swarm a bonfire. A terse one makes it a tool.

Google also reintroduced a minimal thinking level in the API for latency-sensitive routing, per the announcement. That is a small detail with a real consequence: thinking tokens are output tokens, and output tokens are the $7.50 side of the meter. Giving developers a lower floor on thinking is giving them a lower floor on the bill, for the high-volume calls where the answer is mostly retrieval and formatting.

## What would prove it

None of this is verified yet. The 40% fewer output tokens, the 20% to 30% estimated cost reduction, the 54% fewer repeat file reads — all Google internal, all launch day. The benchmark scores are vendor-selected. The comparison that anchors the headline, default thinking against Hydrogen's top score, is not like-for-like.

What would prove it is boring: run your own agent workload on Helium and Hydrogen at the same thinking level, and count tokens per completed task, re-reads, and reverts. Not the score. The invoice.

That is the shift Google is pointing at, whether or not its percentages survive contact with your codebase. The industry spent two years competing on the rate card. The bill was never only the rate. It was how much the model said, how often it re-read, and how much of its work a human threw away.

A model that talks less bills less. Google just put that on the price list's front page.

Source: [Gemini Helium: fast AI for high-volume workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
