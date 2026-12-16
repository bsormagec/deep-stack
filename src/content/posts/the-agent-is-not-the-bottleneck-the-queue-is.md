---
title: "The Agent Is Not the Bottleneck. The Queue Is."
dek: "An engineer merging 100 pull requests a day says the scarce resource is not model output. It is the human review queue the output lands in — and the discipline is knowing when to stop the loop."
date: 2026-12-16
image: "/images/the-agent-is-not-the-bottleneck-the-queue-is.webp"
---
The interesting thing about autonomous coding agents is not how much code they can produce. It is where the code goes next. Production got cheap. Admission did not. Every pull request an agent opens still has to be reviewed, built, merged, deployed, and absorbed by users, and each of those steps has a capacity the model does not control.

That is the argument in Jonathan Nen's "Principles of Loop Engineering," which reached 438 points and 292 comments on Hacker News at the time of this writing. Nen builds agent loops at Pyn — systems that work autonomously, evaluate their own results, and correct course, repeatedly. His nine principles are less a celebration of autonomy than a set of brakes. The first one is backpressure, and it is the whole story in miniature.

## Backpressure is the honest metric

Backpressure is the slow end of a system telling the fast end to wait. In Nen's setup, by his own description, the slow end is him, reviewing and merging. His rule is blunt: each loop gets a limit L on open pull requests, and when the queue reaches that limit, the loop pauses. Bugfix, patching, monitoring, and FIXME loops each have their own cap, because, he writes, any one of them would fill the queue by lunchtime if allowed.

That sounds like project management. It isn't. It is an admission about where the cost moved. A loop without a cap does not produce more merged work; it produces a deeper backlog, more merge conflicts, and more stale branches that someone eventually has to untangle. Nen's example figure is a queue with 500 pull requests piled up — at that depth, he argues, you are inviting conflicts and a logjam, not shipping faster. The tokens were spent either way. The question is whether they bought merged changes or inventory.

His throughput formula makes the arithmetic explicit. Throughput T equals review capacity C divided by one minus the automerge ratio A. On the day Nen reports merging 100 pull requests, 23 automerged and he merged the other 77 by hand: 77 divided by (1 − 0.23) is 100. When he later lifted throughput to 200 a day, he says it was not by reviewing more — he was reviewing less — but by improving the automerge process so a larger share cleared without him.

Read that formula carefully, because it cuts both ways. It says the only way to scale output without scaling reviewers is to raise the share of changes nobody reads before they land. That is not a free lunch; it is a transfer of trust from review to the machinery around review — evaluators that decide how many eyes a change needs, graders that check whether a pull request description matches its diff, and hard stops for changes to architecture, security, or interfaces, which in Nen's system wait for him regardless. The formula is an identity, not evidence that the merged work was good. What it proves is narrower and more useful: if your automerge ratio is low, buying a faster model buys you a longer queue.

## The loop has to be able to say no

The remaining principles are variations on that theme. One owner per output, so two agents do not oscillate over the same file, each undoing the other and burning tokens for no gain — Nen calls that outcome unstable and wasteful in the same sentence, which is the right order. Where ownership cannot be guaranteed, which he concedes is most coding work, merge-conflict rate becomes the proxy signal, and crossing a threshold pauses the loop.

Feedback speed gets the same treatment. A loop that learns about a regression late keeps building on top of it, so by the time the measurement arrives there is more to revert. Nen's shortest loop is lint rules firing from a hook after every file write, with each error message phrased as a prompt the agent fixes in the same flow. Then the build: at 100 pull requests a day, he reports, the CI his team had in January added up to more than 13 hours of builds, and over a few weeks they cut build time from ten minutes to ninety seconds. Then a "cold read," where an agent that has not seen the pull request description describes the change from the diff alone and a judge grades the agreement. By his numbers, pull requests graded C or worse fell from 33% in September to 15% a month later and 8% in November.

Those are one practitioner's self-reported figures from one company, and they should be read that way. There is no independent replication here, no control group, and the grade is assigned by another model. But the direction of the spending is the point. None of that money went to a bigger model. It went to lint hooks, build runners, graders, and queue caps — the plumbing that decides whether agent output becomes software or backlog.

Two principles deserve more attention than they usually get. A loop has to be able to subtract: if no loop can remove code, deprecate a feature, or clear stale backlog, the system only ever adds, and agents are very good at adding. And a loop cannot rewrite its own instructions; a different loop can. The agents that review a pull request did not write it, the review runs on a different model, and the documentation loop never saw the tasks that produced the changes it documents. Separation of duties is an old idea. It turns out autonomous systems need it for the same reason accounting departments do.

## The harness is the real payroll

The most expensive sentence in the piece is easy to skim past. Nen writes that half of every day goes to the harness — the instructions, tools, markdown files, databases, and MCPs that guide the agents, kept in the same monorepo as the product so a fix to the code and a fix to the instructions ship the same way. Support documentation, patching, and customer-reported bugs run without him. The macro direction does not.

That is the honest cost accounting most agent stories skip. The subscription is the visible line item. The harness is the payroll: half an engineer's day, every day, maintaining the system that maintains the system, plus the review capacity that caps throughput, plus the CI bill that scales with pull request volume. Nen is explicit that this pays back, and pays back more with every model release. He may be right. But it pays back to the person who built the harness, which is a different claim from "agents make development cheap."

There is a fair objection, and the Hacker News discussion made versions of it: backpressure, feedback latency, kill switches, and separation of duties are control theory and operations practice wearing new names. True, and not really a rebuttal. The principles are old because the failure modes are old. What changed is the speed of the fast end. When producing a change took a human a day, the queue regulated itself. When a loop can produce changes by lunchtime, the regulation has to be designed, numbered, and enforced by the system itself — a cap L, a conflict threshold, a grade below which nothing automerges, and a kill switch a human can pull by hand, which Nen compares to Toyota's andon cord.

For builders, the takeaway is practical: before adding another agent, measure the queue it will feed. If review capacity is the constraint, the next dollar belongs to automerge criteria, faster builds, and feedback that arrives in seconds instead of days — or to a cap that stops the loop from converting tokens into inventory. An agent that cannot be paused is not autonomous. It is just unmetered.

The model was never the bottleneck. The queue was, and the queue is us.

Source: [Principles of Loop Engineering](https://jonathannen.com/principles-of-loop-engineering/)
