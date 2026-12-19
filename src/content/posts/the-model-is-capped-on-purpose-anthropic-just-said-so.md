---
title: "The Model Is Capped on Purpose. Anthropic Just Said So."
dek: "Anthropic will block pretraining research on its next Opus and has already slowed how fast its public models improve at AI research. Its internal models have no such limits. That asymmetry is the product now."
date: 2026-12-19
image: "/images/the-model-is-capped-on-purpose-anthropic-just-said-so.webp"
---
The interesting thing about Anthropic's new safeguards is not that a lab is restricting its model. Labs do that every week. It is that Anthropic is restricting the one capability that makes every other model cheaper to build — and saying so in plain language.

In a post published December 18, Sam McCandlish, Anthropic's co-founder and Responsible Scaling Officer, announced that starting with the next Opus model, Claude will block research on LLM pretraining: pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes. Since the launch of Claude Fable 5.2, Anthropic has also made targeted training changes to its publicly released models to slow how quickly each new model improves at LLM research and development. Both measures, in Anthropic's own words, are designed to keep public models from advancing substantially beyond the capabilities of Claude Opus 5.5 in this area.

Read that again. There is now a ceiling, it is deliberate, and it sits at a named model.

## The thing being rationed is efficiency

Anthropic's argument rests on a concept worth taking seriously: compute multipliers. A better algorithm can do the same work with fewer chips. McCandlish gives the arithmetic himself — a medium-size compute multiplier might halve the number of chips needed to train a model to a given level, and three such multipliers compound to divide compute demand by eight. Chips are physical and can be export-controlled. Multipliers are ideas. They can be found in cheap experiments, published in a paper, leaked in code, or carried out the door by a researcher changing jobs. Once shared, they cannot be recalled.

That is a real mechanism, and Anthropic is right about its economics. A multiplier that once took human researchers over a year to find might now, by Anthropic's estimate, be found by a state-of-the-art model in hours. If Claude can hand those ideas to anyone with an API key, then anyone can build a powerful model without safeguards, progress can outpace human control, and — Anthropic's third stated risk — China can close a lead Anthropic puts at rarely more than six to 12 months for US labs.

Notice what this framing admits. The scarce resource in AI is no longer just compute. It is algorithmic efficiency, and efficiency is deflationary: every multiplier makes the next model cheaper for everyone. Anthropic is proposing to ration the deflation.

## Two models, one name

The blocks will be visible, Anthropic says, and blocked work falls back to an earlier Claude model automatically in its apps, with API developers able to opt in. Most reinforcement learning and kernel work will not be blocked on the next Opus, though Anthropic expects to add more blocks to future models, possibly including RL. The training changes are different in kind: they are not triggered by requests, they are part of the model itself, limiting what it knows rather than how it acts. Anthropic says Fable 5.2 was at least as honest as a version trained without the changes in an internal evaluation, and within noise on hallucination, general coding, and traditional machine learning.

And then the sentence that set Hacker News on fire: Anthropic's internal research models do not have these limits. McCandlish does not hide from the implication — people might reasonably object that Anthropic is keeping a capability for itself. His defense is control: when Anthropic's models find a multiplier, Anthropic can guard it, test what it builds with it, and slow down. When a released model finds one for someone else, it cannot.

That sounds like a safety argument. It is also, unavoidably, a moat argument. The same policy that keeps multipliers from spreading keeps them concentrated in the one lab that already has them. Both things can be true at once, and builders should price both.

Anthropic has earned some of the suspicion it is now absorbing. McCandlish concedes that in June the company launched a safeguard that weakened Claude's responses without telling users when it affected their requests, before updating it to visibly fall back to an earlier model. Triggering that safeguard invisibly, he writes, was the wrong choice. A lab that has already shipped one silent downgrade now asks customers to trust that the new, admitted downgrade is exactly as narrow as described. That is a hard sell, and the market response arrived within a day.

## The backlash is a data point, not the lede

By Saturday afternoon the Hacker News front page carried four separate threads from this one announcement. The top story, at 1,465 points in the Algolia front-page listing at 20:58 UTC, was a post titled "Anthropic is becoming one of the greatest threats to scientific freedom," amplifying Yann LeCun. The second, at 1,276 points, was a new license: MIT + NO CLAUDE (MITNC-1.0), MIT-style terms for everyone except Anthropic, PBC — its affiliates, crawlers, training pipelines, and internal research models explicitly excluded from any rights. The repository, created December 19, had 983 stars when checked. A fourth thread, a Tell HN post at 486 points, described Opus 5.5 refusing ordinary computational-biology code with a safeguards flag — an anecdote, not evidence, but exactly the false-positive cost Anthropic itself predicts when it says the blocks will not be perfect and may flag work it did not mean to block.

The MITNC license is legally dubious — its own README notes it is source-available, not OSI open source, because the Open Source Definition forbids discrimination against specific persons or organizations. As law, it is a gesture. As a signal, it is precise: public builders are being asked to donate code, benchmarks, and prose into the commons while the lab that trains on that commons caps what the public can do with the result. Some of them have started writing the exclusion down.

## What it costs, and who pays

For builders, the takeaway is practical. You are now buying a model with a published ceiling in one domain, and the ceiling will move only when Anthropic decides it should. Blocked pretraining work falls back to an earlier model, which means the newest, most expensive tier is, for that work, a router to last generation. The training changes are invisible by design — there is no flag to inspect, only a model that improves more slowly at the thing you might be hiring it for. Anthropic says it delayed its next major pretraining run by at least six weeks for weight security and alignment, is testing a 14-day waiting period before using new frontier models on capabilities research, and would prefer laws applying to every frontier developer, with waiting periods of perhaps 60 to 90 days and government power to block training runs or releases. Voluntary restraint, in other words, is the floor Anthropic is asking regulators to build on.

None of this makes the safety case fake. A model that can design its successor without safeguards is a genuine risk, and compute multipliers really do spread like ideas, because they are ideas. But a policy can be sincere and still transfer value: every month the public ceiling holds at Opus 5.5 level while internal models advance, the gap between what Anthropic can build and what its customers can build becomes a competitive asset. The hedge writes itself, and it is the same one as always — open weights and local inference, where the ceiling is your hardware bill rather than someone else's policy. A model you run yourself cannot be capped by a blog post.

Anthropic says it expects this approach to be unpopular. It is right. The question builders should ask is not whether the cap is justified. It is whether they want their roadmap living under it.

Source: [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)
