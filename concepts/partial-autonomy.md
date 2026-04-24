---
topic: AI Era
subtopic: Agents & Autonomy
aliases:
  - Partial Autonomy
  - Autonomy Slider
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/agents-autonomy
---

# Partial Autonomy

## Definition

Partial autonomy is the design stance that LLM products should expose a tunable "autonomy slider" — tab-complete at one end, full-repo agent at the other — keeping a human in the verification loop at every step. Karpathy's framing: "Iron Man suit, not Iron Man robot." The 2025-era claim is explicit: full-autonomy agents are not the right near-term target; partial-autonomy apps are.

## How Founders Apply It

- **Design the slider as the primary UX.** Cursor's surface is the canonical example: tab-complete → chunk edit → whole-repo agent. Perplexity: quick search → research → deep research. Let the user pick how much to delegate per action.
- **Speed up the generation-verification loop.** Small concrete prompts, visual diffs, keyboard shortcuts (command-Y / command-N) to accept or reject. A 10,000-line diff the human can't audit is worthless.
- **Human checkpoints at high-consequence steps.** Before the agent commits, deploys, or spends money — always show the diff and ask.
- **Track trust as a function of eval coverage.** Autonomy can be expanded only where the user trusts the model, and trust is a function of observed reliability on a domain-specific eval suite.
- **Masad's autonomy ladder** is the product roadmap: L1 IntelliSense → L2 Copilot-style completion → L3-L4 today's agents → L5 one operator directing thousands of agents at 95%+ reliability. Ship the next rung, not L5.
- **Sampling and simulation beat more reasoning tokens alone** (Replit v3): fork the environment with a snapshot filesystem, run the agent many ways in parallel, merge the winning branch.

## Who Advocates It

- [[karpathy-software-3|Karpathy]] coined the "autonomy slider" framing and the Iron Man suit analogy. His core claim: "2025 is the year of agents" is wrong — this is the *decade* of agents. Keep humans in the loop.
- [[truell-building-cursor|Truell]] builds the canonical partial-autonomy coding UX — Cursor's entire product is the engineer's autonomy slider. Tab-complete and next-edit prediction were deliberate wedges.
- [[amjad-masad-replit|Masad]] provides the five-level ladder (L1-L5) and the sampling/simulation trick — trust partial autonomy more by running many agents in parallel against a checkpointable VM.
- [[aravind-agentic-search|Srinivas]] applies the slider to search: quick / research / deep research are three autonomy tiers Karpathy explicitly cites.
- [[jared-kaplan-scaling|Kaplan]] frames the trajectory: as task-time-horizons double, the slider moves right; judgment ≈ generation for AI (unlike humans), so users "manage AI like senior reviewers, not first-drafters."
- [[ask-before-ai-startup|Cochran]] adds the trust gate: handoff from human-reviewed minutes to autonomous days happens only when alignment-level trust is earned.
- [[aaron-levie-startups-win|Levie]] extends the same idea to enterprise: per-unit-of-work pricing only becomes sellable when agents have earned partial autonomy in the workflow.

## Tensions / Counter-Views

No speaker in the corpus argues for full autonomy *today*. The tension is the trajectory. Karpathy says the decade of agents, slow walk; Kaplan's extrapolation puts days-to-weeks of autonomous work within a few years; Masad's L5 is "one operator with thousands of agents at 95%+ reliability" as a near-term North Star. Cochran counters that long-horizon agents require alignment progress we don't yet have — so the slider's right end is gated by an open research problem, not just scale.

## Related Concepts / Entities

- [[software-30]]
- [[agentic-search]]
- [[ai-native-products]]
- [[evals-as-moat]]
- [[cursor]]
- [[replit]]
