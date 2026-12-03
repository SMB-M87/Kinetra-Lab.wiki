# feat(bench): i4sim's tier 1 without negligible cuts; standard recording with every column

*Pull request [SMB-M87/Kinetra-Lab#379](https://github.com/SMB-M87/Kinetra-Lab/pull/379), merged 2026-12-03 from `feat/bench-tier1-recording`.*

Two follow-ups to step 7 of Optimization 1 (#243, #375), both settled with the user on 2026-12-03, in two commits.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What i4sim's tier 1 counts | SAFETY STOP's cuts above `negligible_cut_mm_s` (`safety_cuts - negligible_cuts`, which equals `safety_stop_ticks`) plus the contact pair-ticks; the negligible cuts stay a descriptive column in `runs.csv` and the report | Most cuts are negligible flush cuts (69 % under Improved, 95 % under Reciprocal, 99.5 % under Original on the standard experiment), so with no margin a variant with fewer flush cuts won tier 1 whatever its throughput. Departs from D6's "every cut"; settled with the user on 2026-12-03 |
| The standard recording | Recorded anew with every column of `runs.csv`, so the 9 columns step 7 added are pinned; the old columns stay byte for byte | Approved by the user on 2026-12-03; no other recording or golden changes |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Tier 1 leaves out negligible cuts, keeps the others and the contact ticks | `kinetra_i4sim_bench_adapter`: the metrics' line now gives 150 (50 non-negligible cuts + 100 contact ticks, was 157); a line with only negligible cuts gives tier 1 = the contact ticks, while `safety_cuts` and `negligible_cuts` stay 7 | Targeted |
| Verdicts of the bundled comparisons | `kinetra_bench_end_to_end` (comparison-smoke: copy *equivalent*, half speed *worse* on tier 2); departure-check.json and original-reciprocal.json rerun by hand | Targeted, by hand |
| The simulation did not change | The safety net against the old recording, then against the new; Dotio's and Demo's standard experiments against theirs | By hand (Release) |
| The old columns of the recording are unchanged | `diff` of the old columns of the new recording against the old recording: empty | By hand |

## What and why

1. **`feat(bench)`: tier 1 without negligible cuts.** `BenchMetrics::values()` (`labs/i4sim/tests/bench_adapter.cpp`) computes `steering_contacts` as `safety_cuts - negligible_cuts + contact_ticks`; its label reads "SAFETY STOP cuts that are not negligible, and contacts". `judge()` is unchanged. `tools/bench/README.md` (the verdict rule section, with the rerun figures), i4sim's tests README (the objective table and comparison-smoke's note) and i4sim's README say so and note the departure from D6; the two open points about tier 1 counting flush cuts are gone.
2. **`test(i4sim)`: the standard recording anew.** `labs/i4sim/experiments/standard.recording.csv` is now the `recording.csv` of the standard experiment with all 28 columns: the 19 it had (the key, the 16 result columns from `completed` to `ticks` and `events`/`event_log`) plus `safety_cuts`, `negligible_cuts`, `products_per_hour`, `waiting_mover_s`, `active_goal_mover_s`, `overlap_violations`, `motion_violations`, `conservation_violations`, `first_violation_tick`. `kinetra_bench`'s test of the committed recording now expects no uncompared column; the open point about it in `tools/bench/README.md` is removed.

Refs #243.

## Verification

Release build (`cmake --preset release`, GCC 13.3, 4 threads), Linux:

- **The simulation did not change.** Before copying it, `./build-release/kinetra_bench run labs/i4sim/experiments/standard.json --output DIR --events --recorded labs/i4sim/experiments/standard.recording.csv` against the **old** recording: `Every run equals the recording` (with "Not in the recording, so not compared: safety_cuts … first_violation_tick"). That run's `recording.csv` is the new recording. The same command against the **new** recording: `Every run equals the recording`, no column left uncompared, wall time 88 s of 150.
- **The old columns are byte for byte the same** (400 runs, 19 old columns, 28 new):
  ```sh
  git show origin/main:labs/i4sim/experiments/standard.recording.csv > old.csv
  diff <(cut -d, -f1-17,27-28 labs/i4sim/experiments/standard.recording.csv) old.csv   # empty
  ```
  A column-name based comparison in Python (old header looked up in the new one) agrees: identical.
- **Dotio and Demo:** `kinetra_bench run labs/dotio/experiments/standard.json … --recorded labs/dotio/experiments/standard.recording.csv` and the same for Demo: each `Every run equals the recording`.
- **departure-check.json** (Reciprocal without DEPARTURE CHECK against with it, 150 pairs), now: verdict **better**, decided by tier 3.

  | Tier | Change | Interval | Verdict |
  | --- | --- | --- | --- |
  | 1, cuts above 2 mm/s + contacts | +0.7 % (210.7 → 212.2) | [−3.8 %, +5.8 %] | inconclusive |
  | 2, products per hour | +0.1 % | [−0.3 %, +0.4 %] | equivalent |
  | 3, waiting per goal-hour | −2.9 % | [−5.8 %, −0.02 %] | better |

  Step 7 had *better* on tier 1, −5.4 % [−9.5, −1.4], counting every cut; that came from the negligible ones alone: the descriptive `safety_cuts` is still −5.4 % [−9.5, −1.4] and `negligible_cuts` −5.7 % [−10.0, −1.5].
- **original-reciprocal.json** (Reciprocal against Original): still **worse** on tier 1, 14.0 → 212.2 mover-ticks per run, +1410 % [+1339 %, +1486 %] (126 of 150 pairs worse); throughput −4.9 % [−5.3, −4.5], waiting also worse. Exit 1, as expected for a worse candidate.
- **comparison-smoke.json:** copy *equivalent*, half speed *worse* on tier 2; tier 1 is now zero in every run (Original's only cuts there, four in two seeds, are negligible) and *equivalent*.
- Dev preset: `ctest --preset dev -R '^kinetra_(i4sim|bench|(dotio|demo)_bench_adapter:|(dotio|demo)_bench_smoke$)'`: 336 tests passed (327 unit, 9 soak), among them `kinetra_bench_end_to_end` and the updated `kinetra_bench` case that the standard recording now leaves no column uncompared. `check_test_input.py`, `check_math.py --base origin/main`: clean.
- `python3 external/Kinetra/tools/check_docs.py`, `check_copies.py --base origin/main`, `clang-format --dry-run --Werror` on the changed C++: clean.
- **After merging main** (#378, step 11's metamorphic tests, merged cleanly as 407cc6d): the safety net against the new recording, Dotio's and Demo's standard experiments each again `Every run equals the recording`; `ctest --preset dev -R '^kinetra_(i4sim|bench|(dotio|demo)_bench_adapter:|(dotio|demo)_bench_smoke$|(dotio|demo)_metamorphic)'`: 362 of 362 passed.
- CI on f521431 (before the merge): checks, linux, windows UCRT64, windows CLANG64 and changes green; on 407cc6d (after the merge) the same five green.

## Review notes

- `judge()` and the statistics are untouched; only i4sim's metric changes, so another lab's comparison and the verdict rule are unaffected.
- `steering_contacts` keeps its name; its meaning changed, so an output written by an older `kinetra_bench` still compares (it reads the columns), and gives the new tier 1.
- With this tier 1, departure-check is now decided on waiting by an interval whose upper end is −0.02 %, well inside tier 3's 5 % margin: by the settled rule a tier is *better* whenever its interval lies wholly below zero, margin or not. Reported, not changed (the rule is the user's; DEPARTURE CHECK itself is #374).
- The design page's D6 (wiki history) is not edited; the departure is recorded in `tools/bench/README.md` and i4sim's tests README.

https://claude.ai/code/session_01PNJvEnhacznLsBfDPeGdcN

---
_Generated by [Claude Code](https://claude.ai/code)_
