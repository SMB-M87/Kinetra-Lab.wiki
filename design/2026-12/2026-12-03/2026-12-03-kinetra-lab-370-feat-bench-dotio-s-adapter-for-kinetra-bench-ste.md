# feat(bench): Dotio's adapter for kinetra_bench (step 8 of #243)

*Pull request [SMB-M87/Kinetra-Lab#370](https://github.com/SMB-M87/Kinetra-Lab/pull/370), merged 2026-12-03 from `feat/dotio-bench-adapter`.*

Step 8 of the [optimization test foundation](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#plan-in-pull-requests) (#243): the Dotio adapter for `kinetra_bench`. The plan and its decisions D1–D15 are in the design; this pull request settles only how the step is cut, below.

## What and why

Dotio's behavior benchmark (`kinetra_dotio_behavior_benchmark`) becomes the harness's second lab, as the design's [What it takes over](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#what-it-takes-over) asks: *its `Totals` become metrics per run, its difficulties scenarios, the scripted player stays; the cornered-enemy timing table stays a micro-benchmark of its own*. The plan's acceptance: **the fingerprint per seed equals the behavior benchmark's, and its tables are reproduced from `runs.csv`**.

- **Dotio's adapter** in its test helpers, `kinetra_dotio_bench_adapter` (`dotio/testing/bench_adapter.h`): scenarios are difficulties (`easy`, `medium`, `hard`), variants enemy tunings (`{}` or `{"wander": "path"}`, the benchmark's `--wander`), and `seconds` become ticks at 60 updates per second. A run is the benchmark's game, moved unchanged: the scripted player and the observation (`play_behavior()`; the benchmark's 130-line loop split into an `Observer` class).
- **`runs.csv`** holds each run's sums, every field of the benchmark's `Totals` but the times, and its `fingerprint`; the two distance sums with 17 digits, so the statistics follow from the file exactly. `elapsed_ms` is the time of the simulation updates without the scripted player, as the benchmark's *Time per tick* measured.
- **The report** prints the benchmark's statistic table per variant, one column per difficulty, and the fingerprint per difficulty, combined over its seeds as the benchmark did; `--output` adds `statistics.csv`. `--events` writes an event log per run (`tick,slot,event,detail`: spawn, state change, stuck, contact, killed, retired, death), so `recording.csv` works as for i4sim.
- **Experiments** in `labs/dotio/experiments/`: `standard.json` (the benchmark's games: 12 seeds of 180 s, the workload of the performance page) with `standard.recording.csv`, `wander.json` (steering against path wander), and `smoke.json` and `soak.json` for CTest.
- **`kinetra_dotio_cornered_benchmark`** keeps the cornered-enemy table (`--updates N`); `behavior_benchmark.cpp` is gone.
- **`tools/bench`**: only the registration: `lab: "dotio"` dispatches to the adapter, and `kinetra_bench` links it. Nothing of the tables, comparisons or command line changed. Docs: Dotio's README (*Experiments*), the harness README, performance, architecture, the agent guide's boundary table and index, and Lab's impact table.

Refs #243

## Decisions

How this step is cut; the harness's own choices are the design's D1–D15.

| Decision | Choice | Why |
| --- | --- | --- |
| The behavior benchmark | Its statistics move into the adapter; the executable becomes `kinetra_dotio_cornered_benchmark` with the cornered table only | The design folds the statistics into the harness and keeps the cornered timing apart; two programs with the same game would drift |
| Columns | The raw sums of `Totals` (counts and the two distance sums), not the rates | Rates of seeds do not add up; sums do, so a table over any set of seeds follows from `runs.csv`, and step 6 pairs them per seed |
| Key column names | `variant,scenario,seed` | No recording to keep, unlike i4sim's `mode,blueprint` |
| Times | Not compared: `elapsed_ms` (the updates' time) in `runs.csv`, the slowest tick only in the report | A compared column must be equal on every run |
| Event log | The observer's counted events | `--events` and `recording.csv` work as for every lab, and a refactor that keeps the totals but moves an event shows in the log |
| CTest | `kinetra_dotio_bench_smoke` (the smoke experiment on two threads and on one, equal) and `kinetra_dotio_bench_soak` (label `soak`, 100,020 ticks per difficulty) replace `kinetra_dotio_behavior_smoke` and `_soak`; `kinetra_dotio_cornered_smoke` keeps the cornered check | The same checks, now through the harness, plus thread independence |
| `standard.json` | 12 seeds of 180 s, one variant | The benchmark's documented workload; its table equals the benchmark's to the digit. `wander.json` holds the two wander modes |

```mermaid
flowchart LR
    F[labs/dotio/experiments/*.json] --> B[kinetra_bench: lab dotio]
    B --> A[Dotio adapter: difficulties, wander variants]
    A --> P[play_behavior: scripted player and observer]
    P --> T[runs.csv: sums and fingerprint per run]
    T --> S[statistic table and statistics.csv per variant]
```

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| Fingerprint per seed equals the benchmark's | `main`'s benchmark (`--per-seed`) against `kinetra_bench`'s `runs.csv`: kills, damage, deaths, pursuits, stuck and fingerprint of each of 36 standard runs (180 s), 3 smoke runs (10 s) and 9 path-wander runs (30 s) | Release, by hand |
| Its tables follow from `runs.csv` | A script that reads only `runs.csv` recomputes the 25 statistic rows and the three combined fingerprints and compares them with `main`'s benchmark output, for the same three sets | Release, by hand |
| Results do not depend on threads | `kinetra_bench run standard.json --jobs 1 --compare` the 4-thread output; `kinetra_dotio_bench_smoke`; the adapter case at 1 and 4 threads | Release, Targeted |
| The adapter | `kinetra_dotio_bench_adapter:*`: difficulties, variants and their faults, ticks, runs equal to `play_behavior()` alone, path wander takes effect, the event log counts what the run counted and does not change it, the columns, the totals and the report, every bundled experiment | Targeted |
| i4sim unchanged | i4sim's safety net: `kinetra_bench run labs/i4sim/experiments/standard.json --output DIR --events --recorded labs/i4sim/experiments/standard.recording.csv` | Release, by hand |
| Behavior elsewhere unchanged | `ctest --preset dev`, the goldens among them | Full |
| Windows | CI's UCRT64 and CLANG64 jobs | Full |

## Verification

- `main`'s `kinetra_dotio_behavior_benchmark` (built at 82029d0) against this branch's `kinetra_bench`, release preset, `--seconds 180 --per-seed` (12 seeds × 3 difficulties): **36 runs, 0 per-seed differences**; the 25 table rows and the fingerprints `428f10078a68d78e eded063b4da86b9f 6c0fb0a253833e33` recomputed from `runs.csv` alone: **0 differences**. The same for `--seeds 1 --seconds 10` (3 runs) and `--seeds 3 --seconds 30 --wander path` (9 runs): 0 and 0. Only the time rows differ, as times do.
- `kinetra_bench run labs/dotio/experiments/standard.json --jobs 1 --compare` (the 4-thread output) `--recorded labs/dotio/experiments/standard.recording.csv`: `Every run equals the recording`, `Every run equals the earlier output's, but for the times`. 5.5 s on four threads, 18.4 s on one; the benchmark took 19.3 s.
- i4sim's safety net on this branch: `Every run equals the recording` (101.2 s).
- `cmake --build --preset dev`: no warnings. `ctest --preset dev -j4`: 624 of 624 passed, the soak label included (`kinetra_dotio_bench_soak` 61 s).
- `python3 external/Kinetra/tools/check_docs.py`, `python3 tools/math_check/check_math.py --base origin/main`, `check_test_input.py` (with `tools/bench`), `clang-format` and `python3 tools/verify/tests/test_verify_impact.py`: clean.
- CI on b009982: `checks`, `linux`, `windows (UCRT64)`, `windows (CLANG64)` and `changes` green; the logs of the three build jobs show `kinetra_dotio_bench_adapter:*`, `kinetra_dotio_bench_smoke` and `kinetra_dotio_cornered_smoke` passing.

## Review notes

- **The recording holds per C library.** The scripted player picks the direction of each walk with the C library's `sin` and `cos` (float), moved unchanged from the benchmark; the review checklist warns against recording results of those. Kinetra's `sin` and `cos` would make `standard.recording.csv` hold on every platform, but would change every seed's game, against this step's acceptance. It is recorded on Linux with GCC and glibc and documented so; whether the player should switch, with a new recording, is left to the user.
- `bench_adapter.cpp` is long mostly because the statistic list is a table (label, column, format, formula); the game and the observer are the benchmark's code, moved.
- The design's Dotio objective (D10) and its tiers need step 6's comparison; this step provides the per-seed metrics they read.

https://claude.ai/code/session_01PNJvEmxBvYFGE8MV1RNsZn

---
_Generated by [Claude Code](https://claude.ai/code)_
