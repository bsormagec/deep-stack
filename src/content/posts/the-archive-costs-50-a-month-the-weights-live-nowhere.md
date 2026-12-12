---
title: "The Archive Costs $50 a Month. The Weights Live Nowhere."
dek: "OpenFace wants open models to survive their host. It does it by refusing to host them — the center holds only manifests, and the bill for permanence is other people's spare disk."
date: 2026-12-12
image: "/images/the-archive-costs-50-a-month-the-weights-live-nowhere.webp"
---
The interesting thing about OpenFace is not that it archives open-source AI models. It is where the archive is not.

OpenFace, which reached No. 2 on Hacker News on December 11 with 655 points and 133 comments at the evening check, calls itself "the permanent archive for open-source AI." The usual meaning of archive is a building, a server, a company that promises to keep the files. OpenFace inverts it. Its homepage says it stores zero model binaries centrally. What the center holds is kilobyte-scale JSON manifests and .torrent metadata. The weights themselves live in BitTorrent v2 swarms, in HTTP WebSeeds, and in volunteer mirrors anyone can run.

That sounds like a hosting company with no hosting. It is closer to a card catalog for a library whose books are in other people's houses.

## The meter is the design

Read the economics first, because here the economics are the architecture. OpenFace estimates its own central gateway at roughly $40 to $50 a month on a VPS, with $0 a month for weight storage, because storage is pushed to the peer-to-peer network and to WebSeeds. Those are the project's own figures, stated on its homepage, not an independent audit. But the shape of the claim is verifiable from the design: manifests are small, weights are enormous, and only the small part is centralized.

That is the whole trick. A central host for open weights pays for storage and egress on every download, forever, and that bill is why central hosts can be pressured, priced out, or switched off. OpenFace declines the bill. It keeps the index — the part that says what exists and how to verify it — and lets the expensive bytes live wherever someone is willing to seed them.

For builders, the takeaway is practical: the cost of keeping a model downloadable was never the model. It was the egress. Remove the center from the byte path and permanence stops being a hosting contract. It becomes a seeding habit.

## Verification replaces trust

A swarm without verification is just a faster way to download the wrong file. OpenFace's answer, described on its homepage, is layered. Witness workers stream-hash files in RAM, with zero disk storage, compare them against upstream SHA-256 digests, sign the manifest with an Ed25519 key, and publish the canonical .torrent. Downloads are checked per 16 KiB block against SHA-256 Merkle trees, per the project's description. The CLI can pull straight into the Hugging Face cache, cross-seed weights you already have from an existing cache with zero extra disk, and act as a drop-in HF_ENDPOINT mirror, so existing scripts keep working without code changes.

None of that requires trusting OpenFace. That is the point. A signed manifest and a Merkle tree mean a mirror can be anyone — a university server, a home NAS, a Tor onion endpoint, which the project also lists — and the client still knows whether the bytes are the bytes. The archive is MIT-licensed and non-commercial, per the homepage, and the catalog itself is forkable: anyone can sync the complete catalog and torrent index on a small VPS and run an independent mirror.

The registration desk and the ownerless download arrived in the same week. Yesterday's story on this site was a proposed law that would make platforms register the users of covered models. OpenFace is the opposite instinct, built rather than proposed: if downloading open weights starts to need a name on a list, make the download itself have no owner to list.

## The catch is in the loading spinner

Now the honest part, because "permanent" is doing heavy lifting in that headline.

When I fetched openface.co for this piece, the live counters did not render. The catalog, the live swarm, the featured archives, the endangered Tier-0 list, and the survival breakdown — immortal, vulnerable, endangered — all came back as loading states or dashes. The archival queue showed 0 jobs. That does not prove the swarm is empty; a text fetch is not a browser, and JavaScript-driven counters often fail to appear in one. But it does mean the central empirical claim — that real models are really seeded, by real people, in numbers that survive churn — could not be verified from the project's own front door today. A permanent archive whose health dashboard will not load is asking for faith at exactly the point where it promised verification.

The deeper catch is structural. A torrent with no seeders is dead. Permanence in a swarm is not a property of the protocol; it is a property of continued volunteer attention, and attention is the scarcest resource in open source. OpenFace knows this — its design includes endangered tiers, storage pledges from tens of gigabytes upward, and auto-healing seeders that adopt the models with the fewest copies. That is good engineering aimed at the right problem. It is also an admission: the archive survives only if strangers keep donating disk, month after month, for models most of them will never run.

There are smaller caveats worth stating plainly. The project is anonymous — no about page, no named committers surfaced in the Hacker News discussion — which cuts both ways for a censorship-resistance tool. It still sits behind Cloudflare, a US company, for its clearnet gateway, however forkable the catalog behind it may be. And it is not first: a similar project, PirateFace, launched roughly three months earlier, so OpenFace is entering a niche that already has a name for the idea. The MIT license covers the tooling; it does not relicense the models, whose own terms still govern what you may do with the weights.

The Hacker News discussion, for its part, treated the idea seriously rather than as a stunt — hundreds of points and a long comment thread for a piece of infrastructure with no product to sell. That reaction is itself a data point. Builders are not worried that open weights will stop being released. They are worried that the places weights live will stop being neutral.

## What would make it real

OpenFace does not need to replace Hugging Face, and it says it is not trying to. Model cards, discussion, inference widgets, and a mature client library are a platform; OpenFace is redundancy underneath one. The test is narrower and harder: pick a model that gets delisted somewhere, a year from now, and see whether the swarm still serves it, verified, at usable speed, from seeders who are not the founders.

Until then, the honest summary is this. The design is right about where the bill lives, right about verification replacing trust, and right that an index is cheap enough to fork forever. The unproven part is the only part that matters for the word "permanent": whether the swarm shows up, and keeps showing up, after the launch week ends.

An archive that costs $50 a month is easy to keep alive. An archive that lives on other people's disk is easy to kill by forgetting. OpenFace has built the first. It still has to survive the second.

Source: [OpenFace – a permanent archive for open-source AI models](https://openface.co)
