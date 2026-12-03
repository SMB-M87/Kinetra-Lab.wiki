# feat(bench): i4sim's new metrics and invariants per tick (#243, step 7)

*Pull request [SMB-M87/Kinetra-Lab#375](https://github.com/SMB-M87/Kinetra-Lab/pull/375), merged 2026-12-03 from `feat/i4sim-bench-metrics`.*

Step 7 of the [optimization test foundation](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#plan-in-pull-requests) (#243): i4sim's new metrics and its invariants per tick in `kinetra_bench`. The plan and its decisions (D1–D15) are in the design; this pull request carries out D5 (warm-up), D6 (every cut), D7 (waiting window) and D8 (beside the old measure), and the design's invariants for i4sim. Its own commit also holds the verdict rule settled with the user on 2026-12-03, and the docs record two more of the user's decisions from that day.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Verdict rule (settled with the user, 2026-12-03) | A tier is *worse* only when its whole interval lies above zero and past the margin. An interval that straddles zero is *inconclusive* on that tier and passes to the next, which decides. This holds for every tier. A candidate's verdict is its first *better* or *worse* tier; with none, it is *inconclusive* if a tier is, otherwise *equivalent* | Two variants whose cuts differ by chance were each *worse* than the other on tier 1, which has no margin |
| Step 6's acceptance (the user, 2026-12-03) | Met. The known worse variant is Reciprocal against Original, decided on tier 1 (cuts), with throughput also −4.8 % [−5.1, −4.4]. The example decided by throughput alone is Original at half its speed | Recorded in tools/bench's README |
| DEPARTURE CHECK (the user, 2026-12-03) | i4sim's README replaces "about 40 %" (2026-11-27) with #371's measurement and links #374; the check itself is unchanged | The README was out of date |
| How "every cut" is counted (mine, D6) | Cuts in mover-ticks; tier 1 is every cut plus pair-ticks in contact | A cut is made per tick; `safety_stops` (episodes) stays descriptive |

## What and why

- **Every SAFETY STOP cut.** `SafetyStop` counts every mover-tick in which it shortened a move, including those of at most `negligible_cut_mm_s` that `stops()` and `stop_ticks()` leave out. The negligible ones are also counted on their own, so `safety_cuts() - negligible_safety_cuts() == safety_stop_ticks()`. This is a counter only; the run is unchanged.
- **Waiting by displacement.** `FlowMetrics` observes Kinetra's `ProgressWindows` with T = 0.1 s and 1 mm (D7), and counts the mover-ticks with an active goal. The speed-based `waiting_ticks` stays beside it until #244 (D8).
- **Warm-up.** The experiment file takes `warmupSeconds`, from 0 to less than `seconds`; Dotio refuses one. `original-reciprocal.json` and `departure-check.json` get the design's 60 s of 600 (D5). The standard experiment keeps none.
- **New columns beside the old.** After `ticks`, i4sim's `runs.csv` adds:
  - `safety_cuts` and `negligible_cuts`;
  - `products_per_hour`, `waiting_mover_s` (by displacement) and `active_goal_mover_s`, all three measured after the warm-up;
  - `overlap_violations`, `motion_violations`, `conservation_violations` and `first_violation_tick`.
- **Invariants per tick** (`i4sim/testing/invariants.h`). Every run checks them against the settings the run was asked for, not those the simulation reports:
  - *overlap*: no contact while SAFETY STOP is on. With it off, contacts stay a metric.
  - *motion*: the state is finite, centers are on the floor, and a mover that touched nothing stays within the top speed and the acceleration limit. Rounding gets a tolerance of 1e-5. On the speed, the bound also allows the float spacing at the floor's far corner, for the carry a cut move takes along. A contact's impulse may exceed the limits for its tick.
  - *conservation*: open products are distinct, open plus completed equals the highest id opened, movers and their products name each other, and each queue holds open products assigned to its producer, each once.

  `kinetra_bench run` fails a violating run after writing every table. It prints `Invariant violated: variant/scenario/seed: …, first <invariant> at tick N: …` and `replay: kinetra_bench run … --seed N`, then exits with 2.
- **Objective.**
  - Tier 1, `steering_contacts`: every cut plus pair-ticks in contact.
  - Tier 2: `products_per_hour` after the warm-up.
  - Tier 3, `waiting_s_per_goal_h`: waiting by displacement per mover-hour with a goal.

  The margins are unchanged (D4).
- **Recording.** `standard.recording.csv` is **not** recorded anew. A recording, or an earlier `runs.csv`, now compares by column name in the columns it has: the key plus some of the lab's columns, in order. So the nine new columns are named as not compared, and every recorded column still compares. A recording with an unknown column, or without the key, is refused.

Part of #243 (step 7).

## Verification

- **i4sim safety net** (Release, 4 threads): `./build-release/kinetra_bench run labs/i4sim/experiments/standard.json --output DIR --events --recorded labs/i4sim/experiments/standard.recording.csv`
  - Exit 0. It prints `Not in the recording, so not compared: safety_cuts … first_violation_tick`, then `Every run equals the recording`.
  - Every invariant count is zero in all 400 runs, and `safety_cuts - negligible_cuts == safety_stop_ticks` holds in all 400.
  - Wall time 83.5 s, against 77.0 s on `main` (+8 %, from the invariants and the windows).
- **Dotio safety net:** `kinetra_bench run labs/dotio/experiments/standard.json --events --recorded …` → `Every run equals the recording`.
- **Seeded violation, a real mutation** (not committed): `if (!goals.motion.settings.safety_stop || goals.tick % 500 == 0) return;` in `SafetyStop::run`.
  - `kinetra_bench run standard.json --variant improved --variant reciprocal --scenario 3840x2400 --scenario 8640x4800` exits 2 and reports 8 runs of `improved/8640x4800`.
  - Example: `Invariant violated: improved/8640x4800/3: overlap 1, first overlap at tick 10000: …` with `replay: kinetra_bench run labs/i4sim/experiments/standard.json --variant improved --scenario 8640x4800 --seed 3`.
  - That replay alone also exits 2, with the same violation at tick 10000.
  - The mutation is reverted and the build redone.
- **In CTest:**
  - `kinetra_i4sim_bench_adapter:a move that skips SAFETY STOP is an overlap at the tick its movers first touch`. A run asked for SAFETY STOP, whose simulation leaves it out, is first flagged as an overlap at tick 23,402, the tick of its first contact event. The same run asked without SAFETY STOP has no violation.
  - `…motion above the limits the run was asked for…`
  - `kinetra_bench_end_to_end` runs `tools/bench/tests/violation.json`, two movers that start touching. It gets exit 2, the overlap at tick 1, the counts in `runs.csv`, and a replay command; the script runs that replay, which fails the same way.
- **The first run of the invariants found the speed bound wrong, not the simulation.** RVO exceeded the top speed by 1.1e-4: that is the carry a cut move takes along, which is under the float spacing at the position. `improved-no-stop` exceeded it by up to 4 % in ticks with a contact: that is the contact's impulse. The bound now allows the first and skips the second; both reasons are in `invariants.h`.
- **Verdict rule:**
  - `kinetra_bench:a tier is better below zero, worse above zero and past the margin…` checks, among others, that the departure-check example's cuts, [−3.4 %, +5.8 %] with no margin, are *inconclusive*, not *worse*.
  - `…a tier whose interval straddles zero passes to the next, which decides` checks that tier 3 decides *better*, and that with nothing else changed the candidate is *inconclusive* by tier 1.
  - The comparison smoke test still finds half the speed *worse* on tier 2. Its tier 1, four negligible cuts in two seeds of ten, straddles zero and passes to tier 2.
- **Step 6's experiments with the new tiers and warm-up** (Release, 4 threads):
  - `original-reciprocal.json`: Reciprocal *worse* on tier 1. Cuts are +192 % [+179, +204]; products after the warm-up −4.9 % [−5.3, −4.5]; waiting per goal-hour +177 %. Wall time 165 s of a budget of 300.
  - `departure-check.json`: Reciprocal without the check is *better* on tier 1. Cuts are −5.4 % [−9.5, −1.4], now that every cut counts. Products are equivalent, +0.1 % [−0.3, +0.4]; waiting is −2.9 % [−5.8, 0.0]. Stuck at the end: 13 movers against 7 over 150 runs. No invariant violation.
- **Dev build and tests:**
  - `cmake --build --preset dev` (all targets, `KINETRA_LAB_WARNINGS`): no warnings.
  - `ctest --preset dev -R '^kinetra_i4sim' -LE soak`: 287/287 passed; goldens and pressure lines unchanged.
  - `ctest --preset dev -R '^kinetra_(bench|i4sim_bench_adapter)'`: all passed.
  - `…dotio_bench_adapter:|dotio_bench_smoke$`: 9/9.
- **Static checks:**
  - `python3 tools/math_check/check_math.py --base origin/main`: nothing new.
  - `check_test_input.py`: clean.
  - `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
  - clang-format: clean on every changed file.
- **Merge of `main`** after step 9 (#373, Demo's adapter): conflicts only in tools/bench's README; Demo refuses `warmupSeconds` as Dotio does. Then `ctest --preset dev -R '^kinetra_(bench|i4sim_bench_adapter|dotio_bench_adapter:|dotio_bench_smoke$|demo_bench)'`: 56/56, and Demo's standard experiment against its recording (Release): `Every run equals the recording`.
- **Pending:** CI.

## Review notes

- **Tier 1 counts mostly flush cuts.** On the standard experiment, 69 % of Improved's cuts are negligible, 95 % of Reciprocal's and 99.5 % of Original's. D6 says to count them, so tier 1 does. With no margin, a variant with clearly fewer of them wins tier 1 whatever its throughput. Example: departure-check is now *better* on tier 1 by −5.4 %, where step 6's tier, which counted only cuts above `negligible_cut_mm_s`, straddled zero. Whether tier 1 should count only cuts above `negligible_cut_mm_s` is the user's decision.
- **Reading of the rule:** "past the margin" is read as the interval's high end, as before. So an interval wholly above zero that reaches past the margin is *worse*, and one wholly above zero but within the margin is *equivalent*.
- **The recording is not recorded anew.** It keeps its 16 columns and compares in them. Recording it anew, so that the new columns are pinned too, needs the user's approval.
- **`compare_with_main.sh` against `origin/main`** cannot pair this branch with `main` until it merges: `compare` needs both outputs under the same columns.
- **Not done:**
  - `--no-invariants`: every run checks them, at about a tenth of its time.
  - A seeded violation of conservation: no setting of a run can break it.
  - Determinism as a per-run invariant: the end-to-end test already compares runs across thread counts.
  - The inspector's wait rows by displacement (D8, later).
- **Stays out of `labs/demo`**, where step 9 is in progress. `run_command()` and the README's adapter table may conflict with it in a line or two.

https://claude.ai/code/session_01PNJvEmFD5JnrDccFzQrsmW

---
_Generated by [Claude Code](https://claude.ai/code)_
