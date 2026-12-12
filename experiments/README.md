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
- **Runnable in under 5 minutes** on a laptop, with no paid API key unless it's stated in the README.
- **Print a table, not prose.** The note cites the experiment; the experiment prints numbers.

Planned (from the 12-week arc):

| # | Question |
|---|---|
| 001 | Reproduction rate: do agent-reported test results survive independent re-execution? |
| 002 | Retrieval: recall@k for chunk sizes 256/512/1024 on one corpus |
| 003 | Agent cost per *successful* task vs cost per attempt |
| 004 | Tokens/sec and $/1M across batching and quantisation settings |
