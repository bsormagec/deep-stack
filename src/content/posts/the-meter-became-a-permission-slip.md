---
title: "The Meter Stopped Being a Bill. It Became a Permission Slip."
dek: "Anthropic's new cryptography safeguards are live, and they block less than 0.006% of sessions. The problem is who sits inside that fraction — and what the escape hatch costs."
date: 2026-12-09
image: "/images/the-meter-became-a-permission-slip.webp"
---
The interesting thing about Anthropic's new cryptography restrictions is not what they block. It is what they redefine.

For two years the frontier model has been a meter: you pay per token, and the bill is the whole relationship. On December 8, Anthropic changed the relationship. Its updated Usage Policy now prohibits "using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on." The safeguards are live on Claude Opus 5.5, Fable 5.2, and Mythos 5.2. The model is no longer just something you rent. It is something you need permission to use — and the permission can be withdrawn from an entire field of science, by policy, overnight.

That sounds like a narrow safety fix. It isn't.

## The restriction, in Anthropic's own words

The announcement, published December 8 on Anthropic's changelog, is admirably specific about its own scope — and the scope is the story. The safeguards cover "research aimed at finding new ways to break widely used cryptography, such as attacks on today's standard algorithms, their post-quantum replacements, or the design of secure communication protocols." They apply to all customers, including those in Anthropic's Cyber Verification Program. Anthropic expects them to affect less than 0.006% of sessions on Opus.

Read that list a second time. The third item is not an attack on a protocol. It is "the design of secure communication protocols" itself. Taken at its word, the policy places constructive protocol design — the bread and butter of applied cryptography — inside the cryptanalysis safeguards. Anthropic concedes the point in its own announcement: the safeguards "may block some non-violative work, including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory," and "may also flag permitted work by mistake."

A 0.006% false-positive rate sounds small until you ask who the 0.006% are. They are not random users. They are the people doing the work the restriction is supposedly protecting.

## The proof is the attack

Paul Grubbs, a cryptography researcher at the University of Michigan, published the essay that carried this story to the top of Hacker News on December 8, and his central argument is one that people outside the field tend to miss: cryptanalysis and cryptography are not two independent activities. They are, in an important sense, the same activity.

A cryptographer proving a new construction secure does so by showing how an attack on the construction can be transformed into an attack on some underlying hardness assumption. Designing the attack is not a metaphor for the job. It is literally the job. And some of the most consequential breakthroughs in the field were not better algorithms for familiar problems but entirely new ways of thinking about what it means for a system to be secure: Paul Kocher's side-channel attacks, Serge Vaudenay's padding oracle attacks. Both came out of independent, public research. Both changed the security of the internet.

Would a researcher attempting either investigation today, with a frontier model's help, get through the safeguards? The restriction is defined by the aim of the research, not by a list of named schemes. Finding new ways to break widely used cryptography is precisely what Kocher and Vaudenay were doing. The safeguards cannot reliably tell a legitimate mathematical investigation from an attempt to compromise a deployed system — and Anthropic's own announcement admits they will flag permitted work by mistake. Any argument for these restrictions that depends on the model making that distinction reliably is not grounded in the present reality of AI safety. That is Grubbs's line, and it is the load-bearing one.

The timeline matters here, because this did not arrive out of nowhere. On December 2 the NSA called for an immediate transition to post-quantum cryptography. On December 4 the Financial Times reported the agency had asked frontier labs to pause their cryptographic investigations. On December 5, OpenAI and Anthropic jointly acknowledged undisclosed weaknesses in deployed cryptography. On December 6, Reuters reported the NSA was weighing security clearances for sensitive AI-assisted cryptography work, limits on commercial users' cryptanalytic capabilities, and privileged early access to discoveries for the agency. On December 7 the New York Times identified elliptic-curve cryptography as an area of concern. On December 8, Microsoft president Brad Smith proposed that the ability to break encryption might be reserved for government institutions and national laboratories, alongside mandatory government testing of advanced models and customer verification requirements for cloud providers. And on December 8, Anthropic shipped the restriction.

Two days ago this was a proposal being weighed. Today it is a product behavior. That is the speed at which a permission slip gets written.

## Who gets an exception

Grubbs's suspicion is that the big companies will negotiate their way out. Google and Oracle, he writes, will probably obtain access to versions of frontier models with fewer restrictions. Smaller companies, startups, and independent researchers will be out of luck. Among other things, that would be a substantial new barrier to entry in the information security industry — a field where the independent researcher has historically been the one finding the flaws.

The Hacker News discussion focused on a different escape hatch: feasibility. The sharpest objection in the thread is that the restrictions are not practically enforceable — anyone can rent or buy GPUs and run an open model, and open models lag the best commercial ones by months, not years. That is true, and it is also the least reassuring defense available, because the counterpoint arrived in the same thread: if restricting the software does not work, expect the restrictions to move to the hardware. The next generation of inference hardware will not be available to consumers, just like today's TPUs.

That is the shape of the thing now. First the meter, then the permission slip, then the hardware you are not allowed to buy.

## The $22,299 escape hatch

Grubbs ends his essay with practical advice for his own field, and it is the most Deep Stack sentence in the whole piece: hope for the best, prepare for the worst. Preparing for the worst means buying a Mac Studio with the highest-end M5 Ultra, 512 GB of unified memory, and a 1 TB SSD — $22,299, by his accounting — and learning to build your own AI research tools on open-weight models.

That number is the article. Two years ago the cost of doing this research was a token bill. Today the cost of doing it without anyone's permission is a capital purchase, plus the nontrivial work of reproducing the reasoning infrastructure, agentic scaffolding, and tool integrations that the frontier labs spent enormous sums building. Open-weight models may lag behind the best proprietary models, and a six-month lag is a long time in a field where the people with the best models use them to build the next generation faster. But the independence is the point. The expertise to do AI-assisted cryptographic research without the continuing permission of a frontier laboratory is, in Grubbs's words, a worthwhile investment in the independence of the discipline.

For builders, the takeaway is practical: if your work touches cryptography, the rental model now carries a policy risk that no service-level agreement covers. A usage-policy update can remove your tools in the middle of the project that needs them most — and the migration the whole industry is now rushing through is exactly the project that needs them most. The time to price the escape hatch is before you need it, not after the safeguard flags your proof as an attack.

The NSA, Grubbs argues, could win the next Crypto War without firing a shot, all in the name of AI safety. The earlier crypto wars were about who could possess cryptographic knowledge. This one is about who controls the instruments by which new cryptographic knowledge is created. That is a bigger claim than a usage policy. It is also, as of December 8, a usage policy.

Source: [Un cri de cœur chiffré: why restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html)