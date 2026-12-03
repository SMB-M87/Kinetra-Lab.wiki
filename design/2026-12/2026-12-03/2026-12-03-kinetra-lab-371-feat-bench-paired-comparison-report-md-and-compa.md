# feat(bench): paired comparison, report.md and compare_with_main.sh (#243 step 6)

*Pull request [SMB-M87/Kinetra-Lab#371](https://github.com/SMB-M87/Kinetra-Lab/pull/371), merged 2026-12-03 from `feat/bench-comparison`.*

Step 6 of the [optimization test foundation](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#plan-in-pull-requests) (#243): the paired comparison of `kinetra_bench`, `report.md` and `tools/bench/compare_with_main.sh`. The plan and decisions D1–D15 are in the design; this pull request settles only how the step is cut (below), and lists what is open for the user.

## Problem

After step 5, `kinetra_bench` says only *equal or not* (`--compare`, `--recorded`): the refactor's question. An optimization changes results on purpose and has to be judged on many seeds, with intervals, effect sizes and a verdict by the lab's objective, within one build (two variants) and across two (a branch against `main`). The design's [statistics](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#statistics) and [verdict](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#the-verdict) say what; Kinetra's `statistics.h` (SMB-M87/Kinetra#161) holds the mathematics.

Goals, from the plan: an A/A comparison (baseline against itself) gives zero differences and *equivalent*; a known worse variant is found *worse* on the right tier (`original` against `reciprocal` on throughput; a variant without the departure check). Non-goals: i4sim's new metrics, invariants and `warmupSeconds` (step 7), the Dotio and Demo adapters (steps 8, 9), the harness in CI (D15).

## Decisions

How this step is cut; the harness's own choices are the design's D1–D15.

| Decision | Choice | Why |
| --- | --- | --- |
| When `run` compares | Only when the experiment names a `baseline` (new optional field) | The standard experiment, the refactor's safety net, compares eight unrelated variants; without a `baseline` its output, its last line `Every run equals the recording` and its exit status stay as they were |
| What `compare` pairs | Each variant of the baseline output with the same variant of the candidate output, by scenario and seed; refused unless both ran the same experiment text (FNV-1a fingerprint in the new `run.json`) and hold the same runs | Two builds of one experiment: a code change, not a mode. A silently dropped run would bias the pairing |
| What the comparison reads | `runs.csv` only, through the lab's metrics type (i4sim: `BenchMetrics`), at each variant's step from the experiment text | `run` and `compare` judge alike, and two outputs compare without running anything; no column of `runs.csv` or `recording.csv` changes |
| Where the statistics are | Kinetra's `summarize_pairs`, `differences`, `log_ratios`, `standardized_difference`, `stratified_bootstrap`, `percentile_interval`, `bootstrap_p_value`, `equivalent`, `holm_levels`, `rule_of_three`; `tools/bench/comparison.h` only pairs, orients by direction, applies margins and writes | *No mathematics in Lab*; nothing reimplemented |
| Pooling over scenarios | Log ratio for a rate positive in every run (products per hour, ticks per second), stratified difference otherwise; a rate with a zero falls back to difference | The design's rule; scenarios differ by an order of magnitude |
| Holm (D14) | Per tier, over the candidates: each candidate's pooled interval at `1 - holm_levels(p, 0.05)`; per-scenario and descriptive rows at 95 % | Only tiers decide; one candidate keeps 95 % |
| Margins (D4) | Relative for a log ratio; for a difference, a share of the pooled baseline mean (the mean over scenarios of each scenario's mean) | "5 % of the baseline" for waiting, which can be zero on a floor |
| The verdict rule | Literal: *better* when the interval lies wholly below zero (oriented so positive is worse); *worse* when it reaches past the margin; *equivalent* inside the margin; *inconclusive* otherwise or without an interval (fewer than 10 pairs) | As settled; see *Open for the user* |
| i4sim's tiers until step 7 | 1 `steering_contacts` = SAFETY STOP's cuts + contacts (one is zero when the other counts); 2 `products_per_hour` over the ticks run; 3 `waiting_mover_s`, `waiting_ticks` at the variant's step | The columns that exist; step 7 replaces them with every cut, waiting by displacement and a warm-up |
| Exit status | 0 better or equivalent, 1 a candidate worse (or a `--compare`/`--recorded` difference), 3 inconclusive, 2 invalid input | The design's codes; a difference keeps precedence |
| Build info | `tools/bench/build_info.cmake` writes the commits of Lab and Kinetra (`-dirty` with local changes, `unknown` without Git) into a generated header at every build, rewritten only when one changed | `run.json` and `report.md` name the builds a comparison is between |
| `compare_with_main.sh` | A worktree of the base (`origin/main`, or `--base REF`) in `build-compare/base`, both trees built with the `release` preset, this checkout's experiment file run by both, then `compare` | Both outputs run the same file, so their fingerprints agree; the worktree is reused between calls |
| The adapter interface | Unchanged; the metrics are an optional second type passed to `run_with()`. A lab without one (Dotio's, merged in #370) runs as before and compares nothing; Dotio's objective (D10) needs a metrics type of its own | Steps 8 and 9 run in parallel |

```mermaid
flowchart LR
    R[run: runs.csv, run.json] --> V[lab metrics per runs.csv line]
    O[other build: runs.csv, run.json] --> V
    V --> P[pairs by scenario and seed]
    P --> K[Kinetra statistics: bootstrap, d_z, Holm]
    K --> J[verdict by tier and margin]
    J --> T[comparison.csv, report.md, exit status]
```

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A/A: zero differences, *equivalent* | `kinetra_bench:a baseline against itself…` (every row's interval [0, 0]); end to end, `compare` of two outputs (all differences 0) and `comparison-smoke.json`'s copy of Original *equivalent*; by hand, `compare_with_main.sh standard.json --base HEAD`: two builds, every variant *equivalent* | Targeted, by hand |
| A known worse variant on the right tier | Unit: worse on throughput alone → *worse*, tier 2; the reverse → *better*. End to end: Original at half speed *worse*, tier 2. By hand: `original-reciprocal.json`, `departure-check.json` | Targeted, by hand |
| The rule at its bounds; higher tiers first; a change within the margin passes on | `kinetra_bench:a tier is better below zero…`, `…a higher tier decides…` | Targeted |
| Holm, too few pairs, zero in a rate, worst seed, faults | The other `kinetra_bench:` cases | Targeted |
| i4sim's metrics at each step | `kinetra_i4sim_bench_adapter:the comparison's metrics…` at 200 and 800 steps per second | Targeted |
| Behavior unchanged | Safety net: `Every run equals the recording`; all of `ctest --preset dev` | Release by hand, Full |
| Windows | CI's UCRT64 and CLANG64 | Full |

## What and why

- **`kinetra_bench run`** with a `baseline` in the experiment compares every other variant with it and writes `comparison.csv` and `report.md`; every `run --output` writes `run.json` (experiment file, fingerprint and text, commits, build, compiler, threads, times).
- **`kinetra_bench compare BASELINE_DIR CANDIDATE_DIR [--output DIR]`** compares two outputs of the same experiment, each variant against itself.
- **`tools/bench/compare_with_main.sh EXPERIMENT [--base REF] [--output DIR] [-- RUN OPTIONS]`** builds the base beside this checkout and compares.
- **`bench/comparison.h`**: pairing, the rows per metric (pooled and per scenario), the verdict, `comparison.csv`, `report.md`. **`bench/run_record.h`**: `run.json`.
- **i4sim**: `BenchMetrics` in its adapter (11 metrics, 3 tiers); experiments `comparison-smoke.json` (CTest), `original-reciprocal.json` and `departure-check.json` (30 seeds, 600 s, D5).
- Refactor first: `fingerprint()` and `runs_lines()` in `tables.h`; the recording is unchanged.

Refs #243

## Verification

- **Safety net** (release, four threads): `kinetra_bench run labs/i4sim/experiments/standard.json --output … --events --recorded labs/i4sim/experiments/standard.recording.csv` ends with `Every run equals the recording` (87.5 s, exit 0), and again after merging `main` with Dotio's adapter (#370) at 9d0c817 (88.4 s). No recording changed.
- **A/A within one build**: `comparison-smoke.json` and a scratch experiment with a copy of Original: every tier *equivalent*, every interval [0.0 %, 0.0 %], wins/ties/losses 0 / n / 0. **Across two outputs**: `compare` of two runs of the same experiment (one at `--jobs 1`): every variant *equivalent*, exit 0. **Across two builds**: `tools/bench/compare_with_main.sh labs/i4sim/experiments/standard.json --base HEAD` built a worktree of d1c95a5 beside the checkout, ran the standard experiment with both and compared: all eight variants *equivalent*, exit 0; of 528 rows of `comparison.csv`, every estimate is 0 but `ticks_per_second`'s (+5.3 % [+1.2 %, +9.6 %], machine load: descriptive, D12).
- **Original against Reciprocal** (`original-reciprocal.json`, 300 runs, 168 s): Reciprocal *worse*, decided on tier 1 (cuts 8.2 → 197.5 per run). Throughput, tier 2, is *worse* too: −4.8 % [−5.1 %, −4.4 %], d_z −1.28, 4 / 17 / 129; per floor −0.7 % (`1680x960+`) to −8.3 % (`8640x4800`). Waiting by speed *worse*.
- **Without DEPARTURE CHECK** (`departure-check.json`, 300 runs, 211 s): products *equivalent*, +0.1 % [−0.3 %, +0.4 %]; waiting −3.2 % [−5.9 %, −0.6 %], *better*; stuck at the end 7 → 13 of 150 runs; cuts +0.8 % [−3.4 %, +5.8 %], which the literal rule calls *worse* (see *Open for the user*). i4sim's README says the check "raised products and cut waiting by about 40 %" under Reciprocal, measured on 2026-11-27 ([stall remedies](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-27-stall-remedies-in-the-engine)) before later fixes; today, leaving it out costs no products.
- **Seed count (the design's open point, pilot)**: the same comparison on seeds 1–10 gives throughput −4.9 % [−5.5 %, −4.3 %], an interval 1.24 points wide, against 0.68 at 30 seeds; per floor 1.3–4.1 points at 10 seeds against 0.8–2.2 at 30. With a 1 % margin, 10 seeds leave half the margin to the interval; 30 seeds (D5) resolve equivalence for effects up to about 0.6 %.
- `ctest --preset dev -R '^kinetra_(bench|i4sim_bench_adapter)'`: 28 of 28; after the merge with `main`, `-R '^kinetra_(bench|i4sim_bench_adapter|dotio_bench_adapter:|dotio_bench_smoke$)'`: 37 of 37. `cmake --build --preset dev` and `ctest --preset dev -j4`: 628 of 628 passed (no failed list), the 13 golden lines, the pressure lines and the soak cases among them.
- `cmake --build --preset dev`: no warnings (`tools/bench` is warning-free). `python3 external/Kinetra/tools/check_docs.py`, `clang-format`: clean.
- `check_math.py --base origin/main`, `check_test_input.py` (with `tools/bench`), `check_copies.py --base origin/main`: clean.
- CI on 9d0c817: `checks`, `linux`, `windows (UCRT64)`, `windows (CLANG64)` and `changes` green; the logs of the three build jobs show `kinetra_bench:*` (with the comparison cases) and `kinetra_bench_end_to_end` passing. The red `checks` on d1c95a5 was that run cancelled by the push of the merge.

## Open for the user

1. **The verdict rule with no margin on tier 1.** Read literally, *worse* is any interval reaching past the margin on the worse side. With tier 1's margin of zero, two variants whose cut counts differ by chance are each *worse* than the other (`departure-check`: cuts [−3.4 %, +5.8 %] → *worse*), and any change to steering is decided on tier 1 unless its cuts are equal, so throughput and waiting rarely decide. An alternative reading calls *worse* only an interval wholly above zero and past the margin, and *inconclusive* one that straddles zero. One line in `judge()` either way.
2. **The acceptance's "known worse" variants.** Original is better than Reciprocal on every tier, so the known worse one is Reciprocal (found *worse*, but decided on tier 1, with tier 2 also *worse*). The variant without DEPARTURE CHECK no longer costs products. Tier 2 deciding alone is shown with Original at half speed (CTest) instead.
3. **Seed count (D5)**: the pilot above supports 30.

## Review notes

- The comparison only reads `runs.csv`, so it cannot see a run's events; zero counts come from the columns.
- Waiting by speed misses most of Original's waiting ([convergence checks](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-i4sim-convergence-checks#why-the-waiting-grows-under-original-the-measure)), so Original's tier 3 favors it; step 7's measure by displacement fixes that.
- The design's `summary.csv` per metric is not written: i4sim's adapter already writes a `summary.csv` per variant; it follows with step 7.
- `compare_with_main.sh` needs a base with `run.json`: `origin/main` serves once this merges.
- The Dotio worker (step 8) keeps the adapter interface; adding comparison metrics for Dotio means a metrics type and a line in `run_command()` and `compare_command()`.

https://claude.ai/code/session_01PNJvEkJmMxnftoXikwX6cs

---
_Generated by [Claude Code](https://claude.ai/code)_
