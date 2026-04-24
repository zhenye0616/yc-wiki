---
topic: AI Era
subtopic: AI Product Strategy
aliases:
  - Karpathy Software 3
  - Software Is Changing Again
  - Andrej Karpathy
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/ai-product-strategy
---

# Andrej Karpathy: Software Is Changing (Again)

**Speaker:** Andrej Karpathy (ex-Tesla, ex-OpenAI)
**Talk:** [YouTube](https://www.youtube.com/watch?v=LCEmiRjPEtQ)
**Source:** `ai-startup-school/raw/Andrej_Karpathy_Software_Is_Changing_Again__LCEmiRjPEtQ.txt`

## Thesis

Software has fundamentally changed twice in the last few years. Software 1.0 is code written by humans for computers; Software 2.0 is neural-network weights tuned through optimization; Software 3.0 is LLMs programmed in English via prompts. LLMs behave like a new kind of operating system — fallible, humanlike "people spirits" — and the best way to build with them today is partial-autonomy apps with a tunable "autonomy slider," not full agents.

## Key Takeaways

- **Three programming paradigms coexist.** Engineers entering the industry should be fluent in [[software-30|code, weights, and prompts]] and move fluidly between them depending on the task.
- **LLMs are a new OS, circa 1960s.** Closed-source frontier labs (OpenAI, Anthropic, Google) resemble Windows/macOS; open weights (Llama) resemble Linux. Compute is centralized, time-shared, and accessed over the network. A GUI paradigm has not yet been invented.
- **Prefer [[partial-autonomy]] over full agents.** Cursor and Perplexity are the model: human-auditable GUIs, orchestrated LLM calls, and a tunable autonomy slider (tab-complete → chunk edit → whole-repo agent). "2025 is the year of agents" is wrong — this is the *decade* of agents.
- **Keep the AI on a leash.** A 10,000-line diff you can't verify is worthless. Speed up the generation-verification loop: small concrete prompts, visual diffs, command-Y/command-N. Iron Man suit, not Iron Man robot.
- **[[vibe-coding]] is a gateway drug.** Prompting in English collapses the 5–10-year skill barrier. The hard part of Karpathy's MenuGen app was the devops (auth, payments, Vercel config), not the code.
- **Build software for agents as a new consumer.** `llms.txt`, markdown docs, replacing "click here" with curl commands, MCP, and tools like DeepWiki meet LLMs halfway so they can use your product without clicking.

## Entities Mentioned

- [[karpathy|Andrej Karpathy]] — speaker
- [[openai|OpenAI]], [[anthropic|Anthropic]], [[google-deepmind|Google DeepMind]] — frontier LLM "fabs/utilities"
- [[cursor|Cursor]] — canonical partial-autonomy coding app
- [[perplexity|Perplexity]] — partial-autonomy search app with autonomy slider (search → research → deep research)
- [[tesla|Tesla]] — Autopilot as prior partial-autonomy product
- [[vercel|Vercel]], [[stripe|Stripe]] — early movers on LLM-readable markdown docs
- Hugging Face — "GitHub for Software 2.0"
- Waymo — 12-year autonomy cautionary tale
- Anthropic's MCP (Model Context Protocol) — plain text reference

## Concepts Covered

- [[software-30]] — code (1.0) → weights (2.0) → prompts (3.0); English is now a programming language
- [[partial-autonomy]] — the autonomy slider is the design primitive for LLM apps
- [[vibe-coding]] — prompt-driven development as a new on-ramp to building software
- [[ai-native-products]] — custom GUIs, LLM-orchestration, and auditability as the shared anatomy of LLM apps
- [[agentic-search]] — Perplexity's tiered autonomy (quick search, research, deep research) as exemplar

## Notable Quotes

> "2025 is the year of agents — I get very concerned. This is the *decade* of agents. We need humans in the loop."

> "It's less Iron Man robots and more Iron Man suits that you want to build."

> "Remarkably, we're now programming computers in English."

## References

- [[aravind-agentic-search]] — Perplexity's autonomy slider in depth
- [[truell-building-cursor]] — the partial-autonomy coding exemplar
- [[amjad-masad-replit]] — another AI-native software-creation vision
- [[src-vibe-coding]] — tactical vibe-coding playbook
- [[andrew-ng-building-faster]] — "AI is the new electricity" framing Karpathy cites
