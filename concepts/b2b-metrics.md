---
topic: Growth & Metrics
subtopic: B2B Metrics
aliases:
  - B2B Metrics
cssclasses:
  - topic-growth-and-metrics
tags:
  - topic/growth-and-metrics
  - subtopic/b2b-metrics
---

# B2B Metrics

## Definition

B2B metrics is the instrument panel for business-to-business startups: revenue, burn rate, runway, cohort net dollar retention (NDR), gross margin, and CAC payback. The corpus treats these as a small, central-definition set (4-5 metrics, not 50) that must be agreed on company-wide and put at the top of every investor update.

## How Founders Apply It

- **Pre-launch: pick 4-5 key metrics and ship with tracking.** Don't launch blind. Use SQL over your own DB or PostHog's SQL interface. Agree on definitions centrally — "qualified lead" and "active user" must mean one thing.
- **Don't game the definition when numbers look bad** (weekly → monthly → quarterly). You're only fooling yourself.
- **Top of every investor update: revenue, burn rate, runway.** Burn = costs − revenue. $1M bank / $100K burn = 10 months runway.
- **Avoid vanity metrics.** Page views, uniques, GMV/GTV. Blomfield's most-impressive founder sent 10 straight updates with "$0" at the top until revenue flipped.
- **Net Dollar Retention (NDR).** Cohort revenue one year later ÷ cohort revenue at signup. Early-stage healthy: 125-150% (underpricing, upsells, improving sales). Mature SaaS: 110-120%. **Below 100% = fix retention before scaling top of funnel.**
- **Stack monthly cohorts into a layer cake.** Sticky cohorts (high retention) build a growing revenue base without new deals — GoCardless recurring-payments example. Leaky cohorts are Sisyphean.
- **Gross margin = revenue − COGS.** Fixed costs (engineering, rent) are NOT COGS. Pure SaaS historically 95%; AI companies much lower due to OpenAI/Anthropic inference costs. **Credits are cash cost** — hiding behind them bites hard when they run out.
- **Do not scale negative gross margin** without a concrete plan to flip. ZIRP-era grocery-delivery / e-scooter burns are no longer investable.
- **CAC payback, not LTV, pre-PMF** ([[setting-kpis-goals|Divya]]). LTV is a rabbit hole when you're still iterating.
- **Don't split-test at < 10K users.** Not enough volume. Split-test big decisions (pricing tiers), not buttons.

## Who Advocates It

- [[src-b2b-metrics|Tom Blomfield]] delivers the canonical playbook — investor-update triangle, NDR targets, credits-as-cash-cost warning, the layer-cake retention chart.
- [[keeping-users|David Lieb]] generalizes cohort retention from consumer to B2B — same discipline, different time period and action.
- [[setting-kpis-goals|Divya]] argues revenue growth (5-7% WoW good, 10% exceptional per PG) is the default primary KPI post-launch; non-revenue metrics (LOIs, pipeline) only for long-sales-cycle enterprise, biotech, hardware.
- [[business-models-pricing|Aaron Epstein]] provides the retention-math intuition: 95% monthly retention → 54 customers from 100 at year-end; 90% → only 28. That 5% delta is life or death.

## Tensions / Counter-Views

Blomfield and Divya broadly agree — revenue is the honest B2B number. The tension is with AI-era speakers: [[idea-to-650m-exit|Heller]]'s warning that "pilot recurring revenue" is not ARR (pilots close, real contracts don't) implies the metric itself can be gamed if "ARR" includes opt-outable pilots. Caldwell ([[sales-playbook]]) agrees: when reporting MRR/ARR, disclose whether customers are still in opt-out window. No explicit counter in the corpus to instrumenting.

## Related Concepts / Entities

- [[consumer-metrics]]
- [[b2b-pricing]]
- [[value-equation]]
- [[enterprise-sales]]
