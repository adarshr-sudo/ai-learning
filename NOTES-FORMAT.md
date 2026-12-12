# Note format

Copy this when adding an entry to `logs/YYYY-MM/YYYY-MM-DD-slug.md`.

---

# <Title — the claim, not the topic>

**Date:** YYYY-MM-DD · **Time spent:** ~Xh · **Status:** open | settled | corrected

## The claim

One sentence. Falsifiable. If it can't be wrong, rewrite it.

## Why I thought that

The prior, the paper, the blog post, or the thing a colleague said. Include the source so future-me can check whether the source was wrong or I misread it.

## Experiment

```
the exact command(s) — copy-pasteable
```

Setup: hardware, model, versions, dataset size. Anything that would change the result.

## What happened

The numbers. A table beats a paragraph. Include the runs that contradicted the claim — those are the interesting ones.

| metric | value |
|---|---|
| | |

## What I now think

The updated claim, in one or two sentences. Note if it changed and why.

## What I still don't know

The next question, phrased as something I could test. This is the part that makes the next note.

---

## Correction template

If a later note disproves this one:

```md
> **Correction (YYYY-MM-DD):** What I got wrong, what the better claim is, and what changed it. Original text kept below.
```
