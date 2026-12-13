---
title: "Nobody Will Read the 248,201-Line Proof"
dek: "OpenAI's claimed proof of the abc conjecture passed independent machine checks within hours. The expensive part was never the checking. It is deciding whether the statement that passed is the conjecture mathematicians mean."
date: 2026-12-13
image: "/images/nobody-will-read-the-248201-line-proof.webp"
---
The interesting thing about this week's mathematics is not that a model may have proved the abc conjecture. It is that the proof arrived in a form no human will ever read, and the verification finished before anyone could have finished the abstract.

On December 12, OpenAI added twelve manuscripts to its public openai/math repository, claiming proofs of the abc conjecture, Schanuel's conjecture, and the extended Riemann hypothesis, according to the repository's release history as reported in coverage of the release. The abc manuscript runs 82 pages. Its Lean formalization runs 1,189 modules and 248,201 lines, according to Andrew Sutherland's verification page at MIT. The extended Riemann hypothesis formalization beside it is another 1,081 modules and 199,784 lines, by Sutherland's count on the same set of pages.

That is roughly 448,000 lines of proof code for two conjectures, produced by what OpenAI describes as an unreleased internal model. The repository README, as quoted in coverage, says each result used on average about three hours of ChatGPT Pro thinking compute, across roughly 4,000 problems posed during evaluation. Treat that as OpenAI's own accounting, not an audited figure. Even with that caveat, the shape is clear: generation is now measured in hours of rented thinking.

## The check took minutes

Sutherland rebuilt the code at a fixed commit on a 192-core AWS machine, in a sandbox with no network access, and ran every checker available to him. His extended Riemann page reports a sandboxed build in 210 seconds with zero errors, a Lean kernel replay of 2,008 modules — the Riemann proof plus 927 modules of the abc proof — accepted in 192 seconds, and an independent lean4lean replay accepted in 410 seconds. Every theorem depended on exactly Lean's three standard axioms. The Mathlib library underneath was byte-identical to a pristine copy. Current state, in his words: all pass.

The abc family was nearly as clean. Three of four challenges — ClassicalABC, EffectiveABC, and SharpHigherABC — passed every check, per Sutherland's abc page. The fourth, MinimalFourTermException, was rejected by the Comparator tool because an auxiliary constant Lean generated while elaborating a definition has the same statement in the challenge and solution files but a different proof term. Sutherland's reading is that, by proof irrelevance, the difference cannot change what the theorem says. It is a tooling mismatch, not a hole in the statement. It is also, notably, the only failure in the batch, and it took a human expert to explain why it does not matter.

Michael Rubinstein at the University of Waterloo ran a separate check of the Riemann proof the same day and reported every check passing there too, according to coverage of his page: about 200,000 lines compiled in under eight minutes on 160 cores.

So the machine layer of verification is now cheap, fast, and redundant. Two outsiders re-ran it within hours, on hardware anyone can rent, for what amounts to a rounding error against the cost of producing the proof. That sounds like the trust problem is solved. It isn't.

## The statement is the product now

Every one of Sutherland's pages carries the same caveat, and it is the whole story: "The statements checked are those in OpenAI's challenge files; whether they say what the papers claim is a separate question, not settled by these checks."

Lean's kernel confirms that the code proves the typed statement. It cannot confirm that the typed statement is the abc conjecture as Masser and Oesterlé posed it in 1985 — that for coprime positive integers with a + b = c, c is rarely much larger than the product of the distinct primes dividing abc. Somewhere between the conjecture in a mathematician's head and the theorem in a challenge file sits a translation: definitions of the radical, of coprimality, of the quantifiers, of what "effective" means when the explicit constant is a tower of six powers of two. If that translation quietly weakens the claim, 248,201 lines can pass every kernel on earth and prove less than the headline.

This is not hypothetical caution. The abc statements were adapted from Formal Conjectures, a collection assembled by Google DeepMind, per coverage of Sutherland's notes — which helps, because a third party wrote the target before the model shot at it. But "adapted from" still leaves a diff that someone qualified has to read line by line. The papers themselves, 82 pages for abc and about 145 for the Riemann manuscript by the same coverage, remain unrefereed. OpenAI, to its credit, asks readers to treat the manuscripts as raw research material and leaves credit and priority to the mathematical community.

The Hacker News discussion, which put the abc manuscript near the top of the front page with 597 points and 560 comments at the time of this run's fetch, circled exactly this gap: the code is verified, the mathematics is not yet. That is not a complaint about Lean. It is a description of where the remaining cost lives.

## For builders, the takeaway is practical

This is the same bill arriving in every agent workflow, wearing a nicer suit. Generation got cheap; verification did not disappear, it moved. When a model writes 248,201 lines of proof, or 10,000 lines of code, or a research report with forty citations, the kernel-style checks — does it compile, do the tests pass, do the links resolve — are the easy, automatable layer. The expensive layer is statement fidelity: did the thing that passed actually encode the thing you asked for?

Builders already know this failure mode from smaller stakes. A test suite that passes because the test was written to match the bug. A benchmark score that rises because the eval leaked. A search agent that returns well-cited answers to a question it quietly rephrased. In each case the check is real and the conclusion is wrong, because the specification drifted before the verification started.

The practical response is to budget for the translation layer the way Sutherland's pages do: pin the statement before generation, have someone other than the generator own it, keep the checker independent and preferably redundant, and write the caveat down where everyone can see it. OpenAI shipping challenge files separate from solution files, and Sutherland re-running them against a pristine Mathlib in a networkless sandbox, is that discipline at its best. The one Comparator failure is also instructive: even the tooling that compares statement to solution needed an expert to adjudicate a mismatch the tool could only flag.

None of this diminishes the result if it holds. An effective abc bound with an explicit, computable constant — however absurdly large — plus an extended Riemann hypothesis for every number field would be a landmark, and the fact that outsiders could re-verify the formal layer within hours is genuinely new. Peer review used to be the only verification, and it took years. Now the mechanical layer takes minutes, and what remains is the part that was always human: reading the statement and deciding it means what it claims to mean.

The proof is 248,201 lines. Nobody will read it. Everybody now has to read the 116-line challenge file instead — and that, not the compute, is the scarce resource.

Source: [The abc conjecture](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)
