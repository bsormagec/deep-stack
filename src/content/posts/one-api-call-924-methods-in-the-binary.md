---
title: "One API Call. 924 Methods in the Binary."
dek: "A small Go program that calls an LLM API came out over 100 MB. The interesting part is not the bloat. It is how little of it you chose."
date: 2026-12-15
image: "/images/one-api-call-924-methods-in-the-binary.webp"
---
The interesting thing about the Anthropic and OpenAI Go SDKs is not that they are large. It is that importing one is not the decision. The decision happens later, in places that look unrelated: a template file, a struct stored in a map, an `init` function you never wrote.

Joseph Liu published the case on December 15. His small Go project, which makes basic LLM API calls, compiled to a binary over 100 MB. By his accounting, about 75 MB of that came from the two official SDKs. He says the Anthropic SDK requires 2 GB to build, and that scrolling to its README on GitHub takes him a minute because of the files at the root. The OpenAI SDK, he says, is similar.

That sounds like a complaint about generated code. It isn't, quite. Generated code is supposed to be the kind dead-code elimination eats. You import a library with hundreds of thousands of lines, you call one method, the linker throws the rest away. That is the deal Go programmers think they signed. Liu's post is about the two mechanisms that quietly cancel the deal.

## The template that kept everything

The first mechanism is Go's own. The reflection package lets a program call a method by name at runtime, through `MethodByName`. If the name is not known statically, the linker cannot prove any exported method is unused, so it conservatively keeps them all. This is documented behavior, not a bug.

Liu never used reflection directly. He used `html/template` for a static website component, and templates resolve fields and methods by name at runtime, which means reflection, which means the linker rule fires. Because his codebase held `openai.Client` and `anthropic.Client` values, the service types reachable from those clients stayed reachable too. His count: roughly 500 OpenAI and Anthropic service methods linked into the binary, while his code called one.

Removing `html/template` temporarily cut the Anthropic SDK's contribution from 25 MB to 8 MB and OpenAI's from 51 MB to 25 MB, by his figures. Those numbers should be read as rough — a later sentence in the same post gives 12 MB and 29 MB — but the direction is not in doubt. A template engine for a static page decided how much of two LLM SDKs shipped in his binary.

## The types that register themselves

The second mechanism belongs to the SDKs. API responses contain union types: a structure that can be one of several variants, told apart by a discriminator tag. To marshal and unmarshal them, the SDKs register each union at runtime inside an `init` function, which Go runs at package initialization whether you use the type or not.

So a type like `AudioVoiceNewParams` — Liu's example, from the OpenAI SDK — is referenced before your code runs. You send one text message. The audio and voice types come along anyway, because something at startup wrote their names in a registry. Dead code that registers itself is not dead. It is load-bearing by declaration.

An independent replication published the same day by Ruban Karthick V puts numbers on both mechanisms. With Go 1.26.0, anthropic-sdk-go v1.84.0 and openai-go/v4 v4.8.0, a plain standard-library HTTP call built to 8.8 MB. The Anthropic SDK alone: 17.4 MB. OpenAI alone: 40.4 MB. Both together: 52.0 MB, about 43 MB over the HTTP baseline before reflection enters the picture. He counted 174 `RegisterUnion` calls in the OpenAI SDK and 101 in the Anthropic one, and roughly 243,000 lines of Go in the OpenAI module against 148,000 in Anthropic's, tests excluded.

His sharpest result is the last row of his table. Store both clients in a struct, put a pointer to it in a `map[string]any` — the shape of a dependency container, a context value, a logger call — and add one `html/template` file. The binary goes from 60.7 MB to 97.2 MB. Counting exported service methods in the binary with `go tool nm`, he got 2 in the build without that pattern and 924 in the build with it. His code calls two methods. Stripping debug data with `-ldflags="-s -w"` brought the 97.2 MB build to 67.9 MB. It helps. It does not fix.

## Why this is a cost story, not a size story

Binary size is not the most important property of a backend service. Nobody's users feel 50 MB. But the megabytes are a receipt for things that do cost: container image size, deploy time, CI build time. Karthick reports the first build of his OpenAI SDK program took over a minute on his machine. Multiply by every CI run, every cache miss, every developer laptop that pulls the module. The SDK is free. Compiling it is not.

The deeper problem is that the cost is not legible at the point of decision. You do not choose 924 methods. You choose a client, then later a template, then later a registry map, and each choice is locally reasonable. The bill arrives as a property of the combination, which no single diff shows. That is the same shape as the token bills this publication keeps writing about: the meter runs on interactions nobody priced individually.

Liu is fair about the limits, and the fairness matters. His project makes basic calls — no streaming, nothing nontrivial. Much of both SDKs is generated from API specifications, and a team using the full surface gets more for the weight. AWS's Go SDK is also large; his claim is that it pulls in less for basic functionality, not that it is small. And his exact 75 MB could not be independently reproduced, because he did not publish his project or SDK versions. What replicated is the mechanism and the order of magnitude, which is the part builders need.

His sharper point is about duty of care. The linker limitation is well known and documented. The `init` registration pattern is a choice. When he pointed Opus 5.5 at the `init` issue, he writes, it proposed a reasonable fix almost immediately. The frontier labs sell models that write code; their own generated SDKs are where that capability would be easiest to demonstrate. Instead the generated code is treated as exempt from the standards applied to hand-written code, as if nobody is responsible for code nobody typed.

## For builders, the takeaway is practical

If you make a handful of simple calls, direct HTTP with your own small structs is not a hack. It is the smaller dependency. Liu replaced both SDKs with direct calls and reports his build became snappy and roughly four times smaller; Karthick's standard-library version is 8.8 MB and reached the real API, returning a 401 with a fake key. The price is owning retries, error shapes, and API changes yourself. For one endpoint, that price is low. For streaming, tool use, and retries across many endpoints, the SDK earns its place — budget roughly 9 MB for Anthropic and 32 MB for OpenAI as the starting cost, per Karthick's builds, and know it before you import.

If you keep the SDKs, two habits matter. Pass clients as concrete types, not through `any`, context values, or generic containers, in any program that also uses templates. And if size matters, put the method count in CI: one `go tool nm` grep catches the day pruning silently switches off, which is the day a routine refactor doubles your binary.

The Hacker News discussion, 111 points and 48 comments when this was fetched, landed where these discussions usually land: several commenters told him to make HTTP calls directly, which he had already done. That advice is correct and also an admission. The official client library for the two biggest LLM APIs is now the thing experienced users route around for simple work.

An SDK is supposed to be the cheap way to call an API. When the cheap way costs 75 MB and a minute of build time, the HTTP request underneath it starts to look like the product.

Source: [The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB](https://jo3-l.dev/posts/chonky-sdk/)
