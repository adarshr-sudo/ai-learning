# Verification is the bottleneck, not capability

**Date:** 2026-12-12 · **Time spent:** ~3h reading · **Status:** open

## The claim

For AI coding agents in real teams, the limiting factor has moved from *can it do the work* to *can anyone prove it did the work*. Capability improves every few months; verifiability hasn't moved at all.

## Why I thought that

Reading through how the current tools present their work:

- **Vorflux** attaches screenshots, recordings and test output to the PR.
- **OpenHands** returns a diff plus a session transcript.
- **Claude Code / Codex CLI** leave a terminal session in your scrollback.

All three are *agent-reported* evidence. The reviewer's trust root is the same process that is being evaluated. That's not a criticism of the tools — it's a gap none of them close.

## Experiment

Not yet run. Design:

1. Take 10 agent-authored PRs (from OpenHands' own repo history, or synthetic tasks against a known repo).
2. For each, ask: does the reported test result reproduce when a *different* person re-runs the commands in a *fresh* sandbox from the same commit?
3. Record: matches / diverges / unreproducible, and whether the divergence was flakiness or a false claim.

```bash
# sketch — needs a sandbox runner to be worth anything
for pr in $PRS; do
  git checkout "$pr.sha" && $pr.commands | tee "out/$pr.id"
  diff <(expected "$pr.id") <(actual) && echo MATCH || echo DIVERGE
done
```

## What I now think

The interesting metric isn't pass rate — it's **reproduction rate**: what fraction of agent claims survive independent re-execution. Nobody publishes this number, and it's the one that decides whether a reviewer can merge on trust.

If it's above ~95%, the whole trust problem is overblown. If it's below 80%, verification is the product.

## What I still don't know

- How much of the divergence is flakiness versus incorrect reporting? Those need different fixes (isolation/retries vs. recording).
- Does an evidence bundle change reviewer behaviour, or do people still just read the diff? (Needs a small user study, not a benchmark.)
- Is the cost of replay (minutes + dollars per PR) acceptable when it's on the critical path to merge?

Next: build the smallest possible harness for step 1 above, with 5 tasks I control, so the measurement doesn't depend on other people's repos.
