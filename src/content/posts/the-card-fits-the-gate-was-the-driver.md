---
title: "The Card Fits. The Gate Was the Driver."
dek: "Jeff Geerling booted macOS on Arm hardware Apple never sold, then wrote a Metal driver for the discrete AMD cards Apple removed from the Mac. An old RX 580 on a Raspberry Pi now out-generates a base M4 Mac mini on small models, by his testing."
date: 2026-12-24
image: "/images/the-card-fits-the-gate-was-the-driver.webp"
---
The interesting thing about the Arm Hackintosh is not the nostalgia. It is where the gate turned out to be.

This morning's post on this site was about a model that fits in 4.8 GB, and a gate that moved to the license once size stopped being the problem. This is the hardware twin. The card fits. The slot fits. The bandwidth was there all along. What was missing was a driver Apple had no reason to write.

Jeff Geerling published the work today, and it sat at number four on Hacker News at fetch time with 322 points and 147 comments. He booted macOS 27 natively — Apple's XNU kernel, bare metal, no Apple Silicon — on two machines Apple never sold: a System76 Thelio Astra with a 128-core Ampere Altra Max, and a Raspberry Pi 5. Then he did the part that matters for local inference. He vibecoded Windfall, a native Arm Metal driver for discrete AMD GPUs, working with the maintainers of Pectin and Project Malum, the projects that make macOS boot on this hardware at all.

## What he actually built

Start with the workstation, because its spec sheet reads like a Mac Pro that Apple declined to ship. Per Geerling, the Thelio Astra offers a socketed 128-core Arm CPU, eight DDR4 RAM slots — his machine carries 512 GB of DDR4 ECC — NVMe expansion, dual 25 Gbps Ethernet, and 128 lanes of PCIe. Apple hardcoded a 64-core limit into macOS years ago, he reports, so getting 126 of the 128 cores running took XNU kernel hacking. Those 126 cores hit 1.6 teraflops of FP64 in his HPL benchmark, on par with the same machine under Linux, against 1.3 teraflops for a single M3 Ultra he tested last year. All of those figures are Geerling's own measurements.

The individual cores are weak, and he says so plainly: only slightly faster than the Pi 5's A76 cores, apps launching slowly, parts of the UI still falling back to CPU rendering and ghosting. Nobody should mistake this for a fast Mac. That is not the point. The point is the slots.

## The bandwidth Apple took away

Here is the number that explains the whole project. Thunderbolt 5 tunnels PCIe at 64 Gbps, Geerling notes — that is the ceiling on any eGPU dock attached to a real Mac, no matter what you pay for it. A PCIe Gen 4 x16 slot in the Thelio Astra hits 252 Gbps by his account, roughly four times the tunnel. Apple's answer is that its GPUs sit on the same chip as the memory, so they never needed the bus. That is true, and it is also the trade: lower-end Apple Silicon memory bandwidth is, in his words, a far cry from the GDDR6 and GDDR7 on discrete cards.

Windfall is the bridge. It adds Metal support for Polaris-class AMD cards, at least in theory, with some RDNA3 support already added and RDNA4 testing planned, per Geerling. The results he reports are the kind that make builders sit up. An old AMD RX 580 attached to the Raspberry Pi beats the base-model M4 Mac mini in token generation on smaller LLMs like Llama 3.2 3B. An RX 6700 XT in the Astra beats an M4 Pro in Metal compute. He ran llama-bench across Llama 3.2 1B and 3B and the just-released Qwen4 35B A3B, and llama.cpp worked with the driver with, he says, far fewer tweaks than the UI rendering bugs took to fix.

That sounds like a free lunch. It isn't. It is a receipt for a lunch somebody already paid for.

## The caveats are the story

Every benchmark here is one author's testing, published in chart images, with no independent replication. Geerling is candid about the limits, and they are not small. None of this is supported by Apple. System Integrity Protection has to be off. Apple TV, Messages, and Apple Music do not run. The CPU cores are anemic, so anything that falls off the GPU path crawls. The M3 Ultra still trounces these older cards in prompt processing, by his own charts, and wins text generation by a smaller margin. The Pi's single PCIe Gen 3 x1 lane cripples layouts where the model does not fit entirely in the card's VRAM — the bus becomes the bottleneck the moment the weights spill.

And the practical case he makes is narrow: hardware-isolated macOS CI on a Pi 5 he prices at $175 for the 8 GB model — he bought his at $80 — or experimenting with 126 Arm cores and 128 PCIe lanes. Running Linux on these machines is easier and probably more efficient, he concedes. He does not expect many people to build one.

So why does this matter beyond a good Hacker News thread? Because it isolates a variable the industry usually bundles. For a decade, "Mac inference performance" has meant whatever memory bandwidth Apple chose to solder down. The discrete card with fast VRAM existed the whole time, retired in drawers and second-hand listings. What kept it out was not physics. It was a missing driver for an operating system that no longer ships slots. One person, with an AI assistant chewing through a few hundred rendering bugs over a week by his account, wrote that driver. The gate was software, and software gates can be picked.

For builders, the takeaway is practical: when you price local inference, price the bandwidth and the driver, not the badge on the box. A used card's VRAM does not care what year it shipped. What it needs is a path to the model — a slot with real lanes, a runtime like llama.cpp that already works, and a driver that lets the operating system see the card at all. Apple removed the third item and called it integration. Geerling put it back and called it Windfall, which is the right name: value that was sitting there, unclaimed, because nobody with a reason to write the code had bothered.

There is a version of this idea I would use, and it is not a Hackintosh. It is the discipline of asking, for every hardware limit you are quoted, whether the limit is silicon or permission. The RX 580 did not get faster this week. It got allowed.

Source: [An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/)
