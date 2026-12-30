---
title: "Spend the Tokens Once. Keep the Program."
dek: "A coding agent wrote an ImageNet classifier with no neural network in it, and the interesting number is not the accuracy. It is the token count at runtime: zero."
date: 2026-12-30
image: "/images/spend-the-tokens-once-keep-the-program.webp"
---
The interesting thing about Jiayi Weng's "Beating Neural Nets with Code" is not that a program beat AlexNet. AlexNet is from 2012. Beating it in 2026 is beating a museum piece, and Weng says so himself by putting ResNet-18 in the same table.

It is where the intelligence gets paid for.

Weng, writing in a personal capacity — the post carries a disclaimer that the views are his, not his employer's — asked GPT-6.3 Astra at its max setting to write an ImageNet classifier from scratch, with neural networks, pretrained features and gradient descent banned from training through inference. Six months earlier he had written that he could not imagine an agent doing this. This time the agent did it.

The result, on Weng's own numbers: 66.0% top-1 and 83.9% top-5 on the official ImageNet-1K validation set, against 56.5% top-1 for TorchVision's AlexNet and 69.8% for TorchVision's ResNet-18. The inference code is 237 lines of Python. The weights are 62.18 MiB, against AlexNet's 233.09 MiB in the same table. Single-image p95 latency on an H200 is 20.77 ms, basically ResNet-18's 20.98 ms.

So the program is smaller than AlexNet, faster than nothing in particular, and less accurate than a small residual network from 2015. As a vision result, that is a curiosity.

As a billing result, it is something else.

## The meter moves upstream

Weng calls the method Heuristic Learning. Gradient descent updates weights. Heuristic Learning updates code: write a policy, run it, read the feedback, edit the policy, run it again. The intelligence doing the editing is a coding agent. The thing being edited is an ordinary program.

His Go experiment makes the economics explicit, in his own framing. When he spent GPT-6.3 Astra's tokens picking Go moves directly, it won 18.75% of 32 games against the Pachi engine. When he spent the tokens improving a Go program instead — 300 iterations, 36,000 self-play games, the agent seeing only win rates against three opponents — the resulting roughly 2,000-line C++ player won 75.0% of 512 held-out games against Pachi, and needed, in his words, not a single token to play.

Same tokens. Two very different assets. In one case you rent intelligence by the move, forever. In the other you buy a program once and run it for free.

That is the whole Deep Stack argument in one experiment. The per-token meter is not a law of nature. It is a consequence of where you put the model in the loop. Put the model inside every request and you pay on every request. Put the model upstream, writing and revising code that then runs on its own, and the runtime bill collapses to ordinary compute — in the ImageNet case, about 21 milliseconds on an H200 per image, per Weng's table, with no API call anywhere.

The Atari and MuJoCo policies make the same point in miniature. Each task gets its own code policy, called as `action = policy(obs, step)`. Weng notes the policy never calls a neural network and does not use a single token at runtime. On Montezuma's Revenge the heuristic averaged 389,348 points where his own best six months earlier was 400. That number is his, and the comparison columns differ in preprocessing and opening conditions, which he discloses in a footnote.

## What the program actually is

None of this is magic, and the honest reading matters. Both GPT-6.2 Astra and GPT-6.3 Astra independently chose the same classical recipe: Fisher vectors to extract features, ridge regression to classify. That is pre-deep-learning machine learning, the approach that finished second in the 2012 ImageNet competition behind AlexNet itself. The agent did not invent a new mathematics. It revived the runner-up, gave it a better classifier, and tuned it through two rounds of selection — four fresh sessions per round, compared on 16,000 development images, the winner retrained on the full training set.

There is a genuinely neat heuristic in there: double-checking the top 25 predictions against the scores of 512 other classes, so the program learns, in effect, to check for rabbits before committing to Persian cat. That is the kind of specific, inspectable rule a weight matrix never shows you.

But call it what it is. The learning did not disappear. It moved into a dictionary of 992 patterns, a 239,072-number feature vector per photo, and a closed-form solve for 1,000 classes at once. Weng is candid about this too: hardcode a weight into the code and the "model" shrinks on paper, which tells you the code was part of the model all along.

## The catch, in his own tables

The limits are printed in the same post, which is to its credit.

Against modern-ish baselines the heuristic loses. On four other vision tasks, trained from scratch on the same data, Fisher-plus-ridge lost to a CNN every time in Weng's table: Fashion-MNIST 93.61% against 94.77%, Omniglot one-shot 90.00% against 93.25%, CamVid segmentation 45.1 against 55.2 mIoU, NYU Depth 0.83 against 0.71 RMSE. On Atari, against Agent57's published means across 57 games, the heuristics went 19 wins, 1 tie, 37 losses. The Go player that beat Pachi 75% managed only 12.5% against KataGo S65M in the same held-out table. The program beats the teacher it was measured against and loses to the current champion. Both facts are in the post.

And the bill for writing the program is missing. Weng used the max setting of two frontier models, ran selection rounds with eight fresh sessions for ImageNet alone, and 300 iterations of Go self-play. What that cost in tokens or dollars, the post does not say. The runtime is free. The authorship was not. Whether the trade pays depends entirely on how many times the program runs afterward — a classifier serving a billion images amortizes the writing cost to nothing; a script you run twice does not.

That missing number is the one builders should ask for, because it decides whether Heuristic Learning is an economy or a stunt. Weng's prediction is falsifiable, at least: he bets the next model generation, starting from scratch, beats ResNet-18's 69.8% top-1 with no neural network at all. The repository includes code, weights and experiment records, and he says the ImageNet and CIFAR-100 scores can be checked and all 6,144 Go test games replayed on a laptop. That reproducibility is worth more than the headline.

## For builders

For builders, the takeaway is practical: audit where the model sits in your loop. Every place an LLM answers the same-shaped question at runtime — classification, routing, extraction, a policy decision with a stable structure — is a candidate for paying once to have the model write, test and revise a program that answers it for free. The program will probably be worse than the model on the hard tail. Weng's tables say exactly that. But it will be inspectable, versionable, and billed at zero tokens per call, and for high-volume, stable tasks that trade is often the right one.

Neural networks, Weng argues, are a workaround for scarce human intelligence: we collect judgments because writing the program by hand takes a lifetime. Coding agents make the lifetime cheap. Whether that ends with a heuristic AGI is his speculation, and he labels it as a guess. The smaller claim needs no speculation. Intelligence you rent by the token can be converted, task by task, into code you own.

The meter does not disappear. It moves to the writing desk, and it only runs while the program is being written.

Source: [Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/)
