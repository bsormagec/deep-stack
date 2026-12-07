---
title: "Software Is Over. The Moat Was Trust."
dek: "One developer and Claude Opus 5.5 rebuilt the Adobe suite in weeks. The code was never the hard part."
date: 2026-12-07
image: "/images/the-moat-was-trust-not-code.webp"
---
The interesting thing about ArtCraft is not that an AI wrote a Photoshop clone. It is that the clone was the easy part — and everyone involved knows it.

In early October 2026, Brandon Thomas, an Atlanta developer with about fifteen years of experience and roughly a decade of Rust, released a suite of free, open-source applications that imitate Adobe's flagship tools. PhotoCraft stands in for Photoshop, VectorCraft for Illustrator, FilmCraft for Premiere, LightCraft for Lightroom, EffectCraft for After Effects, DesignCraft for InDesign, PdfCraft for Acrobat. Within days the suite grew past Adobe entirely: Word, Excel and PowerPoint clones, a CAD program, an audio program, an interface-design tool. Thirteen apps by October 14, seventeen by late November, all MIT or Apache 2.0, all written in Rust, all on GitHub under the storytold account.

Thomas says he built them with Claude Opus 5.5 as his coding assistant, and described the process as vibe coding. Across the first seven repositories, about 5,031 commits were recorded, and nearly 3,876 of them — 77 percent — list Claude Opus 5.5 as co-author, according to a count of the public repos. On October 15, PhotoCraft alone had 61,507 stars on GitHub, fifteen days after its first commit. The Ars Technica interview that broke the story carried Thomas's quote as its headline: "I one-shotted Photoshop. The whole thing."

That sentence is doing a lot of work, and most of it is wrong in the useful way. Nobody one-shots Photoshop. What Thomas did, in his own telling, was point an agent at a specification — public file-format specs, observed behavior, the visible surface of the software — and let it write the code. The method matters because it is the whole story: the apps are clean-room reimplementations, built without Adobe's source code, which the team says it has never seen. Whether that is true, nobody outside the project can verify. All we have is the creators' own account.

## The clone that works, and the one that doesn't

Mat Duggan's essay, the one Hacker News is arguing about today, is valuable precisely because he tried the things instead of theorizing about them. He downloaded LightCraft, the Lightroom clone, because Lightroom is the Adobe app he actually pays for. He expected to hate it. Instead it started fast — Adobe stuff opens slow, he writes, "I assume to ensure that my paperwork is in order back at HQ" — and it sipped RAM and CPU while doing the job he actually does, which is taking phone photos that suck very much and trying to make them slightly better. The features were not all in the same place, but more or less it worked as he expected.

Then he spent a few hours with DesignCraft, the InDesign clone, and the illusion thinned. Fine for straightforward needs, he writes, but "we're still pretty far from that replacing InDesign as of right now. Great if you have some straight-forward needs for InDesign, but I think the Adobe moat is pretty strong there. InDesign people live or die by impossibly hard to detect errors."

That split is the honest measurement of where this stands. By its own roadmap, PhotoCraft covers only about 25 to 35 percent of a professional's daily workflow. The project itself says it doesn't yet replace Photoshop for everyday work: fifteen tools missing, no generative AI features, no plug-ins. Thomas first promised full parity within a month, then corrected himself on Hacker News to 99 percent within months, not years. The promises keep shifting because the last mile of a professional tool is not features. It is the errors you cannot detect until a print run is ruined.

The Hacker News discussion, 380 points and 323 comments at last check, reads like a field report from people who have actually tried to leave. One commenter set up a Linux dual boot a year ago and says Lightroom is the only thing keeping Windows on the machine — "I literally have never used it otherwise" — and started looking at the vibe-coded Lightroom alternatives last week. Another still pays for Microsoft Office and Windows, not because he likes them, but because he collaborates with people who use Office and the web version is stunted. The lock-in is not the software. It is the people you work with and the files they send you.

## The moat moved three times

Duggan's essay is really a history of Adobe's moat, and it is worth reading straight, because the history is the argument. The moat used to be price and shelf space: a shrink-wrapped box, $649 for Photoshop at some point, then the Suite, where buying the whole was cheaper than buying the two parts you needed, so the file formats became the default and any upstart got acquired and rolled in.

Then Adobe watered down the value argument itself. The switch to Creative Cloud retired the perpetual license, and with it, in Duggan's telling, the relationship changed. The combination of no perpetual license, aggressive dark patterns for signup, and cancellation fees generated what he calls a pure fury that nobody has truly measured. In June 2024 the US government sued Adobe over concealed cancellation fees — on some annual plans the early-termination fee came to half the remaining payments. In March 2026 Adobe agreed to a $150-million settlement, split between civil penalties and free services, with clearer disclosure and easier cancellation, while denying any wrongdoing.

That is the part of the story that makes the clones matter. The moat moved from price to file formats to trust, and Adobe spent the trust itself. Duggan's line is the one to keep: "You can 3D print software but you cannot really clean-room generate trust. But right now you don't need to, because every incumbent keeps giving their trust away, one dark pattern at a time."

## What the bill actually is now

For builders, the takeaway is practical: the cost of producing software that looks and works like an existing product just collapsed, and the cost of the things that cannot be cloned did not move at all.

That sounds like the end of software as a business. It isn't. It is the end of features as a defence. If an agent can watch a product from the outside and rebuild its visible behavior in weeks — and the REA tooling covered here in October already put that capability in any coding agent's hands, though ArtCraft says it used the techniques rather than the tool — then the thing you can still charge for is everything the agent cannot see from the outside: the ecosystem, the file-format compatibility your collaborators depend on, the support, the trust that a tool will not silently corrupt a job, and the muscle memory of fifteen years.

One commenter on the thread saw the next move before anyone else did: "My fear is that frontier LLMs are becoming the next Adobe Suites. Take Claude Artifacts for instance, where presentations, spreadsheets are now supposed to live in the cloud." The moat does not disappear. It relocates to whoever owns the model that does the cloning, and the rent gets collected one level up.

Thomas's bet is that free, near-identical open-source versions of popular paid software will become common, and that "software is over." The first half of that bet is already true enough to use: LightCraft is good enough for the vast majority of users, as the top comment puts it, and good enough is a real category. The second half is the part to watch. If the clones stay at 25 to 35 percent of a professional workflow, Adobe keeps the professionals and loses the hobbyists — which is a bad trade only if the hobbyists were ever the profit. If the clones reach parity, the question becomes whether anyone will trust a vibe-coded InDesign with a print run, and trust is not a feature you can generate.

Duggan ends his essay watching a horse beat a car once and knowing in his heart that the car is going to win in the end. He has the direction right and the vehicle wrong. The car is not the clone. The car is the model that writes the clone, and it is already on the road, charging by the token.

Source: [So all software is free as in money now?](https://matduggan.com/so-all-software-is-free-as-in-money-now/)
