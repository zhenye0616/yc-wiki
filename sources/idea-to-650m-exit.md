---
topic: AI Era
subtopic: AI Product Strategy
aliases:
  - Idea To 650M Exit
  - 650M Exit
cssclasses:
  - topic-ai-era
tags:
  - topic/ai-era
  - subtopic/ai-product-strategy
---

# From Idea to $650M Exit: Lessons in Building AI Startups

**Speaker:** Jake Heller (Casetext founder; co-counsel, sold to Thomson Reuters for $650M)
**Talk:** [YouTube](https://www.youtube.com/watch?v=l0h3nAW13ao)
**Source:** `ai-startup-school/raw/From_Idea_to_650M_Exit_Lessons_in_Building_AI_Startups__l0h3nAW13ao.txt`

## Thesis

The old "make something people want" was hard because you didn't know what people wanted. In the AI era, you do: look at what people already pay other people to do. Pick a profession to assist, replace, or unlock the previously-unthinkable, decompose how the best expert would do it, turn each step into a prompt or deterministic code, then grind evals for two weeks per prompt until you hit 97%+ accuracy. Pricing, trust-building, and post-sale deployment are where most AI startups then collapse.

## Key Takeaways

- **Three idea categories: assist, replace, unlock the unthinkable.** Assistance helps a professional; replacement IS the professional (AI-powered law firm); unthinkable is mass-indexing every legal document — previously unaffordable, now trivial with a thousand parallel Gemini Flash calls.
- **TAM reframing: the AI-era market is the combined salaries of people doing the job**, not the seat count × $20/mo. That's 10–1000× bigger than traditional SaaS.
- **Decompose how the best expert would do it.** For legal deep-research 2 years before OpenAI's, Casetext broke the task into: clarify → plan → search → read-and-rank → note → draft essay → verify citations. Each step maps to a prompt or a function.
- **Evals are the moat.** Most teams stop at 60–70% demo-accuracy and give up at 61%. Grind prompts + eval pairs for two solid weeks and you'll reach 97%+ with a few explainable edge cases. Use frameworks like Promptfoo; start with 100 tests, hold out some, add every real customer failure as a new test.
- **Product quality trumps marketing.** Casetext had okay sales teams on an okay product; the great product turned sales into order-takers and made news and word-of-mouth free.
- **Price to value captured, not seats.** A contract-review service replacing $1000-per-contract human work can charge $500/contract. But *ask customers how they want to pay* — Casetext's wanted predictable per-seat, so they charged $6000/seat instead of per-use.
- **Build trust with head-to-head comparisons.** Run the AI next to the existing human team and compare side-by-side. Pilots close, real ARR doesn't — "pilot recurring revenue" (PR, not ARR) is a coming mass-extinction event.
- **[[forward-deployed-engineer|Forward-deployed engineers]] matter.** Post-sale, someone has to sit next to the customer and make the product actually work in their workflow. The product is not the pixels on the screen — it's the training, support, and human interactions around it.
- **On competition and defensibility:** don't care about competitors; the markets are trillion-dollar; "just build it and you'll see how hard it was."

## Entities Mentioned

- [[jake-heller|Jake Heller]] (speaker), Javed Qadrud-Din — Casetext AI research
- Casetext / CoCounsel — "first AI assistant for lawyers"
- Thomson Reuters — $650M acquirer
- [[openai|OpenAI]] — GPT-4 summer-2022 early access pivot trigger
- Google — Gemini 2.0 Flash reference for parallel document processing
- Promptfoo — open-source eval framework
- [[y-combinator|Y Combinator]]
- Satya Nadella — cited for "forward deployed engineers" trend

## Concepts Covered

- [[evals-as-moat]] — the two-week prompt-grind as the differentiator that most teams skip
- [[ai-native-products]] — decomposing expert workflows into prompts + deterministic glue
- [[founder-market-fit]] — Heller is a lawyer; 30–40% of Casetext engineers were lawyers
- [[mvp-scoping]] — build the simplest deterministic workflow first; only go agentic when the expert's actual workflow varies
- [[b2b-pricing]] — value-based > seat-based, but listen to how customers want to pay
- [[forward-deployed-engineer]] — post-sale embedded engineer as the AI-era GTM motion

## Notable Quotes

> "Pilot recurring revenue — PR, not ARR — is not going to convert into real money. That's a real danger for startups right now."

> "Your product isn't just the pixels on the screen. It's training, support, founder interactions, everything around it."

> "Build something that makes the best person in this field do their work as if they had unlimited time and a thousand AIs working in parallel."

## References

- [[andrew-ng-building-faster]] — overlapping thesis on evals + concrete workflows
- [[altman-future-openai]] — on defensibility emerging after product-market fit
- [[src-enterprise-sales]] — enterprise trust-building mechanics
- [[src-b2b-pricing]] — value-based pricing playbook
- [[ask-before-ai-startup]] — complementary defensibility questions
