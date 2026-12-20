---
title: "The Cache Is 100 Petabytes. The Tokens Are the Cheap Part."
dek: "DeepSeek's updated 3FS filesystem stores the memory of past conversations on a fleet of SSDs. That fleet, not the model, is what makes the next token cheap."
date: 2026-12-20
image: "/images/the-cache-is-100-petabytes-the-tokens-are-the-cheap-part.webp"
---
The interesting thing about DeepSeek's 3FS update is not the filesystem. It is what the filesystem is for.

3FS, the Fire-Flyer File System, is DeepSeek's open-source distributed storage layer for AI training and inference, published under the MIT license. The version that reached the top of Hacker News on Sunday is a new branch, called vnext, and its headline changes are easy to skim past: erasure coding support, and a dedicated client for KV cache that talks to the storage service directly instead of storing cache entries as regular files.

That second change is the story. KV cache is the memory of work a model has already done. When a language model reads your prompt, it computes key and value vectors for every token, and keeping those vectors means the next request that shares the same prefix does not pay to recompute them. For years this cache lived where speed demanded: in GPU memory first, then in host RAM. Both are expensive places to remember things. DeepSeek's answer, documented in the 3FS repository, is to remember on SSDs instead, at a scale that stops sounding like a cache at all.

## A cache the size of an archive

The numbers in the repository are DeepSeek's own production figures, and they should be read that way: vendor-reported, not independently verified. With that caveat stated, they are remarkable. DeepSeek says a dedicated 300-node 3FS instance stores roughly 100 PiB of KV cache for its production serving deployment. Over one day, that instance sustained an average aggregate read bandwidth of 6.3 TiB/s, peaking at 10.8 TiB/s, with average writes of 530 GiB/s and a median read latency of 14.7 milliseconds per request, again per DeepSeek's README.

The consequence of that capacity is the part builders should underline. DeepSeek reports average KV cache hit rates of about 95.0% for DeepSeek-V4-Flash and 97.6% for DeepSeek-V4-Pro, with cache entries living for days: a time-to-live of at least 2.7 days for API traffic and 7.7 days for chatbot traffic across a full week, by the company's own measurement. A cache that survives for a week is not a cache in the usual sense. It is a memory of everything the service has been asked recently, kept because recomputing it would cost more than storing it.

That flips the usual economics. The per-token price list assumes computation is the scarce thing. At a 95% hit rate, most of the computation has already happened, sometime in the last few days, possibly for a different user asking a similar question. What you are buying with a cheap token is not arithmetic. It is a lookup.

## Why the storage layer had to change

None of this works if the cache sits behind a normal file interface. Files carry metadata, directory lookups, and consistency machinery designed for documents, not for millions of small, disposable, latency-sensitive lookups. The vnext branch's dedicated KVCache client bypasses that layer and accesses the storage service through its chunk API directly, according to the README. The cache stops pretending to be a folder of files and becomes what it always was: a key-value store with an expiration date.

Erasure coding attacks the other side of the bill. The classic way to make stored data survive disk failures is replication: keep whole copies, pay for every copy. Erasure coding instead splits data into fragments with parity, so the same durability costs a fraction of the raw capacity. The README does not publish the coding ratio DeepSeek uses, so no specific saving can be claimed from it. But the direction is unambiguous. When your cache is 100 PiB, redundancy is not a rounding error. It is a second fleet of drives, or it is mathematics. DeepSeek chose mathematics.

The training side of 3FS shows the same pattern at a different scale. DeepSeek reports a 240-node production cluster where each storage node carries a 96-core CPU, twelve 96GB DDR5 modules, twenty 30.72TB PCIe 5.0 SSDs, and two 400Gbps RDMA network cards. Aggregate read bandwidth averaged 0.96 TiB/s and peaked at 4.67 TiB/s over a day of concurrent post-training and evaluation, per the README, with write bursts to around 3 TiB/s every twenty minutes during checkpoint writes. One Hacker News commenter did the obvious arithmetic on that node specification and called them 240 very expensive nodes. The comment was a joke. It was also the correct analysis. The storage layer of a frontier lab is now a supercomputer in its own right, and its bill does not appear in any per-token price comparison.

## The catch

There are honest reasons to hold these numbers at arm's length. The vnext branch is three commits, the performance figures are DeepSeek's own, and no independent operator has reproduced a 100 PiB KV cache on this code in public. The Hacker News discussion noticed: one commenter asked whether the SSDs simply burn out under this write load, which is the right question for a cache writing an average of 530 GiB/s by DeepSeek's own figures, and the README does not answer it with endurance data. Another pointed at the three-commit branch and asked how anyone distinguishes battle-tested infrastructure from generated code. DeepSeek's name on the repository is evidence, but it is not proof.

There is also a privacy shape to a week-long cache that deserves one plain sentence. A hit rate of 97.6% means the system is very good at recognizing that your request resembles work already done. That is an engineering triumph and, depending on what the shared prefix contains, a question about what exactly is being shared. The README does not discuss cache isolation between tenants, so nothing stronger can be said than that the question exists and the documentation does not answer it.

For builders, the takeaway is practical: when you compare API prices, you are partly comparing caches. A provider whose cache remembers your system prompt, your codebase context, and your tool definitions for days will bill you for lookups. A provider whose cache forgets in minutes will bill you for recomputation, at the same listed rate. The price list will not tell you which one you are getting. The hit rate will, and almost nobody publishes it. DeepSeek just did, attached to a filesystem.

The model gets the headline. The memory gets the invoice. DeepSeek built a 100-petabyte memory and open-sourced the shelves it sits on.

Source: [3FS: High Performance Distributed Filesystem](https://github.com/deepseek-ai/3FS)
