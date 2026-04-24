---
topic: AI Era
subtopic: AI Product Strategy
aliases:
  - Andrew Ng Building Faster
  - Andrew Ng
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/ai-product-strategy
---

# Andrew Ng: Building Faster with AI

**Speaker:** Andrew Ng (DeepLearning.AI, Landing AI, AI Fund)
**Talk:** [YouTube](https://www.youtube.com/watch?v=RNJCfif1dPY)
**Source:** `ai-startup-school/raw/Andrew_Ng_Building_Faster_with_AI__RNJCfif1dPY.txt`

## Thesis

Execution speed is the strongest predictor of startup success, and AI has compressed every step of the build loop — especially engineering. The biggest opportunities sit at the application layer, not the model layer. Four levers buy speed: concrete ideas, AI-assisted engineering, a portfolio of fast user-feedback tactics, and deep technical judgment about AI building blocks.

## Key Takeaways

- **The application layer is where the value must be.** By accounting identity, apps must generate enough revenue to pay foundation models, clouds, and fabs — so the biggest opportunities have to live there.
- **Agentic AI is the most important trend.** Iterative workflows (outline → research → draft → critique → revise) are the difference between working and not-working for most real tasks; a new orchestration layer now sits above the foundation models.
- **Only pursue concrete ideas.** "Use AI to optimize healthcare assets" is vague — always right, impossible to build. "Let hospitals book MRI slots online" is concrete — buildable this afternoon, falsifiable fast. Vague ideas get kudos; concrete ideas buy speed.
- **Prototype speed has 10×'d; production only 30–50%.** For quick-and-dirty prototypes, write insecure code on purpose (as long as it stays on your laptop). Rebuild the whole codebase three times in a month if you need to — tech stack is now a two-way door.
- **Product management is the new bottleneck.** With engineers much faster, one team proposed a 1 PM : 0.5 engineer ratio. PMs who code and engineers with product instincts win.
- **Use a portfolio of feedback tactics ordered by speed.** Self-dogfood → 3 teammates → 3–10 strangers in hotel lobbies → 100 testers → A/B tests. A/B testing is now one of the *slowest* tactics.
- **Staying on top of AI building blocks compounds.** Prompting, [[evals-as-moat|evals]], guardrails, RAG, voice agents, async, embeddings, fine-tuning, graph DBs — each new block multiplies what you can combine. Teams that pick the wrong architectural bit don't run 2× slower; they waste 10× longer down a blind alley.
- **Everyone on the team should learn to code.** CFO, head of talent, recruiters, front-desk — all perform better when they can code. "Don't learn to code because AI will automate it" may be the worst career advice ever given.
- **Token cost is rarely the real problem.** Don't pre-optimize. Architect for easy swap-out of model providers (Ng open-sourced `aisuite` for this). Evals run on every new model release decide which to switch to.

## Entities Mentioned

- Andrew Ng — speaker
- AI Fund — venture studio building ~1 startup/month
- DeepLearning.AI, Coursera — Ng's education orgs
- [[cursor|Cursor]], Windsurf — prior-gen AI IDEs
- [[github-copilot|GitHub Copilot]] — autocomplete baseline
- Claude Code, OpenAI Codex, o3 — current agentic coding assistants
- Midjourney — used as example of prompt-craft mattering (Tommy's art-history priors beat Ng's)
- SB 1047 — California bill Ng opposed as open-source chilling

## Concepts Covered

- [[evals-as-moat]] — Ng argues strong evals buy you both quality and the freedom to swap models
- [[ai-native-products]] — agentic workflows, orchestration layer on top of models
- [[idea-evaluation]] — concrete vs vague ideas; falsifiability over kudos
- [[vibe-coding]] — prototypes are 10×+ faster; production less so
- [[mvp-scoping]] — "build 20 prototypes to see what works" replacing a single bet

## Notable Quotes

> "When you're vague, you're almost always right. When you're concrete, you may be right or wrong — either way we find out fast."

> "'Don't learn to code because AI will automate it' is some of the worst career advice ever given."

> "Move fast and be responsible."

## References

- [[karpathy-software-3]] — shared "AI is the new electricity" / partial-autonomy framing
- [[altman-future-openai]] — on product overhang and speed
- [[src-vibe-coding]] — tactical vibe-coding playbook
- [[idea-to-650m-exit]] — parallel argument on evals and concrete workflows
- [[evaluating-startup-ideas]] — YC framing of concrete vs vague ideas
