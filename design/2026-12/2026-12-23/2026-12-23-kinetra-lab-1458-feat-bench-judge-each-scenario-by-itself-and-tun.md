# feat(bench): judge each scenario by itself, and tune in the Bench workflow (#248)

*Pull request [SMB-M87/Kinetra-Lab#1458](https://github.com/SMB-M87/Kinetra-Lab/pull/1458), merged 2026-12-23 from `feat/248-gates-per-scenario`.*

## Problem

A gate in `kinetra_bench` judged one pooled number over all scenarios, so a gain in one paid for a loss in another: the motion values of #516 pass "legs per minute not worse than 1 %" while Circle loses a sixth of its legs. The next steps of #1430 judge and tune with these gates. A tuning also could not run in the Bench workflow, and a local one takes hours.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a gate asks for it | `"scenarios": "each"`, or a list of names, on a gate or a tuning constraint; it may stand beside the pooled gate on the same metric | One key; the files that exist keep their meaning |
| When it passes | Only if every covered scenario passes on its own | A gain never pays for a loss elsewhere |
| Correction | None for the number of scenarios, because a pass needs all of them at once; Holm's over the candidates, on each candidate's largest p value | The level of the whole gate stays what the file asks for |
| What a metric's zero means | Each metric of a lab states it beside its pooling: `Zero::none`, `Zero::goal` (none, and it should be so) or `Zero::not_measured`. A row without it does not compile, and in `bench::Metric` the default is not measured | One place, read by the pooled gate, the gate per scenario and the tuning; the safe side is the default |
| A zero that is a result in one run and no data in another: `capture_gap`, `waiting_s_per_goal_h` | Declared `Zero::none`, and the adapter's `has_data` names the runs without data, from columns `runs.csv` already has. A side whose runs in a scenario all lack data counts as not measured | Perfect play must pass, a scenario without a capture game must not; `compare` can judge earlier outputs too |
| Zero in every run on both sides, and zero means none | Judged: passes `not_worse` and `equivalent`, never `better`; it still needs ten pairs | For a count such as contacts, zero is the best result |
| The same, but zero can mean not measured, more is better, or the log ratio is not defined at zero | That scenario is left out and named so; a pooled gate, or a gate per scenario with nothing left, is inconclusive. A `floor` or a limit does not change that | Terrain has no legs to lose, and a gate that judged nothing must not pass |
| Zero in every run of a scenario on one side alone, less is better, and zero can mean not measured | Inconclusive, whichever side it is, pooled too; `at_most` looks at the candidate's side only | Else a candidate that ends no pursuit has the shortest pursuits |
| Zero in the baseline, not in the candidate, and zero means none | Only `floor` allows it: without one, *worse* when the increase is certain, else inconclusive | A share of zero is zero |
| A tuning's own metric at zero in every run of a scenario the baseline scores, where zero can mean not measured | The candidate counts as failing, named `pursuit_s:hard not measured` | Else the search picks the candidate that measures nothing. The validation follows the same rule on the held-out seeds |
| Order | Pooled gates and gates per scenario are read in the experiment's order | The wiki's rule for several gates |
| `at_most` | Refused together with `scenarios` | It already holds in every run |
| Time | `tune --budget SECONDS` starts a generation only if it and the validation still fit at the slowest pace seen, and writes `tuning.csv` and `tuned.json` after each generation | A stopped tuning still validates its best |
| The workflow's request | A line `Bench:` takes an experiment or a tuning file; the file's content decides. A tuning takes no filters | The file names its scenarios and seeds |
| Limits | Budget 17400 s; the step 300 minutes for a tuning, the job's 350 for an experiment | A tuning's results are printed before the job ends; an experiment writes only after its last run, so a shorter step gains it nothing |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| #516's values fail per scenario and pass pooled | `kinetra_bench run` on both gates, seeds 101 to 130 | Release |
| Parsing and refusals of the key, in a gate and a constraint | `bench_tests.cpp`, `tuning_tests.cpp` | dev |
| Zero that means none and zero that can mean not measured, for both kinds of gate, every rule and a tuning constraint; one side alone; the tuned metric | `comparison_tests.cpp`, `tuning_tests.cpp` | dev |
| A lab's declaration reaches the gate: 0.5 s of Dotio, where no pursuit ends, is inconclusive while the wall overlaps pass | `unmeasured.cmake` | dev |
| Which metrics have a zero that can mean not measured | Each lab's `bench_adapter_tests.cpp` | dev |
| The tuned metric keeps the declaration of the lab's table | `tuning_tests.cpp`, on i4sim's table | dev |
| A perfect zero against a run without data | `comparison_tests.cpp`, `tuning_tests.cpp`, the adapter tests of Dotio and i4sim | dev |
| The order of both kinds, in the verdict, the report and the exit code | `comparison_tests.cpp` | dev |
| Left-out scenarios, several candidates, a loss beside an open gate, the report and the table | `comparison_tests.cpp` | dev |
| The validation keeps the scenarios that run | `tuning_tests.cpp` | dev |
| The budget: its arithmetic, a real tuning that stops on it, a refusal | `tuning_tests.cpp`, `tune_smoke.cmake` | dev |
| The workflow: jobs, refusals, budget, log, notice | `test_bench_plan.py`, on the workflow's own scripts | dev |
| The same `tuning.csv` on the runner and locally | One push of `bench/248-tune-smoke` | Bench workflow |

## What and why

Part of #248: step 1 of the plan in #1430.

- **`kinetra_bench`:** gates and tuning constraints per scenario, with their own table in the report and the failing scenarios in the verdict, on the console and in `failed_constraints` (`legs_per_min:circle`). `tune --budget SECONDS`.
- **Bench workflow:** it also tunes. The log holds `report.md`, `tuning.csv`, `tuned.json`, the validation's report and tables, and the sha256 of `tuning.csv`; a notice holds the best values, the verdict and why the search stopped.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/optimisation-paths-tuning`: `bench.yml` and a CMake script).

**The gate finds what the pooled one misses.** `motion-tuning.json` without Fleet and Swarm, seeds 101 to 130, 60 s, legs per minute:

| Gate | Result |
| --- | --- |
| Pooled, not worse than 1 % | Passes: +1.8 % [+0.8, +2.6] |
| Per scenario, not worse than 5 % | Fails: Circle 96 to 80, −16.7 %; Terrain left out; the other seven pass |

**The checks**, on fb84908d13d85967779c71ed0e37f0965fc4449e, all green:

- The `dev` build and `ctest --preset dev-fast` for what this fix round touches, the bench, Dotio, i4sim and all four adapters: 924 tests, among them the standard experiments of the four labs against their recordings. The nine tests labelled `soak` or `slow` in these suites were not run.
- On earlier heads: all 2016 tests that `verify_impact.py` names before the last merge of the train, 1328 again after it, and `test_bench_plan.py`, 33 of 33.
- `tidy_changed.py` on the round's files: 9 runs clean. clang-format 23.1.5, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`: clean.
- The tuning smoke locally: `tuning.csv` still has sha256 `fa5f54d1c09205f944de11bcfd5ac82e702a83cc0c3b77044bd74774369c842f`.

The runner's hash follows in a comment.

**What a zero means**, for every metric a gate can name:

| Lab | None | Can mean not measured, less is better |
| --- | --- | --- |
| Demo | overlaps, exhausted sweeps, contact times and episodes, waiting, limited avoidance, legs timed out, fallbacks, routes planned, fields built; legs | `formation_error`, `slot_error` (no formation), `turning_per_unit`, `peak_curvature` (nothing travelled), `path_length_ratio` (no leg arrived) |
| Dotio | `overlap_ticks`, `stuck`, `routeless_ticks`, `smoothing_fallbacks`, `uncaptured`; `capture_gap` in a capture game | `pursuit_s`, `path_length_ratio` (no pursuit ended), `turning_per_cell`, `peak_curvature` (nothing travelled). Without data: `capture_gap` outside a capture game |
| i4sim | contacts, cuts, stops, violations, stuck movers, times of waiting, stops and solves, fallbacks; `waiting_s_per_goal_h` when a mover had a goal; products | `acceleration_change` (nothing moved), `turning_per_meter`, `peak_curvature` (nothing travelled), `path_length_ratio` (no leg arrived). Without data: `waiting_s_per_goal_h` when no mover had a goal |
| Evo | `empty_ticks`, `starved`, `caught`; grazers, births, crafts, camps | |

Where more is better, a zero is never the best result, so it is left out on both sides whatever it means.

**No committed experiment changes its verdict.** Only a metric of the right-hand column can, and only when it is zero in every run of a scenario on one side alone, or in every scenario on both. Every committed experiment with a baseline ran on its first seed, on all scenarios and variants. Each gate or tier on such a metric had a value above zero there on both sides, except in two scenarios, which then ran on all their seeds:

| Experiment | Scenario | Result |
| --- | --- | --- |
| Demo `paths.json` | terrain-24, 30 seeds | Zero on both sides in every path metric, as before; the other nine scenarios are measured |
| Dotio `capture.json`, `strength-capture.json` | capture-1, 200 seeds | Capture gap above zero for every variant |

No gate where more is better was zero in all scenarios.

## Review notes

- A metric without data in only some runs of a scenario is still judged with zeros for those runs: #1501.
- `uncaptured` counts starts, so its zero means none, also in a scenario that is no capture game.
- With `CCACHE_BASEDIR` set, i4sim's pressure suite cannot find its scenario files, because `__FILE__` becomes a relative path; it was built without it here.
- Exit code 1 has one warning for both commands, "A candidate does not pass".

### For the next worker

- With 30 seeds Rally's interval is about ±5.5 % wide, so a 5 % limit per scenario there may need more seeds.
- A budget too short for one generation and the validation ends with exit code 2 and says how much is needed.

Sessions: [manager](https://claude.ai/code/session_01PNJvEpkxKs6nXXiH4Fgnuo) · step subagent of the manager · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: 72k tokens written (≈ 111 pages) · 7.9M read · $7.13 at 2026-12 prices, 21:32 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpkxKs6nXXiH4Fgnuo","role":"manager","model":"opus","step_model":"opus","written":72003,"read":7938607,"usd":7.13148478,"at":"2026-12-22T21:32:14Z"} -->

Effort: 75k tokens written (≈ 115 pages) · 11.0M read · $11.94 at 2026-12 prices, 00:50 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo7aVh5564kLC24tt1","role":"manager","model":"opus","step_model":"opus","written":74644,"read":11035112,"usd":11.94083214,"at":"2026-12-23T00:50:02Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
