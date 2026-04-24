---
topic: AI Era
subtopic: Coding Tools
aliases:
  - Vibe Coding
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/coding-tools
---

# Vibe Coding

## Definition

Vibe coding is prompt-driven software development — treating the LLM as a different kind of programming language where you "program in English" and the model emits code. The phrase has two common readings in this corpus: the narrow tactical one (Tom Goldstein's how-to: plan, commit, test, reset) and the broader cultural claim (Karpathy's: natural language is now a programming interface and collapses the 5-10 year skill barrier to building software).

## How Founders Apply It

Concrete playbook drawn from the [[src-vibe-coding|Vibe Coding talk]] and operator accounts:

- **Pick tools by skill level.** Non-coders use Replit or Lovable. Rusty/experienced devs use Cursor, Windsurf, or Claude Code.
- **Plan first in a markdown file.** Work with the LLM to write sections, mark "won't do" / "later", implement section-by-section.
- **Treat git as your undo.** Start every feature on a clean branch. When the model goes on a "vision quest," `git reset --hard` and reprompt — do not layer fixes.
- **Write high-level integration tests**, not unit tests — LLMs silently edit unrelated logic.
- **Bug-fix protocol:** paste the raw error message; for hard bugs, ask the LLM to propose 3-4 causes before coding; if a fix takes multiple tries, reset and restart on a clean base.
- **Keep modules small.** Rules files (cursor rules, CLAUDE.md) of hundreds of lines dramatically improve output. Prefer mature frameworks (Rails, Django) over Rust/Elixir — training data is thicker.
- **For prototypes, write insecure code on purpose** (Ng). Rebuild the codebase three times a month if needed — the stack is now a two-way door.

## Who Advocates It

- [[src-vibe-coding|Tom Goldstein]] delivers the canonical YC tactical playbook — planning, git discipline, integration tests, model switching.
- [[karpathy-software-3|Karpathy]] frames vibe coding as a "gateway drug": English-as-a-programming-language is Software 3.0, and the real bottleneck in his MenuGen app was devops, not code.
- [[andrew-ng-building-faster|Ng]] quantifies it: prototype speed is 10× faster, production only 30-50%; everyone on the team should learn to code because AI-assisted coding multiplies leverage.
- [[amjad-masad-replit|Masad]] sees Replit as the habitat — sandboxed VM with auth/DB/deploys — where vibe-coded apps actually run; coding agents are commoditizing.
- [[truell-building-cursor|Truell]] builds the editor the practice runs inside; Cursor's tab-complete and next-edit prediction are the production-grade UX for it.
- [[technical-founder-tips|Diana Hu]] echoes the "pick stack for iteration speed, not prestige" corollary.

## Tensions / Counter-Views

Goldstein and Karpathy agree the model must be kept on a leash; Masad pushes the opposite direction — sampling many agents in parallel against a snapshot filesystem, trusting the winner. [[ask-before-ai-startup|Cochran]] adds the trust caveat: a semi-autonomous solo founder vibe-coding at scale has no diversity of dissent, which is its own risk. No speaker in the corpus argues *against* vibe coding; disagreement is only about how much autonomy to grant.

## Related Concepts / Entities

- [[software-30]]
- [[partial-autonomy]]
- [[ai-native-products]]
- [[cursor]]
- [[replit]]
- [[mvp-scoping]]
