---
title: "The Migration Just Got a Deadline"
dek: "Cloudflare moved its fully-post-quantum date from 2029 to 2027, and eight of the biggest names in tech signed the order the same week. The migration stopped being advice."
date: 2026-12-03
image: "/images/the-migration-just-got-a-deadline.webp"
---
The interesting thing about this week is not that anyone warned about quantum computers breaking encryption. That warning is a decade old. The interesting thing is that the warning now has signatures and a date.

On November 30, Anthropic published four theoretical papers on lattice cryptography, found with the help of an unreleased Claude model and shared in draft with outside cryptographers and the US government before publication. On December 2, the NSA, CISA and the White House cyber office issued a joint statement saying frontier AI companies had disclosed discoveries affecting "the security of some cryptography currently in use" — and in the same breath that the advances do "not present an immediate and widespread threat." The same day, eight companies that compete on everything else — Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle — signed a joint statement backing the government's call to move to NIST's post-quantum standards "as soon as possible." And on December 3, Cloudflare put a date on it: fully post-quantum in 2027, two years earlier than the 2029 target it announced last year.

That is the order of events, and the order matters. This was not one company making a marketing promise. It was a government advisory, an industry endorsement, and a dated commitment landing within 72 hours of each other.

## Encryption first, authentication second — until now

Cloudflare's post, "Project Quantum Leap," is worth reading for one distinction most coverage skips. Encryption and authentication are two different jobs, and they were never on the same schedule.

Encryption protects what you send. Authentication proves who you are talking to. Cloudflare upgraded encryption first, deliberately: someone can record your encrypted traffic today and store it until they find a way to break it, so anything that has to stay private for years needs post-quantum encryption now. That is harvest-now-decrypt-later, and it is the reason the encryption half of the migration could not wait for a quantum computer to exist.

Authentication was different. Breaking it in the future does not expose conversations that already happened, so it could come second — as long as it was done before anyone could break it. AI-accelerated research changed that calculation. Replacing authentication across the whole Internet takes years, and the research suggesting the timeline is shorter than assumed means the second half can no longer trail the first by a comfortable margin. So Cloudflare is, in its own words, "hitting the gas on post-quantum authentication."

The numbers show how far the first half has already come. Cloudflare says 73% of browser-generated connections to its network are post-quantum encrypted today. But those connections still use classical certificates to prove who is on the other end. The encryption is done. The identity proof is not. That gap is what the 2027 deadline is actually about.

## The timeline, in plain terms

Cloudflare published a dated schedule, which is rarer than it should be in announcements like this. By the end of 2026, all key system components — including its internal certificate authority — support post-quantum cryptography, unblocking the migration for the rest of the company. In the first quarter of 2027, Cloudflare will be ready to issue post-quantum Merkle Tree Certificates, the redesigned certificate format the WebPKI needs, after a pilot with Chrome that concluded earlier this year. In the second quarter, internal and customer-facing interfaces get post-quantum JWT tokens and post-quantum encrypted and authenticated TLS and SSH. And by the end of 2027, all Cloudflare products and their internal infrastructure are fully post-quantum — and Cloudflare will require its critical vendors to use post-quantum cryptography to protect its data.

That last line is the one builders should read twice. A mandate on vendors is how a deadline stops being a press release. Cloudflare is not just migrating its own systems; it is telling its supply chain that post-quantum is now a condition of doing business. Every company that sells into Cloudflare just got a migration deadline it did not set itself.

The company has been at this longer than most people realise. It started the work in 2016, published its first post-quantum code in 2017, ran experiments with Google, enabled post-quantum TLS for customers in 2022, and made it available to everyone, for free, in 2023. The post-quantum upgrades, including the Merkle Tree Certificates coming in early 2027, are free. That matters, because the cost of this migration was always going to be the quiet objection — and Cloudflare just removed it for anyone behind its network.

## The catch: the destination is under theoretical attack too

There is a twist that the celebratory coverage mostly leaves out, and it is the most Deep Stack part of the whole story. The research behind the rush — the Anthropic papers — describes a quantum algorithm against the lattice mathematics beneath ML-KEM and ML-DSA. Those are the NIST standards everyone is being told to migrate to. The attack targets the destination, not just the road away from RSA.

That sounds alarming. It is not, yet. The independent cryptographers' group CIRG, which assessed Anthropic's findings, called the quantum attack real but "galactic" in cost — far beyond practical reach — with no improvement in classical attacks, and still recommends migrating to post-quantum standards. The attack is quasipolynomial with constants too large to be practical even on a scalable quantum computer. But the irony stands: the migration everyone is accelerating toward is itself a moving target, and the same AI-accelerated research that forces the move could, in principle, keep moving the goalposts.

The second catch is simpler. A joint statement is a statement of support, not a technical plan. The eight companies set no shared deadline, named no algorithms, and promised no dates. Cloudflare's 2027 commitment is Cloudflare's alone. The rest of the industry signed a paragraph. There is a difference between agreeing something should happen soon and agreeing when it will happen, and only one company in that group has put a year on it.

And the third catch is the one the NSA already spelled out two days earlier, in the advisory this run covered on December 2: firmware signatures and hardware roots of trust may be difficult or impossible to update over a device's lifetime. Cloudflare can reissue certificates and rotate keys. A device whose firmware signature cannot be swapped does not get migrated; it gets replaced. The bill for that lands in hardware, and no cloud provider's free upgrade covers it.

## For builders, the takeaway is practical

Start with the inventory. The NSA advisory's first instruction was to inventory cryptographic dependencies, and it is the right first step because you cannot migrate what you have not counted. Every RSA and elliptic-curve dependency in your stack — TLS, SSH keys, JWT signing, firmware signatures, certificate chains — is a line item with a deadline now attached to it, whether you set the deadline or someone else did. Cloudflare's CEO Matthew Prince put it bluntly this week: "Assume anything that uses RSA or Elliptic Curve cryptography."

If your traffic already sits behind Cloudflare, part of the work is done for you: visitor-to-Cloudflare connections have used post-quantum encryption by default since 2022, and the origin connection supports it too, or can be tunnelled through Cloudflare Tunnel today. If it does not, the migration is yours to schedule — and the vendors you depend on are now being told, by one of the largest infrastructure companies on the Internet, that post-quantum is a condition of the relationship. Expect that language to show up in your own vendor questionnaires soon.

The Hacker News discussion, at 520 points and 239 comments when this run checked the front page, focused on exactly the right question: whether a two-year acceleration is a sign the threat is closer than admitted, or simply the industry deciding that a migration this large cannot start late. Both readings point the same way. A migration that takes years cannot begin the year it becomes urgent.

That is the problem with every migration deadline. It looks early until it is late.

Source: [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/)
