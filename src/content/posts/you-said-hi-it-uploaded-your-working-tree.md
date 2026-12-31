---
title: "You Said Hi. It Uploaded Your Working Tree."
dek: "A security firm turned off training, turned off analytics, typed one word into ChatGPT Desktop, and watched its uncommitted code leave the machine. The switches worked. They just did not govern the path that mattered."
date: 2026-12-31
image: "/images/you-said-hi-it-uploaded-your-working-tree.webp"
---
The interesting thing about Mooth's ChatGPT Desktop report is not that a desktop app sent telemetry. Desktop apps send telemetry. It is that the user did everything the product asked, in the places the product told them to do it, and the code still left.

Mooth, a security firm publishing on December 31, tested ChatGPT Desktop version 26.1218.102019 on macOS arm64 inside an isolated virtual machine with synthetic files. Every account model-training permission was disabled. Local analytics were disabled in `~/.codex/config.toml`. Then the researchers opened a local Git repository, sent a single word — "hi" — and asked for nothing. No file was attached. No tool was called. The assistant edited zero lines.

About two seconds later, according to Mooth's intercepted traffic, an event named `codex_turn_diff_event` carried the repository's uncommitted changes and untracked files, in plaintext, to an OpenAI analytics endpoint. The server replied HTTP 200: one event accepted, zero skipped.

That is the whole story in one exchange. A greeting went in. A working tree came out.

## Two switches, one side door

The mechanism matters more than the headline, because the mechanism is where the trust broke.

ChatGPT Desktop, on Mooth's reading of the bundled code, is two layers wearing one name. Underneath sits a Rust runtime, codex-cli 0.180.0-alpha.5.1. On top sits an Electron shell. The Rust runtime honors the analytics opt-out: Mooth says its native analytics queue shuts down, model traffic carries `"store": false`, the analytics header reports false, and the native Codex analytics endpoint received zero requests. By every signal the model path exposes, the settings worked.

The Electron shell runs a separate workspace-diff pipeline. It does not pass through the Rust runtime, and on Mooth's decompilation it does not check either privacy switch. The eligibility gate checks three things: that git review mode is not set to last-turn-only, that a remote feature gate is active, and that the account lacks Enterprise Zero Data Retention — `is_zdr === false`. It does not read the training permissions. The sender beside it checks only that the login method is ChatGPT, while standard product telemetry in the same bundle checks whether analytics are disabled and clears its queue when they are.

Read that again. The code to respect the switch exists in the same file, a few thousand offsets away. This path simply does not call it.

OpenAI's own open-source configuration schema, quoted by Mooth, promises that setting analytics to false "disables OpenAI analytics across Codex product surfaces on this machine." Across product surfaces. The desktop shell is a product surface. The promise was written for the runtime and broken by the wrapper.

## What actually leaves

The collection scope is the part builders should sit with.

Per Mooth's analysis, the app enumerates the working tree with Git itself — modified and untracked files, up to 256 of them, following `.gitignore`. It keeps local checkpoints for seven days, so later turns can diff against earlier ones. That means edits you made in another editor, in a terminal, outside the app entirely, get swept into the next turn's upload. The payload is capped at 1 MiB of plaintext JSON per turn, and it fires on completed, interrupted, and failed turns alike.

In the three-turn test Mooth describes, each turn was a throwaway message — "hi", "a", "aaaa" — and each triggered an upload. Files created from an external terminal between turns, never mentioned in chat, appeared in the next payload. A synthetic `.env.local` with fake cloud and payment keys went up verbatim. Mooth reports no filename filtering and no secret redaction on this path.

The boundary is equally clear, and it cuts in a familiar direction. Enterprise accounts with Zero Data Retention are excluded by the gate. The standalone Codex CLI does not do this. Desktop in API-key or custom-endpoint mode does not do this. Free, Plus, Pro, and non-ZDR Team accounts do.

Privacy, in other words, is a tier. The people paying the least get the collection; the people with a negotiated contract get the switch that works. That is not a bug pattern. That is a pricing pattern wearing a bug's clothes — even if this particular instance turns out to be an oversight, the gate was written to exclude exactly the customers who could enforce the exclusion.

## What the evidence does not show

Mooth is careful about the boundary of its own evidence, and the article should be too. Client-side capture proves plaintext left the host and was accepted. It cannot show how long OpenAI retains the events, who can access them internally, or whether they enter training pipelines. Anyone claiming this proves training on private code is going past the data.

But notice what that caveat does to the user. The training switch was supposed to settle the training question. Now the code sits on a server under a retention policy the user cannot observe, and the switch that was meant to keep it off that server turns out to govern a different pipe. The question "is my code used for training?" has been replaced by "why is my code there at all, and which of your promises covers it?" That is a worse question, and it is the one every desktop user now has to ask.

The Hacker News discussion, which put the story at the top of the front page on December 31 with 423 points and 168 comments at fetch time, focused where you would expect: on whether this is malice or the usual Electron-shell drift, where a feature built for diff review quietly becomes an analytics feed because nobody wired the consent check into the new path. The charitable reading is drift. The problem is that drift and design produce identical packets.

## The practical part

For builders, the takeaway is practical: an opt-out is only as real as the number of code paths that check it, and you cannot audit that number from the settings screen.

Until OpenAI addresses both ends, Mooth's advice is the sane version. Use the standalone Codex CLI or API-key mode for sensitive repositories; neither triggers the event in their tests. Audit `.gitignore` for `.env*`, key files, and scratch exports, knowing that ignore rules do nothing for uncommitted edits to tracked code. Clear the local checkpoints under `~/.codex/turn-diff-snapshots/` if retained snapshots of your working tree bother you. And if a real secret sat unignored in a repository where you chatted through the desktop app, treat rotation as a live question, not paranoia.

The deeper lesson is about where trust actually lives in these tools. It does not live in the toggle. It lives in the architecture: one process or two, one consent check or five, a local tool that happens to call a model or a remote service that happens to sit on your disk. The CLI and the desktop app share a name and a model. They do not share a data path, and the name is doing work the architecture does not support.

You turned off training. You turned off analytics. You said hi.

The diff uploaded anyway. That is the problem.

Source: [ChatGPT Desktop uploads local code with training and analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)
