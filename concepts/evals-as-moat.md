---
topic: AI Era
subtopic: AI Product Strategy
aliases:
  - Evals As Moat
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/ai-product-strategy
---

# Evals as Moat

## Definition

Evals-as-moat is the claim that proprietary evaluation suites — large banks of input/output pairs specific to a domain workflow, continuously grown from real customer failures — are a durable competitive advantage in an era where models are commoditizing. The moat is not the model; it's the test set that tells you *which* model, *which* prompt, and *which* workflow decomposition actually works for your customers' jobs. Evals also decouple you from any single model provider.

## How Founders Apply It

- **Grind two weeks per prompt to hit 97%+ accuracy.** Heller's Casetext discipline: most teams stop at 60-70% demo-accuracy and give up. Start with 100 tests, hold some out, add every real customer failure as a new test case.
- **Use an eval framework.** Promptfoo is the one Heller names; Ng cites `aisuite` for provider-agnostic swap-out.
- **Run evals on every new model release.** Ng: evals decide which new model to switch to. Token cost is rarely the binding constraint; correctness is.
- **Evals define the autonomy slider's right-edge.** You can only expand the agent's autonomy on tasks it's proven reliable on. Evals are the gating mechanism.
- **Decompose the expert workflow first,** then write evals per step — not one eval for the whole agent. Heller's Casetext decomposed legal research into clarify → plan → search → read-and-rank → note → draft → verify citations, each with its own eval.
- **Brand as the outcome, evals as the engine.** Perplexity's internal hallucination benchmark is load-bearing; accuracy-first is the brand.
- **Designers on eval teams** (Field): who decides what's measured decides what the model optimizes for; product sense needs to be in the room.

## Who Advocates It

- [[idea-to-650m-exit|Jake Heller]] is the corpus's canonical voice: "evals are the moat." The two-week prompt-grind per step is what separated Casetext from the 60%-accuracy competitors that died.
- [[andrew-ng-building-faster|Ng]] generalizes it: strong evals buy you both quality and the freedom to swap models; teams that pick the wrong architectural building block waste 10× the time.
- [[jared-kaplan-scaling|Kaplan]] frames evals as the near-term research bottleneck — oversight signals for nuanced tasks (taste, judgment) are exactly what's needed to push RL further.
- [[aravind-agentic-search|Srinivas]] treats Perplexity's hallucination benchmark as identity: narrow obsessions (accuracy, speed-to-first-token, citation quality) tracked in internal evals.
- [[chollet-how-we-get-agi|Chollet]] reinforces from the research side: "build what you measure" — poorly chosen benchmarks yield shortcut-ruled systems; ARC was designed specifically to resist the measurements that LLMs had optimized for.
- [[dylan-field-figma|Field]] adds: designers should be on eval teams, because product intuition about the user beats researcher intuition in pure abstraction.
- [[ask-before-ai-startup|Cochran]] points to alignment evals as economically load-bearing: long-horizon agents are unsellable without them.

## Tensions / Counter-Views

No speaker argues against evals. The disagreement is whether they're sufficient as a moat. [[altman-future-openai|Altman]] implicitly counters — "real defensibility is often built *after* you have the only good thing in market"; evals alone don't create the distribution or brand position that outlasts commoditization. [[aravind-agentic-search|Srinivas]] partially agrees: evals + brand + speed of iteration; evals alone don't beat the frontier labs if they decide to copy. [[aaron-levie-startups-win|Levie]] argues consumption-pricing + vertical integration are the enterprise moats, with evals the quality floor underneath.

## Related Concepts / Entities

- [[ai-native-products]]
- [[partial-autonomy]]
- [[forward-deployed-engineer]]
- [[build-for-next-model]]
- [[anthropic]]
- [[perplexity]]
- [[ai-moats-debate]] — one of seven moat positions argued in the corpus
