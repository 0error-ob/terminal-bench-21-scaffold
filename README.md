# 0error Ledger — Terminal-Bench 2.1 Scaffold Agent

Scaffold agent for [Terminal-Bench 2.1](https://www.tbench.ai/leaderboard/terminal-bench/2.1).

## Submitted run

Run `tbench-2.1-k5-v01` used Claude Opus 4.7 via OpenRouter, with five trials on each of 89 tasks.

| Metric | Result | Definition |
|--------|--------|------------|
| Task-level pass@5 | **66/89 (74.2%)** | Share of tasks with at least one successful trial out of five |
| Per-trial success rate | **177/445 (39.8%)** | Share of individual trials that succeeded |

All 215 trials that ended with an exception count as failed attempts in both calculations. The official Terminal-Bench 2.1 leaderboard uses per-trial success rate for its headline accuracy and reports pass@k separately. This run measured one model and scaffold configuration. Estimating the scaffold's contribution would require a controlled baseline.

[Public Harbor run summary](https://huggingface.co/datasets/harborframework/terminal-bench-2-leaderboard/blob/main/submissions/terminal-bench/2.0/0error-Ledger__Claude-Opus-4.7/tbench-2.1-k5-v01/result.json) · [Official metric definitions](https://github.com/harbor-framework/terminal-bench-2-1/blob/main/leaderboard/src/leaderboard/core/metrics.py#L28) · [Submission notes](SUBMISSION_NOTES.md)

## Design

Four-phase loop:

1. **Probe** — read the task, identify acceptance criteria, set up a ledger
2. **Execute** — work incrementally, write ledger entries after each significant action
3. **Verify** — run a verifier command that can fail; check against all stated requirements
4. **Stop** — emit `TASK_COMPLETE` only when the verifier passes

Mechanisms:

- *Verifier gating* — re-read requirements, check exact output format, run an adversarial case before declaring complete
- *Ledger state* — decisions and results in a file, not in the conversation
- *Failure classification* — `_classify_failures` triggers a retry path on known stuck states
- *Cost tracking* — token + USD per task

## Usage

```bash
harbor run \
  -d terminal-bench/terminal-bench-2-1 \
  --agent-import-path agent.scaffold_agent:ScaffoldAgent \
  -m openai/anthropic/claude-opus-4-7 \
  -n 4 \
  -k 5 \
  -y
```

- [Harbor](https://github.com/laude-institute/harbor) `0.6.4`
- `LLM_API_BASE` + `LLM_API_KEY` set to your OpenRouter endpoint and key

## Files

| File | Description |
|------|-------------|
| `agent/scaffold_agent.py` | Agent implementation |
| `agent/__init__.py` | Package marker for `agent.scaffold_agent:ScaffoldAgent` |
| `SUBMISSION_NOTES.md` | Run config, exception breakdown, benchmark-awareness disclosure, code provenance |

## Claim boundary

- No per-task answers, no task-name detection, no trajectory replay
- No Claude-specific branches in code, but only Claude Opus 4.7 is tested here
