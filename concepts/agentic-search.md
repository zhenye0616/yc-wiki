---
topic: AI Era
subtopic: Agents & Autonomy
aliases:
  - Agentic Search
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/agents-autonomy
---

# Agentic Search

## Definition

Agentic search is search reframed as a multi-step agent task: the system plans queries, browses pages, uses tools (browser, code, external APIs), cross-checks sources, and returns a cited, synthesized answer — rather than the blue-links-plus-snippet pattern of legacy search. In Perplexity's case it's also the product thesis that the *browser*, not the chatbot, is the next abstraction layer — because agents that live in a browser can use any website that a human can, regardless of whether the site exposes an MCP server.

## How Founders Apply It

- **Design the autonomy slider explicitly.** Perplexity exposes three tiers: quick search (sub-second answer with citations), research (a few minutes of browsing and synthesis), deep research (longer async task). Users choose the trade-off per query.
- **Optimize the narrow obsessions visibly.** Speed-to-first-token, citation quality, hallucination rate. Perplexity's internal hallucination benchmark is load-bearing; accuracy is the brand.
- **Ship a browser, not a chatbot, when you want agents.** Comet treats every query as a process (the way Chrome treats every tab as a process). Omnibox routes between nav, info, and agentic task. Sidecar assistant runs on any page.
- **Use tabs as fallback for missing integrations.** If a third party doesn't expose an MCP server, the browser agent drives the tabs the way a human would. MCP-only agents are hostage to third-party implementation quality.
- **Assume copying is instant.** Frontier labs will clone anything that works. Moat = speed of iteration + brand + narrow obsession.
- **Business model: subs + usage + transactions.** Subscription floor, usage pricing on agentic tasks, transactional cuts where possible (knowing CPA margins are worse than Google's CPC).

## Who Advocates It

- [[aravind-agentic-search|Aravind Srinivas]] is the canonical voice — Perplexity's defining bet. Agentic search → browser as "cognitive operating system" → Comet.
- [[karpathy-software-3|Karpathy]] holds up Perplexity as the exemplar of [[partial-autonomy]] done right: autonomy slider, human-auditable citations, orchestrated LLM calls.
- [[altman-future-openai|Altman]] counters from the platform side — OpenAI wants reasoning + platform primitives (agent store, "sign in with OpenAI") to be the substrate; Perplexity is a product layered on top.
- [[jared-kaplan-scaling|Kaplan]] provides the trajectory — as task-time-horizons double every ~7 months, agentic workflows (search included) become the natural next capability.

## Tensions / Counter-Views

Srinivas and Altman frame the competitive landscape opposite each other: Aravind says the moat is narrow product obsession + brand speed; Altman implies the advantage ultimately goes to whoever owns the substrate model and platform. [[aaron-levie-startups-win|Levie]] adds the [[innovators-dilemma]] angle: Google cannot give the best agentic-search answer without destroying its own ad auction — the structural opening that lets Perplexity survive. No speaker argues that pure ten-blue-links search is the future; disagreement is only over who captures the value.

## Related Concepts / Entities

- [[partial-autonomy]]
- [[ai-native-products]]
- [[innovators-dilemma]]
- [[perplexity]]
- [[evals-as-moat]]
