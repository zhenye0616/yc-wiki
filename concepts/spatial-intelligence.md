---
topic: AI Era
subtopic: Research Science
aliases:
  - Spatial Intelligence
  - World Models
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/research-science
---

# Spatial Intelligence

## Definition

The capacity to understand, generate, reason about, and act in 3D worlds — not just 1D token streams. Fei-Fei Li's thesis: language took evolution less than a million years; vision took 540 million; intelligence arose *with* vision, and AGI cannot be complete without spatial intelligence. Unlike language (which is purely generative and has no ground truth in nature), vision is projection-based, inherently 4D with time, and combines generation with reconstruction from the real world. The corresponding foundation-model class — world models — is positioned as the next research frontier alongside LLMs.

## How Founders Apply It

Operationally, spatial intelligence is a *foundation-model problem with two end markets on a continuum:*

- **Generation side** — games, metaverse, creative tools, VFX, architectural design. Dial the model toward synthesis.
- **Reconstruction side** — robotics, real-world perception, autonomous systems. Dial toward grounding in measured 3D input.

The same underlying model serves both by varying the loss and conditioning, which is what World Labs is building.

Chelsea Finn's robotics playbook makes the reconstruction side concrete:

- **Pre-train on everything, post-train on curated demonstrations.** The LLM recipe transferred.
- **Data diversity beats target-environment data.** In the Pi-zero mobile-manipulation work, mobile data was 2.4% of the mix; training on diverse static data from 100+ rooms closed most of the generalization gap to novel Airbnbs.
- **Hybrid data.** Real-world + synthetic, with quality gating. Simulation alone has a reality gap; YouTube alone has an embodiment gap; industrial-automation data has scale but no diversity.
- **Frontier LLMs are weak planners for robots.** Off-the-shelf VLMs lack the visual grounding robotics needs; purpose-trained hierarchical policies beat them.

## Who Advocates It

- [[fei-fei-li-spatial-intelligence|Fei-Fei Li]] is the defining voice — "AGI will not be complete without spatial intelligence." World Labs builds foundation models whose outputs are 3D worlds, spanning generation and reconstruction on a single continuum.
- [[chelsea-finn-robots|Chelsea Finn]] delivers the embodied-AI counterpart at Physical Intelligence — Pi-zero as a 3B-parameter VLA, diffusion action head on a PaliGemma backbone, data-diversity-beats-scale as the lesson.
- [[chollet-how-we-get-agi|François Chollet]] echoes the structural argument from a different angle — language scaling alone misses core structure; intelligence requires abstractions and discrete search over them.
- [[musk-superintelligence|Elon Musk]] predicts humanoid robots will outnumber all other robots 10x and humans 5-10x — a massive bet on physical embodiment requiring spatial intelligence at scale.
- [[jumper-scientific-discovery|John Jumper]] — AlphaFold's protein-structure work is a domain-specific spatial-intelligence success story; 3D structure as the representation, with mid-scale research ideas amplifying data 100x.
- [[karpathy-software-3|Andrej Karpathy]] — Tesla Autopilot as the prior partial-autonomy embodiment of spatial reasoning; Li was his PhD advisor.

## Tensions / Counter-Views

Li's frame treats spatial intelligence as a distinct modality requiring structural priors that pure language scaling won't produce. Kaplan's scaling-laws position is quieter on this but implicitly more optimistic — spatial tasks should yield to the same pre-training + RL recipe with enough data and compute. Finn's field data lands between them: scale is necessary but *subordinate* to solving the problem; data diversity, curated post-training, and the right architectural choices (tokenized actions with stop-gradient) matter more than raw pre-training compute.

Chollet's adjacent view: structure matters, and the right abstractions (Type-1 perception + Type-2 program search) are what spatial-intelligence systems will need — arguably a sharper structural claim than Li's.

## Related Concepts / Entities

- [[scaling-laws]]
- [[ai-native-products]]
- [[evals-as-moat]]
- [[build-for-next-model]]
- [[physical-intelligence]]
- [[google-deepmind]]
- [[tesla]]
