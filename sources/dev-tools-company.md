---
topic: Go-to-Market
subtopic: Dev Tools GTM
aliases:
  - Dev Tools Company
  - How To Start A Dev Tools Company
cssclasses:
  - topic-go-to-market
tags:
  - topic/go-to-market
  - subtopic/dev-tools-gtm
---

# How To Start A Dev Tools Company

**Speaker:** Nicolas Dessaigne (YC group partner, ex-Algolia co-founder/CEO)
**Talk:** [YouTube](https://www.youtube.com/watch?v=z1aKRhRnVNk)
**Source:** `startup-school/raw/How_To_Start_A_Dev_Tools_Company_Startup_School__z1aKRhRnVNk.txt`

## Thesis

Dev tools companies are built by developers for developers — the founder is their own user. Runtime products beat build-time products (must-haves vs nice-to-haves, usage scales with customer growth). Open source is a strong GTM but only when it fits (libraries, frameworks, sensitive data). Founders lead sales and marketing long past $1M ARR; engineers own documentation, support, and launches. Hacker News is the launchpad.

## Key Takeaways

- **Team:** 74% of YC dev-tools companies have only technical co-founders (vs. 45% of all YC). You don't need a business co-founder.
- **Good vs bad ideas:** Runtime ideas (APIs, infra) beat build-time ideas (docs, QA, testing) because runtime is must-have, not nice-to-have, and usage grows with customer. Libraries and frameworks often can't monetize except via hosting.
- **LLM space:** crowded (dozens of observability tools). If you start there, know your differentiation — or start anyway, "sticking with the wrong idea too long" is worse than picking a noisy space.
- **MVP:** 10x better on a tiny thing beats broad feature parity. Algolia's first customer paid $2K/month for a CLI-indexed glorified autocomplete, no API client, no admin UI.
- **Outreach first, bottom-up later.** Nobody knows you yet. Start with your network, personalize every message — developers hate the form-letter DMs you've received.
- **Hacker News is the launch venue.** Show HN for launches; engage every commenter including haters (classy replies convince readers). Segment and Ollama both got their ideas validated on HN.
- **[[do-things-that-dont-scale|Do things that don't scale]].** Stripe founders sat next to early customers coding alongside them. Be prepared to throw away 90% of early code.
- **Open source by product type:** must for libraries/frameworks and data-sensitive products (databases, CRM/EHR APIs). Optional for APIs and applications. Monetize via hosting, open core (Enterprise features: SSO, audit logs, SLA, DR), or — discouraged — support contracts.
- **Non-open-source pricing patterns:** usage-based (Stripe, Algolia) or good/better/best plans (self-serve → team → enterprise CTO-sold).
- **Sell yourself till ~$1M ARR.** Even then hire technical sellers — Algolia called first reps "product specialists." PostHog's CTO is the sales leader.
- **Docs as marketing.** Algolia didn't consider a feature done until docs were done. Docs team didn't write docs — they built tooling (e.g., auto-injecting API keys into copy-paste examples).
- **Engineers do support.** Great GTM signal: support engineer fixes and deploys a customer bug in 20 minutes. Creates happy customers and builds product intuition.
- **Marketing hack rule at Algolia:** every engineer did one marketing hack per month (blog post, meetup talk, HN Search hack). Traditional marketing CMOs don't understand the developer persona.
- **Common mistakes:** waiting for perfect idea; sticking with wrong idea too long (50% of YC companies pivot); thinking you need a biz co-founder; choosing trendy tech stack over familiar one; overbuilding before user feedback; hiring too early.

## Entities Mentioned

- [[stripe|Stripe]] — bottom-up dev-tool exemplar
- Algolia — speaker's prior company (search API, usage-based)
- [[vercel|Vercel]] — Next.js hosting monetization model
- [[github-copilot|GitHub Copilot]] — contextual dev tools reference
- GitLab — YC public dev-tools company
- PagerDuty — YC public dev-tools company, "14,500 companies"
- Docker, Terraform, Datadog, Apollo, Airbyte, Supabase, Segment, PostHog, Mixpanel, Firebase, Fivetran — recurring dev-tool references
- Databricks, Elastic, HashiCorp, GitLab — open-source monetization success stories
- React, Next.js, LangChain, Pandas — library/framework examples
- Medplum — open-source EHR example
- Ollama — HN launch success story
- Twilio — API-first dev tool reference

## Concepts Covered

- [[dev-tools-gtm]] — this is the canonical explainer for the pattern.
- [[founder-led-sales]] — "you are the best salesperson for your product. Wait until ~$1M ARR to hire."
- [[launching]] — Hacker News as the primary dev-tool launch venue, launching multiple times.
- [[do-things-that-dont-scale]] — Stripe-style hand-crafted customer onboarding is the dev-tool founder baseline.

## Notable Quotes

> "It doesn't mean that it's a bad idea — but if you are starting in that space you need to have a clear idea of how you are going to differentiate."

> "Documentation is marketing. That's how people are going to interact with your product."

> "Traditional marketers … they don't really understand the persona. Only other developers do."

## References

- [[src-enterprise-sales|Enterprise Sales talk]] — Dessaigne explicitly points viewers here.
- [[sales-playbook]] — founder-led sales fundamentals.
- [[launching-startup]] — general launch mechanics; this talk is the dev-tools-specific version.
- [[dev-tools-gtm]]
- [[founder-led-sales]]
