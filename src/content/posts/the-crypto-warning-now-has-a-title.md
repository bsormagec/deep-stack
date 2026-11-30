---
title: "The Crypto Warning Now Has a Title"
dek: "Anthropic's lattice result leaked through a hashed tweet. Nothing breaks today — but the countdown now has a name, and the bill lands on whoever migrates last."
date: 2026-11-30
image: "/images/the-crypto-warning-now-has-a-title.webp"
---

The interesting thing about Anthropic's cryptanalysis result is not that it breaks encryption. It doesn't — not today, not on any machine that exists, and probably not on the machines anyone is building next. The interesting thing is that the warning now has a paper title, a workshop, and a date, and the people who have to act on it still haven't seen the paper.

On Monday, November 30, the story broke the way stories break now: sideways. Charles Hoskinson, one of the cryptographers briefed on the result, posted a cryptographic hash of the paper's title on X — a commitment to the title without revealing it, in the tradition Robert Hooke would have recognized. Hours later, Michael DeBono fed the hash to Gemini and Fable and decrypted it by brute-force guessing, trying every plausible title until one matched. The title is "Quasi-Polynomial Quantum Algorithms for Integral Lattices and Module Lattices of Small Rank Over Power-of-Two Cyclotomic Rings." The Hacker News thread carrying the leak reached the top of the front page with 310 points and 434 comments by the afternoon. Reuters, citing three sources familiar with the matter, reported that Anthropic plans a public announcement later today. As of this writing, that announcement has not landed.

## How we got here

This did not start on Monday. On November 16–17, Anthropic presented the result at the Lattice Frontier workshop at MIT, run by MIT CSAIL and ZKProof.org. Andrew Curran, who reported on the workshop, wrote that 14 members of the newly formed 21-member Cryptography Incident Review Group attended, along with NIST representatives, and that a Day 2 panel was titled "Understanding the Anthropic results." His reading of the evidence: Claude had "found an advance in lattice or related cryptanalysis that shifts the state of the art without yet yielding a practical attack upon deployed systems." He added a sentence that now reads like a schedule: "I think crypto, for now, is safe — but this upcoming announcement, which I expect will arrive as early as Monday, will be intended as a warning that this safety is ephemeral."

Scott Aaronson, who wrote about the rumors four days earlier — saying he was "almost certain" the labs were sitting on one or more crypto bombs — confirmed the title on his blog on Monday afternoon. The paper, as the title says, gives a quasipolynomial-time quantum algorithm — n to the power of polylog n — for integral lattices and module lattices of small rank over power-of-two cyclotomic rings. Translated out of the jargon: two of the structured lattice problems that post-quantum cryptography is built on, RingLWE and ModuleLWE, can no longer be considered quantumly hard. Assuming the result is correct, and Aaronson says he is proceeding on that assumption, the structured lattices fall. What survives, for now, is generic LWE — the unstructured version, which nobody likes building with because the key sizes are larger.

That is the mechanism. The rest is timing and temperament.

## What it does not do

Aaronson is unusually blunt about the limits, and the bluntness is the point. The algorithm's constants are, in his words, "apparently bad enough to render it impractical, even supposing you had a scalable quantum computer capable of running (e.g.) Shor's factoring algorithm." It needs a quantum computer that does not exist. And the ModuleLWE-based systems in current use are apparently not used in isolation, so even a practical version would not simply unlock the world's secrets. One strand of the Hacker News thread expects a letdown when the announcement drops: a result with no implications for current or near-future cryptosystems, dressed up by a week of rumor into something it isn't.

That sounds like the whole story. It isn't.

Constants get improved. That is the history of algorithms in one sentence, and Aaronson says so himself: "constants can be and very often are improved." A quasipolynomial algorithm with bad constants today is a research program tomorrow, and the program now has a name, a lab, and a paper that the field can read, check, and extend. The fall of RingLWE and ModuleLWE does not break anything deployed. It does something quieter and more expensive: it moves the deadline for every migration plan that assumed those structures were safe, and it moves it earlier than anyone budgeted for.

NIST finalized its post-quantum standards in 2022, built in part on exactly these structured lattices. Aaronson remembers asking, at the time, why the field was dancing on the ledge — why not accept the larger key sizes of generic LWE in exchange for a less structured problem, one less likely to admit a clever algorithm? He never got an answer that fully made sense to him. He does now, in a way: the ledge was cheaper, and cheaper won. The bill for that choice is now being itemized.

## The disclosure fight is the story too

The other half of the Hacker News thread is not about lattices at all. It is about the week of silence. Anthropic briefed a private group of cryptographers, presented at a closed workshop, and said nothing public while the rumor spread — while its stock, freshly public, traded on the speculation. Some commenters call that shameful: a lab sitting on a result described as system-breaking, letting the rumor monster run for days. Others call it normal: disclosure to small expert groups before public release is how serious cryptography has always worked, and a public dashboard of unpublished security research would be irresponsible.

Both sides are describing something real. The old norm — brief the experts, give defenders a window, publish when the patch exists — assumed the window belonged to the defenders. Here the window belonged to whoever was in the room, and the room was small, and the company in the middle of it had just IPO'd. Aaronson himself, who refused to lie when asked directly and got called a rumor-mongerer for it, writes that he does not understand why Anthropic didn't just release the paper once the rumors started circulating, "given the lack of any imminent threat."

There is a version of this story where the silence was caution. There is a version where it was leverage. The paper will settle the math. It will not settle which version is true, and that is worth remembering when the announcement lands: the result is a theorem, but the week around it was a choice.

## The meter is the migration

For builders, the takeaway is practical: inventory what you actually depend on. If your stack touches post-quantum key exchange or signatures built on RingLWE or ModuleLWE — and if you followed the NIST standards, it probably does — you now have a named reason to know where those dependencies live, which libraries implement them, and what your migration path to generic LWE or another surviving construction looks like. Not because anything breaks today. Because the cost of migrating late is the cost of migrating under a deadline set by someone else's paper, and that cost is always higher than migrating on your own schedule.

Anthropic's July results, for scale, were HAWK — a NIST third-round candidate that is not deployed — and a seven-round AES-128 attack. Anthropic said both affected no production systems. This one is different in kind: it touches the standards themselves, the ones the industry spent years converging on. The migration is not a patch. It is a re-architecture of the trust assumptions underneath a large share of deployed cryptography, and re-architectures are billed in years, not sprints.

The leak itself deserves a footnote. A hashed title, decrypted by guessing with two frontier models, is a small demonstration of the thing the paper is about: the models are now good enough to do cryptanalysis-adjacent work as a party trick, on a Monday afternoon, for fun. The paper's author is a model. The title's decryptor was a model. The thing being decrypted is the future of the cryptography the models themselves will run on.

Crypto is safe, for now. The warning is not safe, and it never was.

Source: [Now It Can Be Told](https://scottaaronson.blog/?p=10405)
