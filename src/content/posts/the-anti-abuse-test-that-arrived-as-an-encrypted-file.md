---
title: "The Anti-Abuse Test That Arrived as an Encrypted File"
dek: "Anthropic says the Claude Desktop device check was a test against account farms, now turned off and removed. The interesting part is not the label people put on it. It is that defending a flat-rate subscription ended up inspecting the customer's machine."
date: 2026-12-28
image: "/images/the-anti-abuse-test-that-arrived-as-an-encrypted-file.webp"
---
The interesting thing about the Claude Desktop story is not whether the word "trojan" fits. It is what the mechanism reveals about where the cost of abuse prevention now lands.

A Hacker News thread titled "Anthropic engineer confirms putting a trojan in Claude Desktop" had reached 2,255 points and 634 comments when I checked the front page on December 28. The headline overstates what was confirmed. The underlying facts are strange enough without the help.

## What was actually in the app

The technical record comes from LiteLoaderCC, an independent project that published a teardown called "What Does Claude Actually See?" The authors examined Claude Desktop on Windows, versions 19.39161.4 and 20.3155.1, after a capture on the evening of December 25, 2026.

Inside the install sat a file named `resources/umber-finch.bin`: 191,337 bytes in the older version and 255,597 bytes in the newer one, according to the report. It was encrypted, and the key was not on the machine. About 30 seconds after a first-party sign-in, the client asked Anthropic's server for a device-check token. In the one captured response — 1,136 bytes of JSON, per the report — the server sent a 64-character challenge, a list of 26 requested checks, and a grant whose first 32 bytes were an AES-256-GCM key. That key decrypted one block of the local file into a 61,712-byte WebAssembly program.

Read that design slowly. The inspection code ships to everyone, unreadable. The server decides who runs it, which checks it runs, and hands over the key only at runtime. The same captured grant even opened the older version's file, which the report reads as a cohort or rotation scheme rather than a per-version key, while being explicit that the real rule is unknown.

That is not how ordinary telemetry is built. It is how you build something you do not want the account farms to read.

## 153 questions, 26 requests

The number that travelled was 136. It needs its caveat attached, because the report attaches it.

When the researchers ran the decrypted program in an offline harness — a test process, placeholder inputs, no network — it made 153 native system queries and assembled a 136-field report, padded to a fixed 8,291 bytes. The report states plainly that this shows what the component can ask, not what Claude actually reported from anyone's machine. In the live capture, the server requested 26 checks, and fields the server did not name were not collected.

Capability is still worth pricing. Per the report's table, the inner program could query machine and hardware identifiers, TPM public keys, Secure Boot and BitLocker state, Defender status, loaded modules, environment variables, user and administrator names, virtual-machine and cloud signatures, hook and injection tools, hosts-file changes, and listening TCP ports. A five-second counter tallied keyboard and mouse events in the main window — counts only, the report notes, not characters or coordinates. The outer wrapper collected roughly 38 more basic fields of its own.

Two limits matter just as much. The report says the encrypted file does not open a socket or read your chats. And the check ran only for first-party sign-in, behind a remote gate and organization eligibility, with no personal switch the researchers could find.

So the honest sentence is narrower than the headline: an auto-updating desktop app carried an opaque inspection module, activated remotely for some accounts, capable of asking far more about the machine than the 26 checks requested in the one observed session.

## The defence, and what it concedes

Anthropic engineer Addy Osmani confirmed the test publicly. "This was a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude, which is against our policy," he wrote. "It didn't read your chats and we've turned off the test." He added that Anthropic will share more if it decides to make this part of its abuse prevention, and in a later reply that he was not involved in the changes but pushed for them to be turned off.

That sounds like a closed incident. It isn't, quite. Still unanswered in the public record: how many accounts were in the test, which fields were actually sent from real machines, how long any of it is kept, and whether the check returns in disclosed form. A December 28 update to the LiteLoaderCC report adds one hard fact in Anthropic's favour: the latest stable release, 20.3155.2, no longer contains `umber-finch` at all — the authors byte-searched both the macOS and Windows packages and found zero occurrences of the module's identifiers. Turned off became removed, at least in that build.

But notice the economics underneath. A flat-rate subscription that can be resold is an arbitrage opportunity; account farms exist because the gap between the subscription price and the value of the compute is worth industrializing. The lab then has three places to put the defence: the price, the server, or the customer's machine. Anthropic, in this test, chose the machine — and chose to do it quietly, because a disclosed check is a check the farms can rehearse against.

The cost did not disappear. It moved, from Anthropic's abuse budget onto every legitimate user's trust in the client. That trade may even be defensible. Making it invisibly is the part that converts a fraud tool into a headline with 2,255 points.

There is also a disclosure gap that does not depend on anyone's label. Anthropic's privacy policy, effective December 10, 2026, lists device type, operating system, time zone, IP address, and "probabilistic identifiers," with fraud prevention among its purposes. As the DEV Community analysis of this incident notes, it does not describe a device check of the kind the report analyzed. A policy that covers the category in the abstract while the mechanism stays secret is compliance without information.

## For builders, the takeaway is practical

Desktop AI clients are now privileged, auto-updating software that sits next to your source code, your environment variables, and your credentials. The model is the part everyone evaluates. The client is the part that can change overnight, per account, behind a remote flag.

So treat the client like any other vendor agent on a production machine. Inventory which AI desktop apps are installed, on which versions, signed in how. Separate three questions that this story kept collapsing into one: what the code can collect, what was observed being collected, and what the vendor confirms. Stage updates where your tooling allows it. And ask vendors, in writing, whether the client runs device or anti-abuse checks, what categories they can touch, what control exists, and how long the data lives.

The Hacker News discussion split, predictably, between "this is a trojan" and "this is normal anti-fraud." Both miss the builder's question, which is simpler: could you have known? For the users in this test, the answer was no — not from the app, not from the settings, not from the privacy policy. They learned it from a reverse-engineering report published on Christmas week.

Anthropic removed the file. The incentive that produced it — flat prices, resold access, farms at scale — is still exactly where it was.

Source: [What Does Claude Actually See?](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md)
