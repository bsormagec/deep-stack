---
title: "The Same Work Has Two Prices, 28 Times Apart"
dek: "A developer talked a 144 km² hometown into existence through a 10-year-old Echo Dot. The interesting number is not the town. It is that the work cost under $100 on one meter and an estimated $2,791 on the other."
date: 2026-12-14
image: "/images/the-same-work-has-two-prices.webp"
---
The interesting thing about the hometown game is not the Echo Dot. It is the receipt.

A developer in Kudowa-Zdrój, a small spa town in Poland on the Czech border, spent about three weeks of spare time building a browser-based 3D open world of his hometown, covering 144 km² by his account, from the spa park to an airfield in a Czech village. He built almost the whole thing by voice, talking to a refurbished 10-year-old Echo Dot. About 1,000 people played in the first week after he posted the link in local groups, again by his account. Kids drove to school. Adults went looking for their houses.

That sounds like a story about voice interfaces. It isn't. It is a story about which meter you stand under.

## Two prices for the same tokens

The budget section of his write-up is short, and it is the whole story. He paid just under $100 for a month of Codex Pro. His usage export, covering November 19 to December 3, shows 370 threads in which the models processed 7.54 billion tokens, of which 7.41 billion were cached input. At standard short-context API rates, he estimates, the same Astra and Sol usage over those two weeks would have cost $2,791.

Read that again. Same models. Same work. One price under $100, the other an estimated $2,791 — more than 28 times apart, and the $2,791 covers only the two weeks in the export, not the full three-week build.

Neither number is the cost of the work. That is the point. The subscription price is not what the compute cost; it is what a flat monthly plan charges a heavy user who stays inside its limits, and he is explicit that he used several limit resets and that an OpenAI metering bug gave him discounted tokens. Under $100 is not a reproducible price. It is what this particular user happened to pay, with help from a bug.

The $2,791 is not a bill anyone paid either. It is a counterfactual: his own estimate of what the same usage would cost at API list rates. And 7.41 of the 7.54 billion tokens — about 98 percent, by simple division of his figures — were cached input. The headline token count is mostly the model re-reading context it had already seen. Seven and a half billion tokens sounds like seven and a half billion units of new work. It is mostly the same town, read again and again, at cache prices.

So the honest sentence is not "he built a town for $100." It is: the subscription meter and the API meter disagree by a factor of 28, and the token count is mostly cache. The efficiency story people will tell about this project — look how cheap AI got — is really an arbitrage story. He bought the work through the cheaper of two price lists, and the cheaper list was further discounted by a metering error.

## What the voice actually did

The setup deserves a fair description, because it is genuinely well built. Saying "Alexa, open Jarvis" sends a signed request from a custom Alexa skill through a Cloudflare Tunnel to a Mac Studio. There, an OpenClaw harness running GPT-6.2 Sol in Fast mode holds the conversation, keeps project state and decisions in Markdown files, and delegates implementation to Codex sessions running GPT-6.2 Astra. The Echo's light ring shows whether the system is listening or busy.

The world itself was assembled from OpenStreetMap roads and buildings, Polish county lidar scans with detailed geometry, Blender exports, and Three.js streaming models as the player moves. When a place was missing, he walked the game, noticed, and asked for it. When a building looked wrong, the model looked for newer photos. When a new exercise trail was missing from every map, the model found the blueprints in a public procurement portal.

And the agent did not just build. It playtested. His session log lists a 7-hour-51-minute run reworking 26 buildings, a 4-hour-40-minute unattended playtest starting from the pump room with eight companions and a dog, and hours more on cars, pedestrians, and collisions. The longest runs happened between prompts, overnight. The human contribution was taste: walking his own town, knowing which building was wrong, saying so out loud from the couch.

The Hacker News discussion split the way it usually splits on projects like this. Some commenters argued the quality is the point — that there are thousands of similar AI-built games and they blur together. Others argued the neighbors are the point: real people played it, looked for their houses, and enjoyed it, and that settles the question that matters. Both can be true. A game can be ordinary as a game and still be the first software a town has ever had made specifically for it.

## The bill that is not in the $100

For builders, the takeaway is practical: when someone quotes you a miraculous build cost, ask which meter produced it.

The $100 excludes the Mac Studio the system runs on, the Echo Dot, and three weeks of spare time from someone who already knew how to wire an Alexa skill to a tunnel to a harness. It excludes the limit resets. It includes a metering bug working in his favor. None of that makes the project less impressive. It makes the price non-transferable. You cannot budget your own version at $100, because $100 was never the price of the work. It was the price of standing in the right queue when the meter misread.

This is now the normal shape of AI economics. The same token has a subscription price, an API price, a cached price, and a price during a bug, and the spread between them is larger than most efficiency gains anyone will ship this year. Models get somewhat cheaper. Choosing the right meter makes you 28 times cheaper, until the plan changes, the limits tighten, or the bug gets fixed.

He built his town. His daughters walked to their grandparents' house in it. That part is real, and it is the part worth copying.

The $100 is not.

Source: [I turned my hometown into a 144 km² open world by talking to an old Echo Dot](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/)
