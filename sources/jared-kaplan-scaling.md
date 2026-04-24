---
topic: AI Era
subtopic: Scaling & Models
aliases:
  - Jared Kaplan Scaling
  - Jared Kaplan
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/scaling-models
---

# Jared Kaplan: Scaling and the Road to Human-Level AI

**Speaker:** Jared Kaplan (Anthropic co-founder)
**Talk:** [YouTube](https://www.youtube.com/watch?v=p8Jx4qvDoSo)
**Source:** `ai-startup-school/raw/Scaling_and_the_Road_to_Human-Level_AI_Anthropic_Co-founder_Jared_Kaplan__p8Jx4qvDoSo.txt`

## Thesis

AI progress isn't magic — it's two scaling laws, one for pre-training compute and one for reinforcement learning compute, each holding across many orders of magnitude. Kaplan's ex-physicist "ask dumb questions" instinct uncovered both. The resulting trajectory: the time-horizon of tasks an AI can complete is doubling roughly every seven months, which extrapolated puts days-to-weeks-long autonomous work within a few years. The missing ingredients for human-level AI are organizational knowledge, long-horizon memory, and better oversight signals for fuzzy tasks.

## Key Takeaways

- **Two scaling axes, not one.** Pre-training scales predictably with compute/data/params; RL scales predictably too (Andy Jones's Hex study showed clean ELO-vs-compute lines years before it went mainstream).
- **Time-horizon doubling every ~7 months** (per METR). Current frontier models handle hours-long software-engineering tasks; extrapolation puts days, weeks, months within a few years.
- **Ingredients left for AGI are mundane, not mystical.** Organizational context, persistent memory, and oversight signals for nuanced reward (taste, good jokes, research judgment) — all being actively built into Claude 4.
- **[[build-for-next-model|Build products that don't quite work yet]].** Because the frontier is moving predictably, a product Claude 4 almost handles will be shipped by Claude 5. Ambition pays a scaling-laws dividend.
- **AI integrating AI.** The main bottleneck is integration speed, not raw capability; using AI to integrate AI into existing workflows is where most of the compounding value lives near-term.
- **Judgment ≈ generation for AI, unlike humans.** This has a sharp product consequence: humans manage AI like senior reviewers, not first-drafters.
- **How to break a scaling law.** Kaplan's honest answer: whenever scaling appeared to break in his career, the cause was a training bug — architecture, precision, or bottleneck — not a fundamental limit.
- **Economic pressure aligns alignment research.** Long-horizon agents are commercially useless without being controllable, so near-term alignment progress is driven by basic viability, not altruism.

## Entities Mentioned

- [[anthropic|Anthropic]] — Kaplan's company; co-founded with Dario and Daniela Amodei
- [[claude|Claude]] — the 4.x family; Kaplan highlights improved agentic coding, memory, and oversight
- [[openai|OpenAI]] — implicit baseline (GPT-3 was the pre-training scaling-law substrate)
- AlphaGo / Hex (Andy Jones) — the earliest clean RL scaling-law result
- METR — measured the 7-month time-horizon doubling
- AI 2027 — extrapolation referenced for the capability timeline
- Dario Amodei — "Machines of Loving Grace" essay cited as the optimistic endpoint picture

## Concepts Covered

- [[scaling-laws|Scaling Laws]] — Kaplan's own contribution; he frames them as a physicist-style regularity spanning many orders of magnitude
- [[partial-autonomy|Partial Autonomy]] — AI as a colleague whose work you sanity-check; matches Karpathy's "autonomy slider"
- [[ai-native-products|AI-Native Products]] — build at the boundary; anticipate the next model
- [[build-for-next-model|Build for the Next Model]] — explicit "Claude 4 almost, Claude 5 ships" design rule
- [[evals-as-moat|Evals as Moat]] — implicit in his advice to find reward signals where RL can still make progress

## Notable Quotes

> "We found that there's actually something very, very, very precise and surprising underlying AI training. This really blew us away — trends as precise as anything that you see in physics or astronomy."

> "If scaling laws are failing, it's because we've screwed up AI training in some way."

> "Experiment on the boundaries of what AI can do, because those boundaries are moving rapidly."

## References

- [[chollet-how-we-get-agi|François Chollet: How We Get To AGI]] — explicit counterpoint on whether scaling suffices
- [[altman-future-openai|Sam Altman: Future of OpenAI]] — parallel view from the other frontier lab
- [[ask-before-ai-startup|Ask These Questions Before Starting An AI Startup]] — same "AGI in 2-3 years" planning horizon
- [[anthropic]] — entity page
- [[claude]] — entity page
- [[scaling-laws]] — concept page
