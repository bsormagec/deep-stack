---
title: "The Crypto Breakthrough Now Needs a Security Clearance"
dek: "Google, OpenAI and Anthropic have already stopped their AI cryptography research at the NSA's request. Now the agency is weighing clearances, a first look at every finding, and limits on what commercial models may even try."
date: 2026-12-07
image: "/images/the-crypto-breakthrough-now-needs-a-security-clearance.webp"
---
The interesting thing about the NSA's plan to restrict AI cryptography research is not the restriction. It is that the research has already stopped.

Google effectively brought its cryptography work to a standstill in November. Anthropic has been in a holding pattern since October. OpenAI paused too. All three did it at the NSA's request, weeks before the public knew anything had been found. Reuters reported on December 6, citing two people familiar with the matter, that the agency is now weighing whether to make the pause permanent, formal, and policed — with security clearances for the people doing the work, a first look at any significant finding, and limits on what commercial AI users may even ask a model to try.

The restriction would not start something. It would ratify what already happened, and give it a legal shape.

## The pause came first

The sequence matters, because the public version of this story is only a week old. On December 2, the NSA and a group of American tech firms announced that one or more important cryptographic protocols were weaker than previously believed. Bitcoin fell sharply. Google and Mozilla sped up their moves away from the P-256 elliptic-curve standard, and Let's Encrypt and OpenSSH said they were abandoning it too.

But the pauses predate the announcement by weeks. Anthropic's holding pattern began in October, according to one of Reuters' sources — nearly two months of lost work by the time the story broke. Google's standstill began in November. The Information reported last Monday that OpenAI had also paused, and The New York Times reported on Thursday that the pauses at OpenAI and Anthropic were implemented at the NSA's behest. The Google pause and the NSA's plans for stricter rules had not previously been reported at all.

On Saturday, OpenAI and Anthropic issued the joint statement this newsletter covered two days ago: their researchers had found weaknesses in some internet cryptography while testing unreleased models, the findings do not affect NIST post-quantum standards, and both labs are bringing their own migrations forward to the first half of 2027. The statement also carried a warning aimed directly at the restriction idea: "Systems earn trust by surviving repeated attempts to break them. Slowing legitimate research will not prevent adversaries from making similar discoveries."

## What the NSA wants

Three proposals, as reported by Reuters. First, US government-issued security clearances for people in the AI industry doing sensitive cryptography work. Second, steps to limit the ability of commercial AI users to find weaknesses in cryptographic algorithms — the models themselves, throttled at the point of use. Third, a requirement that the NSA get a first look at any significant finding from AI-backed code-breaking work before anyone else sees it.

The agency has already shared the proposed rules with the AI companies. What Reuters could not determine is the part that decides whether any of this is real: whether the proposals become formal requirements, how they would be imposed, which agency would police them, or how widely they would apply. Reuters also could not ascertain how the NSA would enforce a security-clearance requirement on theoretical science — a requirement often imposed on private-sector employees doing sensitive government work, but rarely used to restrict research.

If the rules do take effect, Reuters reports, they would be the most stringent US restriction on cryptographic technology since the 1990s, when the American government tried and ultimately failed to impose controls on the use and export of advanced encryption programs.

## The 1990s called

The comparison is doing a lot of work, and it cuts both ways. The 1990s crypto wars ended with the government losing: export controls on strong encryption collapsed, the Clipper chip died, and strong cryptography became something anyone could download. The Hacker News discussion on the Reuters report kept returning to the same point — that the barrier to entry has only fallen since then. One commenter put it plainly: this is not atomic research, where the barrier is a physical process. China has the models, most of Europe has them too, and the hardware is dual-use. The only people the NSA would be handicapping, the argument goes, are American researchers.

There is a counterpoint in the same thread, and it is the stronger one for the NSA's side: the research in question is not a cryptographer with a laptop. It is datacenters full of cutting-edge models doing what would have been the work of generations of mathematicians in weeks. That scale is new, and it makes the old "anyone can do this" argument feel incomplete. But the counter-counterpoint is sitting in the same thread too: local models already exist, and the cat is out of the bag on that count. Restricting the frontier labs does not restrict the capability. It restricts the institutions willing to comply.

That is the shape of the whole dispute. The NSA is not trying to ban mathematics. It is trying to put a gate around the only organizations large enough to do this research at scale and law-abiding enough to stop when asked. And they did stop when asked, which is the part that should worry everyone else.

## The bill is measured in months

Here is where the meter actually sits. The pause has already cost nearly two months at Anthropic, according to one of Reuters' sources. The same source said some estimates put the power and abilities of China's AI models at only 90 days behind their American counterparts. Do the arithmetic and the pause stops looking like caution. It looks like the lead itself, spent in two months of standing still while the gap is measured in three.

The clearance proposal adds a second cost, quieter and harder to reverse. US AI companies employ foreign experts all over the world. If the rules take effect, those companies would either have to seek exemptions or restrict key research to American staff. One source told Reuters that some non-American cryptographers face the prospect of seeing their own work classified in such a way that they themselves would be forbidden from accessing it. A clearance regime does not just slow the research. It decides who is allowed to do it, by passport.

The labs' own argument, in their Saturday statement, is that this buys nothing: "AI is advancing quickly, and American labs are not the only research labs." Independent cybersecurity expert Christopher Soghoian put the same point more bluntly to Reuters: "The US government nationalizing AI-enabled encryption research will not protect national security. There is no way to maintain a monopoly over math."

## Sword or shield

Soghoian's other line is the one that will outlast this news cycle. "The problem with the NSA is you never know whether it is the sword or the shield calling the shots." The agency's espionage focus has historically led to worries that it would use its knowledge of cryptographic weaknesses to spy on others rather than fix or replace unsafe algorithms. A first-look rule hands that tension a formal structure: every significant finding flows through the spy agency before it reaches the people who need to fix the systems it protects.

Soghoian's proposed alternative is to let experts publicly discuss their findings and empower NIST to lead the government's engagement — NIST has been largely silent through this, and its brief December 3 statement on adopting post-quantum cryptography did not address the nature or severity of the secret findings about non-quantum algorithms. He also noted that the US government lacks the legal authority to ban private encryption research — though, he added, government directives only need to be backed with legal powers if they are challenged. The labs, so far, have not challenged anything. They paused when asked.

Nicholas Weaver, a senior research scientist at UC Berkeley, wrote on social media that he is "now convinced there is a real cryptographic result that is significant but not catastrophic." That is the most careful summary available of what the labs actually found, and it is worth holding onto, because everything else here is a fight about what to do with a result nobody outside a small circle has seen.

For builders, the takeaway is practical: the cryptography your systems depend on is now a policy question as well as a math question, and the two move at different speeds. The math moved in weeks. The migration to post-quantum standards will take years. And the research that would tell you which of your systems is actually exposed is currently sitting in a holding pattern, waiting for a clearance form.

The labs found the weakness. The government found the labs. What happens next depends on whether anyone is still allowed to look.

Source: [NSA weighing restrictions on AI-powered cryptography work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/)
