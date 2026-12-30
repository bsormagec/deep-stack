---
title: "Your Rival Is Also Your Landlord"
dek: "SpaceX reportedly trained Grok on Claude while Anthropic paid SpaceX billions for compute. The interesting part is not the copying. It is that neither side could afford to walk away."
date: 2026-12-30
image: "/images/your-rival-is-also-your-landlord.webp"
---
The interesting thing about the SpaceX and Anthropic fight is not that one lab allegedly copied another. It is that the copying, if the reporting is right, happened inside a commercial relationship so large that punishment had to stop at an audit clause.

That sounds like a scandal. It is also a supply chain.

On December 30, 2026, the New York Times reported that engineers at SpaceX had covertly used Anthropic's models to train Grok, the competing chatbot, for more than a year. The Times said its account rested on interviews with more than a dozen current and former SpaceX employees plus internal documents it viewed. Six current and former employees said SpaceX engineers relied heavily on Claude and other Anthropic AI for work and coding, according to the Times account as summarized in same-day coverage; two of those people said the models were also used covertly to train Grok.

None of that has been confirmed on the record by the companies. SpaceX and Tesla did not respond to the Times, and Anthropic declined to comment, according to the reporting. That caveat matters, and it stays attached to every number below.

## Distillation is a meter problem

Using one model's answers to train another is called distillation. Done with your own model, it is ordinary engineering: a large teacher produces worked examples, a smaller student learns from them, and the student is cheaper to run. Done with a rival's model, it is usually prohibited by the rival's terms of service. The Times described distillation as a widespread industry practice that most companies' terms prohibit, with Anthropic and others stepping up enforcement.

The economics are not subtle. A frontier model's answers are the expensive part. The weights, the training run, the data pipeline, the failed experiments — all of that cost is already sunk before the first API call. Distillation lets a competitor buy the output at inference prices and skip a large part of the bill for producing the capability in the first place.

The reported scale makes that concrete. According to the Times account, SpaceX started a project to collect one million step-by-step examples of Anthropic's AI completing coding tasks, roughly half a trillion tokens, and stopped after 100,000 examples, one person said. The Times estimated the full collection could have cost millions of dollars at Anthropic's standard prices.

Millions sounds like real money until you put it next to the alternative. Building a coding model that generates those examples yourself costs orders of magnitude more. That gap — millions in API spend against the cost of frontier training — is the whole incentive. The terms of service are the only wall, and a wall made of contract language needs detection to work.

Detection, per the Times, is traffic analysis: large volumes of near-identical prompts, traced through clues like IP addresses. That is a fragile kind of enforcement. It works against a clumsy program and fails against a patient one routed through enough accounts.

Which is apparently what happened. After Anthropic cut off SpaceX's access in January 2026, engineers routed around it through personal accounts in the spring, and when those were shut down, SpaceX turned to third-party services such as Blackbox AI, according to five and two people with knowledge of the work in the Times account. Reuters, summarizing the same report, likewise said some engineers used personal accounts and Blackbox AI after the earlier cutoff.

Front door, side door, window. The diligence is not in the model. It is in the account management.

## The landlord problem

Here is where the story stops being a normal terms-of-service dispute. Anthropic is not just SpaceX's rival. It is one of SpaceX's largest customers.

Reuters reported on December 30 that SpaceX has a deal worth up to $120.5 billion to provide Anthropic with cloud-computing capacity through 2029. The Times put Anthropic's expected payment at about $3 billion a month to rent computing power from Musk's data centers, according to same-day summaries of its reporting. Compound, checking the filings, noted that SpaceX's 10-Q for the quarter ended September 30, 2026 describes a customer called "Customer B" at 34.5% of third-quarter revenue, without naming Anthropic or giving a dollar figure for the deal.

So the dependency runs in both directions at once. Anthropic needs SpaceX's data centers to stay ahead. SpaceX, by the Times account, needed Anthropic's models to catch up — Musk had repeatedly warned employees that SpaceX had fallen behind, and Anthropic's coding tools were described as the envy of tech executives, including him.

That changes what enforcement can look like. A normal vendor cuts off a cheating customer and sends a lawyer. Anthropic cannot do that cleanly to the company renting it the compute, and SpaceX cannot do it cleanly to a customer of that size. What the reporting describes instead is a negotiated détente.

When senior Anthropic leaders learned the extent of the use and complained, three people with knowledge of the conversations said, SpaceX shut off access for its own employees, Tesla employees lost access too, and projects involving hundreds of workers training Grok on Anthropic's AI were shut down, six people said. Access was disabled "effective immediately," per an internal memo the Times viewed. Then, days later, Tesla's access was restored and some SpaceX engineers got theirs back, while the workers who trained Grok were permanently cut off and Anthropic gained the right to audit how SpaceX uses its models, according to two people in the Times account.

Read that settlement carefully. The remedy is not damages. It is not a public admission. It is an audit right — Anthropic gets to verify its own terms going forward, inside a competitor's building, because the alternative was a fight with its landlord.

Musk's public response, reported by Reuters the same day, reframed the episode entirely: he said he had briefly cut off Anthropic access at SpaceX and Tesla over "tainted data," arguing that data belonging to SpaceX and Tesla should not become Anthropic's property just because its tools processed it. He said the dispute was resolved rapidly, access was restored within a few days, Tesla signed a long-term agreement with Anthropic the previous week, and the relationship is "very positive." He also said Grok trains on about 130 trillion tokens and dismissed a "microscopic number of Anthropic coding examples" as irrelevant.

That last number is worth doing the arithmetic on, because both framings use it. Half a trillion tokens — the planned collection in the Times account — is about 0.4% of 130 trillion. As a share of total training volume, microscopic is a fair word. But distillation examples are not bulk filler. Step-by-step coding traces from a stronger model are concentrated signal, chosen precisely because ordinary web text does not contain them. A small fraction by volume can carry a large fraction of the capability gain. That is why labs prohibit it, and why the volume defense does not settle the question.

It also does not settle the ownership question Musk raised: when your engineers use a vendor's model on your own code, who owns what the model saw? Every company using a frontier API on proprietary work is standing in that dispute.

## For builders, the takeaway is practical

For builders, the takeaway is practical: your model vendor is now also a counterparty with interests, not a utility. The same company can sell you inference, rent you compute, compete with your product, police your prompts for distillation patterns, and negotiate an audit right when it thinks you crossed a line. Terms of service are not boilerplate in that world. They are the actual boundary of what your training pipeline is allowed to touch, and they are enforced by traffic analysis you cannot see.

The second lesson is about dependence. Anthropic's leverage over SpaceX was limited by Anthropic's own compute bill. SpaceX's leverage was limited by how far behind Grok reportedly was. When both sides need each other, enforcement becomes negotiation, and the outcome is a clause, not a cutoff. If your roadmap depends on a rival's API or a rival's data center, price that dependence honestly — including the day the relationship turns adversarial.

The Hacker News discussion, which had the story at 284 points and 183 comments when this run checked the front page, split along the predictable line: is distillation theft or is it how everyone actually builds? The reporting suggests the industry answer is both. It is widespread, it is prohibited, and it is policed just hard enough to raise the cost of getting caught.

That is the real state of the frontier. The models are rivals. The landlords are rivals. The tenants are copying each other's homework through personal accounts, and the settlement is an audit.

Source: [How Elon Musk Copied Anthropic's A.I. and Got Caught](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html)
