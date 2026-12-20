# ci(coverage): leave the gates and Evo's suites out of the coverage preset, and report the step's margin

*Pull request [SMB-M87/Kinetra-Lab#1143](https://github.com/SMB-M87/Kinetra-Lab/pull/1143), merged 2026-12-20 from `fix/1132-coverage-step-timeout`.*

## Problem

The `linux (coverage)` job on `main` timed out at 55e42bef (run 50565813914): the step *Logic suites with coverage counters* hit its `timeout-minutes: 30` with 1496 of 1497 tests done. No test failed. The step had been close to the limit for a while. This is the third time it has crept up (#569 raised 15 to 30 minutes, #876 gave Evo's school cases more room).

The step's time on the last six `main` pushes:

| Run | Head | Step (configure + build + ctest) | ctest wall | Sum of test times |
| --- | --- | --- | --- | --- |
| 50541578476 | 51462b7b | 29.1 min | 1537 s | 5741 s |
| 50551181896 | 6c52f525 | 27.4 min | | |
| 50556589434 | 3d3c88e3 | 28.8 min | 1527 s | 5718 s |
| 50558840722 | 259ecfaa | 19.3 min | | |
| 50565110428 | 6d25fde7 | 20.4 min | 1064 s | 3810 s (a fast runner) |
| 50565813914 | 55e42bef | 30.0 min, cut off | | 5565 s + the running one |

On a slow runner the step already had only about one minute of margin before the night's merges.

Where the test time goes (sum of test times, run 50541578476 / 50565813914):

- **Evo's suites** (`kinetra_evo*`): 2042 s / 2109 s, about 37 % of the total. `coverage_report.py` filters gcovr to Demo, Dotio, i4sim, `labs/shared` and `tools/bench`. Evo's sources are not in the report at all.
- **The gates** (`kinetra_bench_guarantee_mutation:*`, `kinetra_bench_standard:*`): 678 s. They replay recorded runs and check a guarantee against its mutations. `kinetra_bench_guarantee_mutation:i4sim` alone takes 335 s. ctest starts it about 21 minutes into the run, so it also forms the run's tail.
- Everything else: 3021 s / 3121 s.

Goals: `main` is green again, the step has a real margin, nothing in the report is lost, and a step that creeps up gets flagged before it is cut off.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Raise the limit or take suites out | Take out suites that add (almost) no coverage; the limit stays at 30 | The limit has been raised before and the step crept up to it again. Taking out these suites costs 0.2 points of line coverage (measured below) and saves about 45 % of the test time |
| Evo's suites | Out of the `coverage` test preset, by name (`"name": "^kinetra_evo"` in the preset's exclude filter; this also drops `kinetra_evo_observe_seeds` of `tools/evo_observe`, which is not in the report either) | Evo's sources are not in the report. Evo links only `kinetra_lab` and `kinetra_lab_storage`, which the other applications and `labs/shared/tests` also exercise. Evo's suites still run in the `build`, sanitizer and Windows jobs, so nothing goes untested |
| The gates | A new label `gate` on `kinetra_bench_guarantee_mutation:*` and `kinetra_bench_standard:*` (now `LABELS "unit;gate"`), excluded from the `coverage` preset | They re-run scenarios that the adapter and smoke suites already cover, and the mutations have their own unit tests (`bench_adapter_tests.cpp`, Kinetra's `avoidance_guarantee_tests.cpp`). They keep `unit`, so `dev-fast` and CI's `build` still run them |
| Both still run on every pull request | Yes. The `ci` and `windows-native` test presets exclude only `soak`, `slow` and `release-shot`, so `cmake --workflow --preset ci` in `linux (build)` and `cmake --workflow --preset windows-native` in `windows (UCRT64)` and `windows (CLANG64)` run Evo's suites and the five gates on every pull request, as before; the one `slow` Evo case (`one-founder-pace`) runs in `ci-slow` and `windows-native-slow` on `main`, as before | Accepted by the orchestrator on that condition; the coverage preset is the only one that changes |
| Keep it from creeping back | `tools/coverage/step_budget.py` runs at the end of the step. It writes the step's time, its margin and the five slowest tests into the run's summary. Above 75 % of the limit it emits a `::warning::` annotation that names the fix (move a suite out with the `gate` label) | A lesson becomes a check. A warning, not a failure: runner speed varies by 1.5× (runs above), so a hard budget would turn `main` red on noise. The warning gives notice about 7 minutes before the cut-off |
| The check stays in step with the workflow | `tools/coverage/tests/test_step_budget.py` checks that the step passes its own `timeout-minutes` as `--limit-minutes`, and that the preset still excludes `gate` and Evo | If someone raises the limit or edits the preset, the check doesn't silently stop working |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The preset leaves out exactly the gates and Evo | `ctest --preset coverage -N`: 979 of 1514 tests, 0 named `kinetra_evo`; `ctest -N -L '^gate$'`: the five gates | Full |
| No coverage of the report is lost beyond noise | A local coverage build: the new preset, then the excluded suites on top of the same counters, with `coverage_report.py` after each | Full |
| The budget line and warning | `test_step_budget.py` (7 cases, and 10 from the tester), run by `kinetra_coverage_report` | Targeted |
| The coverage job passes on `main` | It runs on a push to `main` only; see *Verification* for the estimate, then the first run after the merge | Full |

## What and why

Closes #1132

The red `main` comes from the coverage step's run time, not from a failing test. The `coverage` test preset now leaves out the suites that add no coverage to the report: Evo's, and the bench gates under the new label `gate`. The step now reports its own margin and warns when the margin gets thin.

## Verification

Risk level: Full (`verify_impact.py`: `.github/workflows/ci.yml`, `CMakePresets.json`).

The coverage job runs only on a push to `main`, so I checked it locally on a 4-core container with GCC (the same `-j 4` as CI):

- `cmake --preset coverage`, `cmake --build --preset coverage`: clean.
- `ctest --preset coverage -j 4`: 979 tests, all passed, 439 s wall, 1532 s summed.
- Then the excluded suites (`^kinetra_evo|guarantee_mutation|bench_standard`, without soak, release-shot and graphics) on top of the same counters: 517 tests, all passed, 511 s wall, 1286 s summed.
- `coverage_report.py` before and after the excluded suites:

| Module | Lines, new preset | Lines, with the excluded suites | Branches, new / with |
| --- | --- | --- | --- |
| Demo | 95.8 % (3051/3186) | 96.0 % (3060/3186) | 87.1 % / 87.7 % |
| Dotio | 96.7 % (3508/3629) | 96.7 % (3508/3629) | 88.2 % / 88.3 % |
| i4sim | 95.7 % (4612/4820) | 95.9 % (4622/4820) | 85.2 % / 85.4 % |
| Shared | 92.1 % (1423/1545) | 91.9 % (1425/1551) | 81.3 % / 81.1 % |
| Bench | 78.7 % (2341/2975) | 79.2 % (2356/2975) | 74.4 % / 75.1 % |
| **Total** | **92.4 %** (14935/16155) | **92.6 %** (14971/16161) | 82.7 % / 83.0 % |

  The report loses 36 lines and 66 branches, mostly the guarantee mutations' paths in the Demo and i4sim snapshots and in the bench's comparison. Evo only adds 6 lines of shared headers that no other suite instantiates.
- **The step's margin afterwards (estimate):** on CI's slow runners the suites left in the preset sum to 3021–3121 s (runs above). At `-j 4` and the measured parallel efficiency (1537 s wall for 5741 s summed), that is about 14 minutes of tests. Configure and build took 5.3 minutes in the failing run. The step then takes about **19–20 minutes of 30 on a slow runner, a margin of about 10 minutes** (65 % of the limit, under the 75 % budget), and about 13 minutes on a fast one. The first `main` run after the merge prints the measured margin in its summary.
- `python3 -B -m unittest discover -s tools/coverage/tests`: 14 tests OK. `step_budget.py` on the log of run 50541578476 at 25 minutes: prints the line and the warning. `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`: clean. There is no C++ in this change, so no clang-format, tidy or `check_math.py` run.

## Review notes

- The wiki page [Tools-coverage](https://github.com/SMB-M87/Kinetra-Lab/wiki/Tools-coverage) needs to cover the `gate` label, Evo's absence from the preset and the budget line. That is the writer's job after the merge.
- If Evo's sources ever join the report (`MODULES` in `coverage_report.py`), its suites come back into the preset. At that point the step needs room again: a split job or a higher limit, decided with that change.

### For the next worker

- The step's per-test times are in the job log: `gh api repos/SMB-M87/Kinetra-Lab/actions/jobs/<id>/logs`, then grep `Passed +[0-9.]+ sec`. The artifact zip is on a blob host that the cloud proxy blocks.
- Runner speed varies by 1.5× between `main` runs, so compare sums of test times, not wall times, and look at the slow runs.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpMert1G7wmrfxn41t) · [tester](https://claude.ai/code/session_01PNJvEkiFzmiuikoVXZ71au) · [reviewer](https://claude.ai/code/session_01PNJvEkMmCB7yhfdAhXRZsz) · [orchestrator](https://claude.ai/code/session_01PNJvEkHN3AuRVNDbHFQgzM)

Effort: 20.1k tokens written (≈ 31 pages) · 6.39M read · $2.22 at 2026-12 prices, 02:33 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpMert1G7wmrfxn41t","role":"worker","model":"opus","written":20119,"read":6392865,"usd":2.21664136,"at":"2026-12-20T02:33:26Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
