# Experiments

Each experiment is self-contained: its own directory, its own README, one command to run.

```
experiments/
  001-name/
    README.md      # question, how to run, what to measure
    main.go        # or a Python file; keep it small enough to read in one sitting
```

Rules:

- **One question per experiment.** If it answers two things, split it.
- **Runnable in under 5 minutes** on a laptop, with no paid API key unless the README says so.
- **Print a table, not prose.** The note cites the experiment; the experiment prints the numbers.

## Planned, mapped to the curriculum

| # | Question | Month | Feeds |
|---|---|---|---|
| 001 | Reproduction rate: do agent-reported test results survive independent re-execution? | 2 | `logs/2026-12/verification-is-the-bottleneck` |
| 002 | Retrieval: recall@k for chunk sizes 256 / 512 / 1024 on one corpus | 3 | Repo assistant |
| 003 | Agent cost per *successful* task vs cost per attempt | 4 | K8s troubleshooting agent |
| 004 | Fine-tuned small model vs commercial API: accuracy and cost per 1,000 | 5 | Incident classifier |
| 005 | Tokens/sec and $/1M across batching and quantisation settings | 6 | Capstone |

Experiments 002–005 are what turn each monthly project from "it demos" into "it's measured". If a month ships a project without its experiment, the month isn't done.
