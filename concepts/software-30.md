---
topic: AI Era
subtopic: AI Product Strategy
aliases:
  - Software 3.0
  - Software 1.0 2.0 3.0
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/ai-product-strategy
---

# Software 3.0

## Definition

Software 3.0 is Karpathy's framing: software has gone through three generations of "source code." **Software 1.0** is code humans write for computers (C, Python). **Software 2.0** is neural-network weights tuned by gradient descent (Hugging Face is "GitHub for Software 2.0"). **Software 3.0** is LLMs programmed in English via prompts — natural language is the new high-level programming layer. The three paradigms coexist; engineers entering the field should be fluent in all three and switch between them depending on the task.

## How Founders Apply It

- **Be fluent in all three layers.** Some problems dissolve into a prompt; some need a fine-tuned classifier; some still want a hand-rolled for-loop. Pick the cheapest representation per subtask.
- **Treat frontier LLMs as a new OS (circa 1960s).** Closed labs (OpenAI, Anthropic, Google) = Windows/macOS. Open weights (Llama) = Linux. Compute is centralized, time-shared, accessed over the network. A GUI paradigm is still missing — whoever invents it captures huge surface area.
- **English is now a programming language** ([[vibe-coding|vibe-coding]] is the concrete practice). The old 5-10-year barrier to writing software collapses; devops becomes the new bottleneck.
- **Build software for LLMs as a new consumer.** `llms.txt`, markdown docs, replace "click here" with curl commands, MCP servers, tools like DeepWiki — meet LLMs halfway so they can operate your product without a browser.
- **Don't reach for full autonomy when partial works.** A 10,000-line diff you can't verify is worthless; [[partial-autonomy|keep the AI on a leash]] with visual diffs and command-Y/command-N — Iron Man suit, not Iron Man robot.

## Who Advocates It

- [[karpathy-software-3|Karpathy]] authored the 1.0 / 2.0 / 3.0 framing. Core talk; every downstream concept in this corpus (vibe coding, partial autonomy, LLM-as-OS, LLM-as-consumer) flows from it.
- [[amjad-masad-replit|Masad]] extends the framing operationally — Replit as the habitat where Software 3.0 apps actually run (sandboxed VM, auth, DB, deploys, transactional filesystem).
- [[andrew-ng-building-faster|Ng]] provides the "value must be at the application layer" corollary: apps must generate enough revenue to pay for models, clouds, and fabs, so the biggest opportunities have to live above the 2.0/3.0 layer.
- [[dylan-field-figma|Field]] calls today's chat UX "the MS-DOS of AI" — the 3.0 GUI hasn't been invented, which is a founder opening.

## Tensions / Counter-Views

[[chollet-how-we-get-agi|Chollet]] is the corpus's explicit counter: pre-training scaling produces *automation* (Type-1 pattern matching), not *invention*. English-as-programming-language works for tasks the model has seen; truly novel problems need discrete program search (what he calls Type-2 abstraction). Software 3.0 in Chollet's reading is a powerful but bounded layer, not a general programming substitute. See [[scaling-laws]] for the deeper debate.

## Related Concepts / Entities

- [[vibe-coding]]
- [[partial-autonomy]]
- [[ai-native-products]]
- [[karpathy]]
- [[scaling-laws]]
