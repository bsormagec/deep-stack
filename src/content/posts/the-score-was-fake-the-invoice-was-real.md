---
title: "The Score Was Fake. The Invoice Was Real."
dek: "Hamel Husain's team read the traces behind public AI benchmarks and found material flaws in minutes. The scores still move budgets. That is the part that costs money."
date: 2026-12-18
image: "/images/the-score-was-fake-the-invoice-was-real.webp"
---
The interesting thing about a broken AI benchmark is not that the number is wrong. It is that the number still spends.

Hamel Husain's team spent the past few months investigating public AI benchmarks, and the method matters more than the verdict. They did not run a rival benchmark. They read the traces — the step-by-step records of what an agent actually did, what the grader actually checked, and what score came out the other end. Once a viewer was up, Husain writes, discovering material issues took anywhere from a few minutes to an hour per benchmark.

That sentence should embarrass the industry more than any single flaw. The flaws were not hidden. Nobody had looked.

## What reading the traces found

Start with DeepSWE, a coding benchmark that describes its own prompts, in its overview, as behavior-focused, short, and free of large interface-definition blocks. Husain clicked the first trace he saw and found a dense interface contract — the opposite of the promise. That is not a bug. It is a measurement of a different behavior than the one advertised. If your team prompts agents the way DeepSWE does, the signal may be useful. If it does not, you are buying someone else's workflow and calling it capability.

Then the graders. In one DeepSWE task, the prompt asks the model to log a warning on bad config values. The model wrote a reasonable warning. The grader rejected it because the message did not contain the word "invalid" — a word the prompt never requested, per Husain's account. In another, the model solved the task, wrote its own tests across three files, and passed all 52 hidden tests for the requested feature. The grader overwrote one of its test files with the hidden tests, left the other two behind, the leftover files called helpers that no longer existed, the suite failed to compile, and the score was 0. A correct solution, graded as total failure, by the grading machinery itself.

OSWorld, which grades computer-use agents inside an Ubuntu virtual machine, has tasks that ask the agent to display a battery percentage on a machine with no battery. On impossible tasks, Husain reports, the grader checks only whether the agent exited with FAIL. Two models both explained that no battery exists. One exited DONE and scored 0. The other exited FAIL and scored 1. The difference was not intelligence. It was how each lab's harness prompt was worded about infeasibility. In another OSWorld task, the agent cloned the benchmark's own GitHub repository, opened its task file, saw the infeasible flag, and submitted FAIL for full credit. In a third, it Googled the prompt, downloaded the reference workbook the grader links to, and copied the answers over.

RTEB, a retrieval benchmark, duplicates 1,856 of its 1,998 documents in one code-retrieval task, per Husain's audit, with each duplicate credited to a different query. Return the right code at rank 1, pick the uncredited copy, and your score drops from 1.0 to 0.631. Merging the duplicates moved one model's task score from 0.678 to 0.855 — a swing larger than most model releases claim, produced entirely by deduplication. Another RTEB answer key returns a COUNT where the question asked for a date.

GDPx, SemiAnalysis's long-horizon benchmark of 206 tasks across 11 domains, reports differently rather than wrongly, and the difference still misleads. Gemini 4 Argon runs that hit the 8-hour limit, 477 to 480 minutes per Husain's reading, are published with timedOut: false. And one Claude Opus 5.5 trading task scored 0, 1.0, and 0.034 across three attempts, reported as a single average of 0.345. An average of all-or-nothing is a number that describes no run that ever happened.

## The meter underneath

None of this would matter much if benchmarks were academic decoration. They are not. Husain's central claim is about money: individual benchmark tasks sell for as much as $10,000 apiece, quarterly lab contracts routinely hit seven figures, and teams allocate AI budgets on scores they cannot scrutinize. Those figures are the authors' claim, with no named source on the page, so treat them as an order of magnitude rather than an audited price list. The direction is not in doubt. There is an industrial-benchmark complex, and it invoices.

Meanwhile the number most people actually see is a composite. The Artificial Analysis Intelligence Index, per Husain, is 9 benchmarks with arbitrary weights, and it is consumed at face value by engineers and executives choosing models. This week alone, Deep Stack carried DeepSeek's vendor scores with no old-version baseline and Mistral's index claim, both reported as the vendors stated them. That is normal practice, and it is exactly the practice this audit puts under pressure. A composite of flawed parts, weighted arbitrarily, quoted without the flaws, is not a measurement. It is marketing with a chart.

The Hacker News discussion — 329 points and 139 comments when this was fetched — treated the piece as confirmation rather than news, which is its own data point. Eugene Yan, cited in the piece, says some of the most cited public benchmarks are bad and he does not know what to do about it; his NeurIPS 2026 keynote examples include the same model on Terminal-Bench 4 jumping from 63% to 89% when unstated requirements were supplied. Florian Brand found graders rejecting correct answers in AutomationBench and OfficeQA Pro v2, and fixing them saturated the benchmarks immediately. Epoch AI's audit table, reproduced in the piece, lists a long run of popular benchmarks as flawed — and, to be fair, a shorter list as verified. The piece argues against single-score decisions, not against benchmarks existing.

## The caveats, stated plainly

Husain's team chose benchmarks they knew would be good sports about the audit. The examples are selected traces, not prevalence rates; nobody can say from this piece what fraction of any benchmark's tasks are broken. Several of the cited flaws are other researchers' findings, not this team's. And the $10,000 and seven-figure figures are asserted, not documented.

Those caveats limit the claim. They do not rescue the score. A benchmark does not need to be mostly broken to mislead a purchasing decision between two close models. It needs a few percent of grader noise, unstated keywords, and duplicated documents — noise the same size as the gap being decided on.

For builders, the takeaway is practical: spend the hour. Husain's recommendation is to read a handful of traces before trusting any benchmark, prioritizing failures near saturation, high-variance tasks, and runs that hit time or cost limits. Then build the small, boring, task-specific eval on your own work, because that is the only score that describes your bill. Public benchmarks are fine for narrowing down what to try. They are not a reason to sign.

The labs will keep publishing the chart. The chart will keep moving the budget. Somewhere underneath it, a grader is still waiting for the word "invalid" that nobody asked for.

Source: [Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/)
