---
title: "Same $8, Same $40. A Tenth of the Bill."
dek: "OpenAI kept GPT-6.3 Astra at exactly GPT-6.2 Astra's token price. The interesting number in the launch is not on the pricing page. It is the cost of finishing a task."
date: 2026-12-12
image: "/images/same-8-same-40-a-tenth-of-the-bill.webp"
---
The interesting thing about GPT-6.3 Astra is not that it is smarter. It is that OpenAI is now selling the flagship on a number the pricing page does not show.

On paper, nothing moved. OpenAI's announcement, published December 11, lists GPT-6.3 Astra at $8.00 per million input tokens, $0.40 per million cached input tokens, and $40.00 per million output tokens — unchanged, OpenAI says, from GPT-6.2 Astra. If you only read the rate card, this launch is a non-event. Same model family, same sticker, a point release with better manners.

That reading is wrong, and OpenAI knows it. The announcement's own benchmark section leads with cost efficiency, and its sharpest claim is not a score. On Terminal-Bench 4.1, OpenAI says, GPT-6.3 Astra beats Claude Fable 5.2 at approximately one-tenth of Fable's cost per task. Silicon Report, reading OpenAI's launch table, puts the figures at $4.40 per task for GPT-6.3 Astra against $49.98 for Fable 5.2, with scores of 67.3% and 65.8% respectively. Same $8 and $40 list rates on both sides, per Silicon Report's comparison. A gap of more than eleven times in what a finished job costs.

That gap cannot come from the price of a token. It can only come from how many tokens the work takes — fewer detours, fewer retries, fewer tool calls that go nowhere, a shorter path from prompt to done. The meter did not get cheaper. The model got thriftier inside the meter.

## The score is close. The bill is not.

Look at the rest of OpenAI's table and the pattern holds. On the AA Intelligence Index, OpenAI lists GPT-6.3 Astra at 64.0 against Fable 5.2's 64.8 — slightly behind. Silicon Report puts the cost of that index run at $6.13 for Astra against $26.54 for Fable. Roughly the same intelligence, roughly a quarter of the bill, by OpenAI's own accounting.

Elsewhere the scores do move. OpenAI reports 89.6% on Vals Code Migration against Fable's 85.8%, 78.9% on Terminal-Bench-Science against 74.6%, and 64.7% on Julius DeepFinance against 62.0%. FrontierCode-AA 2.0 is the one coding row where Fable still leads, 48.8% to 48.4%, per the same table. This is a vendor table, chosen by the vendor, and some rows are internal evaluations — OpenAI labels its data-science benchmark as internal in the table itself. Treat the exact figures as a claim to verify on your own workload, not as a measurement of it.

But the direction of the claim matters more than its precision. A year of flagship launches trained builders to compare two numbers: the benchmark score and the price per million tokens. OpenAI is now arguing, in its own launch post, that both numbers are the wrong unit. The unit is the task. What does a finished migration cost? What does a solved terminal problem cost? A model that is 2% smarter and 90% cheaper per completed job is not a slightly better model. It is a different budget line.

## Three times the usage is a price cut wearing a quota's clothes

The other numbers in the announcement point the same way. OpenAI says ChatGPT Plus, Pro, and Business users get 3× the usage compared with GPT-6.2 Astra, and that API serving is 25% faster across standard and fast modes. Neither is a token-price cut. Both are the same thing in practice: more finished work for the same subscription, less waiting for the same API call.

That is how frontier pricing moves now. The list price stays frozen — $8 and $40, level with Anthropic's flagship, per Silicon Report — because the list price is the number everyone screenshots. The real competition happens one layer down, in usage multipliers, serving speed, cache discounts, and tokens burned per task. A builder who budgets from the rate card alone will miss every one of those moves.

The long-context cliff is still there, and it still bites. Silicon Report, citing OpenAI's model page, notes that prompts longer than 272,000 input tokens move the whole request to long-context rates: $16 per million input tokens, $0.80 cached, and $60 output. The context window is 1,050,000 tokens by the same account. So the thrift has a boundary. Feed the model a quarter-million tokens of repository and the per-token price doubles before the model writes a word. Cost per task is the right unit, but it is not a forgiving one — it punishes exactly the bloated-context habits that agent loops encourage.

## The day-long task is the real product

Then there is persistent mode. OpenAI says the new mode, in Codex and the Responses API, gives Astra additional time to work through complex problems independently, sometimes for more than a day, testing approaches and revisiting assumptions. Native audio and video understanding arrives in the same release — OpenAI says Astra can now perceive motion and sound directly, rather than through transcripts and frames.

Persistent mode is where cost-per-task stops being a benchmark footnote and becomes the whole question. A model that works for a day is not billed like a chat reply. It is billed like a contractor. The only number that matters is what the finished job cost against what it would have cost another way — and whether the job was worth doing at all. OpenAI's one-tenth claim, if it survives contact with real workloads, is the difference between "let it run overnight" being a luxury and being a default.

The Hacker News discussion — 1,634 points and 916 comments at the time of writing, the largest AI thread on the front page — is right to be skeptical of vendor arithmetic. Cost-per-task figures depend on the harness, the retry policy, the effort setting, and which tasks the vendor chose to print. A tenth of Fable's cost on OpenAI's chosen bench could be a third on yours.

For builders, the takeaway is practical: stop comparing flagships by the rate card. Run your own ten tasks, count what each model actually spends to finish them — retries, tool calls, cached tokens, the long-context cliff included — and compare that. The sticker price is now the least informative number in the launch post, and OpenAI just told you so itself.

The price didn't move. That was never where the money was.

Source: [Introducing GPT-6.3 Astra](https://community.openai.com/t/introducing-gpt-6-3-astra-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732)
