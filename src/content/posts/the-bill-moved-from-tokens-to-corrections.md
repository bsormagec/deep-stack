---
title: "The Bill Moved From Tokens to Corrections"
dek: "A developer ran the same job through a frontier model and a local Qwen4. The local model was free — and thirty minutes slower. That gap is the whole story."
date: 2026-12-08
image: "/images/the-bill-moved-from-tokens-to-corrections.webp"
---
The interesting thing about Mikael Klabbet's experiment is not that a local model can now do a developer's job. It is that the job got done, the invoice said zero, and the cost showed up somewhere else entirely: in thirty extra minutes of corrections.

Klabbet, writing on his own blog on December 7, took a real work task — a feature spanning frontend and backend, one he estimated at one to two hours with his usual AI-assisted workflow, six to eight without it — and ran it twice. Once through Copilot's "auto" router, which resolved to GPT Terra 6.1, and once through Qwen4 35B A3B, the model Qwen released on Friday, December 4. Qwen4 is a 35-billion-parameter model with 3 billion parameters active per token, and it ran on his own machine. The GPT run cost 202 Copilot credits, about $2. The Qwen4 run cost nothing, if you ignore the $6,000 laptop it ran on.

That sounds like a win for the local model. It isn't. Not yet.

## Planning was a tie

Klabbet starts every task with a plan, and he sent the same planning prompt to both models. Qwen4 finished in four minutes and thirty seconds. GPT Terra 6.1 took five minutes flat. The plans were, in his words, almost as good — with one exception that matters more than the thirty seconds saved. Qwen4's plan missed the security parts.

Planning is the part of the job where the frontier model's advantage is supposed to be largest. It is the ambiguous, judgment-heavy work: deciding what a feature needs before anyone has written a line of code. A local model keeping pace there, thirty seconds faster, is the result that should make you sit up. The model that used to be the toy is now writing a plan that a working developer calls almost as good as the frontier's.

Almost, though, is doing a lot of work in that sentence.

## Implementation was not a tie

Once the plans were in hand, the two runs diverged. GPT Terra 6.1 finished the implementation in 58 minutes with 4 corrections. Qwen4 took 89 minutes and 10 corrections. A correction, in Klabbet's accounting, means he reviewed the output, found something wrong, and had to prompt the model again to fix it.

Here is the detail that keeps this from being a simple speed story. Qwen4 was not slower at generating code. Klabbet is explicit about this: the generation speed was comparable. The extra thirty-one minutes came from the corrections. And the corrections came from something narrower than "the local model is worse at coding." GPT was better at filling in the blanks of underspecified requirements. Klabbet's initial prompt assumed things without saying them, and GPT guessed what he meant more often than Qwen4 did.

"Qwen4 was not worse in generating code," he writes. "It was worse in guessing what I really wanted."

That is the sentence the whole experiment turns on. The frontier model's edge, in this task, was not raw capability. It was mind-reading — the accumulated, expensive ability to infer intent from a sloppy brief. The local model did the work fine. It did the wrong work more often, because the brief had holes in it and nobody had told it where they were.

## The security gap is the same gap

After both implementations were done, Klabbet ran Copilot Review on both results. The GPT code came back with zero issues. The Qwen4 code had two, both security-related. Both traced back to the same root cause: Qwen4 had not included the security checks in its original plan, so it never implemented them.

Two caveats belong here, and Klabbet states one of them himself. Copilot Review runs GPT under the hood, as his own footnote admits, so the zero-versus-two score is not an independent verdict. A GPT judge grading GPT code against Qwen4 code is a measurement with a thumb on the scale. But the underlying fact survives the caveat: the security items were missing from Qwen4's plan, and a plan is where security gets decided. A model that plans without the security section does not merely write less secure code. It writes code that looks finished while a whole category of work is silently absent.

This is the part of the local-model story that the benchmark tables never show. A benchmark measures whether the model can solve a defined problem. Real work is mostly undefined problems with holes in the brief, and the cost of those holes is paid in corrections — or, worse, in things nobody notices until production.

## The split is the meter move

Klabbet's conclusion is not "replace the frontier model." It is a split: use GPT for planning and Qwen4 for implementation. The frontier model does the ambiguous, judgment-heavy work — the plan, where the security sections live and the blanks get filled. The local model does the bulk generation, where it is already fast enough. His arithmetic from this one task says the split could cut token spend by 80 percent.

Eighty percent is his number from one task, not a measured month, and it should be read that way. But the shape of the idea is what matters, because it reframes the local model entirely. The question stops being "can the local model replace the frontier model" and becomes "which parts of the job actually need the frontier model." If the answer is "the planning, not the typing," then the frontier model becomes a specialist you rent by the minute, and the local model becomes the workhorse you already own.

That is also where the $6,000 laptop stops being a joke and starts being the real price tag. Klabbet is candid that his own spending frames the experiment: Claude alone would cost him $500 a month out of pocket, he writes, while Copilot's "auto" mode with its 10 percent discount lands him at $200 a month. The local model is "free" only if the hardware, the electricity, and the thirty extra minutes are all already paid for. For a salaried developer whose employer absorbs the token bill, that trade looks bad — and the top comment on the Hacker News thread says exactly that: an hour of a developer's time costs far more than any tokens, so why pay in time to save money. The counterargument in the same thread is that API-rate spending can run into many thousands of dollars a month for heavy users, and that locally runnable models have only crossed a viability threshold in the last couple of months, just as flat-rate plans start to look less guaranteed.

Both comments are right, which is why the experiment is worth more than its n of one. The developer whose employer pays the token bill and the developer paying $500 a month out of pocket are not making the same decision. The meter moved, but it moved differently for each of them. For one, the frontier model is still the obvious choice. For the other, thirty minutes of corrections is the price of never seeing a token bill again.

There is a version of this idea I would use, and it is Klabbet's split, with one amendment. The planning step is not just where the frontier model earns its $2. It is where the security decisions live, and where the underspecified requirements get nailed down. Write the brief properly — fill in the blanks yourself instead of paying a frontier model to guess them — and the local model's correction count should fall. Klabbet says as much: had he written a better prompt, with fewer holes, he assumes the result would have been much more even. The interesting follow-up experiment is not a faster local model. It is the same experiment with a complete brief.

For builders, the takeaway is practical: if you are evaluating a local model, do not benchmark it on generation speed. Benchmark it on corrections. Count how many times you have to go back, and what kind of thing you are going back for. If the misses are security sections and unspoken requirements, the fix is not a bigger model. It is a better plan, written once, by whatever model — or person — is best at guessing what you meant.

The local model is here. It just bills in minutes now, not tokens. That is the problem, and also the opportunity.

Source: [Local LLM Development is here?](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/)
