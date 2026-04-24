# YC Wiki — Log

Chronological record of ingest/lint operations. Auto-appended during Phase 3 consolidation.

---

## 2026-04-22 — First-pass ingest

**Operation:** `ingest` — two-phase protocol
**Corpus:** 42 YC video transcripts
- `ai-startup-school/` — 17 AI-era talks
- `startup-school/` — 25 founder-fundamentals lectures

**Pages created:** 102
- Sources: 42 (one per talk)
- Entities: 28 (companies, products, people; recurring across ≥2 talks)
- Concepts: 32 (ideas, frameworks, playbooks; recurring across ≥3 talks)
- Analyses: 0 (created on demand)

**Phase 1 — Manifest generation** (single lead agent)
- Sampled 10 transcripts across both folders to calibrate taxonomy
- Drafted 87-entry manifest: 42 sources + 21 entities + 24 concepts

**Phase 2 — Page creation** (4+4 parallel agents)
- 4 source-page writers in parallel: AI-school batches (9+8) and Startup-School batches (13+12)
- Manifest expanded from 87 → 102 based on recurrence patterns surfaced by source writers:
  - New concepts (8): `do-things-that-dont-scale`, `build-for-next-model`, `test-time-compute`, `value-equation`, `magic-moment`, `forward-deployed-engineer`, `tar-pit-ideas`, `spatial-intelligence`
  - New entities (7): `musk`, `paul-buchheit`, `airbnb`, `doordash`, `jake-heller`, `tom-blomfield`, `monzo`
- 4 entity/concept writers in parallel: 14 + 14 entities, 16 + 16 concepts

**Phase 3 — Consolidation** (single lead agent)
- Rebuilt `index.md` from manifest (grouped by folder, then topic)
- Validated 1,146 wikilinks across 102 pages — all resolve to manifest link targets

**Known follow-ups:**
- Source pages written before the manifest expansion do not yet link to the 15 later-added entities/concepts. A second-pass enrichment would backfill those cross-references.
- Analyses folder is empty at first-pass. Strong candidates surfaced by Phase 2 writers:
  - "What is a moat in the AI era?" (7+ speakers take positions)
  - "Founder-led sales vs build-and-they-will-come" (tension between Truell and the startup-school sales lectures)
  - "How much to bet on model improvement" (build-for-next-model vs hedged product strategies)

---

## 2026-04-22 — Second-pass enrichment + first analysis

**Operations performed:**

1. **Demoted `windsurf` entity.** Always-paired with Cursor in the corpus; no standalone thesis from any speaker. Deleted `entities/windsurf.md`, removed manifest entry, converted 9 `[[windsurf]]` wikilinks across the wiki to plain "Windsurf" text. Entities total: 28 → 27.

2. **Second-pass enrichment of source pages.** Two parallel agents backfilled cross-references to the 15 manifest additions that post-dated Phase 2:
   - AI-school batch (12 of 17 pages updated): `test-time-compute`, `build-for-next-model`, `spatial-intelligence`, `forward-deployed-engineer`, plus `musk`/`paul-buchheit`/`jake-heller`/`airbnb` entity links.
   - Startup-school batch (18 of 25 pages updated): `do-things-that-dont-scale`, `tar-pit-ideas`, `value-equation`, `magic-moment` concepts, and `paul-buchheit`/`airbnb`/`doordash`/`tom-blomfield`/`monzo` entities. `airbnb` is now linked from 9+ pages — the single most-referenced startup example in the corpus.
   - Total net additions: ~70 new wikilinks.

3. **First analysis page.** `analyses/ai-moats-debate.md` synthesizes 7 distinct moat positions (speed, product compounding, brand, consumption economics, trust/alignment, tacit knowledge, platform distribution) across Aravind, Truell, Levie, Cochran, Altman, Nadella, Ng, and Kaplan. Surfaces two live tensions: "build defensibility now vs ship first, defend later" (Cochran vs Altman) and "incumbents' innovator's dilemma is/isn't a moat" (Aravind+Levie vs Nadella+Altman).

**Final totals:** 102 pages — 42 sources, 27 entities, 32 concepts, 1 analysis
**Validation:** all wikilinks checked (see count above).

---

## 2026-04-22 — Third-round: lint + 2 analyses

**Operations performed:**

1. **Lint pass.** Scanned 103 pages for orphans and weak inbound support.
   - Orphan found: `analyses/ai-moats-debate.md` (0 inbound). Fixed by linking from `concepts/innovators-dilemma.md` and `concepts/evals-as-moat.md`.
   - Thin entity: `entities/figma.md` (1 inbound). Backfilled from `sources/aaron-levie-startups-win.md` + `sources/technical-founder-tips.md` (3 inbound now).
   - Concepts flagged earlier as thin (`magic-moment`, `forward-deployed-engineer`, `spatial-intelligence`) turn out healthy after Phase 3B enrichment: 7, 7, 3 inbound respectively. No trims needed.
   - Most-linked targets in the wiki: `ai-native-products` (47), `y-combinator` (28), `openai` (25), `aaron-levie-startups-win` (25), `partial-autonomy` (24), `truell-building-cursor` (21). Density is healthy.

2. **Two new analysis pages.**
   - `analyses/founder-led-sales-vs-product-first.md` — Truell/Aravind/Ng "product compounds, sales effort washes out" vs Sales Playbook / Dev Tools company / First Customers tactical-funnel camp. Levie + Altman provide the reconciling "it depends on the market" middle ground. Key tension surfaced: Truell's anti-growth-engineering stance may not actually conflict with Dessaigne's structured GTM — they're talking about different things (paid marketing vs. structured sales motion).
   - `analyses/build-for-next-model-debate.md` — Kaplan/Masad/Truell/Cochran "plan for the endgame" vs Altman/Ng "ship today, defend later". Levie's 2-3 year window reconciles. Notable: the disagreement is less about predicting the future than about where founder effort has highest marginal return.

**Final totals:** 104 pages — 42 sources, 27 entities, 32 concepts, 3 analyses.
**Validation:** all wikilinks resolve.
