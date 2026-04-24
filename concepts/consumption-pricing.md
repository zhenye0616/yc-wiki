---
topic: Go-to-Market
subtopic: Pricing
aliases:
  - Consumption Pricing
  - Usage-Based Pricing
cssclasses:
  - topic-go-to-market
tags:
  - topic/go-to-market
  - subtopic/pricing
---

# Consumption Pricing

## Definition

A pricing model in which the customer pays per unit of work consumed — API call, document processed, agent action — rather than per seat or per month. Aaron Levie argues consumption is the AI-era default because agents do *work*, not desk-sharing, and the economic surface of the work (replacing $120K/yr labor line items) is 100–1000x bigger than the seat count. The counter-view, from Tom Blomfield, is that pure usage-based pricing suffers from cliff-risk in downturns and customers distrust uncapped bills.

## How Founders Apply It

Levie's consumption + subscription floor:

- **Charge a fraction of the human cost per unit of work.** 10¢ token cost → $2 charged, saving the customer 80%. Margin comes from the delta between AI cost and labor cost.
- **Keep a subscription anchor for recurring revenue.** Pure usage is volatile; a floor smooths the top line.
- **Seat-based pricing caps you at the size of the job function.** A 100-seat SaaS company has $100 × 100 = $10K MRR ceiling; an agent doing the same team's work can be priced at $1M of replaced labor.
- **Don't let AWS/OpenAI credits hide your real margins** — credits are cash cost. Blomfield's warning: "companies hiding behind credits have a nasty shock coming."

Blomfield's hybrid pattern: start new customers on usage for a month or two, observe actual consumption, then offer a discounted flat-fee commitment based on observed usage. Customers prefer predictable bills; startups prefer recurring revenue floors.

Cap uncapped usage. Customers distrust bills they can't bound; a monthly cap at 2x expected usage keeps trust without leaving money on the table.

Jake Heller's Casetext lesson: ask customers how they *want* to pay. Casetext's value equation said per-contract was fair; customers wanted predictable per-seat; Casetext charged $6000/seat and closed. Consumption is a model, not dogma.

## Who Advocates It

- [[aaron-levie-startups-win|Aaron Levie]] is the loudest voice — consumption + subscription floor as the AI-era default; the "backlog of $120K/yr jobs" frame makes the math obvious.
- [[amjad-masad-replit|Amjad Masad]] frames it as the inevitable replacement for per-seat SaaS as agents do the work of humans; application software prices "go to zero."
- [[src-b2b-pricing|Tom Blomfield]] counters — pure usage is volatile, customers distrust uncapped bills, prefer committed recurring revenue over consumption; cites airlines (2.7% margin) as the commodity warning.
- [[business-models-pricing|Aaron Epstein]] classes usage-based as one of the nine billion-dollar business models but notes only a subset succeed with it.
- [[dev-tools-company|Nicolas Dessaigne]] — Stripe and Algolia as usage-based exemplars where volume tracks customer growth.
- [[idea-to-650m-exit|Jake Heller]] moderates: listen to the customer's pricing preference; the value equation matters more than the billing mechanism.

## Tensions / Counter-Views

The sharpest disagreement in this corpus. Levie says consumption is the future because labor-replacement math demands it. Blomfield says consumption is a cliff in a downturn and founders should bias toward MRR contracts. Both agree on the value equation; they disagree on billing structure. Reconciliation: hybrid models — usage-observed, then flat-fee committed — capture both the upside and the predictability.

## Related Concepts / Entities

- [[b2b-pricing]]
- [[value-equation]]
- [[enterprise-sales]]
- [[b2b-metrics]]
- [[box]]
- [[ai-native-products]]
