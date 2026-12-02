---
title: "The Crypto Warning Just Became a Work Order"
dek: "The NSA stopped warning about post-quantum cryptography and started assigning the bill — and the bill is payable in hardware, not in software updates."
date: 2026-12-02
image: "/images/the-crypto-warning-became-a-work-order.webp"
---
The interesting thing about the NSA's announcement on December 2 is not that it says to move to post-quantum cryptography. That advice is years old. The interesting thing is the tense it uses. The agency told National Security Systems owners, operators, and vendors to "immediately accelerate" the transition, and said delaying "exposes sensitive information, increases costs, and disrupts critical mission systems." That is not a forecast. That is a work order with a price attached.

The same day, a second document arrived from the same building, and the two read like they disagree. A joint statement from the Office of the National Cyber Director, the NSA, and CISA said the government's current assessment, made in consultation with the AI companies, is that recent advances in so-called Super Intelligence "do not present an immediate and widespread threat" to the cryptography in use. Read together, the two documents say something precise: nothing is broken today, and you should start paying anyway. The threat is not imminent. The bill is.

## The attack is still theoretical. The inventory is not.

The discoveries behind all of this are real but narrow. On November 30, Anthropic released four papers describing a quasi-polynomial quantum algorithm against the structured-lattice problems behind ML-KEM and ML-DSA, the two post-quantum standards NIST adopted in 2022. Scott Aaronson's reading, which has held up through the week, is that the algorithm's constants are too large to be practical even on a scalable quantum computer. The independent Cryptography Incident Review Group reached the same conclusion in its initial assessment on December 1: the attack "falls far short of compromising the current NIST standards," with no improvement in classical attacks, and the group recommended continuing the migration to post-quantum cryptography.

So nothing deployed is broken. The NSA says so itself, in the joint statement. What changed is the shape of the unknowns. Frontier AI companies have now responsibly disclosed discoveries that touch cryptographic systems in use, and the government is no longer willing to treat the migration timeline as a research problem. In June, President Trump signed Executive Order 14412, "Securing the Nation Against Advanced Cryptographic Attacks," to accelerate the country's post-quantum readiness. The December 2 advisory is that order turning into homework: implement CNSA 2.0, the NSA's Commercial National Security Algorithm Suite, and do it on a schedule set by procurement cycles, not by cryptographers.

The Hacker News discussion, which put the advisory at the top of the front page with 336 points and 216 comments at the December 2 afternoon check, spent most of its energy on the apparent contradiction between the two documents. That sounds like the right argument. It isn't. The contradiction dissolves the moment you stop asking whether crypto is broken and start asking what it costs to change it.

## The meter is the inventory

The advisory's action list reads like a procurement checklist, and that is the point. Inventory every cryptographic dependency, including public-key algorithms, digital signatures, and firmware validation mechanisms. Prioritize quantum-resistant firmware signatures and hardware roots of trust. Specify CNSA 2.0 requirements in acquisitions. Develop transition plans for fielded equipment, including hardware replacement where necessary. Build in cryptographic agility — enough processing power, memory, and capacity for future algorithm updates.

Every item on that list is a cost line, and the most expensive one is the second. Firmware signatures and hardware roots of trust are the parts of a device that may be difficult or impossible to update over its operational lifetime. The NSA's own words: failing to implement quantum-resistant protections during acquisition "could create persistent vulnerabilities and require costly hardware replacement." A router, a sensor, an industrial controller, a satellite — once it ships with a signature scheme baked into silicon or immutable firmware, the migration is not a patch. It is a replacement. The device becomes a countdown you have already paid for, and the only question is when it comes due.

This is the part of the story the lattice debate misses. The argument about whether Anthropic's algorithm is practical is an argument about a quantum computer that does not exist yet. The argument about firmware signatures is an argument about devices that already exist, in the field, in the millions, with lifespans measured in decades. Adversaries are already collecting encrypted traffic to decrypt later — the NSA says so plainly in the release — which means the harvest-now-decrypt-later clock started before anyone published anything. The systems you cannot update are the ones whose data is already being warehoused against a future break.

That is also why "immediately accelerate" is a directive to system owners, not a dated deadline. There is no date in the release. There is a procurement logic instead: every acquisition decision made from today onward either buys a device that can be re-keyed or buys a device that will have to be thrown away. The NSA is telling buyers to stop buying the second kind.

## The rumor that made this urgent

It is worth saying plainly what did not happen, because the week has been full of it. No one has broken RSA-2048. The claim circulated on social media in late November, was repeated by Elon Musk, and was corrected by Reuters the same day: Musk had cited reports of a break rather than reporting one as fact. As of December 1, there was no paper, no reproducible attack, and no factored RSA-2048 number. The two real results were narrower: AI-assisted factoring records at RSA-260 and RSA-896 in September, and Anthropic's theoretical lattice attack in November. Neither touches deployed systems today.

The NSA's advisory is best read as the government pricing in the rumor cycle itself. The labs are now producing cryptanalytic results fast enough that the responsible-disclosure channel — companies quietly telling the government what their models found — has become a standing process. The joint statement names it: frontier companies disclosed discoveries, the government consulted them, and the assessment is that nothing is immediately threatened. But the same statement says the capabilities are evolving rapidly enough that industry and government must upgrade "expeditiously." The message to builders is that the interval between a discovery and a disclosure is now short, and the interval between a disclosure and a demand is shorter still.

## For builders, the takeaway is practical

Start with the inventory. The NSA's first step is the cheapest and the most neglected: know every place your system depends on public-key cryptography, every signature it verifies, every firmware image it trusts. Most teams cannot produce that list today, and the list is the migration. Without it, you are guessing at the size of the bill.

Then buy agility, not algorithms. The advisory asks for systems with enough processing power, memory, and capacity to take future algorithm updates — which is a polite way of saying that the cheapest device that meets today's spec is the most expensive device you will ever own. A system that cannot swap its crypto is a system with an expiry date, and the expiry date is set by someone else's research progress.

And treat the firmware signature as the decision, not the detail. If you ship hardware, or buy hardware that will live in the field for a decade, the signature scheme is the product decision that matters most right now. A device whose root of trust cannot be updated is a device you will replace at full cost, on a schedule you do not control, because a model somewhere found a shortcut you did not expect.

The NSA did not announce a break. It announced that the grace period is over, and that the cost of waiting is now measured in hardware. That is a less dramatic headline than a broken cipher. It is also a more expensive one.

Source: [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
