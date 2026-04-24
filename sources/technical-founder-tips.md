---
topic: Founder Fundamentals
subtopic: Founder Psychology
aliases:
  - Technical Founder Tips
cssclasses:
  - topic-founder-fundamentals
tags:
  - topic/founder-fundamentals
  - subtopic/founder-psychology
---

# Tips For Technical Startup Founders

**Speaker:** Diana Hu (YC group partner, ex-CTO Azure Reality, ex-Niantic AR director)
**Talk:** [YouTube](https://www.youtube.com/watch?v=rP7bpYsfa6Q)
**Source:** `startup-school/raw/Tips_For_Technical_Startup_Founders_Startup_School__rP7bpYsfa6Q.txt`

## Thesis

A technical co-founder is not "a dev who builds your app" — they're a full partner committed to whatever-it-takes, including front-end, back-end, DevOps, UX, and IT. The right technical posture shifts by stage: ideate with a days-long prototype, build an MVP in weeks ([[do-things-that-dont-scale|do things that don't scale]], 90/10 solutions, pick stack for iteration speed not scale), then post-launch balance tech-debt tolerance with listening hard to user data to iterate toward PMF. Hiring engineers before PMF usually slows you down and steals the insight work from the founders.

## Key Takeaways

- Three stages, three posturings: prototype (days, can be [[figma|Figma]]/renderings/one script), MVP (weeks, working enough to get paying commitments), post-launch (iterate with hard+soft data toward PMF).
- "90/10 solution" (coined by [[paul-buchheit|Paul Buchheit]]): restrict functionality/situations/data/geo to slash scope. [[doordash|DoorDash]] launched as a Palo Alto-only static HTML page with PDF menus, Google Forms backend, and Find My Friends for driver tracking.
- Choose tech for iteration speed, not prestige. Jedi/idiot midwit meme: great founders and first-timers both pick simple stacks (PHP, Django, Firebase, Stripe, Auth0) — it's the mid-wit who over-engineers with Kubernetes, Kafka, and microservices and dies.
- Hiring engineers before PMF is usually a mistake: onboarding eats a month, and the key product insights get lost to people who aren't founders. Justin.tv shipped MVP with just four founders.
- The only tech choices that truly matter are the ones tied to customer-facing promises (e.g., Azure Reality's Unity API surface). Everything else is disposable and should be rewritten as you scale.
- Post-launch, tech debt and breaking-from-load are fine — Pokemon Go's load balancer failed at launch and it's now a billion-dollar-a-year franchise. Fix what blocks PMF; let the rest burn.
- Continuously launch, not once. Segment launched 5 times in a month, iterating features (Google Analytics → Mixpanel → Intercom → Node → PHP → WordPress) based on Hacker News and user feedback.
- Role evolution: 2–5 engineers you still code ~70%; 5–10 drops to <50%; beyond 10 you stop coding and choose architect vs VP-eng track.

## Entities Mentioned

- Optimizely — YC W10, prototyped JS A/B test editor in a weekend after first idea failed
- [[doordash|DoorDash]] — Palo Alto-only launch page in one afternoon
- [[paul-buchheit|Paul Buchheit]] — originator of the "90/10 solution" framing
- Justin.tv / Twitch — four-founder MVP, hired later from overlooked Google engineers
- [[stripe|Stripe]] — manual bank paperwork behind the API at launch
- Segment — 5 launches in a month, pivoted from classroom analytics to API
- WePay — pivoted from consumer Venmo-ish product to GoFundMe API after noticing analytics
- Way Up — JJ Fliegelman chose Django/Python/Postgres/Heroku over "10x more popular" Rails
- Azure Reality (speaker's company, acquired by Niantic) — AR SDK for game developers

## Concepts Covered

- [[mvp-scoping|MVP Scoping]] — ruthless restriction and do-things-that-don't-scale
- [[do-things-that-dont-scale|Do things that don't scale]] (PG essay) — manually onboard via direct DB edits, insane custom support
- 90/10 solution ([[paul-buchheit|Paul Buchheit]]) — restrict dimensions until you can ship in weeks
- Vibe coding / iteration-first stack — pick stack by dev speed, not benchmarks
- Continuously launching — each new feature is a fresh launch on HN/Twitter

## Notable Quotes

> "The only tech choices that matter are the ones tied to your customer promises."

> "I sometimes hear 'this task is not in my pay grade.' No — that's not going to cut it here. You gotta do it."

> "Feel the heat for that tech that is totally fine."

## References

- [[how-to-build-mvp|How to Build An MVP]] — companion lecture; same 90/10, ship-fast philosophy
- [[launching-startup|The Best Way To Launch Your Startup]] — continuously-launch playbook
- [[cofounder-relationships|Keys To Successful Co-Founder Relationships]] — why a technical co-founder matters vs a dev shop
- [[evaluating-startup-ideas|How to Get and Evaluate Startup Ideas]] — founder-market fit for technical builders
- [[talking-to-users|How To Talk To Users]] — the soft-data side of iterating post-launch
