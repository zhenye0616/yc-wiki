---
topic: AI Era
subtopic: AI Product Strategy
aliases:
  - Build For The Next Model Debate
  - Temporal Hedging Debate
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/ai-product-strategy
---

# How Much Should You Bet on the Next Model?

## Question

Across the AI Startup School talks, speakers agree capability will keep rising — but disagree sharply on how to time product bets around that. Should a founder build for today's model and harden defensibility now, or design for the model two or three generations out and let the current one be a placeholder? The disagreement is smaller than it sounds on the surface and bigger than it sounds underneath.

## The Positions

### 1. Build for the next model — don't over-fit to current limits

The [[build-for-next-model]] camp argues features that are impossible today will be trivial in 18 months; anything you build specifically to compensate for today's limits becomes scaffolding you then have to tear out.

- [[jared-kaplan-scaling|Jared Kaplan]] makes the quantitative case. Task time-horizon is doubling every seven months on both [[scaling-laws|pre-training and RL scaling axes]] — that's a compounding trajectory that makes hedges built around today's ceilings actively wasteful.
- [[truell-building-cursor|Michael Truell]] frames it operationally: "When scaling trends are real, aim at the endgame, not at making today's tools slightly better." Cursor's winning bet was taking seriously that all coding would flow through models within five years — competitors claimed to believe this but didn't act on it.
- [[amjad-masad-replit|Amjad Masad]] designs [[replit|Replit]]'s habitat the same way: the product is not the current agent but the sandbox agents will live in when they're radically more capable.
- [[ask-before-ai-startup|Jordan Cochran]] pushes furthest — "plan two years out as if AGI is roughly two years away, even though the plan will be wrong." The plan will be wrong, but it will be less wrong than planning for six months.

### 2. Build for today — defensibility is built after, not before

- [[altman-future-openai|Sam Altman]] is the cleanest counter: "Real defensibility is often built after you have the only good thing in market." Don't waste the early days building fortresses around products people don't yet want.
- [[andrew-ng-building-faster|Andrew Ng]] makes it a methodology: execution speed on *today's* tools is the strongest predictor of success; the application layer is where the opportunity sits, not the model layer. Speed today compounds into insight about what tomorrow's model will change.
- [[aravind-agentic-search|Aravind Srinivas]] is closer to this camp than he sounds — the moat is iteration speed plus brand, not a capability prediction. "Assume the frontier labs will copy your hit." Betting on a specific future capability is a distraction from outrunning them today.

### 3. A 2–3 year window (the reconciling view)

- [[aaron-levie-startups-win|Aaron Levie]]: "Ride the AI tailwind or don't start — the window closes in 2–3 years." Long enough to build durably; too short to bet on AGI-shaped futures. Design for agents that work today, but price them on consumption so you capture upside as capability grows without re-architecting.
- Levie's position absorbs both sides: commit to the current trajectory (next 2-3 [[scaling-laws|scaling steps]]), don't over-index on either today's ceiling or a speculative AGI endpoint.

## Tensions

- **"The plan will be wrong" cuts both ways.** Cochran uses it to justify planning further out (the long plan will be less wrong). Altman uses it implicitly to justify planning less (don't build defensibility for a market that doesn't exist yet). Both are coherent; the disagreement is about whether early-stage founder time is better spent predicting or shipping.
- **What counts as "betting on the model."** Truell's Cursor bet looks bold retrospectively, but Truell himself says "it didn't feel bold" — at the time, it was a small team changing direction in a living room. This frames the disagreement: "build for the next model" may be less a prediction than a willingness to throw out current work when better capability arrives. Altman's "build defensibility after" is compatible with that if defensibility is the thing you add *later*, not the thing you skip.
- **The enterprise/consumer split is doing work.** Levie and Cochran are oriented to enterprise; Altman and Ng are closer to the builder/application layer. Enterprise AI can't plan only for today because procurement and integration cycles are measured in quarters; consumer AI can't plan only for the next model because users are on whatever ships Friday. Speakers rarely name which audience they're advising.
- **Nobody argues for building for two-models-ago**. Every camp agrees on forward motion. The contested variable is only *how far forward*.

## Synthesis

Re-read with attention, this is less a disagreement about the future and more a disagreement about where early-stage founder effort has highest marginal return. Truell, Kaplan, Masad, and Cochran say: the trajectory is so steep that over-investing in today's workarounds is the common failure mode — pick the endgame and let current capability underperform until it catches up. Altman and Ng say: under-investing in execution is the more common failure — ship today's thing, and the trajectory will pull you forward as long as you keep moving. The two camps converge on a shared prescription that looks like Levie's: commit to the next 2–3 steps of the trajectory, price so upside accrues to you, and don't bet on AGI-shaped futures or defend against frontier-copy by building moats too early.

## References

- [[build-for-next-model]] — concept page
- [[jared-kaplan-scaling]] — time-horizon doubling trajectory
- [[truell-building-cursor]] — "aim at the endgame"
- [[amjad-masad-replit]] — agent habitat thesis
- [[ask-before-ai-startup]] — 2-year AGI planning horizon
- [[altman-future-openai]] — build defensibility after, not before
- [[andrew-ng-building-faster]] — speed at the application layer
- [[aravind-agentic-search]] — iteration speed + brand over capability bets
- [[aaron-levie-startups-win]] — 2-3 year window
- [[scaling-laws]], [[ai-moats-debate]], [[innovators-dilemma]] — adjacent concept / analysis pages
