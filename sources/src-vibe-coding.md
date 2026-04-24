---
topic: AI Era
subtopic: Coding Tools
aliases:
  - How To Get The Most Out Of Vibe Coding
  - Vibe Coding Talk
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/coding-tools
---

# How To Get The Most Out Of Vibe Coding

**Speaker:** Tom Goldstein (YC partner), with tips from YC Spring Batch founders
**Talk:** [YouTube](https://www.youtube.com/watch?v=BJjsfNO5JTo)
**Source:** `startup-school/raw/How_To_Get_The_Most_Out_Of_Vibe_Coding_Startup_School__BJjsfNO5JTo.txt`

## Thesis

Vibe coding is a practice you can get measurably better at — and the best techniques are the same ones a professional software engineer would use: plan first, commit often, write tests, stay modular, and reset aggressively when the model goes off the rails. Treat the LLM as a different kind of programming language where you program with natural language and must supply detailed context.

## Key Takeaways

- **Tool choice by skill:** Non-coders → Replit or Lovable (great UI, backend logic breaks). Rusty/experienced → Windsurf, Cursor, or Claude Code.
- **Plan before coding.** Work with the LLM to write a comprehensive plan in a markdown file in your project folder. Mark sections "won't do" (too complicated) or "ideas for later." Implement section by section, have the LLM mark each complete.
- **Git is your friend.** Start every feature on a clean git slate. Don't trust the editor's revert. If the AI goes on a "vision quest," `git reset --hard` and reprompt — don't accumulate layers of bad code.
- **Write high-level integration tests**, not low-level unit tests. Simulate a user clicking through the app end-to-end. Tests catch the LLM's habit of making unnecessary changes to unrelated logic.
- **Bug-fix protocol:** paste the raw error message first — often enough. For complex bugs, ask the LLM to propose 3–4 possible causes before writing code. If a fix takes multiple attempts, reset and start over with the correct fix on a clean base. When in doubt, switch models.
- **Write LLM instructions files** (cursor rules, windsurf rules, Claude.md). Founders have hundreds of lines of rules that dramatically improve effectiveness.
- **Documentation:** download API docs into a subdirectory and tell the LLM to read them locally — more reliable than MCP servers or web fetching.
- **Complex features:** build them as standalone reference projects in a clean codebase first, then have the LLM reimplement inside your main repo, pointing at the reference.
- **Modularity matters.** Small files, clear API boundaries between services. Large monorepos with hidden interdependencies confuse LLMs and humans alike.
- **Tech stack picks:** mature frameworks with lots of training data (e.g., Ruby on Rails) outperform Rust/Elixir for AI coding.
- **Extras:** paste screenshots for UI bugs, use voice (Aqua at 140 wpm), refactor fearlessly once tests exist, switch models weekly — the state of the art changes rapidly.
- Use LLMs for non-coding work too: DNS configuration, Heroku setup, favicon generation and resizing.

## Entities Mentioned

- [[cursor|Cursor]]
- Windsurf
- [[replit|Replit]]
- Lovable — no-code visual UI builder
- Claude Code — Anthropic's coding CLI
- [[claude|Claude]] Sonnet 3.7 — Goldstein's preferred implementation model
- Gemini — best for whole-codebase indexing and planning per Goldstein
- GPT 4.1 — tried, "not yet as impressed"
- Aqua — voice-to-text YC company
- Heroku — deployment target in example

## Concepts Covered

- [[vibe-coding]] — this is the canonical YC explainer of the practice.
- [[ai-native-products]] — coding tools as the first native AI workflow pattern.
- [[partial-autonomy]] — the model-as-assistant stance throughout (reset, redirect, supervise) rather than full autonomy.

## Notable Quotes

> "Think of the AI as a different kind of programming language. Instead of programming with code, you're programming with language."

> "If you're copy-pasting error messages all the time, something's gone awry. Take a step back."

> "Don't make multiple attempts at bug fixes without resetting — the LLM just adds more layers of crap."

## References

- [[vibe-coding]] — the concept page this talk defines.
- [[amjad-masad-replit]] — Replit's thesis for the no-code end of the spectrum.
- [[truell-building-cursor]] — Cursor's editor thesis.
- [[dev-tools-company]] — complementary angle on building tools for developers.
