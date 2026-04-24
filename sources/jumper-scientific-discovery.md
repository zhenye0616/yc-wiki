---
topic: AI Era
subtopic: Research Science
aliases:
  - Jumper Scientific Discovery
  - John Jumper
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/research-science
---

# John Jumper: AI is Revolutionizing Scientific Discovery

**Speaker:** John Jumper (Google DeepMind, Nobel Laureate)
**Talk:** [YouTube](https://www.youtube.com/watch?v=2Yguz5U-Nic)
**Source:** `ai-startup-school/raw/Nobel_Laureate_John_Jumper_AI_is_Revolutionizing_Scientific_Discovery__2Yguz5U-Nic.txt`

## Thesis

The public AI narrative over-weights data and compute and under-weights research ideas. AlphaFold 2's advance came from a small team and a training run that fit in 128 TPU-v3 cores for two weeks — what differentiated it was a set of mid-scale ideas, not scale. Measured rigorously: AlphaFold 2 trained on 1% of the data matched AlphaFold 1 on 100% — meaning the research ingredient was worth ~100x the data. The larger lesson for AI founders: in AI for science, ideas amplify data and compute, and accessibility plus external benchmarks are what build the social trust that turns a model into a scientific tool.

## Key Takeaways

- **Research is worth 100x data.** The clean ablation: AlphaFold 2 at 1% data ≈ AlphaFold 1 at 100% data. A reminder that mid-scale ideas — not just transformers, not just scale — drive breakthroughs.
- **No single idea is the answer.** AlphaFold 2's ~30 GDT gain over v1 decomposed across many ablations; equivariance alone accounted for only 2–3 points. "It's about many mid-scale ideas that add up."
- **Biological-relevance threshold matters more than 1% improvements.** Grinding accuracy upward is invisible until you cross the line at which an experimental biologist actually uses the model.
- **Blind benchmarks are the only honest signal.** CASP has run every two years since 1994 on structures whose answers are unpublished. Internal benchmarks are overfit by construction.
- **Open-source code wasn't enough — the database was.** Releasing 300K (later 200M) predicted structures in an accessible database is what triggered viral adoption. Specialists trusted the code release immediately; general biologists only trusted the database when they could check it against their own unpublished protein.
- **Users do the darnedest things.** Two days after release, Morowaki chained proteins together with linker residues — the best protein-interaction prediction in the world fell out of "prompt engineering for proteins."
- **Experiments test hypotheses, not predictions.** A common misunderstanding is that AI-predicted structures must be individually verified; the MIT Zhang Lab used a rough AlphaFold prediction to re-engineer a molecular syringe for targeted drug delivery — the prediction was a hypothesis generator, not a ground truth.

## Entities Mentioned

- [[google-deepmind|Google DeepMind]] — Jumper's team
- AlphaFold 1 / AlphaFold 2 — the systems; v2 is the Nobel-recognized advance
- Protein Data Bank (PDB) — 50-year-old open dataset that made the work possible
- CASP — the biennial blind-assessment competition
- MIT Zhang Lab — used AlphaFold to re-engineer a contractile injection system for targeted delivery
- Al-Quraishi lab — ran the 1%-data ablation study
- Yoshitaka Morowaki — found emergent protein-interaction prediction two days after release

## Concepts Covered

- [[scaling-laws|Scaling Laws]] — Jumper's explicit pushback: scale matters, but ideas amplify it 100x here
- [[evals-as-moat|Evals as Moat]] — external blind benchmarks (CASP) as the reliability bedrock
- [[ai-native-products|AI-Native Products]] — the database-as-product insight parallels how consumer AI products distribute

## Notable Quotes

> "We tell too many stories about the first two — data and compute — and not enough about the third, research."

> "The real cost of compute is the cost of ideas that didn't work."

> "When you build the right tool, when you solve the right problem, it matters and it changes the lives of people who are doing things not that you would do but building on top of your work."

## References

- [[chelsea-finn-robots|Chelsea Finn: Building Robots]] — parallel pre-train / curated post-train recipe story
- [[jared-kaplan-scaling|Jared Kaplan: Scaling]] — contrasting emphasis on scale as the primary driver
- [[chollet-how-we-get-agi|Chollet: How We Get To AGI]] — shared suspicion that pure scale is overcredited
- [[google-deepmind]] — entity page
- [[evals-as-moat]] — concept page
