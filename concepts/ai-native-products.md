---
topic: AI Era
subtopic: AI Product Strategy
aliases:
  - AI-Native Products
  - AI Native Products
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/ai-product-strategy
---

# AI-Native Products

## Definition

AI-native products are designed around LLM capabilities from day one rather than retrofitted onto legacy UIs. The shared anatomy, per Karpathy: a custom GUI, orchestrated LLM calls underneath, and a tunable autonomy slider — all auditable by the human. The concept frequently stands in contrast to "AI-enabled" SaaS (a chatbot bolted onto an existing app) and to "chat-first" products (which the corpus treats as a transitional UX, not the destination).

## How Founders Apply It

- **Custom GUI, not a chat box.** Field's "chat is the MS-DOS of AI" — the real interfaces haven't been invented. Midjourney-in-Discord and shared-prompt feeds are underexplored primitives.
- **Decompose expert workflows into prompts + deterministic code.** Heller's Casetext: clarify → plan → search → read-and-rank → note → draft → verify citations. Each step is a prompt or a function.
- **Build for the next model, not the current one.** Masad: "Be okay with building crappy products today because the models will get better in two months." Kaplan: "Build products that don't quite work yet" because the 7-month time-horizon doubling puts them in reach.
- **Evals gate autonomy.** Grind prompts + eval pairs until 97%+; that's what lets you expand the autonomy slider.
- **Build for agents as a new consumer** (Karpathy). `llms.txt`, markdown docs, MCP endpoints, replace "click here" with curl commands — let LLMs operate your product without clicking.
- **AI is better at 0→1 than 1→100 today** (Field). Prototyping and greenfield get the biggest lift; established codebases less so. Architect for easy model swap-out (Ng's `aisuite`).
- **Unstructured data is the unlock** (Levie). 80% of enterprise information was locked in docs, contracts, PDFs; agents finally make it queryable. That's the new nouns-and-verbs layer.
- **Pivot from "making apps" to "solving problems"** when app software goes to zero (Masad).

## Who Advocates It

- [[karpathy-software-3|Karpathy]] defines the shared anatomy: custom GUI + LLM orchestration + autonomy slider + auditability. Cursor and Perplexity as the reference designs.
- [[amjad-masad-replit|Masad]] argues the application-software layer itself is going to zero; Replit pivots from "making apps" to "solving problems" with agents running on the user's behalf.
- [[dylan-field-figma|Field]] frames today's chat UX as temporary — "MS-DOS era" — and makes design/craft the differentiator when code is cheap.
- [[aaron-levie-startups-win|Levie]] locates the AI-native opportunity in unstructured data + the jobs-backlog that was uneconomic at human wages but cheap for agents.
- [[idea-to-650m-exit|Heller]] operationalizes it as expert-workflow decomposition + two-week eval grinds per prompt.
- [[andrew-ng-building-faster|Ng]] positions the application layer as where the value must accrue (by accounting identity: apps pay for the models, clouds, fabs).
- [[truell-building-cursor|Truell]] demonstrates it in practice: "form factor has to look different" — forking VS Code to make the AI surface the primary differentiator.
- [[ask-before-ai-startup|Cochran]] poses the question directly: "app commoditization or app raising-the-bar — pick your thesis per vertical."
- [[chollet-how-we-get-agi|Chollet]] supplies the design caution: build what you measure; poorly chosen evals yield shortcut-ruled systems.

## Tensions / Counter-Views

Masad and Cochran split on the destination. Masad sees all application software going to zero (build agents that solve problems). Cochran says it could go either way per vertical — some markets will commoditize, some will raise the bar. [[aaron-levie-startups-win|Levie]] argues the opposite of commoditization for enterprise: liability and switching costs keep vendors in the loop. Field's chat-as-MS-DOS directly contradicts any founder who thinks a chatbot wrapper is a durable product.

## Related Concepts / Entities

- [[software-30]]
- [[partial-autonomy]]
- [[evals-as-moat]]
- [[build-for-next-model]]
- [[consumption-pricing]]
- [[agentic-search]]
