---
topic: AI Era
subtopic: Robotics
aliases:
  - Physical Intelligence
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/robotics
---

# Physical Intelligence

## What It Is

Physical Intelligence (often written "Pi") is the robotics-foundation-model startup co-founded by Chelsea Finn with collaborators from Stanford and Google. Rather than building one robot per task, Pi trains a single generalist Vision-Language-Action (VLA) model — Pi-zero — across many embodiments, environments, and tasks, using a pre-train / post-train recipe borrowed directly from language modeling. Pi is the canonical AI-era example in this corpus of a robotics company whose thesis is "frontier models for bodies."

## Why It Matters in This Corpus

Physical Intelligence is the concrete subject of [[chelsea-finn-robots|Chelsea Finn's talk]] — every empirical claim she makes (pre-train on everything, post-train on curated demonstrations, diversity beats target-environment data, tokenized actions + stop-gradient preserves language following) is grounded in Pi-zero experiments. It also functions across the AI-startup corpus as the evidence-of-existence that the scaling-and-foundation-model playbook can cross into physical systems: when Musk talks about humanoids outnumbering humans 10-to-1, or when Kaplan draws capability-horizon curves, Finn's work is the parallel case that keeps those claims from being pure speculation.

## Appearances

- [[chelsea-finn-robots|Chelsea Finn: Building Robots That Can Do Anything]] — the full thesis talk. Pi-zero (3B-parameter VLA on a PaliGemma backbone with flow-matching action head) is the object of study; mobile-manipulation generalization to novel Airbnbs with only 2.4% mobile data is the headline result.
- [[musk-superintelligence|Elon Musk: Digital Superintelligence]] — adjacent humanoid-robotics context; Musk's "pedal-to-the-metal on robotics" frame is what makes Finn's foundation-model approach commercially urgent.

## Related Entities / Concepts

- [[tesla]]
- [[scaling-laws]]
- [[evals-as-moat]]
- [[ai-native-products]]
- [[spatial-intelligence]]

## External

https://www.physicalintelligence.company
