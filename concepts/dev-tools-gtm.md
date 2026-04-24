---
topic: Go-to-Market
subtopic: Dev Tools GTM
aliases:
  - Dev Tools GTM
  - Developer GTM
cssclasses:
  - topic-go-to-market
tags:
  - topic/go-to-market
  - subtopic/dev-tools-gtm
---

# Dev Tools GTM

## Definition

Dev Tools GTM is the go-to-market motion specific to products whose users are developers: bottom-up adoption (an engineer tries it on a side project, then brings it to work) paired with a top-down enterprise close (CTO-signed contracts for SSO, audit logs, SLA). The founder is usually their own first user; documentation is a primary marketing channel; Hacker News is the canonical launch venue; and the founder sells the product personally well past $1M ARR.

## How Founders Apply It

- **Technical-founder defaults.** 74% of YC dev-tools companies have only technical co-founders vs 45% across YC overall. You do not need a biz co-founder.
- **Prefer runtime over build-time.** Runtime products (APIs, infra) are must-have and usage scales with customer growth; build-time products (docs, QA, testing) are nice-to-have and get cut first.
- **MVP = 10× better on a tiny thing.** Algolia's first paid customer paid $2K/month for a CLI-indexed glorified autocomplete — no API client, no admin UI.
- **Launch on Hacker News.** Show HN for launches. Engage every commenter including haters — classy replies convince silent readers. Launch multiple times.
- **Docs as product.** Algolia did not consider a feature done until docs were done. Docs team didn't write docs — they built tooling (e.g., auto-injecting API keys into copy-paste examples).
- **Engineers do support.** Support engineer fixes and deploys a customer bug in 20 minutes: best GTM signal you can give.
- **Monthly marketing hack per engineer** (Algolia): blog post, meetup talk, HN search hack. Traditional marketers don't understand the developer persona.
- **Open source by product type.** Must for libraries/frameworks and data-sensitive products (databases, EHR APIs). Optional for APIs and applications. Monetize via hosting, open core (SSO, audit logs, SLA, DR behind a paywall), or — discouraged — support contracts.
- **Pricing:** usage-based (Stripe, Algolia) or good/better/best (self-serve → team → CTO-sold enterprise).
- **Founder sells till ~$1M ARR.** Even first reps should be "product specialists" not closers. PostHog's CTO is the sales leader.
- **Integrate with adjacent AI tools.** Figma shipped an MCP server so Cursor/Windsurf could read designs — GTM surface, not a competing product.

## Who Advocates It

- [[dev-tools-company|Nicolas Dessaigne]] delivers the canonical playbook — ex-Algolia, covering team composition, runtime-vs-build-time, HN launches, docs-as-marketing, engineer-led support, open-source monetization.
- [[truell-building-cursor|Truell]] demonstrates the compound-via-product-quality flywheel — "multiple team sprints on growth engineering washed out next to feature improvements." Distribution started with one co-founder posting thoughtful analyses on Twitter.
- [[dylan-field-figma|Field]] extends the pattern to design-for-developers — Figma's MCP server integrates with coding tools rather than competing.
- [[src-enterprise-sales|Koomen]] supplies the top-down enterprise close that complements bottom-up adoption (SOC 2, procurement, security review).

## Tensions / Counter-Views

No speaker in the corpus argues against developer-led GTM for dev tools. Mild tensions: Dessaigne says hire technical sellers at ~$1M ARR; Truell keeps the founder-led product-engineering focus longer and credits product quality (not sales) for growth. Open-source choice is another split — Dessaigne treats it as mandatory for libraries/frameworks and optional elsewhere, while the AI-tools cohort (Cursor, Replit) are largely closed. [[dev-tools-company|Dessaigne]] notes: the trap is "trendy tech stack over familiar one" — pick the stack for iteration speed, not prestige.

## Related Concepts / Entities

- [[founder-led-sales]]
- [[enterprise-sales]]
- [[launching]]
- [[ai-native-products]]
- [[stripe]]
- [[vercel]]
