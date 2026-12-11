---
title: "Shrinking the Model Does Not Shrink It Out of Scope"
dek: "A draft bill would make Hugging Face and GitHub register who downloads certain Chinese open models — and quantizing one to fit your own machine does not break the link."
date: 2026-12-11
image: "/images/shrinking-the-model-does-not-shrink-it-out-of-scope.webp"
---
The interesting thing about the TRACE Act is not that Washington wants to know who is downloading hacking tools. It is that the bill, as written, reaches the model sitting on your own hardware.

Representatives Josh Gottheimer and John Moolenaar introduced the TRACE Act on December 9, 2026. Their press release frames it as a response to Chinese state-backed hackers using free, open-source AI tools, and it names Hugging Face and GitHub as the kind of platforms that would have to register anyone who uploads or downloads powerful models, agents, and hacking tools developed by foreign adversaries, including China. That is the pitch. The draft text is where the scope lives, and the draft is broader than the pitch.

## What the draft actually says

Start with the mechanism, because it is concrete. Under the published draft, a covered platform — any online service that hosts or distributes a covered model for download and is based in the United States or serves users there — would have to collect registration information before a user may upload or download a covered model. A downloader gives a name, country, affiliation, and a verified email and phone number, plus payment information if applicable. An individual uploader gives a government ID. An organization gives formation documents, an employer identification number if it has one, and the verified identity of each beneficial owner. The platform also keeps a record of each transfer: date, time, IP address, and which model moved.

Then the penalties. The draft fines a platform up to $50,000 per violation, and a user who knowingly gives false information up to $10,000 per violation. Those figures come from the draft itself, not from a summary of it.

The question that decides everything is what counts as a covered model. The draft's answer has two parts. First, origin: the model, agent, or tool was developed or provided by a foreign entity of concern, or derived from a foundation model that was. Second, for foundation models only, one of three triggers: its total parameter count sits at or above a level the Secretary of Commerce sets within a year of enactment and updates at least annually, the Secretary designates it, or the uploader declares it was trained, tuned, or marketed for offensive cyber operations or chemical, biological, radiological, or nuclear weapons work.

Read that second part again. Two of the three triggers require no hacking purpose at all. A model can enter scope because it is large enough, by a threshold that does not exist yet, or because Commerce names it. The lawful use you had in mind for it is not in the test.

## The derivative clause is the local-inference clause

The definition that matters most to people who run models at home is one short paragraph. "Derived from," the draft says, means anything created by fine-tuning, distilling, merging, quantizing, or otherwise modifying the weights of a foundation model.

That sentence does a lot of quiet work. The entire local-inference ecosystem runs on derivatives. You do not download a frontier model in its original precision and run it on a desktop card; you download a quantization, often made by a stranger, often several steps removed from the original release. Fine-tunes, merges, distillations, GGUF conversions — that is not an edge case of open models. That is the supply chain.

Under this draft, none of that severs the connection to the original. Quantizing a Chinese model into GGUF does not by itself break the link, and neither does fine-tuning it abroad. The derivative inherits the origin. So the registration desk does not sit only in front of the original release on Hugging Face. It sits in front of the shrunken copy you were going to run locally, uploaded by someone in another country, for a purpose that has nothing to do with hacking.

The scale of that is not small. Hugging Face's November 30 report, cited in the Hacker News story that put this bill in front of 1,295 points and 574 comments, says Chinese labs produce a majority of the Hub's most-liked open models and that Qwen alone has more than 180,000 derivatives. Hugging Face's summer report recorded 39.6 million monthly GGUF downloads for Qwen, against 20.8 million for Gemma and 7.5 million for Llama. Those are Hugging Face's own numbers, and they describe the everyday traffic of local inference: tens of millions of downloads a month, most of them derivatives, a large share of them Chinese in origin.

That is the builder consequence. The friction would not land on an abstraction called "open source." It would land on the specific workflow of pulling a quantized Qwen, DeepSeek, or Kimi derivative and running it on hardware you own — the workflow whose whole point was that no meter, no account, and no permission slip stood between you and the weights.

## What the bill does not do

Honesty requires the other half. This is a published draft, not law. The parameter threshold that decides how much of the ecosystem is actually covered would be set by Commerce after enactment, so the exact sweep is unknowable today; a high threshold would shrink the covered set to a handful of frontier-scale models, and a low one would sweep in the models people actually run at home. The draft also contains real privacy limits: registration data may be used only for compliance, may not be sold, may not be used for advertising, profiling, or training a model, must be deleted no later than two years after the account was last accessed, and may be disclosed to law enforcement only under a warrant, court order, or subpoena. And its rules of construction say it does not authorize denying access to a user who complies, and does not require registration for models that are not covered. Nobody is banned from anything in this text. They are registered.

The Hacker News headline that carried the story asks whether Anthropic's CEO wants to destroy open LLMs through this bill. That claim deserves the same discipline. The piece behind it documents real connections: donors reporting Anthropic as their employer gave the two sponsors' principal campaign committees at least $45,750 in the 2025–2026 cycle, per Federal Election Commission filings — personal contributions, not corporate Anthropic money. Anthropic says it funded the advocacy organization Public First Action with $40 million, earmarked, in Anthropic's own announcement, for education and policy work and excluded from influencing candidate elections; that organization ran ads praising Gottheimer and announced plans to highlight Moolenaar. And in June 2025, Anthropic's head of policy testified before Moolenaar's committee urging Congress to, in his written testimony's words, "implement appropriate export restrictions on certain model weights." All of that is documented. None of it shows that Anthropic drafted or requested the TRACE Act, and the intent in the headline is the author's framing, not an established fact. The connections are worth knowing. They are not proof of authorship.

For builders, the takeaway is practical: watch the threshold, not the headline. If this bill moves, the number Commerce eventually sets — and whether derivatives keep inheriting origin at every size — decides whether registration is a narrow rule about a few frontier models or a standing identity check in front of the quantized models on your own disk. The pitch is about hackers who leave no trace. The text is about everyone who downloads.

The model on your own hardware was supposed to be the one thing nobody could meter. This draft does not meter it. It just asks your name first.

Source: [Anthropic CEO Dario Amodei wants to destroy open LLMs through the TRACE Act](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants)
