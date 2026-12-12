# Reading

Short and opinionated. If it's on this list, it changed how I think about something — not "it's popular".

| Source | Why it matters (one line) | Status |
|---|---|---|
| *AI Engineering* — Chip Huyen | The only book that treats cost, latency and evals as first-class, which is the infra half of the problem | reading |
| *Designing Data-Intensive Applications* — Kleppmann | Not AI, but the reasoning transfer is total: batching, caching, consistency, backpressure | done |
| Building Effective Agents — Anthropic | The clearest statement that most "agents" should be workflows; useful antidote to framework enthusiasm | done |
| Evals (Hamel Husain's writing) | Argues evals before tools, and shows what a real task set looks like | reading |
| PagedAttention / vLLM paper | Where KV-cache memory goes, and why batching determines $/token | queued |
| RAG original paper (Lewis et al.) | The baseline everyone cites and few have read | queued |
| Prompt caching / context engineering docs (Anthropic, OpenAI) | The economics of the same tokens, twice | queued |

## How I read

- **Papers:** abstract → figures → method → limitations. Skim the related-work section; it's a bibliography, not an argument.
- **Books:** one chapter per sitting, with a note per chapter. If I can't write the note, I didn't read the chapter.
- **Blog posts:** check the numbers and the date before the prose. Most AI blog posts are undated opinions about a version that no longer exists.

## Deliberately skipped

- "Top 50 AI tools" lists — no measurement, no mechanism.
- Framework tutorials (LangChain, LlamaIndex) — I'd rather build the loop once by hand, then let a framework save typing.
- Fine-tuning-first content — until evals and retrieval are understood, fine-tuning is a way to spend money.
