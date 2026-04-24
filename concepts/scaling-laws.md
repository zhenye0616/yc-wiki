---
topic: AI Era
subtopic: Scaling & Models
aliases:
  - Scaling Laws
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/scaling-models
---

# Scaling Laws

## Definition

Scaling laws are the empirical, power-law relationships between model capability and inputs — compute, data, parameters — discovered to hold across many orders of magnitude. Kaplan (with others) first published them for pre-training in 2020; subsequent work established analogous laws for reinforcement learning and test-time (inference) compute. The laws are the operative "physics" underlying AI roadmaps: they turn capability forecasting into extrapolation.

## How Founders Apply It

- **Plan on the trajectory, not today's model.** Kaplan: "Experiment on the boundaries of what AI can do, because those boundaries are moving rapidly." Products that Claude 4 almost handles will be shipped by Claude 5.
- **Build for the next model, not the current one.** Masad: "Be okay with building crappy products today because the models will get better in two months." Karpathy echoes the same stance.
- **Capability forecast: time-horizon doubling every ~7 months** (METR). Current models handle hours-long software-engineering tasks; extrapolation puts days, then weeks, then months within a few years.
- **Two scaling axes, not one.** Pre-training scales with compute/data/params; RL scales with compute on a clean ELO curve (Andy Jones's Hex study). Test-time compute is the third axis (o1/o3-style reasoning).
- **Token cost is rarely the binding constraint.** Ng: don't pre-optimize. Architect for easy provider swap-out. Evals decide which new model to adopt.
- **"How to break a scaling law."** Kaplan's honest answer: whenever scaling appeared to fail, the cause was a training bug — architecture, precision, bottleneck — not a fundamental limit. A founder building against the curve should assume continuity unless they have a specific reason not to.

## Who Advocates It

- [[jared-kaplan-scaling|Kaplan]] is the canonical source — he co-discovered the pre-training laws and extends the framing to RL and time-horizon doubling. "Trends as precise as anything in physics or astronomy."
- [[altman-future-openai|Altman]] treats scaling as the contrarian 2015 bet that founded OpenAI — then-crazy, now load-bearing. The resulting "product overhang" from reasoning models is the current founder opportunity.
- [[truell-building-cursor|Truell]] used the scaling-laws conviction as the explicit pivot trigger in late 2022: "all of coding flows through models within five years" was believable only if you took the laws seriously.
- [[amjad-masad-replit|Masad]] applies scaling-laws forecasting to the roadmap: L1→L5 autonomy ladder assumes reliability continues to improve predictably.

## Tensions / Counter-Views

[[chollet-how-we-get-agi|Chollet]] is the explicit counter: pre-training scaling produces automation, not invention. A 50,000× scale-up of base LLMs barely moved ARC-AGI; the real 2024 shift was test-time adaptation (test-time training, program synthesis, CoT-as-reprogramming), not more pretraining. Scaling is necessary but insufficient; fluid intelligence requires discrete program search over compositional abstractions. Kaplan and Chollet implicitly frame the two ends of the roadmap debate — Kaplan sees AGI as a function of continued scaling plus three "mundane" ingredients (org context, memory, oversight signals); Chollet sees scaling hitting diminishing returns without a Type-2 abstraction layer.

## Related Concepts / Entities

- [[test-time-compute]]
- [[build-for-next-model]]
- [[partial-autonomy]]
- [[ai-native-products]]
- [[anthropic]]
- [[openai]]
