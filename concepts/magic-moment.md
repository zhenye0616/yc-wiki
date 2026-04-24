---
topic: Growth & Metrics
subtopic: Retention
aliases:
  - Magic Moment
  - Aha Moment
cssclasses:
  - topic-growth-and-metrics
tags:
  - topic/growth-and-metrics
  - subtopic/retention
---

# Magic Moment

## Definition

A single, measurable user behavior that is strongly correlated with long-term retention. The canonical example is Facebook's "7 friends in 10 days": users who hit that threshold stuck around at dramatically higher rates; users who didn't, churned. The magic moment gives the team a concrete onboarding target to engineer toward — re-design the first-run experience so new users reach the moment as fast as possible. The exact number (7 vs 8 friends) is less important than locating the tipping point and aligning the org around it.

## How Founders Apply It

Tom Blomfield's playbook:

1. **Find the action correlated with retention.** Dig into cohort data — which first-week behaviors predict week-12 active usage?
2. **Pick a threshold.** Facebook: 7 friends in 10 days. Monzo: 3 phone-book friends added for p2p transfers (added +20 percentage points of retention). Don't be pedantic about the exact number.
3. **Re-engineer onboarding to hit the moment ASAP.** Every screen, prompt, and nudge pre-moment is fair game.
4. **Align the team on the one metric.** Magic-moment-attainment becomes a weekly KPI.

David Lieb's complementary framing: the magic moment lives inside the *cohort action* definition, not on the "did they open the app" axis. Bad actions: "viewed the red notification bell" (Google+ used this and looked healthier than it was). Good actions: Instagram's "viewed 3+ posts," Uber's "completed a ride," Google Photos' "tapped a photo to view full-screen" — each correlated with real value received.

Pete Koomen's sales version: Optimizely's **demo magic moment** was showing A/B tests running on the customer's own live website in real time — not a dummy page. The demo magic moment is the point in a sales conversation that makes the buyer say "I need this."

## Who Advocates It

- [[src-consumer-metrics|Tom Blomfield]] delivers the canonical framework — Facebook's 7 friends, Monzo's 3 p2p contacts. "Don't be pedantic about the exact number."
- [[keeping-users|David Lieb]] frames the upstream question: what action do you track per cohort? The magic moment is the correct answer to "what proves the user got value?"
- [[src-enterprise-sales|Pete Koomen]] extends the concept to sales demos — Optimizely's magic moment was live A/B tests on the customer's website. The demo is a movie script, and the magic moment is the turn.
- [[launching-startup|Cat Manalac]] indirectly: Robinhood's waitlist "rank in line counter" was a magic-moment engine at pre-launch — the behavior (checking your rank) retained users before the product even shipped.

## Tensions / Counter-Views

Lieb's strong caution: magic-moment thinking is only useful if your cohort action is real. Many startups pick a shallow action (app opens, notification-bell clicks) and chase a metric that has no correlation with actual value. The concept is powerful but brittle — it requires a prior investment in honest cohort-retention measurement, which Blomfield and Lieb both emphasize is harder than it looks (don't blindly trust analytics tools; build cohort curves from raw logs first).

## Related Concepts / Entities

- [[consumer-metrics]]
- [[b2b-metrics]]
- [[user-research]]
- [[launching]]
- [[enterprise-sales]]
- [[monzo]]
