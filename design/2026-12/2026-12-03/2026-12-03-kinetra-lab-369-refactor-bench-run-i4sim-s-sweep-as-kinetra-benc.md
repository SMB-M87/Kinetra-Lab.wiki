# refactor(bench): run i4sim's sweep as kinetra_bench on Kinetra's runner

*Pull request [SMB-M87/Kinetra-Lab#369](https://github.com/SMB-M87/Kinetra-Lab/pull/369), merged 2026-12-03 from `refactor/kinetra-bench`.*

Step 5 of the [optimization test foundation](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#plan-in-pull-requests) (#243): `kinetra_bench` with the i4sim adapter on Kinetra's runner (`Kinetra::Experiment`, SMB-M87/Kinetra#163), and i4sim's sweep files converted to experiments. The plan and its decisions D1–D15 are in the design; this pull request settles only how the step is cut, below.

## What and why

i4sim's sweep (`kinetra_i4sim_sweep`) becomes the first lab of the harness, as the design's [What it takes over](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#what-it-takes-over) asks: the same run (`run_motion()`), the same columns and the same pairing by seed, on Kinetra's runner instead of i4sim's own thread pool. The move is a refactor: the standard experiment's recording compares equal, byte for byte.

- **`tools/bench/`** (new, built with the tests): `kinetra_bench run EXPERIMENT [--jobs N] [--output DIR] [--events] [--compare DIR] [--recorded FILE] [--variant V ...] [--scenario S ...] [--seed N ...]`. The lab-neutral part: the experiment file (`experiment_file.h`), `runs.csv` and `recording.csv` with their comparisons and fingerprints (`tables.h`), and `run` over any adapter, dispatched on the file's `lab`.
- **i4sim's adapter** in its test helpers, `kinetra_i4sim_bench_adapter` (`i4sim/testing/bench_adapter.h`, from `sweep.h`): floors as scenarios, `motion` objects as variants, one run, its columns, its event log and the summary per variant (`summary.csv`, `floors.csv`).
- **Kinetra's runner** replaces `run_sweep()` and `sweep_runs()`: `kinetra::experiment_runs()` (matrix order variant → scenario → seed) and `kinetra::run_experiment()`. Its errors are `std::invalid_argument` (`The experiment has no variant none`), where the sweep threw `std::runtime_error`; `kinetra_bench` exits with 2 for both, as before. `--jobs 0` is refused by the command line as before, and by the runner too.
- **The six sweep files** moved to `labs/i4sim/experiments/` and were converted, as the design says (`blueprints` → `scenarios`, `modes` → `variants`, plus `lab: "i4sim"`); the contiguous seed lists became ranges (`{"from": 1, "count": 10}`). `standard.recording.csv` moved unchanged.
- `kinetra_i4sim_sweep`, `kinetra_i4sim_sweep_tests` and `kinetra_i4sim_sweep_end_to_end` are gone; their cases moved to `kinetra_bench_tests`, `kinetra_i4sim_bench_adapter_tests` and `kinetra_bench_end_to_end`. Lab's verification table, agent guide (boundary table, functionality index), architecture, performance page and READMEs follow.

**The refactor's safety net is now**

```sh
cmake --build --preset release --target kinetra_bench
./build-release/kinetra_bench run labs/i4sim/experiments/standard.json --output /tmp/bench-refactor --events \
    --recorded labs/i4sim/experiments/standard.recording.csv   # must end with "Every run equals the recording"
```

Refs #243

## Decisions

How this step is cut; the harness's own choices are the design's D1–D15.

| Decision | Choice | Why |
| --- | --- | --- |
| The sweep files | Converted to the experiment format, as the design says, not read by a compatible reader | One format for every lab; a second reader would be dead code once the files are converted, and unknown properties stay errors, so an old sweep file is refused with `Unknown property in the experiment: blueprints` |
| Their place | `labs/i4sim/experiments/` | They are experiments now; the old wiki pages link to pinned commits, so nothing that links them breaks |
| Columns of i4sim's `runs.csv` | Unchanged, also the names `mode` and `blueprint` | The step proves the move is a refactor by the committed recording comparing equal; renamed headers would change that file. Step 7 adds columns and records anew anyway, and can rename them then |
| Lab-neutral or i4sim | The experiment file, the tables, the comparisons and the command line in `tools/bench`; floors, variants, the run, its columns and the summary in the adapter | The design's split ([where it lives](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#where-it-lives)): Dotio and Demo reuse the first, and i4sim's test helpers do not depend on the tool |
| The adapter's interface | A template over the adapter type (`Result`, `columns`, `run`, `write_values`, `event_file`, `report`), no virtual base | Each lab has its own result type; the only consumer is `run_with<Adapter>()` |
| Left for later steps | `baseline`, `warmupSeconds`, `--no-invariants`, `compare`, statistics and `report.md` | No metric or comparison uses them yet (steps 6 and 7) |

```mermaid
flowchart LR
    F[experiment.json] --> R[tools/bench: read the file]
    R --> A[i4sim adapter: floors, variants]
    R --> M[kinetra::experiment_runs]
    M --> P[kinetra::run_experiment: N threads]
    A --> P
    P --> T[runs.csv, summaries, events, recording.csv]
    T --> C[--compare, --recorded]
```

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| The move is a refactor | `kinetra_bench run standard.json --events --recorded standard.recording.csv`: `Every run equals the recording`; `recording.csv` byte-identical to the committed one and to the old sweep's; all 400 event logs byte-identical to the old sweep's (`diff -r`); `runs.csv` identical in its header and its 17 compared columns; `summary.csv` and `floors.csv` identical but for `run_seconds` | Release, by hand |
| Behavior elsewhere unchanged | The 13 golden lines, the pressure lines and the rest of `ctest --preset dev` | Full |
| The file format | `kinetra_bench:*`: read as written, seed ranges, every fault named (also the sweep's old names), every bundled experiment loads, the standard recording lists its runs in the runner's order | Targeted |
| The adapter | `kinetra_i4sim_bench_adapter:*`: floors and settings, its faults, runs on Kinetra's runner equal at 1 and 4 threads and equal to `run_motion()`, event logs, result columns, summaries | Targeted |
| The command line | `kinetra_bench_end_to_end`: two runs compare equal by output and by recording, one run alone by its replay command, a changed recording, an unknown variant, `--jobs 0` and an unknown command are refused | Targeted |
| Windows | CI's UCRT64 and CLANG64 jobs | Full |

## Verification

- Old sweep on `main` (with Kinetra at 66f3eb5) against the new tool, release preset, four threads: old `Every run equals the recording` in 91.8 s; new `Every run equals the recording` in 88.1 s, and again on this branch's pointer (Kinetra cd26577) in 86.3 s with the same `events/` and recording; `diff -r` of the two `events/` trees empty; `cmp` of both `recording.csv` with `labs/i4sim/experiments/standard.recording.csv` equal; `runs.csv` header and columns 1–17 equal; `summary.csv` and `floors.csv` equal but for `run_seconds`.
- `cmake --build --preset dev`: no warnings (`tools/bench` is warning-free and added to the warning-free directories).
- `ctest --preset dev`: 615 of 615 passed with Kinetra at 66f3eb5 and again at cd26577, the 13 golden lines, the pressure lines and the contact suite among them.
- `xvfb-run cmake --workflow --preset graphics`: 678 of 678 passed.
- `tools/capture/capture_media.sh build-graphics` under xvfb: every capture in Lab's `docs/media` byte-identical. Two of Kinetra's GIFs, `ui-debug-menu.gif` and `ui-debug-layers.gif`, render differently on `main` too: they show Demo's debug menu, which #365 changed without refreshing them; this branch changes nothing they draw, so they are left for a Kinetra pull request.
- `python3 external/Kinetra/tools/check_docs.py`, `python3 tools/math_check/check_math.py --base origin/main`, `check_test_input.py` (with `tools/bench`), `check_copies.py --term kinetra_i4sim_sweep --term i4sim/sweeps --term 'sweep file'`, `clang-format` and `python3 tools/verify/tests/test_verify_impact.py`: clean.
- CI on dc0576c: `checks`, `linux`, `windows (UCRT64)`, `windows (CLANG64)` and `changes` green; the logs of the three build jobs show `kinetra_bench:*`, `kinetra_i4sim_bench_adapter:*` and `kinetra_bench_end_to_end` running.

## Review notes

- The recording's columns keep the sweep's names (`mode`, `blueprint`), so the harness's own vocabulary (variant, scenario) and i4sim's table differ until step 7.
- `kinetra_i4sim_motion_benchmark` stays; the design folds it into `kinetra_bench --jobs 1` once the performance page points at the harness.
- `write_csv_field` now exists in `bench/tables.h` and in i4sim's `motion_run.h` (the benchmark's and the event log's); the second goes with the motion benchmark.

https://claude.ai/code/session_01PNJvEpri6yDp6rnZuWPefu

---
_Generated by [Claude Code](https://claude.ai/code)_
