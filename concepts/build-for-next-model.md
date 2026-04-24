---
topic: AI Era
subtopic: AI Product Strategy
aliases:
  - Build For The Next Model
  - Frontier Building
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/ai-product-strategy
---

# Build for the Next Model

## Definition

A strategic posture in which AI startups deliberately design products that don't quite work today, because the next frontier-model release will close the capability gap. The premise: scaling laws and RL scaling laws have held across many orders of magnitude, and the time-horizon of tasks models can complete is doubling roughly every seven months. Companies that over-engineer for today's limitations (prompt hacks, complex orchestration around weak reasoning) lock themselves into workarounds that become dead weight when the underlying model improves.

## How Founders Apply It

Concrete heuristics that recur across the corpus:

- **Ship crappy products today** — Amjad Masad's blunt formulation: "be okay with building crappy products today because two months down the line the models will get better and your product will suddenly become viable."
- **Live at the capability frontier.** Ship the feature that works 40% of the time now and will work 95% in six months, rather than the feature that works 95% today but will be commoditized.
- **Don't over-specialize orchestration.** If you build a ten-step RAG pipeline to work around a model's context-window limits, the next 2M-token model kills your differentiation.
- **Build the capability your product will need at L5 autonomy, not L2.** Masad's five-level ladder: don't optimize for today's Copilot-style completion; design for the agent operator spinning up a thousand sandboxes at 95%+ reliability.
- **Invest in evals that scale with the model.** Your eval suite, not your prompts, is what survives the next release. Andrew Ng's `aisuite` for hot-swapping providers is the architectural corollary.

The posture is not "wait for the model" — it's "ship ambitious now, watch the model catch up to you."

## Who Advocates It

- [[jared-kaplan-scaling|Jared Kaplan]] delivers the quantitative case: two scaling laws, 7-month time-horizon doubling — "experiment on the boundaries of what AI can do, because those boundaries are moving rapidly." A product Claude 4 almost handles will be shipped by Claude 5.
- [[amjad-masad-replit|Amjad Masad]] gives the operator version: "the models will get better in two months — your product will suddenly become viable." Replit's L1–L5 autonomy ladder is built on this assumption.
- [[aaron-levie-startups-win|Aaron Levie]] applies it to the GTM window — three years to found AI companies before incumbents ship their agents; build for the AI tailwind or don't start.
- [[truell-building-cursor|Michael Truell]] — the Cursor pivot was "all of coding flows through models in 5 years," a thesis competitors claimed to share but didn't act on.
- [[altman-future-openai|Sam Altman]] frames the "product overhang": reasoning models opened a design space most startups haven't built for yet; price-performance is falling 5x per week.

## Tensions / Counter-Views

François Chollet's pushback is explicit: scaling produces automation, not invention. A 50,000x scale-up of base LLMs barely moved ARC-AGI; "building for the next model" fails if you're betting on capabilities scaling alone can't unlock. Chollet argues test-time adaptation and discrete program search are the real frontier — the *kind* of improvement matters, not just "better."

Jordan Cochran adds a softer hedge: planning two years out is correct, but the plan will still be wrong. Treat "build for the next model" as a directional stance, not a deterministic forecast.

## Related Concepts / Entities

- [[scaling-laws]]
- [[test-time-compute]]
- [[ai-native-products]]
- [[evals-as-moat]]
- [[partial-autonomy]]
- [[anthropic]]
- [[cursor]]
