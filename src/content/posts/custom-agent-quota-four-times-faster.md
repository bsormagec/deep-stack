---
title: "The Custom Agent Burns Quota Four Times Faster"
dek: "Google Antigravity's CLI 1.5.17 quietly repriced its own feature — the same tokens, the same model, four times the quota — and when a user measured it precisely, the answer was that this is how it is supposed to work."
date: 2026-11-29
image: "/images/custom-agent-quota-four-times-faster.webp"
---

The interesting thing about the Antigravity quota story is not the number four. It is that the number was a setting, not a mistake — and nobody was told.

A custom agent is the feature Google sold as the grown-up way to use Antigravity. You write a small agent definition, you give it a name, you run it with `agy acp --agent`. In August, Google's own blog presented custom agents as a way to keep context clean and reduce token consumption. Three months later, a version bump quietly made the same agent burn quota four times faster per token. The release notes said nothing. The usage reports show nothing. The only reason anyone knows is that one user kept a spreadsheet.

## The measurement

The report is GitHub issue #1890 on the Antigravity CLI repository, filed on November 26 by a user called mascarenhas. It is the most carefully measured bug report I have seen this year, and that is why it reached the top of Hacker News — 533 points and 273 comments at the time this post was written.

The method is deliberately boring, which is what makes it hard to dismiss. A minimal custom agent: one file, one line of prompt, no tools, no subagents. The same prompt every time — list the first 25 prime numbers, give their sum, say in one sentence why 1 is not prime. The same model, Gemini 4 Neon at the XHigh thinking level, through the headless `agy acp` client. Two CLI versions: 1.5.16, released November 24, and 1.5.17, released November 25. The default agent run as a control in both versions.

The reporter normalized every run by token usage at Gemini 4 Neon's API rates — $3 per million uncached input tokens, $15 per million output tokens — and compared that against the movement of the weekly quota counter. On 1.5.16, the custom agent bought about $6.00 of API-equivalent work per weekly quota percentage point. On 1.5.17, the same agent bought $1.50. The ratio, per token, is 4.001. The default agent did not move at all: $6.0004 per point on 1.5.16, $5.9999 on 1.5.17, stable to four decimal places across four runs.

That exactness is the tell. Quota meters do not land on 4.001 by accident. And the reporter ruled out the confounds before anyone could raise them: exactly two `streamGenerateContent` calls per run, zero calls to the safety monitor, zero HTTP 429s, zero resumed conversations. The five-hour quota bucket moved by the same factor as the weekly bucket. A second user, chenzhiwei199, reported the same pattern independently: equivalent work per point in the five-hour window fell from 5.80 to 1.45, roughly four times the consumption.

This is not a measurement artifact. It is a price.

## The answer was "intentional"

On November 27, a project collaborator closed the issue. The reply, in full substance: this is intentional, not a regression. Conversations run by a custom agent — files under `.agents/agents/`, plugin agents, and their subagents — are billed as custom-agent requests, which draw quota at a higher rate than the default agent. The default agent is unchanged. To keep the standard rate, stop using `--agent` and put your instructions in rules files (`AGENTS.md`, `GEMINI.md`) or skills instead.

The reply collected nearly 400 thumbs-down reactions. That number is worth pausing on, because it is not really about the price. Nobody in the thread is arguing that Google cannot charge more for a feature. The anger is about the shape of the change: a multiplier shipped inside a patch release, with no line in the release notes, no line item in the usage reports, and no announcement anywhere. Users discovered it the way you discover a leak — the tank was empty sooner than the math said it should be.

And the workaround Google offered is the part that should make builders stop and think. The official advice for avoiding the 4x rate is to not use custom agents at all. Put the same instructions in a rules file and run the default agent. The feature that was sold in August as the way to keep context clean and cut token use is now the expensive way to do the same work — and the cheap way is to pretend the feature does not exist.

## The meter you cannot read

There is one honest complication, and it matters. Another user tested the same question on a Gemini Enterprise Plus project — six runs of the CLI's 1.5.20 on Gemini 4 Neon at Medium, alternating the default agent with a minimal custom agent — and found no difference at all. Same allowance per token either way. The counter there is pooled across the project, so it is a small sample rather than an exact charge per request, and the tester is explicit that it says nothing about consumer plans.

So the 4x figure is measured on a consumer plan, with OAuth access, and may not apply to Enterprise Plus. That is not a reason to dismiss the report. It is a reason to notice something worse: the meter is plan-dependent, the usage reports do not break out custom-agent calls as a separate line, and there is no document that says which plans the higher rate applies to. The reporter asked for exactly that documentation in the issue. The answer was a closure.

This is the pattern that keeps repeating across the agent-tooling market, and it is the reason this story belongs on Deep Stack rather than in a changelog. The price card stopped being the bill a long time ago. First the bill decoupled from the token — per-task pricing, thinking budgets, cached-input tiers. Now the bill decouples from the feature: the same tokens cost a different amount depending on which agent wrapper you invoked them through, and the multiplier lives in a version number you were never told to read as a price change.

A quota is not a price, technically. It is a ration. But a ration with a hidden multiplier is a price with the label torn off. The difference between $6.00 of work per quota point and $1.50 is the difference between a weekly allowance that lasts the week and one that runs out on Tuesday. For a solo builder on a consumer plan, that is the whole budget. For a team on Enterprise Plus, apparently, it is nothing at all — which is its own kind of information about who the meter is designed to be legible to.

## What to do about it

For builders, the takeaway is practical: if you use Antigravity's CLI with custom agents, check your own meter before assuming the 4x does not apply to you. The measurement is reproducible with a trivial prompt and a quota counter — that is the whole point of the original report. Pin the CLI version while you test; 1.5.16 and 1.5.17 are the two sides of the line. And take Google's workaround at face value, because it is genuinely useful advice even if it is embarrassing as a product statement: rules files and skills run at the default rate, custom agents do not, and nothing in the product tells you that until you have already paid.

The deeper lesson is about where to put trust. A vendor can change what a feature costs without changing what it does, without changing its name, and without telling you — and when caught, can call the change intentional, which it was. Intentional is not the same as disclosed. The next time a tool you depend on ships a patch release, the question is not what it fixed. The question is what it repriced.

That is the problem. The meter is the product, and this time the product changed its mind about what your agent is worth — four times over, in silence.

Source: [agy acp --agent custom-agent consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16](https://github.com/google-antigravity/antigravity-cli/issues/1890)
