---
title: "The Agent Got 26 Times Faster. You Get 2.7 Hours a Week."
dek: "OpenAI's Skydive replaces the screenshot loop with live video, cuts desktop tasks from 11 minutes to about 2 — and then publishes the number that matters: how little of it your plan actually buys."
date: 2026-12-15
image: "/images/the-agent-got-26-times-faster-you-get-27-hours-a-week.webp"
---
The interesting thing about Skydive is not that it is fast. It is that OpenAI finally had to price speed in hours.

Skydive, announced by OpenAI on December 14, is a new computer-use interface inside the ChatGPT desktop app for macOS. You speak or type, and the model sees your screen, clicks, types, and moves across your apps while you watch. OpenAI says it operates over 10 times faster than ChatGPT's existing computer use. The Hacker News discussion — 1,582 points and 1,354 comments at the time of this morning's front-page fetch — treated it as a capability launch.

It is also a meter launch. Read the availability table OpenAI published in its own announcement, and the product changes shape.

## The screenshot loop is dead

Start with the mechanism, because it is real. In OpenAI's description, previous computer use worked in a loop: ask for a screenshot, send the screenshot to the model, act, then ask for a new screenshot to see what happened. The model was blind between frames. Every step paid a round-trip, and the thing it was steering — a live desktop — kept moving while it thought.

Skydive replaces the loop with streams. OpenAI says it rebuilt its inference stack to stream real-time audio and images to the model, and rebuilt the software connecting the model to the computer. The screen arrives as a live video feed of the entire desktop, continuously, including while actions are running. Your voice goes in as a stream of audio tokens. OpenAI claims this gives the model an understanding of the passage of time, which is marketing language for a concrete fact: it can see the consequence of a click while the click is still unfolding, instead of discovering it in the next still frame.

That is a runtime upgrade, not a model upgrade. OpenAI's own comparison is against the same model, GPT-6.1 Terra, running in the existing computer-use feature. The intelligence did not change on December 14. The plumbing did. For builders, that is the part worth copying: the bottleneck in computer use was never only the model's reasoning. It was the frame rate of its eyes.

## Three speed numbers, three different claims

OpenAI published three numbers, and they do not measure the same thing.

The first is response time: how quickly the model can see new information and click based on what it sees. By OpenAI's measurement, Skydive is 17 times faster on the Default tier and 26 times faster on the Fastest tier than the same GPT-6.1 Terra in existing computer use. That is a reaction-time claim. It is the biggest number and the smallest unit of analysis.

The second is end-to-end task time. On OSWorld 2.1, a benchmark of tasks in desktop software, OpenAI says Skydive takes around 2 minutes per task compared with 11 minutes before, at similar accuracy — over 5 times faster, by OpenAI's figures. The reported median human time on the same benchmark, per OpenAI, is 1.6 hours per task.

The third number is the one in the headline of the announcement: over 10 times faster. It sits between the other two and corresponds to neither exactly.

None of this is independently verified yet; every figure above is OpenAI's, measured against OpenAI's previous product. But the ordering is honest in a way launch posts usually are not. Reaction time improved 26-fold. Finished work improved about 5-fold. The gap between those two numbers is everything the model does not control: apps loading, pages rendering, previews generating. OpenAI says so itself in its limitations section — Skydive still has to wait for apps and websites to respond, just as you do.

A faster agent does not make the software it drives any faster. It just arrives at the waiting sooner.

## Now the price list

Here is the table OpenAI published. Skydive has no separate allowance. It pulls from your existing ChatGPT and Codex usage limits, both when it is taking an action and while it is listening. If you spent your entire weekly allowance on Skydive, OpenAI estimates you would get 5 hours a week on Pro 100, 10 hours on Pro 200, 25 hours on Pro 500 at Default speed, 2.7 hours on Pro 500 at Fastest, and 5 hours on Business Premium.

Sit with the Pro 500 row, because it is the whole story in one line. Default and Fastest draw on the same allowance. Default buys 25 hours a week. Fastest buys 2.7. The arithmetic is simple: 25 divided by 2.7 is about 9.3, so Fastest burns the allowance roughly nine times as fast. What does that ninefold burn purchase? Response time going from 17 times faster than the old system to 26 times — about one and a half times quicker reactions, by OpenAI's own ratios.

That is not a criticism of the engineering. It is what real-time inference costs. A model watching a live video feed of your desktop and listening to a continuous audio stream is not processing a prompt; it is processing a broadcast. The meter cannot be tokens in any way a user would recognize, so OpenAI translated it into the unit that actually binds: hours of agent time per week.

And notice what counts. Listening counts. OpenAI says the allowance drains when Skydive is acting or while it is listening. The old computer-use loop billed you, in effect, for decisions. This one bills you for attention — the model's, held open on your screen, whether or not anything is happening on it. Silence is not free when someone is being paid to watch for you to break it.

Two hours and forty-two minutes a week, at the fastest setting, on the top plan, if you use nothing else. Every Codex session and every ChatGPT conversation that week comes out of the same pool. The agentic future, at full speed, is a part-time employee with a very short shift.

## Who gets it, and who watches

Access is narrow in the usual pattern. OpenAI is rolling Skydive out on macOS to Pro users outside the European Economic Area, the United Kingdom, and Switzerland, and to Business Premium users globally. Windows and the excluded Pro regions are promised soon, with no date in the announcement. So the fastest computer-use tier on the market is, at launch, a Mac feature that a large share of paying Pro users cannot open.

The safety design had to speed up with everything else. OpenAI says its safeguards check what Skydive is about to say or do in real time and can block an action before it happens. It says images, video, and audio from the app are never stored or retained — and then, in the next breath, that it may retain a transcript, a text summary of the screen, and a record of actions if safety checks flag a concern. Both statements can be true. Together they mean the recording is off until the safeguard decides it is on.

Control stays with the user in the ways that matter on paper: move the mouse to take over, press Escape twice to end the session, and Skydive pauses for a few seconds for review before actions like sending a message or permanently deleting files, per OpenAI. A few seconds is a human-scale gate on a machine-scale process. It presumes you were watching. The entire pitch of the product is that you can talk while it works — which means the moments it needs your attention are exactly the moments it trained you to spend elsewhere.

## For builders, the takeaway is practical

Ask of every agent product the question OpenAI just answered in public: how many agent-hours does the top plan buy per week? Not tokens, not credits, not requests. Hours. Skydive's answer — 25 at working speed, 2.7 at full speed, shared with everything else — is the most honest unit of agentic pricing published this year, and OpenAI published it about itself.

The screenshot loop died this week, and good riddance; two minutes instead of eleven is the difference between a demo and a tool. But the constraint did not disappear. It moved, from the model's eyes to your allowance.

The agent got 26 times faster. The week did not get any longer.

Source: [Meet Skydive](https://openai.com/index/meet-skydive)
