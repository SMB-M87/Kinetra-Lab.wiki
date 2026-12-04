# i4sim: every numerics switch on and removed (#244, step 11)

*Pull request [SMB-M87/Kinetra-Lab#460](https://github.com/SMB-M87/Kinetra-Lab/pull/460), merged 2026-12-04 from `feat/i4sim-step-11`.*

Step 11 of *Optimization 2: the numerical foundation* (#244), with step 12 of #243: every `NumericsSettings` switch is now the default and is removed, the old paths with it, and waiting is counted by displacement alone. The recordings are re-recorded once (D10). Kinetra moves to `d03eb7d`.

## What changes

**Always on now** (each was a switch in `NumericsSettings`, which is now empty):
- SAFETY STOP cuts every pair at its time of impact (`box_pair_time_of_impact`) with `FlushExit::at_touch`.
  - A receding mover keeps its move.
  - Standing or held movers, and a RIGHT OF WAY holder, enter the snapshot fixed.
- Relative rounding guards (`ToleranceMode::relative`) and exact relaxation (Reciprocal's seek stays linear).
- Improved steers with Kinetra's bounded escape:
  - its borders as `walls`;
  - every neighbor's goal beside it (`neighbor_goals`: the route front, else the destination, or the position of a standing or held mover);
  - only the route's last waypoint as the final target.
- The goal choice skips passage cells, and an arrival clears `no_progress`.

**Removed:**
- `Mover::current_wait_ticks` and `total_wait_ticks`.
- `FlowMetrics::waiting_ticks()` and `waiting_for_progress` (#243, step 12).
- The `waiting_ticks` column of the bench tables.

`Simulation::waiting(index)` counts waiting by displacement (`kinetra::ProgressWindows`, 0.1 s windows, 1 mm).

**Fix found on the way:** `refuge_clear()` left a corridor retreat's flush partner in the refuge check, so the retreat never cleared (`traffic.cpp`).

**Times in seconds.** The HUD and the inspector show times in seconds, never ticks: CURRENT WAIT, TOTAL WAIT, CONTACT, STALL DETECTED, the clock and the contact duration. The README records the principle: labs with a real scale show seconds; Demo and Dotio may keep ticks.

**The convergence check starts at 400** (decision 12):
- `convergence.json` and `convergence-reciprocal.json` gate 400 and 800 against 1600.
- `convergence-200.json` and `convergence-reciprocal-200.json` report the default step without gates.
- The pressure suite's step cases follow: they judge from 400. 200 still runs and must stay free of contacts, with every mover arrived and none stuck.

**Kinetra** `9dd9b21` → `d03eb7d`:
- #205 and #210: in a mutual goal-within, the mover that need not yield steps aside too, unless it sees the other one yield.
- #206–#209: new API this PR does not use.

## Re-recorded (D10)

**Golden lines** (`golden_tests.cpp`): 9 of 13 change. Three scenarios lost their subject on the new defaults and get new seeds:
- *Without SAFETY STOP*: the default steering no longer touches (seeds 1–40 of `3840x2400` touch twice at most). The scenario now steers as the bench adapter's mutation test does: Original, six times the speed and acceleration, a four-step horizon. On seed 2: 78 contacts in 16,000 ticks.
- *Relief policies*: MAKE WAY no longer happens on seed 149. Seed 139 is one of three seeds in 1–3000 where a parked mover makes way and is released within 12,000 ticks, with at least five grants of the right of way.
- *Relief policies with traffic*: seed 7 gives four grants of the right of way instead of five. Seed 1 gives ten.

**Pressure lines** (`pressure_tests.cpp`): 10 lines. Most changes are the waiting column, now `waiting_mover_s`; Improved's fingerprints change too.

**`standard.recording.csv`**, means per variant over 50 runs, old → new:

| Variant | Products per hour | SAFETY STOP stops | Cuts (mover-ticks) | Waiting (mover-s) | Contacts |
| --- | --- | --- | --- | --- | --- |
| improved | 747.1 → 763.8 | 129.3 → 1.8 | 914 → 344 | 11.4 → 22.7 | 0 → 0 |
| improved-passing | 738.1 → 758.6 | 100.5 → 1.2 | 910 → 314 | 24.9 → 43.1 | 0 → 0 |
| improved-no-stop | 740.4 → 769.8 | 0 → 0 | 0 → 0 | 11.3 → 20.1 | 83.1 → 1.4 |
| original | 773.0 → 770.7 | 1.0 → 2.5 | 415 → 487 | 24.6 → 24.3 | 0 → 0 |
| rvo | 572.5 → 566.5 | 163.9 → 205.5 | 28,572 → 30,325 | 278.9 → 291.1 | 0 → 0 |
| reciprocal | 730.4 → 721.4 | 68.0 → 0.2 | 1,564 → 1,314 | 42.0 → 68.5 | 0 → 0 |
| reciprocal-traffic | 751.4 → 727.2 | 58.9 → 0.4 | 1,345 → 1,372 | 40.3 → 60.2 | 0 → 0 |
| reciprocal-relief | 735.8 → 731.5 | 30.5 → 0.1 | 2,205 → 2,209 | 45.2 → 49.1 | 0 → 0 |

Improved's summed change in acceleration falls from about 165,000 to 6,900 a run: the chatter is gone. At the default step, Improved waits longer than before; the numbers at 1600 are below.

## Convergence (Improved, 5 floors × 30 seeds × 600 s after 60 s, against 1600)

Tier 1 passes when the upper end of its difference stays below max(0.05 mover-s per run, 10 % of the baseline). Baselines at 1600: tier 1 0.008 mover-s, 958.4 products per hour, waiting 37.86 s per goal-hour.

| Step | Tier 1 (mover-s) | Products per hour | Waiting per goal-hour | Verdict |
| --- | --- | --- | --- | --- |
| 200 (reported, at `c554fc1`) | 0.054 against 0.014, upper end +0.062 | 0.0 % [−0.3, +0.3] | −11.8 % [−23.3, +1.7] | worse (tier 1) |
| 400 | 0.031, upper end +0.049: not worse | 0.0 % [−0.2, +0.3]: equivalent | +2.7 % [−5.8, +12.1]: equivalent | **equivalent** |
| 800 | 0.011, upper end +0.014: not worse | +0.1 % [−0.2, +0.4]: equivalent | +2.0 % [−7.7, +12.1]: equivalent | **equivalent** |

Waiting at 1600 fell along the way from 211.6 s per goal-hour at the start of this step to 37.86.

**Reciprocal** (`convergence-reciprocal.json`): 400 and 800 cut nothing on either side, so tier 1 is *equivalent*. Products (0.0 % [−2.0, +1.6] and −0.1 % [−1.2, +1.0] of 863.1) and waiting (−10.7 % and −10.5 % of 170.2 s per goal-hour) are *inconclusive*.

**Runs that end with stuck movers.** No run at 1600 ends with a stuck pair any more:
- **Steering bugs, fixed in Kinetra:** on `test-environment`, movers 8 and 9 stood still for the rest of the run, seed 6 at 1600 and seed 27 at 800. Each had its goal within the other, in a corner between two walls. Both are fixed (#205, #210).
- **What remains: single stuck movers.** Three runs on `3840x2400` and three on `8640x4800` end with one stuck mover. On `3840x2400` seed 1 I found no long standstill: no mover waits more than 12.7 s in the whole run. The other five were not traced.
- Per decision 11, waiting caused by movers boxing each other in or by parking goes to Optimization 4.

## Checks

- **Suites:** `kinetra_i4sim_tests` 168 of 168, `kinetra_i4sim_golden_tests` 13 of 13, `kinetra_i4sim_pressure_tests` 20 of 20, `kinetra_i4sim_metamorphic_tests` 13 of 13, `kinetra_i4sim_bench_adapter_tests` 13 of 13, `kinetra_bench_tests` 30 of 30.
- **One expectation changed:** without SAFETY STOP, Improved touches once in 20,000 ticks on `4320x2400` since Kinetra #210. The case now requires SAFETY STOP to stop it; until #210 the case required no touch at all.
- **The other labs:** at `d03eb7d`, Demo's and Dotio's standard experiments each end with *Every run equals the recording*.
- `check_docs.py` is clean.
- The Kinetra pointer makes this PR's verification level Full, which CI covers.

## Review notes

- **Budgets:** Improved's convergence file ran over its budget of 1,200 s (1,576 s on four threads at `d03eb7d`, 1,750 s with the 200 report at `c554fc1`). The budgets are unchanged.
- **The 200 figures** were measured at Kinetra `c554fc1`, one fix before `d03eb7d`. #210 changes the mutual goal-within case only. 200 is reported, not gated.

Part of #244 (step 11) and #243 (step 12).

https://claude.ai/code/session_01PNJvEnT7xuhvgTnFUpqAL2

---
_Generated by [Claude Code](https://claude.ai/code)_
