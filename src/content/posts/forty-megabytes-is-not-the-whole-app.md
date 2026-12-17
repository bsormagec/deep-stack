---
title: "Forty Megabytes Is Not the Whole App"
dek: "OpenCode dropped Electron for a native Rust shell and advertises 40 MB of memory. The browser did not disappear. It moved to a background download, a plugin rewrite, and a newer-browser requirement."
date: 2026-12-17
image: "/images/forty-megabytes-is-not-the-whole-app.webp"
---
The interesting thing about OpenCode leaving Electron is not that a coding agent got faster. It is where the weight went.

OpenCode v2.6.0, in the project's own changelog, replaces Electron and SolidJS with Rune, a native Rust stack, for both the desktop app and the embedded web UI. The headline numbers are the project's: up to 100 times faster, as low as 40 MB of CPU memory and 90 MB of GPU memory in Windows Task Manager, and installers up to 40 percent smaller. Zero Chromium at launch. Automatic migration from v2.5.1. The same app in your browser.

That sounds like the browser tax finally got repealed. It isn't. Read the breaking-changes section, which is where this release actually lives.

## The qualifiers are the story

Every number in that headline carries a qualifier, and the qualifiers do the work. "Up to" 100 times faster does not say faster at what — startup, scrolling a long session, and opening a large diff are different workloads, and the changelog does not publish a method or a machine. "As low as" 40 MB is a floor, on one operating system, in Windows Task Manager, and it excludes the 90 MB of GPU memory named in the same sentence. Add the two figures OpenCode itself gives and the idle app is closer to 130 MB before an agent does anything.

None of that makes the claim false. A native shell that does not boot a full Chromium to draw a chat window should be lighter, and anyone who has watched an Electron app sit on a laptop fan knows the tax is real. But a floor is not a footprint. The honest reading is narrower: OpenCode measured a best case, on its own setup, and the best case is genuinely small. What your machine shows with three sessions, a terminal, and a diff open is a number nobody has published yet. The Hacker News discussion, 251 points and 135 comments when this was fetched, split exactly there — relief that someone finally left Electron, suspicion about what "100x" was measured against.

For builders, the takeaway is practical: treat the 40 MB as a direction, not a budget. The direction is right. The budget needs your own Task Manager.

## The browser moved, it did not leave

The clearest line in the changelog is buried under breaking changes. When the built-in browser feature is enabled, the desktop app downloads a browser engine of roughly 134 to 186 MB in the background shortly after launch, paused on metered or Low Power connections on Windows and macOS, but not on Linux. Disable the browser feature and the download is skipped.

This is not a trick. A coding agent that opens and inspects web pages needs a real web engine; no native widget toolkit draws the modern web. Electron's sin was never that it contained Chromium. It was that Chromium was the price of admission, paid at every launch, whether you needed a browser or not. OpenCode has turned that fixed cost into a variable one. If your agent never looks at a page, you never pay it. If it does, you pay roughly 134 to 186 MB of download, per OpenCode's own range, plus whatever that engine uses while it runs — a figure the changelog does not state.

That is the meter move in miniature. The cost did not vanish. It became conditional, deferred, and easier to miss, because it now arrives in the background after the fast launch you were sold. Conditional is better than fixed. It is also harder to audit, and the changelog is honest enough to print the range if you read past the headline.

## Who else pays

A shell rewrite bills more people than the download. GUI plugins move to a new runtime called Psychoscript, and existing Electron-era GUI plugins need an update to keep working, even though server and terminal entrypoints keep working, per the changelog. The embedded web UI now requires WebAssembly JSPI, which means Chrome or Edge 137 or newer, Firefox 153 or newer, or Safari 27 or newer, per OpenCode's stated requirements. The installer rejects Linux x64 CPUs missing SSE4.2 and POPCNT and Intel Macs missing AVX. Desktop itself requires macOS 13, Windows 10 version 1803, or Linux with glibc 2.31, all per the same changelog.

Each of those is defensible alone. Together they describe the real price of leaving Electron: the compatibility surface Electron quietly provided — one Chromium, everywhere, plugins written against the web platform — has to be rebuilt or dropped, and the dropping lands on plugin authors, older browsers, and older CPUs. Electron was bloated partly because it was carrying that compatibility for everyone. A native shell is lean partly because it declines to.

There is a second, quieter meter change in the same release, and it matters more to the token bill than the RAM figure. OpenCode now auto-compacts long sessions earlier: 1M-context Claude models compact near 367,200 tokens instead of 850,000, matching what OpenCode describes as Anthropic's default, and direct OpenAI API keys cap GPT-6.1 and newer Sol and Terra models at a 500,000-token input window, matching Codex's default, with long-context rates still applying above 272,000 tokens. Both are opt-out in config, per the changelog.

Sit with that. The advertised context window is 1M tokens. The harness now starts summarizing your session at roughly a third of it, because past that point sessions, in OpenCode's words, grow slow and expensive. That is probably the right call — a window you cannot afford to fill is marketing, not capacity — but it means the effective product is defined by the harness's compaction threshold, not the model's spec sheet. The shell got lighter. The session got shorter. Both decisions are about the same thing: the advertised number is not the usable number, and somebody has to choose where the real limit sits.

## What to actually check

If you run OpenCode, v2.6.0 is worth trying for the launch alone, and the automatic migration from v2.5.1 lowers the cost of finding out. But measure the thing the headline does not: memory with your real sessions open, whether the browser engine download fires on your setup, and whether your GUI plugins survived the Psychoscript move. And check your compaction setting before a long session surprises you at 367,200 tokens — the opt-out exists, but only if you know to look for it.

The Electron tax was visible. You could see it in Task Manager and complain about it by name. What replaces it is a set of smaller, conditional costs — a background download here, a plugin rewrite there, a context window that ends earlier than the box says. That is a better deal. It is just not the deal in the headline.

Forty megabytes is the app with nothing turned on. The work still has to live somewhere.

Source: [Goodbye Electron: Native Desktop and Web on Rune](https://opencode.ai/changelog/v2.6.0)
