---
title: "Open Is a Download Permission, Not a Hardware Promise"
dek: "A primer on open models that drew 1,335 points on Hacker News prices the tiers honestly: a frontier-class open model wants a rig in the high six figures, the in-between setups are five figures with compromises, and the cheap on-ramp is $10 to $20 of API credit. The word \"open\" tells you almost none of that."
date: 2026-12-25
image: "/images/open-is-a-download-permission-not-a-hardware-promise.webp"
---
The interesting thing about open-weight models is not that they are open. It is that "open" describes exactly one thing — permission to download — and almost nothing about what happens after the download finishes.

That is the honest core of "Getting Started with Open Models," an opinionated primer by abalashov that sat at number 13 on Hacker News at fetch time with 1,335 points and 183 comments, a day after it was posted. The author calls it quick-and-dirty, and it is. It is also the clearest map I have seen of a landscape this site has been circling all week, one gate at a time.

Earlier this week, a 95B model fit in 23 GiB on a laptop. Then GLM-5.4's open weights arrived at roughly 780 GB and fit nothing a normal person owns. Then a 26B reasoning model compressed to 4.8 GB, and the gate moved to its license. Then an old AMD card fit a Raspberry Pi, and the gate turned out to be the driver.

This guide is the map of all of those gates at once.

## Three parts, not one product

The primer starts by separating what the subscription bundles together: the harness, the model, and the inference API between them. The harness runs the agent loop, exposes tools, and manages context. The model generates tokens. The inference API, in the author's framing, is where the logging, guardrails, and retention decisions live.

That separation sounds like taxonomy. It is actually the whole argument. Once the three parts are interchangeable, the question stops being "which company's agent do I rent" and becomes "which meter do I want to stand under." A harness you run yourself, pointed at a model someone else serves, is a different economic object than the same model wrapped in a flat-rate subscription — even if the tokens coming out are identical.

Most people never see the seams, because the subscription hides them. The guide's first useful act is showing where they are.

## The tiers, priced

Here is the sentence the whole piece hangs on, in the author's own framing: "open-weight" just means available for download by anyone. It does not mean you can run it.

Serving a frontier-class open model like Kimi reasonably, he estimates, takes a commercial-grade 8xB300 rig running from the high six figures into the millions of dollars, depending on the exact configuration. That is his estimate, not a quote from a vendor, and he is careful to say specifics vary. But the order of magnitude is the point. The weights are free. The machine that makes them useful at commercial quality costs more than a house.

Below that sits the in-between tier: RAM offloading, lookup tables, and other techniques that cram models like GLM 5.3 Flash and DeepSeek V4.1 Flash into hardware individuals can plausibly own. His verdict is that these are still solidly five-figure setups, often with compromises that make them less than commercially viable beyond individual scale. That matches what this site keeps finding. The model fits. The fit is not the same as serving.

Then there is the tier that actually belongs to normal people: consumer hardware running magnitudinally smaller models. The author is blunt about the trade. They are useful below a complexity threshold and nowhere near the big models at long-horizon tasks. The skill, he argues, is developing intuition for where that boundary sits — SQL joins, commit summaries, and command flags on one side; sustained multi-step work on the other.

Three tiers. Three completely different bills. One word, "open," covering all of them.

## The cheap door is the metered one

The most counterintuitive part of the guide is where it tells beginners to start: not with local hardware, but with $10 to $20 of OpenRouter credit. One API, one balance, hundreds of models. Try the frontier-class open models on other people's hardware first, learn what they feel like, and only then decide what, if anything, is worth running yourself.

The daily-driver recommendation is the Flash tier — DeepSeek V4.1 Flash, GLM 5.3 Flash — smaller cut-down versions of frontier models that, in his words, heavily reward cache hits. His figure for how good they are is about 90% as good as the big models, and he flags it himself as an unscientific, made-up number. Treat it that way. The mechanism underneath it is real, though: when most of an agent's input is re-read scaffolding and tool definitions, a model that discounts cached input heavily changes what a day of work costs, at the same headline rate.

Then comes the argument the subscription user does not want to hear. API pricing looks expensive next to a $20-a-month flat rate, and against a subsidised subscription it is. His counter is that paying per token makes you a "tokenomist" — someone who learns which model fits which job, what a harness wastes, and where the cache saves you — and that this skill is preparation for the day the flat rates end or ratchet up. All subscriptions have limits, he notes. Nobody gives away unlimited inference for a negligible sum for long.

That is the meter argument stated plainly. The flat rate is not the real price of the work. It is a price someone is currently willing to lose money on, and building your workflow on it means building on a number that will move.

## The caveats are part of the value

This is a gist, not a benchmark paper, and it says so. The author calls his model picks N=1 anecdata, warns that the December 2026 version numbers will age badly within months, and admits his privacy argument for routed inference is an evidence-free belief rather than a finding. His benchmark section is essentially an instruction to stop reading benchmarks and judge outputs yourself, which is either wisdom or abdication depending on your temperament.

None of that weakens the piece. It is what an honest field guide looks like: one experienced person's map, labelled as one person's map. The numbers in it — the rig estimate, the five-figure middle tier, the $10 to $20 on-ramp, the made-up 90% — are his figures, offered as orientation, not measurement. A reader who treats them as verified prices will be misled. A reader who treats them as orders of magnitude will be roughly right, which is all a map owes you.

## What to actually do with this

For builders, the takeaway is practical: stop asking whether a model is open and start asking which of the three bills you are paying. The five-figure rig, with its compromises and its electricity. The per-token API, with its cache economics and its discipline. Or the subsidised flat rate, with its comfort and its expiry date.

Those are genuinely different commitments, and the industry's vocabulary works hard to blur them. "Open" blurs the first two. "Unlimited" blurs the third. The guide's contribution is refusing both blurs in one document a beginner can finish.

The weights being downloadable is the beginning of the decision, not the end of it. That was always true. It just took someone writing it down plainly, with prices attached, to make it obvious.

Source: [Getting Started with Open Models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0)
