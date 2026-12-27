# Context Pruning Lab

[![License: MIT](https://img.shields.io/github/license/frankbria/context-pruning-lab)](LICENSE)
[![Follow on X](https://img.shields.io/twitter/follow/FrankBria18044?style=social)](https://x.com/FrankBria18044)

> An experiment: does pruning an agent's context a little after every turn beat waiting
> until it's nearly full and compacting it all at once?

Coding agents usually let their context grow until it reaches about 80% of the window, then
summarize it in one go. This lab tests the alternative: score every item in the context
after each interaction and drop the least important ones, so the context never gets near
the limit. It's for anyone building or studying agent memory who wants a small,
readable implementation and an honest record of what was and wasn't shown.

It's a research prototype, not a library or a Claude Code plugin. Work stopped in
November 2025.

```text
$ python demo.py
...
=== DEMO 4: Comparison with Linear Growth ===
...
Interaction | Smart Pruner | Dumb Pruner | Difference
------------------------------------------------------------
          5 |         1548 |        1935 | +       387
         10 |         2484 |        3870 | +      1386
         15 |         2871 |        5805 | +      2934
         20 |         2871 |        7740 | +      4869
         25 |         2871 |        9675 | +      6804
```

## Quick start

Python 3 (checked with 3.13). The pruner, the baseline, their tests and the demo use only the
standard library plus pytest.

```bash
git clone https://github.com/frankbria/context-pruning-lab.git
cd context-pruning-lab
python -m venv .venv && source .venv/bin/activate
pip install pytest

python demo.py                               # four demos; press Enter between them
pytest test_pruner.py test_baseline.py -q    # see "Status" for current failures
```

`pip install -r requirements.txt` adds matplotlib, pandas and the Anthropic SDK. Experiments
1 and 3 need matplotlib (and Experiment 3 needs numpy), and they save a PNG under `experiments/`.

## How it works

There are two context managers. Both estimate tokens as characters ÷ 4.

**`ContinuousPruner`** (`pruner.py`): after each interaction it adds the user message and
the agent reply, rescores every item, and removes the lowest-scoring items until it has
removed a set fraction of the tokens just added.

- **Score** (0–1): recency (40%, exponential decay with a 10-interaction scale), access
  count (20%), item type (30%, for example `core_decision` 1.0, `user_message` 0.70,
  `debug_log` 0.30), and a pin bonus (10%).
- **Never pruned:** CORE-tier items, pinned items, anything scoring 0.95 or higher, and the
  last 3 interactions.
- **How much is removed:** 10% of the added tokens for the first 5 interactions, rising
  linearly to 60% by interaction 15, then 60% from there on. `target_size` doesn't change
  this. It's used for utilization figures and the CORE budget (CORE capped at 25% of
  `target_size`, with overflow put in HOT at importance 0.95).
- **Removed items** are relabelled WARM or COLD in memory. Nothing is stored or retrievable.

An older adaptive rate (0.90–1.10 of the added tokens, tuned by utilization) is still in
the file as `calculate_adaptive_rate()`, but `add_interaction()` no longer uses it.

**`DiscreteCompactionBaseline`** (`baseline.py`): a rule-based stand-in for batch
compaction. When the context reaches 80% of `target_size`, it keeps the last 5
interactions and the top 20% of older items by importance, aiming for 30%. It doesn't
summarize anything; it only drops items.

## What was tested, and what the repo records

| Experiment | What it does | Recorded result |
|---|---|---|
| 1. Stability (`experiments/experiment_1_linear_growth.py`) | Synthetic interactions through the pruner | Context levels off instead of growing linearly. Its acceptance checks were written for the older adaptive rate. |
| Convergence (`experiments/convergence_validation.py`) | Five synthetic scenarios (5K/20K/40K targets, several seeds) | Passed under the adaptive rate. With the current code it reports 0 of 5, because the rate is no longer within 0.90–1.10. |
| 2. CORE budget | Unit tests for the 25% CORE cap | Covered in `test_pruner.py`. |
| 3. Information preservation (`experiments/experiment_3_preservation.py`) | Plants decisions, then checks keyword recall after 200 interactions | Both strategies recalled 100%, so the experiment didn't separate them (see [SPRINT_3_SUMMARY.md](SPRINT_3_SUMMARY.md)). |
| 4. Two-agent pilot (`experiments/experiment_4/`) | Claude as coder and simulated user on simple tasks | Pilot only: [results/experiment_4/PILOT_RESULTS.md](results/experiment_4/PILOT_RESULTS.md). |
| 5. SWE-bench token use (`experiments/experiment_5/`) | 15 SWE-bench Lite problems × both strategies, with Claude Sonnet 4 | See below. |

### Experiment 5 in detail

The runner clones each problem's repository at its base commit. It sends the problem
statement, then feeds up to 40 files one message per turn, and Claude replies to each. The
files are the ones named in the problem's hints. If none are named, it uses the first 40
Python files found in the repo, which are often unrelated to the bug (for psf/requests they
started with `docs/conf.py` and the bundled `chardet` package). Both strategies get the
same files in the same order. The agent's replies don't steer what it reads next.

What it measures is the input and output tokens billed by the API, and the estimated peak
context. It doesn't check whether a fix was produced or correct. The runner marks a run
successful when it got past the first turn (`success=(turns > 1)`), so the "15/15 success"
in the results docs means only that.

From `results/experiment_5/swe_bench_exp_20251105_091500.json`:

- **API errors affect six of the 15 problem pairs.** Two continuous-pruning runs
  (django-11039 and django-11049) hit the usage limit on every call and recorded 0 tokens.
  Four more logged errors partway through: continuous django-11019 (usage limit) and
  sympy-12419 (a 500), and baseline requests-3362 and requests-863 (400s). The
  conversation logs keep only every 5th turn, so they can't show that any run was
  error-free. Every figure below carries that caveat.
- Total tokens, depending on which pairs are counted:

  | Pairs counted | Baseline | Continuous | Reduction |
  |---|---|---|---|
  | All 15 (the 62.7% headline in [N15_RESULTS_ANALYSIS.md](results/experiment_5/N15_RESULTS_ANALYSIS.md)) | 39,927,662 | 14,910,991 | 62.7% |
  | 13 with nonzero recorded tokens under both | 36,631,425 | 14,910,991 | 59.3% |
  | 9 with no logged API error | 23,848,452 | 9,497,877 | 60.2% |

- Estimated peak context on the 13 pairs with nonzero recorded tokens averaged 103,612
  tokens with the baseline and 26,874 with continuous pruning. The highest continuous
  peak was 44,344.
- The baseline compacted in 7 of 15 problems. sympy-11400 had one hinted file, so it ran
  for only 2 turns under both.

So, for this scripted workload, continuous pruning sent roughly 60% fewer tokens on every
count, with the errors above unresolved. Whether an agent
solves problems as well with the pruned context wasn't tested.

## Reproducing Experiment 5

This spends real API credit: the scripts estimate roughly $130 per strategy for 20
problems. It also clones each problem's repository under `data/swe_bench/`.

```bash
pip install -r requirements.txt datasets
export ANTHROPIC_API_KEY=...
python experiments/experiment_5/experiment_runner.py 15   # number of problems; default 2
```

`datasets` isn't in `requirements.txt`. Without it, or if SWE-bench Lite can't be
downloaded, the loader prints a warning and switches to simulated problems, and the run
carries on with those. Results go to
`results/experiment_5/`, with per-problem conversation logs that record every 5th turn.
`experiments/experiment_5/run_n20_overnight.sh` wraps the same command with `uv run` and
logs to `/tmp`.

## Status

- In `pytest test_pruner.py test_baseline.py`, three of the nine `TestAdaptiveRate` tests
  fail: `test_adaptive_rate_history_tracking`, `test_adaptive_rate_in_metrics_summary` and
  `test_adaptive_rate_integration`. They expect `add_interaction()` to use the 0.90–1.10
  adaptive rate, which it replaced with the warmup/ramp schedule. The rest pass.
- `demo.py` still prints "removes 110% of added" in Demo 1, which describes the old rate.
- The sprint and results documents in the repo root, `docs/` and `results/` are working
  notes written as the project went. Read their claims with the caveats above in mind:
  the N=15 analysis ends "READY FOR PRODUCTION DEPLOYMENT", and
  [docs/BLOG_POST_N15_RESULTS.md](docs/BLOG_POST_N15_RESULTS.md) reads the 100% success
  rate as "No Quality Degradation". Both rest on the `turns > 1` measure.
- A Claude Code integration through
  [codeframe-claude-plugin](https://github.com/frankbria/codeframe-claude-plugin) was
  planned. It appears only in that repo's specification documents.
- [TECHNICAL_SPECIFICATION.md](TECHNICAL_SPECIFICATION.md) has the original research
  design, and [FUTURE_RESEARCH.md](FUTURE_RESEARCH.md) the ideas left open.

## Layout

```text
pruner.py, baseline.py         the two context managers
test_pruner.py, test_baseline.py
demo.py                        interactive demo of the pruner
experiments/                   experiments 1, 3, convergence; experiment_4/ and experiment_5/
data/                          synthetic conversation scripts and SWE-bench task list
results/                       recorded results for experiments 4 and 5
docs/, *.md in the root        specifications, sprint notes and write-ups
```

## Contributing

Issues and pull requests are welcome. The most useful next step would be measuring
solution quality in Experiment 5, for example by running each problem's tests against the
agent's patch.

## License

MIT. See [LICENSE](LICENSE).
