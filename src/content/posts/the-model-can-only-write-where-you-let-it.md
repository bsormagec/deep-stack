---
title: "The Model Can Only Write Where You Let It"
dek: "Microsoft's TRELLIS.3 treats 3D generation as a permission problem: one model, one chosen region, and everything outside that region stays exactly as it was. The weights, however, are not out."
date: 2027-01-01
image: "/images/the-model-can-only-write-where-you-let-it.webp"
---
The interesting thing about TRELLIS.3 is not that it makes 3D objects from images. Plenty of models do that now, and most of them produce something you have to accept or throw away. It is that Microsoft Research built the model around a boundary. You tell it where it is allowed to write. Everything else is read-only.

That sounds like a small interface detail. It isn't. It is the difference between a generator and a tool.

## One operator, many jobs

TRELLIS.3, from Microsoft Research with Tsinghua University and USTC, reached the top of Hacker News on January 1 with 371 points and 126 comments at the time of this writing. The paper behind it, posted to arXiv on December 30, calls it a unified 3D generation model for the agent era. The unification is literal. Generating a whole shape, refining surface detail, repairing a broken part, extending a scene, and synthesizing a standalone component are all formulated as the same operation: generate geometry inside a designated target domain, given conditions.

The domain is built from blocks of 16³ voxels, per the project page. Select the full volume and you get a whole object. Select a thin shell around an existing surface and you get detail refinement. Select the handle of a cup and you get a local edit, with the adjacent cup wall supplied as context so the new handle actually joins the cup. Select nothing around the part and the model completes the hidden contact faces instead, producing a piece you can assemble later.

Three conditions steer each call. Semantic references — text, images, part crops — say what to make. Spatial cues, such as 3D-registered image features or point clouds, say where it goes. Geometric context, the clean neighboring blocks, says which existing surfaces the new geometry must continue. The project page puts it plainly: the target domain determines where the model can write.

For builders, that framing matters more than the render quality. An agent driving this model does not need a different specialized network for each stage of a workflow. It inspects the current geometry, picks a region, calls the same 3.88-billion-parameter sparse transformer the project page describes, inspects again, and decides the next move. The workflow lives outside the model. The model is one addressable primitive.

## No round trip, no drift

The second decision is what the model writes into. Earlier TRELLIS generations, as the paper describes them, chained separate networks through a pretrained 3D variational autoencoder: decode a mesh from one latent space, re-encode it into another, repeat. Each conversion can introduce seams at edit boundaries and accumulate reconstruction error in regions that were supposed to stay untouched. Edit the handle five times and the cup slowly stops being the cup you approved.

TRELLIS.3 drops the VAE. It runs flow matching directly on an explicit surface-displacement field, where each voxel stores the displacement from its center to the nearest surface, per the paper. There are no inside/outside labels, so open sheets and non-manifold junctions — geometry a signed-distance field struggles with — are representable. On a fixed grid, only the target blocks update. Every other field value stays bit-for-bit where it was, ready to be reused in the next call without a re-encoding round trip.

That is the honest version of "lossless context preservation," and it is worth more than it sounds. Multi-turn editing is where generative tools usually fall apart, not because any single generation is bad, but because each pass quietly taxes the parts you already liked. A representation that makes untouched regions structurally untouchable removes that tax. The agent loop the paper demonstrates — spotting fused fingers on a statue and re-carving only that area, extending a marketplace tile by tile — depends on exactly this property.

## The numbers, with their conditions attached

The evaluation in the paper covers 210 single-image cases across 14 domains, generated at 2048³ resolution. In the authors' human preference study, raters chose TRELLIS.3 in 599 of 700 pairwise comparisons against four baselines — 85.6 percent, with 66 losses and 35 ties, per the paper. Preference against the strongest baseline, Pixal3D, was 70.6 percent. On automated metrics it ranked first on ULIP-2 and DINO-align, second on Uni3D behind its own predecessor, and first on directional organization of surface detail while trailing Pixal3D on raw detail coverage.

Read those numbers with the conditions the paper itself states. The baselines ran at their maximum supported capacity, which was 1536³ for TRELLIS.2, Pixal3D, and Hi3D 1.0, against TRELLIS.3's 2048³. That is the authors being transparent, and it is also an advantage: more resolution buys finer detail, and fine detail is what raters reward. The benchmark cases, the baseline settings, and the rater pool are all the authors' own. None of that makes the result fake. It makes it a lab result, priced accordingly.

There is also a compute bill hiding in the pipeline shape. The coarse-to-fine procedure invokes the same model repeatedly from 128³ up to 2048³, with 12 to 25 Euler steps per resolution according to the paper, plus windowed refinement at the two finest scales. The paper does not headline a per-asset latency or a GPU memory figure, and the agent workflows multiply those calls further — every inspect-and-repair loop is another generation. Addressable editing is cheaper than regenerating everything, which is the real saving. But nobody should budget for this as a one-shot model. It is a loop, and loops bill by the iteration.

## The part you cannot download

Here is the catch, and it is not subtle. Microsoft released shape-generation inference code under the MIT license, but the pretrained weights are, in the repository's own wording as reported from the README, subject to approval. Training code is still listed as a to-do. Without a checkpoint, the code generates nothing, and the multi-turn editing workflows in the paper cannot be reproduced from the public release at all.

The surrounding dependencies add their own fine print. The pipeline relies on Qwen3-VL, DINOv3, and Bria's RMBG-2.0 as auxiliary models, and the README notes RMBG-2.0's open weights are for non-commercial use. Running inference needs Linux, Python 3.12, and a BF16-capable NVIDIA GPU. So even when the checkpoint lands, "MIT-licensed" describes the code, not the stack you would actually ship.

This pattern is becoming familiar: the paper is the product announcement, the code is the scaffold, and the weights are the part under review. TRELLIS.3 may clear that review quickly. Until it does, every claim in the paper — the 85.6 percent, the drift-free edits, the agent loops — is a claim about a system only its authors can run.

For builders, the takeaway is practical: steal the interface idea now, and wait on the model. A generative primitive with an explicit write region, clean context, and a representation that does not degrade what it did not touch is the right shape for agent-driven creation, in 3D and probably elsewhere. If the weights ship with a usable license, TRELLIS.3 becomes testable and this becomes a different article. If they do not, it remains a well-argued design document with excellent renders.

A generator you cannot run is a promise. A boundary you can copy is a tool.

Source: [TRELLIS.3](https://microsoft.github.io/TRELLIS.3)