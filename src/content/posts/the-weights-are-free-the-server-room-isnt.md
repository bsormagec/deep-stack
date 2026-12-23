---
title: "The Weights Are Free. The Server Room Isn't."
dek: "Z.ai released GLM-5.4's weights today, ungated, in 282 shards totaling about 780 GB. The loop architecture saved parameters. It did not save you the hardware bill."
date: 2026-12-23
image: "/images/the-weights-are-free-the-server-room-isnt.webp"
---
The interesting thing about today's GLM-5.4 weights release is not that the model is open. It is what "open" weighs.

This morning's post on this site was about Inferrax running a 95-billion-parameter model in about 23 GiB on a laptop, by refusing to load most of it. This afternoon, the other end of the same argument arrived on Hacker News: Z.ai published the full weights of GLM-5.4 on Hugging Face, ungated, ready to download. The download is roughly 780 gigabytes.

Both stories are about local inference. Only one of them fits in your house.

## What actually shipped today

GLM-5.4 itself is not new. Z.ai launched it in November as its first flagship built on a Loop Transformer architecture, and this site covered that launch — the looped layers, and Z.ai's claim of intelligence comparable to 2T–3T parameter models. That claim is still a vendor claim; no independent benchmark in the primary sources settles it, and today does not change that.

What is new today is the exit option. The Hugging Face repository, zai-org/GLM-5.4, went public with 282 safetensors shards. Hugging Face's own metadata puts the checkpoint at 753,985,860,610 parameters and about 780 GB of files, already quantized to MXFP8. Read that last part again. The 780 GB is not the raw BF16 master copy you could shrink later. It is the compressed version. The shrinking already happened, and this is what is left.

For scale: a consumer graphics card holds 24 or 32 GB of VRAM. The weights alone are roughly twenty-five to thirty times that, before a KV cache, before activations, before the serving stack asks for room to work. The model card lists SGLang, vLLM, TokenSpeed, and Transformers as deployment paths, which is another way of saying the intended home is a multi-GPU server. Nobody is running this on a desk. The loop architecture is a genuine efficiency idea — reuse layers instead of stacking more of them — but efficiency at the margin of a 754-billion-parameter model still lands you in a server room.

## The meter did not move

Here is the part that decides what most teams will actually do. Z.ai's pricing page lists GLM-5.4 on its API at $1.40 per million input tokens, $0.26 for cached input, and $4.40 per million output tokens. That is exactly the same row as GLM-5.3, and GLM-5.2 before it. The weights dropped; the rental price did not blink.

That tells you who the weights are for. If you are a team burning a few hundred million tokens a month, the arithmetic is not close: renting at those rates costs less than the electricity, let alone the accelerators, the rack, and the person who keeps the serving stack alive at 3 a.m. Self-hosting a 780 GB checkpoint only starts to argue for itself at sustained high volume, or when the data cannot leave your building, or when you need to fine-tune in ways the API will not sell you.

So the weights are not really a product. They are insurance. They are the guarantee that if Z.ai changes the price, changes the terms, or disappears, the model you built on does not disappear with it. That insurance is genuinely valuable — the last year of API price changes and model retirements taught everyone that lesson. But insurance you can only cash in with a server room is insurance priced in hardware.

## The license has one gate, and it moved today

The license is worth reading because it is almost MIT. The GLM-5.4 License grants free use, copying, modification, distribution, sublicensing, selling, deployment, and fine-tuning. One condition stands out: if you or your affiliates operate a Model-as-a-Service business — giving third parties API access to inference or fine-tuning with meaningful control over inputs — and your group's aggregate revenue exceeds $1 billion over any consecutive 12 months, you must pass a Z.ai security review before any commercial use. Embedded end-user products and mere request relaying are explicitly excluded.

In other words, the gate is not aimed at builders. It is aimed at the handful of companies large enough to resell the model as infrastructure. For everyone else, the terms are permissive in the way that matters.

One detail deserves a footnote, because it says something about how these releases actually go. The license file first committed to the repository this morning set that revenue line at $10 billion. About four hours later, it was edited down to $1 billion, where it stands now. Nothing about the model changed in those four hours. The boundary of who needs permission did. Open weights with a custom license are open at the pleasure of the text file, and the text file can be revised on release day.

## For builders, the takeaway is practical

Treat today's release as two separate facts. First, the exit option for a flagship-class model genuinely opened: ungated weights, permissive license for almost everyone, day-one support in the major serving frameworks. That is real, and it is the direction the whole field should move.

Second, the price of exercising that option is about 780 GB of weights and the multi-GPU hardware to hold them, while the API meter sits exactly where GLM-5.3 left it. For most teams, renting remains the rational choice, and the weights matter as leverage and insurance, not as a deployment plan.

This morning a 95B model fit a laptop by never fully arriving. This afternoon a 754B model arrived in full, and it wants a server room. Open is a property of the license. Local is a property of the hardware. Today, only one of those changed.

Source: [zai-org/GLM-5.4 on Hugging Face](https://huggingface.co/zai-org/GLM-5.4)
