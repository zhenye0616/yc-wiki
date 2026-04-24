---
topic: AI Era
subtopic: Research Science
aliases:
  - Chollet How We Get AGI
  - François Chollet
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/research-science
---

# François Chollet: How We Get To AGI

**Speaker:** François Chollet (Keras creator, Ndea)
**Talk:** [YouTube](https://www.youtube.com/watch?v=5QcCeSsNRks)
**Source:** `ai-startup-school/raw/Fran_ois_Chollet_How_We_Get_To_AGI__5QcCeSsNRks.txt`

## Thesis

Intelligence is not skill; it's the *efficiency* with which you convert past experience into operational competence over a space of novel future situations. Pre-training scaling laws produce automation, not invention — a 50,000× scale-up of base LLMs barely moved ARC-AGI. Real fluid intelligence needs [[test-time-compute|test-time adaptation]] (which started working in 2024) plus a second missing piece: discrete program search over compositional abstractions. AGI will come from hybrid systems that fuse Type-1 (perception/intuition) with Type-2 (program synthesis) abstraction.

## Key Takeaways

- **Intelligence = skill-acquisition efficiency, not skill itself.** Confusing skill with intelligence is a category error — like confusing a road network with a road-building company. Exam benchmarks measure crystallized skill, not intelligence.
- **Scaling alone doesn't cross the AGI threshold.** ARC-AGI 1 (2019) resisted the pre-training paradigm — basilines stuck near 0% despite 50,000× scale-up. Test-time adaptation (test-time training, program synthesis, CoT-as-reprogramming) was the real shift.
- **Two kinds of abstraction, both necessary.**
  - *Type 1* (value-centric): continuous distance, perception, intuition — what transformers excel at.
  - *Type 2* (program-centric): discrete graph isomorphism, reasoning, refactoring — what LLMs fail at (sorting, addition of digits-as-tokens).
- **ARC-AGI 2** (March 2025) is harder, all tasks require deliberate thinking, basilines score 0%, static reasoning systems score 1–2%; test-time-adapting systems do meaningfully better but remain below human level. Tested on 400 random people in San Diego; majority-vote of 10 = 100%.
- **ARC-AGI 3** (preview July 2025, full 2026) shifts to agency: the model is dropped into an unknown interactive environment with limited action budget and must infer goals, controls, and gameplay on the fly. Efficiency matters as much as success.
- **Kaleidoscope hypothesis.** The world seems endlessly novel but consists of a small number of recombinable "atoms of meaning" (abstractions). Intelligence mines these atoms and recombines them to face new situations.
- **Hybrid path forward.** Type-1 intuition fights combinatorial explosion in Type-2 program search. The Ndea architecture: a programmer-like meta-learner that, given a new task, synthesizes a program (deep-learning modules for perception + symbolic modules for reasoning) via deep-learning-guided discrete search, drawing from a growing global library of reusable abstractions.
- **Deep learning automates; discrete search invents.** Every historical example of AI creativity (AlphaGo's move 37, DeepMind's AlphaEvolve, 90s antenna designs) used discrete search.

## Entities Mentioned

- François Chollet — speaker
- Ndea — Chollet's new research lab
- ARC-AGI 1 / 2 / 3 — the benchmark series
- Keras — Chollet's open-source DL framework (context)
- [[openai|OpenAI]] — o3 cited as the breakthrough test-time-adapting system
- GPT-4.5, Llama 4 — baselines at 0% on ARC-AGI 2
- [[google-deepmind|Google DeepMind]] — AlphaGo, AlphaEvolve cited as discrete-search exemplars
- Jared Kaplan — referenced for scaling-laws talk

## Concepts Covered

- [[scaling-laws]] — thesis-scale counter: sufficient for automation, insufficient for invention
- [[evals-as-moat]] — ARC framed as the benchmark that directed attention, measured things others couldn't
- [[ai-native-products]] — "build what you measure"; poorly chosen metrics yield shortcut-ruled systems
- [[test-time-compute]] — Chollet frames test-time training / program synthesis / CoT-as-reprogramming as the 2024 shift
- Discrete program search, type-1/type-2 abstraction — core concepts not in manifest; noted for lead
- [[innovators-dilemma]] — not cited directly but implicit: labs pursuing pre-training-only approaches are hitting diminishing returns

## Notable Quotes

> "Skill is not intelligence, and displaying skill at any number of tasks does not show intelligence."

> "Deep learning doesn't invent, but search does."

> "You hit the target but you miss the points."

## References

- [[jared-kaplan-scaling]] — direct foil: scaling-laws argument Chollet pushes against
- [[musk-superintelligence]] — "this year or next" SI claims Chollet implicitly rejects
- [[fei-fei-li-spatial-intelligence]] — parallel argument that pure language scaling misses core structure
- [[altman-future-openai]] — o3 is the test-time-adaptation exemplar Chollet cites
- [[karpathy-software-3]] — "autonomy slider" maps loosely to Chollet's abstraction-library meta-learner
