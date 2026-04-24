---
topic: Growth & Metrics
subtopic: B2B Metrics
aliases:
  - B2B Startup Metrics
  - B2B Metrics Talk
cssclasses:
  - topic-growth-and-metrics
tags:
  - topic/growth-and-metrics
  - subtopic/b2b-metrics
---

# B2B Startup Metrics

**Speaker:** [[tom-blomfield|Tom Blomfield]] (YC group partner, ex-[[monzo|Monzo]], ex-GoCardless)
**Talk:** [YouTube](https://www.youtube.com/watch?v=_mKeVGSqQac)
**Source:** `startup-school/raw/B2B_Startup_Metrics_Startup_School___mKeVGSqQac.txt`

## Thesis

Instrument your startup before you launch — four or five key metrics, centrally defined. For B2B the key trio is **revenue, burn rate, runway**; the deep cuts are **net dollar retention** (must be >100%) and **gross margin** (software target 80-90%, operational businesses often much lower). Avoid vanity metrics and don't scale negative gross margin.

## Key Takeaways

### Before launch
- Pick 4-5 key metrics, not 50. Ship with basic tracking — don't launch blind.
- Use the simplest analytics you can operate — SQL queries over your database, or PostHog's SQL interface.
- **Agree on definitions centrally.** Marketing and sales arguing over what "qualified lead" means kills more meetings than no metrics at all. Active user definition varies wildly — Monzo: one financial transaction per week; competitors: once per 2-8 weeks. Internal consistency matters more than the "right" definition.
- Don't game your definitions when numbers look bad (weekly → monthly → quarterly). You're only fooling yourself.

### Vanity Metrics to Avoid
- Page views / unique visitors / impressions
- GMV (gross merchandise value), GTV (gross transaction value) — a Middle East neobank showed 50%/2-week GTV growth while revenue was flat because they were giving massive cashback to attract big merchants.
- Stick with **revenue** as your core B2B metric. Most impressive founder Blomfield ever saw sent 10 straight monthly investor updates with "$0" at the top — honest, kept her focused on the fix.

### The Investor-Update Triangle
- **Revenue, burn rate, runway** all at the top of every update.
- Burn rate = monthly costs − monthly revenue (net). $1M bank and $100K burn = 10 months runway.

### Retention / Net Dollar Retention
- Stack monthly cohorts → "layer cake." Sticky cohorts (high retention) build up a growing layer cake of revenue without you signing new deals. GoCardless-style recurring-payment customers almost never churn.
- Leaky buckets (low retention) force you to refill faster than you leak — Sisyphean.
- **Net Dollar Retention (B2B SaaS):** sum of cohort revenue one year later ÷ cohort revenue at signup. Above 100% = cohorts growing (upsell > churn).
- **Example:** 10 customers × $10K/mo = $100K. A year later: 2 churned (−$20K), 3 upgraded 10K→20K (+$30K). Net = $110K = 110% NDR.
- **Early-stage benchmark: 125-150% NDR.** Reasons: initial underpricing, added features, improving sales skill. Mature B2B SaaS: 110-120% is healthy.
- **Below 100% NDR = something's wrong.** Fix retention before scaling top of funnel.

### Gross Margin
- **Gross margin = revenue − COGS (variable cost per customer).** Fixed costs like engineering salaries and rent are NOT COGS.
- Pure B2B SaaS historically had 95% gross margin. AI companies today have much lower GM due to OpenAI/Anthropic inference costs.
- **Credits are cash cost.** Companies hiding behind OpenAI credits have a nasty shock coming when credits run out.
- Operationally-intensive businesses (grocery delivery, heat-pump install, painting) often have 5-15% GM. Ask: is there a software-only version of this business?
- **Do not scale negative gross margin** unless you have a concrete plan to flip it. In the ZIRP era, Uber, 10-minute grocery, and e-scooter companies used capital as a weapon and burned tens of billions. Higher rates now mean investors won't fund this. Monzo lost £30-40/customer and scaled to 500K customers before flipping to +£30-40/customer by bringing tech in-house, introducing fees, and launching new products.

### Final Warnings
- Don't split-test buttons at <10K users — you don't have the volume. Split-test big decisions ($80/yr vs $200/yr plan, yes).
- Metrics don't replace talking to customers. Brian Chesky still hosts Airbnb guests in his home.

## Entities Mentioned

- [[tom-blomfield|Tom Blomfield]] — speaker
- [[monzo|Monzo]] — speaker's neobank (extensive case study)
- GoCardless — speaker's recurring-payments company (sticky-cohort example)
- [[stripe|Stripe]] — high-retention recurring-payment benchmark
- PayPal — benchmark
- PostHog (YC W20) — SQL analytics recommendation
- [[openai|OpenAI]] — COGS for AI companies
- [[anthropic|Anthropic]] — COGS for AI companies
- Uber — Blitzscaling negative-margin cautionary tale
- [[airbnb|Airbnb]] / Brian Chesky — "still hosts guests in his home"

## Concepts Covered

- [[b2b-metrics]] — canonical playbook.
- [[consumer-metrics]] — the consumer sibling is a separate talk.
- [[b2b-pricing]] — pricing sets the NDR ceiling (underpriced products get upsold fast).

## Notable Quotes

> "If you're ashamed of this number, you hide it away. But if you put it up front and central and pay attention to it, it's the right thing to focus on."

> "Any early stage B2B SaaS company should be looking at net dollar retention well above 100%."

> "Companies that hide behind OpenAI credits and claim huge gross margins have a nasty shock coming when those credits run out."

## References

- [[b2b-metrics]] — concept page.
- [[keeping-users]] — cohort retention deep dive.
- [[src-consumer-metrics|Consumer Metrics talk]] — consumer sibling.
- [[src-b2b-pricing|B2B Pricing talk]] — the pricing lever for improving NDR.
- [[setting-kpis-goals]]
