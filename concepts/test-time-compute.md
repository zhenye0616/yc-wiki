---
topic: AI Era
subtopic: Scaling & Models
aliases:
  - Test-Time Compute
  - Reasoning Models
  - Inference Scaling
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/scaling-models
---

# Test-Time Compute

## Definition

A scaling axis distinct from pretraining: spending more compute at inference — via chain-of-thought, search, self-critique, or multiple sampling — to produce better answers from the same underlying model. OpenAI's o1/o3 family crystallized the approach in late 2024. Test-time compute behaves like a scaling law in its own right: more inference tokens or more parallel samples reliably improve performance on reasoning tasks, adding a second exponential to AI progress on top of pretraining scaling.

## How Founders Apply It

Practical implications for builders:

- **Price/performance moves fast.** Altman notes o3 was 5x more expensive a week earlier than his talk. Any product built around "this inference is too expensive" ages in weeks.
- **Latency is the tradeoff.** Test-time compute exchanges wall-clock seconds for accuracy. Consumer chat UIs can't always eat 30-second latencies; agentic tasks (running in the background) can.
- **Sampling + simulation can beat pure reasoning tokens.** Amjad Masad's Replit Agent v3 forks the sandbox file system, runs the agent N ways in parallel, and merges the winning branch — giving environment feedback where o3-style thinking alone is "synopsistic."
- **Evals must be redesigned per generation.** Static reasoning benchmarks that o3 saturates don't predict behavior on ARC-AGI 2 or long-horizon agentic tasks; Chollet's ARC-AGI 3 tests efficiency, not just success.
- **The architectural frontier is fusion.** Nadella's "next algorithmic frontier": an end-to-end integrated response-reasoning loop fusing pretraining, post-training, and test-time compute into one training objective.

## Who Advocates It

- [[chollet-how-we-get-agi|François Chollet]] — test-time adaptation (o3) is "the real shift" that pure pretraining scaling couldn't produce; scored a breakthrough on ARC-AGI 1 where base LLMs stayed near 0% despite 50,000x scale-up.
- [[altman-future-openai|Sam Altman]] — reasoning models (o3, o4-mini) opened "a new design space most startups haven't built for"; the product overhang is enormous.
- [[nadella-microsoft-ai-bets|Satya Nadella]] — lists test-time compute + RL as the third scaling regime after pre-train and post-train; predicts an integrated response-reasoning loop as the next paradigm.
- [[amjad-masad-replit|Amjad Masad]] — pushes past "more reasoning tokens" to environment simulation: snapshot-based file system enables N-parallel agent runs where thinking alone plateaus.
- [[jared-kaplan-scaling|Jared Kaplan]] — two scaling axes (pre-training and RL); test-time compute sits inside the RL regime and exhibits the same multi-order-of-magnitude regularity.

## Tensions / Counter-Views

Kaplan and Chollet frame test-time compute very differently. Kaplan sees it as one more axis where scaling laws hold predictably — another engine for the same trajectory. Chollet sees it as a *qualitative* break from the pretraining paradigm: it introduces the program-search-like Type-2 reasoning LLMs had been missing. Both agree test-time compute matters; they disagree on whether it's continuity or rupture.

Masad's practical counter: more reasoning tokens without environment feedback is "synopsistic" — theoretical reasoning without reality check. Environment-grounded sampling (running the code, observing the outcome) beats pure thought in agentic tasks.

## Related Concepts / Entities

- [[scaling-laws]]
- [[build-for-next-model]]
- [[ai-native-products]]
- [[evals-as-moat]]
- [[partial-autonomy]]
- [[openai]]
- [[anthropic]]
- [[chatgpt]]
