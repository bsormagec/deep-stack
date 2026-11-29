---
title: "The Double Precision You Already Own"
dek: "NVIDIA cut native FP64 on the B300 to about 1.3 TFLOPS. A paper from RIKEN's Satoshi Matsuoka says the double precision you need was never in the FP64 units at all — it was hiding in the FP8 tensor cores, and software can get it back."
date: 2026-11-29
image: "/images/the-double-precision-you-already-own.webp"
---

The interesting thing about the death of FP64 is not that it died. It is that it died quietly, in a product line nobody was watching, and the people who noticed first were not the chip buyers. They were the ones who run the science.

For decades, double precision was the thing you bought a scientific GPU for. FP64 was the hardware requirement: if your simulation needed 64-bit arithmetic, you bought the silicon that did 64-bit arithmetic, and you paid for it in die area, power, and price. NVIDIA's B200 still did that — roughly 40 TFLOPS of native FP64. Then the B300 arrived, and the number collapsed to about 1.3 TFLOPS. That is a 31-fold regression in a single generation, and it was not an accident. The silicon that used to do double precision now does FP8 and NVFP4 tensor math instead, at 10 to 15 PFLOPS. The AI workload ate the scientific one.

That sounds like the end of the GPU as a scientific computer. It isn't.

## The precision was never in the units

Matsuoka's paper — "FP8 is All You Need (Part 1)", posted to arXiv in May 2026 and revised in September — argues that native FP64 was always the wrong thing to ask the hardware for. The claim, in plain terms: take a 64-bit number, split it into small pieces using the Chinese Remainder Theorem, run the pieces through the FP8 tensor cores, and reconstruct the exact 64-bit answer on the other side. The technique is Ozaki Scheme II, and the FP8 tensor core becomes the multiplication substrate while a bounded set of integer deconstruction and reconstruction work, FP32 reductions, and data movement wraps around it.

The instrument for the argument is a model Matsuoka calls Tensor–Memory Equilibrium, a Roofline extension with four parameters. At its upper bound, the model says reducing FP64 work to FP8 costs nothing against an ideal native-FP64 machine of equal bandwidth. Every surveyed kernel class reaches the memory roof — with two priced exceptions. Large dense-square matrix multiplication sits at a deconstruction floor near half of the FP8 arithmetic roof, about 235 of 473 TFLOPS on the upcoming Rubin GPU. The 3-D FFT is walled by a per-output integer epilogue at 4.9 to 6.7 times its roof in software, recoverable, the paper says, with minor hardware and one moderate ask.

The headline numbers are the ones that make the argument hard to ignore. Ozaki Scheme II lifts the emulated FP64 ceiling from about 1.3 TFLOPS to about 135 TFLOPS on the B300, and to about 473 TFLOPS on Rubin. The B300's emulated ceiling is more than a hundred times its native one, and Rubin's projected emulated ceiling exceeds even the B200's native FP64 ceiling by more than an order of magnitude in the compute-bound regime. The hardware you already own got roughly a hundred times faster at FP64 without a new chip.

## The bill moves from silicon to software

For builders, the takeaway is practical: the price of double precision stops being a hardware line item and becomes a software cost. You do not buy a second machine for the science and a first machine for the training. You buy one machine and pay the emulation tax in deconstruction and reconstruction work — work that, by the paper's own model, has a threshold. Below a certain arithmetic intensity, emulation is conversion-bound: the cost of splitting and rebuilding the numbers dominates, and the tensor cores sit idle. Above it, the FP8 substrate does the work and the memory roof is the limit. That threshold is the number to watch, because it decides which of your kernels actually get faster and which ones just get more complicated.

There is a second, quieter consequence. If FP64 is a derived accuracy guarantee rather than a hardware requirement, then the question you ask a vendor changes. Not "how much FP64 does this chip have" but "how much of the tensor core can I reach through emulation, and what does the library cost me." The meter moved. The vendor's spec sheet still lists a number — 1.3 TFLOPS, printed in small type — but the number that matters is the one in the software stack.

The Hacker News discussion, 181 points and 54 comments at the midday check, focused less on the arithmetic than on whether the argument survives contact with a real machine. That is the right argument to have, and it is also the argument the paper itself invites. This is Part 1 of a two-part program, and it is the analytical half: a roofline model, engine-checked constants, and projections — not measured silicon. The implementation that validates the projections is the follow-on.

## The correction is part of the story

The paper also carries its own correction, and that is worth more attention than the headline. The first version's headline number was higher — around 500 TFLOPS — until NVIDIA's DevTech team flagged an error, and the corrected emulated ceiling on the B300 is about 135 TFLOPS. A paper that ships its own error correction and keeps the argument is a different kind of document than a press release. It is also the reason the skepticism in the thread is credentialed rather than reflexive: Jack Dongarra, whose name is on the LINPACK benchmark the field still measures itself by, is the skeptic in the room, and the joint paper with Torsten Hoefler, "Do We Still Need GPUs?", reframes the question rather than settling it.

None of that makes the paper wrong. It makes it unfinished in exactly the way a Part 1 should be unfinished. The claim is conditional by design — the FP8 operation is the candidate dominant multiplication substrate, with a native-FP64 fallback kept in the hierarchy for the cases where emulation does not pay. A fallback is not a concession. It is the difference between a research claim and a procurement decision.

The procurement decision is, in the end, the thing this paper is about. Scientific computing spent a decade watching its hardware budget get reallocated to AI training, and the B300's 1.3 TFLOPS was the receipt. Matsuoka's answer is not to demand the silicon back. It is to notice that the silicon that replaced it is ten thousand times faster at the wrong precision, and that precision is a software problem with a known solution. The FP64 you thought was gone was hiding in the FP8 tensor cores all along.

That is the problem, restated as an opportunity: the chip you already own is a scientific computer again, if the software gets there first.

Source: [FP8 is All You Need (Part 1): Debunking Hardware FP64 as the HPC Holy Grail](https://arxiv.org/abs/2606.06510)
