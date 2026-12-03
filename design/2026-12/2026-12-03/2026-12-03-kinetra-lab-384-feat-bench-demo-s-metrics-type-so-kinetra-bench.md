# feat(bench): Demo's metrics type, so kinetra_bench compare judges Demo's experiments

*Pull request [SMB-M87/Kinetra-Lab#384](https://github.com/SMB-M87/Kinetra-Lab/pull/384), merged 2026-12-03 from `feat/demo-bench-metrics`.*

## Problem

`kinetra_bench compare` gives a verdict only for a lab with a metrics type of its own; i4sim has one (#371, #375), Demo had none, so a Demo experiment with a `baseline` ran but compared nothing, and `compare` refused Demo's outputs. Demo's adapter (#373) already measures everything the objective needs in `runs.csv`.

Goals: Demo's objective as a metrics type, so that `run` (with a `baseline`) and `compare` judge Demo's experiments by the shared verdict rule; an A/A comparison of Demo's standard experiment is *equivalent*; legacy steering against reciprocal avoidance (`avoidance.json`) is decided, legacy *worse*; Dotio still refuses comparison. Non-goals: any simulation, recording or golden change; Dotio's objective (D10); Demo's invariants per tick.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Tiers and margins | Tier 1 deep overlaps and exhausted sweep budgets, margin 0; tier 2 contact pair-seconds, 5 %; tier 3 legs per minute, 1 %; tier 4 waiting by displacement, 5 % | Settled with the user on 2026-12-03 (#377) |
| Formation error | Descriptive only: reported per scenario and pooled, never part of the verdict | Settled with the user on 2026-12-03; so no tier has to leave scenarios out |
| Verdict rule | The shared one in `judge()`: *worse* when the whole interval is above zero and reaches past the margin, *better* only wholly past −margin, *equivalent* within ±margin, otherwise *inconclusive* and the next tier decides | Settled with the user on 2026-12-03 (#382) |
| Tier 1 as one metric | `deep_overlaps_and_exhausted_sweeps` = deep-overlap pair-ticks + exhausted-sweep ticks, zero goal; both counts stay descriptive columns too | One tier as settled, as i4sim's tier 1 adds cuts and contact ticks |
| Directions and pooling | Legs per minute higher-is-better, a rate pooled by log ratio; contact, waiting and the counts lower-is-better, pooled by difference | The metrics' meaning; pooling as i4sim's (a rate by log ratio, counts that can be zero by difference) |
| Gate | Demo now accepts an experiment `gate` on one of its tiers (it refused one only for want of tiers); `warmupSeconds` is still refused | The gate is the comparison's generic mechanism; Demo measures no warm-up |

How it works: `demo::testing::BenchMetrics` in Demo's bench adapter (test helpers) mirrors i4sim's: static `metrics` and `objective`, and `values()` of one `runs.csv` line. Every Demo variant runs at 120 ticks per second, so it needs no variant settings. `kinetra_bench` passes it to `run_with()` for Demo and dispatches it in `compare` through a shared `compare_outputs<Adapter>()`; Dotio's outputs are refused with "Lab dotio has no metrics to compare".

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Metrics read from `runs.csv`, tiers and margins as settled, directions, faults | `kinetra_demo_bench_adapter:the comparison's metrics are read from a line of runs.csv` | Targeted |
| `run` with a baseline judges by Demo's objective; `compare` of two Demo outputs | `kinetra_demo_bench_smoke`: [comparison-smoke.json](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/demo/experiments/comparison-smoke.json) (Bottleneck, 10 seeds of 10 s): copy *equivalent*, legacy *worse* on tier 2, exit 1; two outputs of it compared, every variant *equivalent*, exit 0 | Targeted |
| Dotio still refuses comparison | `kinetra_dotio_bench_smoke`: `compare` of its two outputs exits 2, "Lab dotio has no metrics to compare" | Targeted |
| A/A of Demo's standard experiment | `kinetra_bench run standard.json` twice, `compare` | Manual, Release |
| Legacy against reciprocal decided | `kinetra_bench run avoidance.json` (now with `"baseline": "reciprocal"`) | Manual, Release |
| No behavior change | i4sim's, Dotio's and Demo's standard experiments against their recordings | Manual, Release |

## What and why

Demo gets a metrics type for `kinetra_bench`'s paired comparison, with the tiers and margins settled with the user, so `run` and `compare` give a verdict on Demo's experiments. `avoidance.json` names reciprocal avoidance as its baseline; a small `comparison-smoke.json` exercises the comparison in CTest. The bench README, Demo's README (a *Comparison* section under Experiments) and Dotio's test table follow.

Closes #377

## Verification

Release build (`cmake --preset release`, `kinetra_bench`), Linux, GCC 13.3, 4 threads:

- **i4sim safety net**: `./build-release/kinetra_bench run labs/i4sim/experiments/standard.json --output DIR --events --recorded labs/i4sim/experiments/standard.recording.csv` → *Every run equals the recording* (101.7 s of 150 s).
- **Dotio**: `run labs/dotio/experiments/standard.json --events --recorded labs/dotio/experiments/standard.recording.csv` → *Every run equals the recording*; `kinetra_bench compare` of its output → exit 2, `Lab dotio has no metrics to compare; kinetra_bench compares i4sim's and Demo's outputs`.
- **Demo**: `run labs/demo/experiments/standard.json --events --recorded labs/demo/experiments/standard.recording.csv` → *Every run equals the recording* (62.9 s of 120 s).
- **A/A**: a second `run standard.json`, then `kinetra_bench compare std1 std2` → `reciprocal against reciprocal in the baseline output: equivalent`, exit 0; every tier [0, 0], 0 / 300 / 0.
- **Legacy against reciprocal**: `run labs/demo/experiments/avoidance.json --output DIR` (600 runs, 62.4 s of 240 s) → `legacy against reciprocal: worse`, exit 1, **decided on tier 2**:

| Tier | Metric | Margin | Reciprocal | Legacy | Change | 95 % interval | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | deep overlaps + exhausted sweeps | none | 0 | 0 | 0 | [0, 0] | equivalent |
| 2 | contact pair-s | 5 % | 0.024 | 1.083 | +4508 % | [+4024 %, +5021 %] | **worse** |
| 3 | legs per min | 1 % | 605.1 | 240.0 | −60.3 % | [−62.3 %, −58.4 %] | worse (not deciding) |
| 4 | waiting agent-s | 5 % | 1.121 | 0.814 | −27.4 % | [−33.7 %, −21.0 %] | better (not deciding) |

  Formation error (descriptive): 0.32 against 0.76 units, +140 %.
- **Gate**: a Demo experiment with `"gate": {"metric": "nonsense"}` is refused before any run, naming Demo's four tiers; with `legs_per_min` it gates and reports the other tiers as findings.
- **Targeted** (`python3 tools/verify/verify_impact.py`, level Full): `cmake --build --preset dev --target …` (its list) and `ctest --preset dev -R '<its regex>'` → 327 of 327 passed; `check_docs.py`, `check_copies.py --base origin/main`, `check_math.py --base origin/main`, `check_test_input.py` clean; clang-format clean.
- CI green on 5cff4cd (checks, linux, windows UCRT64, windows CLANG64, changes).
- **After merging `main` (#383, Kinetra pointer c0f0bb0 → 5abbcf6, refactors #172–#175)**, rebuilt in Release: i4sim's, Dotio's and Demo's standard experiments each *Every run equals the recording*; `compare` of Demo's standard output before and after the merge *equivalent*; `avoidance.json` rerun gives the same report (legacy *worse* on tier 2, +4508 % [+4024, +5021]), and `compare` of its two outputs finds both variants *equivalent* to themselves. CI pending on the merge head.

## Review notes

- **Tier 3 pooling with Terrain.** Legs per minute is a rate pooled by log ratio, but Terrain commands no legs (zero in every run), so by the existing rule (#371) the comparison pools it by difference in every experiment with Terrain, the standard and avoidance experiments among them. Pooled by difference, Fleet's and Swarm's thousands of legs per minute outweigh the other showcases' tens, so a loss in Maze or Doorway alone would hide within the 1 % margin. Recorded as an open point in the bench README; leaving Terrain out of tier 3 (or pooling per scenario by log ratio where defined) is the user's to decide.
- Legacy is *better* on waiting by displacement (tier 4) than reciprocal: legacy steering stands still less often, though it touches more and completes fewer legs. It does not decide, as tier 2 does first.
- The adapter test's own tier list (Kinetra's paired statistics on statistics of a run) stays; it splits tier 1 into its two counts, which `BenchMetrics` adds.
- No recording, simulation or golden changes; `standard.json` keeps no baseline (the refactor's safety net).

https://claude.ai/code/session_01PNJvEpx8mqhzaGF3VKYb6R

---
_Generated by [Claude Code](https://claude.ai/code)_
