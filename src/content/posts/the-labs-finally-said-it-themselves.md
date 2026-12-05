---
title: "The Labs Finally Said It Themselves"
dek: "Anthropic and OpenAI signed the same statement about a weakness their unreleased models found. The disclosure is the news — and the bill is the migration."
date: 2026-12-05
image: "/images/the-labs-finally-said-it-themselves.webp"
---
The interesting thing about the joint statement is not the weakness. It is the signature line.

Anthropic and OpenAI compete on everything: benchmarks, pricing, talent, the definition of the frontier itself. On December 5 they published the same words, on the same day, about the same discovery. Researchers at both labs, separately, while testing unreleased models, found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed. That is the whole statement, more or less — and it is the first time either lab has said any of this in its own voice.

For a week, this story has been told by everyone except the people who found it. On November 30, a report of Anthropic's presentation at an MIT lattice workshop set off the rumor that a lab was sitting on a break in deployed cryptography. On December 2, the NSA told National Security Systems owners to immediately accelerate the move to post-quantum cryptography, and referred to discoveries that "frontier SI companies" had responsibly disclosed. On December 3, Cloudflare committed to being fully post-quantum in 2027, and eight companies — Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle — signed a joint statement backing the migration. Every chapter so far has been someone else describing what the labs found. This one is the labs describing it themselves. That is the news.

## What the statement actually says

Read it plainly, because the plain reading is the story. The weaknesses were found by unreleased models — models the public cannot test, probing mathematics the public cannot see. Both labs reported the findings promptly to the US government and have been working closely with it since, including "close consultation on what to disclose and when." The government referred to the discoveries in its December 2 announcement. The statement does not name the cryptography affected, does not describe the method, and does not give a timeline. Access to the findings is restricted. Security around the labs' most capable models has been tightened. Methods and exact discovery timelines will not be published.

Two reassurances sit in the middle of it, and both are worth taking exactly as written. The weaknesses do not affect NIST's post-quantum standards, and they are not an immediate threat to the public. The new standards rely on different mathematics that does not share the same weaknesses — which is why both labs say they strongly support the government's call to speed up the migration. The weaknesses are also, the statement says, unrelated to Anthropic's recent papers on lattice cryptography, the November 30 work that started this whole week. That is a deliberate line. It separates the theoretical lattice result — which independent cryptographers called real but "galactic" in cost — from whatever the unreleased models actually found.

## What we still do not know

The statement's silence is doing real work, and the Hacker News discussion filled it the way discussions do: with the most specific rumor available. The leading hypothesis, traced through cryptographer John D. Cook's writeup and a LinkedIn post by Alfred Menezes, is that a new algorithm reduces the security of an N-bit elliptic curve key from N/2 bits to N/3 bits — a cube-root algorithm for discrete logarithms on elliptic curves. Under that hypothesis, a 256-bit key, long believed to provide 128 bits of security, would provide about 85. Cook's back-of-the-envelope puts the cost of mounting such an attack somewhere between $10 million and $1 billion — "enough energy to bring a lake to a boil" — and Bitcoin researcher Justin Drake, working from the same numbers, said holders of less than $10 million in assets need take no action. Nothing would change for RSA, under this hypothesis. And the NSA has recommended the 384-bit curve P-384 for years; under the new math, a 384-bit key would provide exactly the 128 bits of security that 256-bit keys were thought to provide.

That is speculation, and it should be read as speculation. The statement names no algorithm, and the thread's own argument is about exactly that gap: several commenters said the labs should say more, because uncertainty is itself a cost — nobody can make an informed decision about which systems to prioritize without knowing what was actually found. Others answered that the details would help attackers as much as defenders, and that coordinated disclosure through the government is the norm for findings like this. Both sides are right, which is the point. The disclosure is not a technical document. It is a coordination signal: move now, and here is the direction.

There is a smaller signal on the same front page, and it is worth noticing. OpenSSH proposed switching its default generated key type to ECDSA NISTP384 — the 384-bit curve. The ecosystem is already drifting toward the longer key before anyone has confirmed why.

## The bill has a date now

Here is the sentence that matters most for builders. Anthropic and OpenAI write that they are "aggressively bringing forward the migration of our own systems from several years out to the first half of 2027, with critical systems finishing migration earlier." Several years out, to the first half of 2027. That is not a warning. That is a schedule, published by the two companies whose models found the problem.

The NSA's December 2 advisory already said delaying the migration "exposes sensitive information, increases costs, and disrupts critical mission systems," and warned that firmware signatures and hardware roots of trust may be impossible to update over a device's lifetime. Cloudflare dated its own commitment a day later. Now the labs that found the weakness have dated theirs. The migration stopped being advice on December 2. On December 5 it became a timetable with the labs' own systems on it — and everyone else's systems inherit the same deadline without the labs' resources. The cost of migrating late was always the story. Now it has a date attached.

## The finder is now the thing being fenced

The last paragraph of the statement is the one that will age strangest. Both companies write that they are "increasing safeguards around our commercial and internal models to prevent them from helping to develop new attacks on widely used cryptography."

Read that again. The capability that found the weakness — unreleased models, tested for their cryptographic abilities before release — is now being fenced off from the same work. The labs test their models' cryptographic capabilities "to learn what they can do before we release them, and because finding weaknesses early gives defenders time to act." That is the stated logic, and it is sound. But it leaves an asymmetry nobody in the statement addresses: the models that found this are unreleased, the methods are unpublished, the timelines are withheld, and the public gets the statement while the labs keep the capability. The Turing Award-winning cryptographer Shafi Goldwasser, cited in the statement, wrote this week that slowing legitimate research will not prevent adversaries from making similar discoveries. The labs agree with her in print. In practice, they are restricting access to the findings and tightening the models.

That sounds like a contradiction. It isn't. It is the same move, made twice: find the weakness early, and make sure only the finders can use it. The question the statement does not answer is how long that asymmetry holds — how long the weakness is known to two labs and their government, and to no one else. The answer to that question is the real deadline, and it is not in the statement.

For builders, the takeaway is practical: the migration is no longer a background task with a vague horizon. Two labs just moved their own deadline to the first half of 2027, and the standards they are moving to — the NIST post-quantum standards — are the ones the statement says are unaffected. Inventory the cryptography your systems actually depend on, prioritize the pieces you cannot update later, and treat the migration as a dated commitment rather than a research interest. The weakness may or may not touch your systems. The deadline touches all of them.

The labs found something, told the government, and told the rest of us just enough to move. That is the disclosure. The bill is the migration.

Source: [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography)
