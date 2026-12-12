# ai-learning

Working notes from learning applied AI **from an infrastructure angle** — agents, evals, retrieval, and the systems underneath them.

Not a tutorial collection, not a bookmark dump. Every note makes a claim, shows the experiment behind it, and states what I still don't understand.

---

## Why this exists

I've spent nine years on the side of systems that page someone at 3am. Most AI writing is about capability; very little is about the parts I care about — what it costs, when it fails, how you prove it worked, and what happens under load.

So this repo is me building that understanding in public, one measured claim at a time.

## How the notes work

Every entry follows one template ([NOTES-FORMAT.md](NOTES-FORMAT.md)):

1. **Claim** — one sentence, falsifiable
2. **Why I thought that** — the prior or the source
3. **Experiment** — what I ran, with the command and the numbers
4. **What happened** — including when it contradicted me
5. **What I still don't know** — the next question

If a note has no numbers and no next question, it's not a note — it's a bookmark, and it doesn't belong here.

## The 12-week arc

| Weeks | Focus | The artifact it produces |
|---|---|---|
| 1–2 | **Evals** | A task set, a pass-rate harness, a failure taxonomy |
| 3–4 | **Retrieval** | Chunking/hybrid/rerank comparison, recall@k numbers |
| 5–6 | **Agents** | Tool-use failure modes, cost and latency per *successful* task |
| 7–8 | **Inference infra** | Batching, KV cache, quantisation: tok/s and $/1M measured |
| 9–10 | **Context engineering** | Long context vs RAG vs fine-tune: a decision framework with data |
| 11–12 | **AI in ops** | An incident-triage loop with guardrails and a human gate |

The ordering is deliberate: **evals first.** Without a measurement, every later note becomes an opinion.

## Layout

```
logs/         dated notes (YYYY-MM/YYYY-MM-DD-slug.md)
experiments/  runnable, each with its own README and one command
reading/      annotated list — opinionated, ~8 entries, not 80
```

## Rules I'm holding myself to

- One artifact per week. A week with no note is a week where I read instead of learned.
- No link dumps, no "top 10 tools" posts, no tutorial clones.
- Numbers or it didn't happen.
- When a note turns out wrong, I edit it and add a **Correction** section rather than deleting it. Being wrong in public is the point.

## Index

- 2026-12-12 — [Verification is the bottleneck, not capability](logs/2026-12/2026-12-12-verification-is-the-bottleneck.md)

---

MIT licensed. Notes are mine, take them, correct them.
