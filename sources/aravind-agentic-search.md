---
topic: AI Era
subtopic: Agents & Autonomy
aliases:
  - Aravind Agentic Search
  - Aravind Srinivas
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/agents-autonomy
---

# Aravind Srinivas: Perplexity's Race to Build Agentic Search

**Speaker:** Aravind Srinivas (Perplexity CEO)
**Talk:** [YouTube](https://www.youtube.com/watch?v=2jOnoTEk-xA)
**Source:** `ai-startup-school/raw/Aravind_Srinivas_Perplexity_s_Race_to_Build_Agentic_Search__2jOnoTEk-xA.txt`

## Thesis

Against Google, OpenAI, and Anthropic — all of whom will copy anything that works — the only durable moat for a consumer AI startup is speed of iteration plus brand built on narrow, obsessive focus (for Perplexity: accuracy, speed-to-first-token, citation quality). The next bet is Comet, a browser as "cognitive operating system" — the browser is where search naturally graduates into agents, and it's materially harder to copy than another chatbot.

## Key Takeaways

- **Assume the frontier labs will copy your hit.** OpenAI, Anthropic, and Google raise tens of billions and must justify capex with revenue — they'll clone anything promising. Your moat is speed, brand, and a clearly-stated obsession.
- **Browser, not chatbot, is the next abstraction.** Comet is Perplexity's bet: omnibox for nav + info + agentic tasks, sidecar assistant on any page, parallel async tasks across tabs. Every query/prompt is a process, the way Chrome treated each tab as a process.
- **Google's innovator's dilemma is real.** Direct answers to "best hotels in SF with Bay Bridge view" with booking links destroy Expedia/Booking ad auctions. Google can't give the good answer without killing the margin — a recurring "AI Mode" relaunch with different names but no real exposure to users.
- **Agents need the browser.** If a third party doesn't expose an MCP server, the browser agent can just use tabs the way a human would. MCP-only agents are hostage to third-party implementation quality.
- **Brand as network effect.** AI products don't have in-app network effects like WhatsApp — chat history is portable. Brand + consistent obsession is what earns the right to keep playing.
- **Triage your own bugs.** Aravind defends hands-on bug-fixing by CEOs; notes Sundar is now doing bug support on X. Sets the tone.
- **Business model: subs + usage + transactions.** Subscriptions already growing billions/year trajectory; usage-based pricing for agentic tasks is coming but lower-margin than CPC; CPAs historically far worse than Google's CPC margins — which is exactly why Google never became a transactions platform.
- **Pre-launch origin.** Started as natural-language-SQL over Twitter; pivoted when it became clear LLMs could handle unstructured web. Discord bot first; launched 7 days after ChatGPT (before ChatGPT had web search). 700k queries on New Year's Eve was the [[magic-moment|aha moment]] of conviction.
- **"Never give up" tactic: watch [[musk|Elon Musk]] YouTube videos.**

## Entities Mentioned

- Aravind Srinivas — speaker
- [[perplexity|Perplexity]], Comet (Perplexity's browser)
- [[openai|OpenAI]], [[chatgpt|ChatGPT]], [[anthropic|Anthropic]], [[google-deepmind|Google DeepMind]] — competitive landscape
- Google Chrome, Bard, Gemini, AI Mode, AI Overview — Google's shifting product names
- [[cursor|Cursor]], [[github-copilot|GitHub Copilot]], Claude Code — internally mandated coding tools
- Nvidia, Samsung — distribution / partnership context
- Selfbook, TripAdvisor, Yelp, Shopify, Formerly, FMP, Stats Perform — data/booking partners
- Larry Page — read his book for UX-obsession inspiration
- [[musk|Elon Musk]] — "never give up" inspiration reference

## Concepts Covered

- [[agentic-search]] — Perplexity's defining concept; orchestrating browsing, tool use, citations, verification
- [[partial-autonomy]] — autonomy slider (quick search / research / deep research) Karpathy cites
- [[innovators-dilemma]] — Google as the canonical case; ad-margin protection blocks the right answer
- [[ai-native-products]] — obsessive narrow focus (accuracy, speed, citations) as brand/moat
- [[evals-as-moat]] — Perplexity builds internal hallucination benchmarks; accuracy as their identity
- [[magic-moment]] — NYE 700k-query spike as Aravind's conviction "aha moment"

## Notable Quotes

> "The only moat you have is speed. It's like running a marathon but at an extremely high velocity."

> "Google IO last year was AI Overview and Perplexity is dead. This year was AI Mode and Perplexity is dead. I read all of that. It's always fun."

> "If something is really worth doing, it's only natural that people with a lot of funding will go and do it."

## References

- [[karpathy-software-3]] — Perplexity held up as the partial-autonomy app exemplar
- [[altman-future-openai]] — direct competitor's view on platform vs product
- [[nadella-microsoft-ai-bets]] — model-as-substrate framing applies
- [[truell-building-cursor]] — parallel speed-and-focus playbook vs GitHub Copilot
- [[aaron-levie-startups-win]] — incumbents' innovator's dilemma as startup opening
