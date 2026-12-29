---
title: "The Voice That Fits in 254 Kilobytes"
dek: "Kanti Tiny puts an English neural voice, its engine, its dictionary and its rules into 259,878 bytes, according to the project README. The interesting thing is not that speech got small. It is that the whole dependency stack went with it."
date: 2026-12-29
image: "/images/the-voice-that-fits-in-254-kilobytes.webp"
---
The interesting thing about Kanti Tiny is not that a text-to-speech model fits in 254 KB. Small models fit in small files every week now. It is what the 254 KB includes.

Most "small model" announcements count the weights and leave the rest of the bill off the page: the runtime, the pronunciation dictionary, the grapheme-to-phoneme rules, the Python process that holds it all together. Kanti counts those. According to the repository README, the 259,878 bytes built for an ESP32-S3 break down as 189,893 bytes of voice weights, 2,417 bytes of lookup tables, 35,376 bytes of dictionary and rules, 12,670 bytes of voice engine code and 19,522 bytes of word-rule code. That is the whole thing. There is no eSpeak NG underneath and no ONNX Runtime beside it, the README says, and the engine needs no Python, no model file to load and no operating system call.

The Hacker News thread sat at number 13 with 189 points and 72 comments when I checked the front page on December 29. The numbers in that title are doing the work, and for once the numbers survive reading the README.

## The comparison, counted the same way

The project site does something rarer than shrinking a model. It counts its competitors the same way it counts itself, and says what it left out.

On selected speech files and tables, the site puts Kanti Tiny at 0.23 MB of speech data — 227,686 bytes, program code excluded — against 0.83 MB for eSpeak NG, 3.51 MB for Flite SLT and 24.69 MB for KittenTTS Nano. In the site's own ratios, Nano uses 108 times as much speech data, Flite 15 times and eSpeak NG 3.6 times. Those are the project's measurements, from its engine size report and December memory logs, not an independent benchmark. But the counting method is stated, the exclusions are stated, and the file sizes are checkable. That is more than most size claims give you.

Memory tells the same story with a caveat attached. On an Apple M4 Mac, the site reports peak memory while speaking the same sentence at 1.6 MB for Kanti, 3.4 MB for eSpeak NG, 4.8 MB for Flite and 455 MB for KittenTTS Nano, each the median of five runs for the whole process. The site is explicit that these are desktop process figures, not microcontroller figures. The engine itself keeps 501,932 bytes of working memory, according to the site, and the README puts working memory at about 0.5 MB.

That distinction is the product. A 455 MB peak is fine on a laptop and meaningless on a chip. Half a megabyte is a firmware budget line.

## What runs, and how fast it does not

Kanti Tiny is plain C99 with no memory allocation and 24 kHz output, according to the README. The browser demo runs the same engine and the same weights compiled to WebAssembly, the site says, and all 50 test sentences matched the desktop build sample for sample. The repository test does the same check: 50 sentences, sample count and checksum, expected result "50 of 50 sentences match, sample for sample," per the README.

Determinism sounds like a footnote. On firmware it is the feature. The same sentence makes the same samples on a desktop, in a browser and in an emulator, which means a bug report is a sentence, not a hardware lottery.

Speed is where the bill comes back. On a real ESP32-C3 board, the README reports 9.96 seconds to generate "Hello, I am Kanti," which is 1.65 seconds of speech — about 6 seconds of work for each second of speech, measured. The ESP32-C3 build needs 287 KB of RAM and no extra memory chip, according to the README. On an ESP32-P4 with PSRAM and its vector unit, the README reports 0.5 seconds of work per second of speech on two cores, measured on a real board. Everything else in the board table is an emulator estimate, and the README says so: ESP32-S3 variants may keep up with speech on two cores, several other boards fit but pause before each line, and a list of smaller boards — ESP32 without PSRAM, ESP8266, Raspberry Pi Pico, Arduino Uno R4 Minima among them — need more memory than the roughly 0.5 MB the code requires.

So the honest summary is not "speech on any chip." It is "speech on the right chip, with a pause on the cheap one." A six-second wait for a one-second sentence is a doorbell, not a conversation. For an alarm, an intercom or a washing machine that says which cycle finished, a pause before the line may be acceptable. For anything interactive, the ESP32-S3 class is the floor, and even there the speed is an emulator estimate until someone flashes a real board.

## The catch is in the training data

The limits are stated plainly, which is why they are believable. English only, one voice. In the project's own tests, about 1 in 5 rare words and more than 1 in 3 rare names came out wrong, according to the README, though respelling a word can fix it. The site adds that Kanti Tiny has not yet entered its blind listening test, so every voice in its comparison table is unrated. Nobody should buy a quality claim here, because the project has not made one it can cash yet.

Then there is where the voice came from. Kanti Tiny was trained on the project's own proprietary audio dataset, about 11 hours of speech made with Ming-3.0-tts-0.5B and then filtered and aligned by the team, with Kokoro 82M helping time the training clips, according to the README. The sentences come partly from a proprietary text dataset of things devices say and partly from Wikipedia, and the dictionary is built from the CMU Pronouncing Dictionary.

Read that again. The 254 KB voice is a distillation of a 0.5B-parameter teacher. The frontier did the expensive part; Kanti kept the part that fits. That is not a criticism. It is the actual economics of small models now: you pay once, upstream, with a big model and a dataset nobody else gets, and what ships is a quarter of a megabyte that never phones home.

But it does mean "open" needs its usual asterisk. Code, weights and docs are Apache-2.0, according to the README, and you can sell products with it if you ship the NOTICE and CMUDICT-LICENSE files. The training data and training code are not in that licence. You can ship the voice. You cannot rebuild it from scratch, and you cannot retrain it on your own language without doing the upstream work yourself. A larger voice, Kanti Small at 5.4 MB — 5,678,184 bytes of voice, dictionary and rules without engine code, per the README — plays on the site now, with open weights promised in the coming days and training still in progress, according to the Hacker News post. Promised is not shipped.

## Why a quarter of a megabyte matters

For builders, the takeaway is practical: speech stops being a service and becomes a component.

A hosted voice API bills per character, needs a network, and sends your user's text to someone else's server. A 24 MB model with a 455 MB process peak needs a computer. A 254 KB C99 engine with half a megabyte of working memory needs a board you were already shipping, and the text never leaves the device — the site makes the same point about its browser demo, which runs offline once the voice has loaded.

The project site frames the use case better than most pitch decks: if you know every phrase in advance, ship recordings. You need text to speech when someone can type a name you have never seen. A room label, a plant name, a patient name on a medical device. That is a narrow job, and narrow jobs are exactly where a tiny model beats a general one, because the failure mode is bounded and the respelling workaround is in the user's hands.

There is a version of this I would use tomorrow: a device that speaks one English voice, offline, deterministically, for the cost of 254 KB of flash I was not using. There is also a version I would not: anything where a mispronounced name is a safety problem, where the language is not English, or where the pause on a cheap chip reads as broken.

The voice got small. The dependency stack went with it. That is the part worth copying.

Source: [Show HN: Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model](https://kantiai.com/#try)
