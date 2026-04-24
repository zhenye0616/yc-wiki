# YC Wiki

An LLM-built, Obsidian-ready knowledge base distilled from **42 talks** at Y Combinator's *AI Startup School* and *Startup School* — Karpathy, Altman, Musk, Nadella, Fei-Fei Li, Aravind Srinivas, Paul Graham, and more.

Instead of re-watching 30+ hours of video to find one quote about pricing or moats, you get a hyperlinked wiki you can grep, browse, or query with an LLM.

**Totals:** 42 source summaries · 27 entities · 32 concepts · 3 cross-talk analyses · ~70 internal `[[wikilinks]]`.

## What's inside

```
yc-wiki/
├── sources/    # One page per talk: thesis, key takeaways, entities/concepts mentioned, quotes
├── entities/   # Speakers, companies, products that recur across ≥2 talks
├── concepts/   # Frameworks, playbooks, theses that recur across ≥3 talks (vibe-coding, founder-market-fit, partial-autonomy, value-equation, …)
├── analyses/   # Cross-talk synthesis pages (e.g. "What is a moat in the AI era?" — 7 speakers compared)
├── index.md            # Auto-generated table of contents, grouped by topic
├── log.md              # Ingest/lint history
├── .manifest.json      # Single source of truth for all pages, links, and topics
└── .manifest-schema.json
```

Every page has YAML frontmatter (`topic`, `subtopic`, `aliases`, `tags`) and uses Obsidian-style `[[wikilinks]]`.

## How to use it

**Browse it.** Open the folder in [Obsidian](https://obsidian.md) — graph view, backlinks, and the topic-color CSS snippet are pre-configured. Or just read the markdown in any editor; `index.md` is the entry point.

**Search it.** `grep -r "founder-market fit" .` — every page is plain markdown.

**Talk to it.** Point Claude / Cursor / your favorite LLM at the folder and ask questions like:
- "What do speakers disagree about when it comes to AI moats?"
- "Summarize everything in the wiki on cold email."
- "What's the YC consensus on cofounder equity splits?"

The wiki was *built* by an LLM, so it's already structured for one to read.

## How it was built

A two-phase pipeline driven by a manifest schema:

1. **Phase 1 — Manifest generation.** A lead agent samples ~10 transcripts, calibrates a topic taxonomy, then drafts a manifest entry (title, link, summary, aliases, topic) for every page that will exist.
2. **Phase 2 — Page writing.** Multiple agents work in parallel from the manifest — one batch writes source summaries, another writes entity/concept pages — using `[[link]]` values from the manifest as a controlled vocabulary so wikilinks never break.
3. **Phase 3 — Consolidation.** `index.md` is rebuilt from the manifest; `log.md` gets an append.

The manifest (`.manifest.json`) is the single source of truth — no agent ever has to read another page to know what links exist.

## Clone it

```bash
git clone https://github.com/zhenye0610/yc-wiki.git
cd yc-wiki
# open in Obsidian, or just `ls`
```

## Adapt it to your own corpus

The pipeline is corpus-agnostic — point it at your own transcripts, papers, or docs. To do so:

1. Drop raw text/transcripts into a `raw/` folder.
2. Update `.manifest-schema.json` if your taxonomy differs.
3. Run the two-phase ingest (manifest → pages → index).

A reusable ingest prompt/script is on the roadmap — open an issue if you'd find that useful.

## License

[MIT](LICENSE). Talk content is summarized for educational purposes; original talks © their respective speakers and Y Combinator.
