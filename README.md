# ai-learning

Working notes from a 6-month AI engineering curriculum — learned **from an infrastructure angle**.

Not a tutorial collection, not a bookmark dump. Every note makes a claim, shows the experiment behind it, and states what I still don't understand.

---

**Status:** Month 1, Week 1 · Dec 2026 → target completion Jun 2027
**Plan:** [PLAN.md](PLAN.md) — 6 months, ~265 hours, 6 projects, **one task per week**
**Resources:** [RESOURCES.md](RESOURCES.md) — every link, grouped by what it's for
**Notes:** 1 published (see index below)

## Why this exists

Nine years on the side of systems that page someone at 3am. Most AI writing is about capability; very little is about the parts I care about — what it costs, when it fails, how you prove it worked, and what happens under load.

So this repo is the understanding built in public, one measured claim at a time.

## How it works

Three directories, one rule.

```
PLAN.md        the curriculum: per month a project, per week a task + the resources
RESOURCES.md   every link in one place, grouped by purpose
logs/          dated notes (YYYY-MM/YYYY-MM-DD-slug.md)
experiments/   runnable code, one question each
reading/       annotated sources — opinionated, short
```

**Each week in PLAN.md is a task with a "done when" clause** and the specific resource to open for it. A week is complete when the task's condition is met — not when the video finished playing.

**The rule:** if a note has no numbers and no next question, it's a bookmark, not a note — and it doesn't belong here. Template in [NOTES-FORMAT.md](NOTES-FORMAT.md).

## Progress

| Month | Theme | Weeks | Status |
|---|---|---|---|
| 1 | AI & LLM fundamentals — Mini GPT | 1–4 | **in progress** |
| 2 | LLM application engineering — document processor | 5–8 | not started |
| 3 | Advanced RAG — repo assistant | 9–13 | not started |
| 4 | Agentic AI & MCP — K8s troubleshooting agent | 14–17 | not started |
| 5 | Open models & fine-tuning — incident classifier | 18–21 | not started |
| 6 | Production AI systems — capstone | 22–26 | not started |

**Projects shipped: 0 / 6.** That number is the honest one; hours logged don't count.

## One deliberate deviation

The plan puts RAG evaluation in Month 3 and production evals in Month 6. I'd rather have a measurement harness in **Month 2**, so every later project has a baseline to beat instead of a vibe.

I'll do that as an experiment rather than rewriting the curriculum — the plan stays intact, the measurement comes early.

## Index

- 2026-12-12 — [Verification is the bottleneck, not capability](logs/2026-12/2026-12-12-verification-is-the-bottleneck.md)

---

MIT licensed. Notes are mine — take them, and correct them.
