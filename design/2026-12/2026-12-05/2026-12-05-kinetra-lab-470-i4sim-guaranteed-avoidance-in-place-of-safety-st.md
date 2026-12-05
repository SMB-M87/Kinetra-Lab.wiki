# i4sim: guaranteed avoidance in place of SAFETY STOP (#245, step 6)

*Pull request [SMB-M87/Kinetra-Lab#470](https://github.com/SMB-M87/Kinetra-Lab/pull/470), merged 2026-12-05 from `feat/i4sim-guaranteed-avoidance`.*

Part of #245, the i4sim half of step 6 ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-geometry-guarantee#plan-in-pull-requests), D1 A, D2 A, D6). The last of three stacked pull requests; #464 and #465 are merged, so this one goes against `main`.

## What and why

Behind `"geometry": {"guaranteedAvoidance": true}`, off by default (`GeometrySettings::guaranteed_avoidance`), Reciprocal keeps movers apart by construction with Kinetra's `AvoidanceGuarantee::hard`. SAFETY STOP is off under it whatever its setting says (`safety_stop_on()`, D6): a contact is counted in tier 1, not cut.

- **Who cooperates.** Moving movers cooperate and brake together (D1 A). Parked, held, junction- and corridor-waiting movers and a right-of-way holder are fixed, as they already are for the ORCA planes.
- **Borders** are fixed `hard_only` boxes: the segment itself, the border gap thick. A mover keeps the clearance (2 mm) from a border, as from a neighbor.
- **Preferred velocity.** The border step and the stop lines shape the velocity the avoidance prefers. The hard constraints bound the result, which no border step changes afterwards.
- **Neighbor and border query** reach as far as `guarantee_bounds()` (D2 A, swept-bounds neighbors).
- **Arrival snap.** It checks the current neighbors under the guarantee, as it does with SAFETY STOP on.
- **New column** `unguarded_solves`: mover-ticks with a pair that started outside the guarantee. Its metric is `unguarded_solve_mover_s`.
- **`guarantee.json`'s candidates** now run with the guarantee at 200, 400 and 800 steps per second, within 1 %. **`guarantee-1600.json`** holds 1600 on 60 seeds within 2 % (below). `bench_tests` checks both files' gates, seeds and variants.
- A refactor commit shares Reciprocal's avoidance settings and the cooperation rule, and moves the border gap to `simulation_constants.h`.
- `end_to_end.cmake` reads the new column.
- **Docs:** i4sim's README (steering profiles, invariants) and the tests README (geometry object, column, guarantee check).

## Measurement

`guarantee.json` with 1600 still in it: 750 runs, five floors × 30 seeds × 600 s after 60 s, one build at Kinetra `d03eb7d`. The baseline is Reciprocal with SAFETY STOP at 200 steps per second: tier 1 0.0069 mover-s per run, 893.4 products per hour, waiting 94.9 s per goal-hour.

| Step | Tier 1 `at_most 0` | Products per hour (`not_worse` 1 %) | Waiting per goal-hour | Ticks per second | Unguarded, mover-s per run |
| --- | --- | --- | --- | --- | --- |
| 200 | 0 in every run, passes | +1.2 % [+0.3, +1.9], not worse | +67.0 % [+43.7, +98.9] | −20.0 % | 0.044 |
| 400 | passes | +1.2 % [+0.2, +2.1], not worse | +66.7 % [+41.6, +102.1] | −11.1 % | 0.065 |
| 800 | passes | +1.3 % [+0.6, +2.0], not worse | +48.5 % [+33.9, +62.7] | −11.9 % | 0.049 |
| 1600 | passes | −0.2 % [−3.2, +1.6], **inconclusive** within 1 % | +87.6 % [+55.5, +136.3] | −10.7 % | 0.028 |
| 1600, 60 seeds | 0 in all 300 runs, passes | −0.1 % [−1.9, +1.2] of 892.8, **not worse within 2 %** | +97.4 % [+71.0, +131.3] | | |

- Reported, not gated: tier 3, waiting, +49 to +88 % per goal-hour; the cost in ticks per second, −11 to −20 %.
- No run has a contact, a cut or an invariant violation.
- **1600 within 2 %, decided on 2026-12-05 (safety first, as for Demo).**
  - At 1600 about 1 % of throughput is lost, on `8640x4800` alone: −1.2 % [−3.0, +0.6] on 30 seeds and −1.3 % [−2.7, 0.0] on 60 (2,028 against 2,002 products per hour, 35 of 60 seeds lose). Waiting there rises +229 % [+201, +257].
  - Every other floor gains, and `8640x4800` stays within ±1 % at 200, 400 and 800.
  - Sixty seeds left 1 % *inconclusive*. With no contact and a limited loss, the guarantee wins, and waiting is reported.
  - Gates hold for a whole experiment, so 1600 has its own file, `guarantee-1600.json` (60 seeds, 2 %, budget 3,900 s; measured 3,396 s). `guarantee.json` keeps 1 % and 2,400 s (about 1,700 s without 1600).
  - Both files exit 0.
- Against the previous step in the same build (#464's measurement), Reciprocal without SAFETY STOP and without the guarantee touched at 200 in 10 of 150 runs and lost 1.0 % [−1.8, −0.3] throughput at 800.

**Finding, fixed in this PR.** The first version kept a mover within SAFETY STOP's 0.001 mm border gap: each border was a box moved beyond it by the clearance less the gap and shortened at its ends.

- On the full check it touched borders in 37 to 52 of 150 runs per step, up to 241 pair-seconds in one run.
- Every contact traced to the corner of a block: a mover's corner came at it diagonally, past the shortened ends.
- Within a clearance above the gap, no fixed shape keeps a mover off such a corner while it lets the mover slide along both sides within the gap.
- A corner circle placed only for movers centered beyond the end still let pairs start inside it, and one run touched.
- So a border is now kept the clearance from: no contact in all 600 runs.

## For #246

The waiting under the guarantee in dense traffic on the largest floor is a measure for the baseline of O4 step 3 (planning and assignment).

| Step | Waiting on `8640x4800` | Pooled over the five floors |
| --- | --- | --- |
| 1600, 60 seeds | +229 % [+201, +257] against 71.5 s per goal-hour; 59 of 60 seeds wait longer | +97 % |
| 200–800, 30 seeds | | +49 to +67 % |

The hard constraints brake pairs that the ORCA planes alone let close, and on the largest floor, the densest traffic, that costs the most.

## Verification

- `ctest -R '^kinetra_(i4sim|bench)' -LE 'soak|slow'`: 340/340 on the merged head, Kinetra `67ad575`; `kinetra_bench` again 35/35 after the split. The pressure suite gains a case: the five pressure scenarios at 200 and 800 steps per second under the guarantee, without SAFETY STOP, have no contact.
- `kinetra_bench run labs/i4sim/experiments/standard.json --events --recorded …`: every run equals the recording. Only the five new columns are not compared.
- `tools/tidy/tidy_changed.py --base origin/main`: 18 runs clean. `tools/math_check/check_math.py`: nothing new. `check_docs.py`: every link resolves.
- Kinetra `d03eb7d..67ad575`, which `main` brought in, adds the distance field, slot tracking and alpha-beta search; avoidance is unchanged, so the measurement at `d03eb7d` stands.

## Review notes

- **Waiting rises by half to nine tenths at every step.** The hard constraints brake pairs that the ORCA planes alone would let close; this is tier 3, reported. The simulation runs 11 to 20 % fewer ticks per second.
- **Movers keep 2 mm from borders under the guarantee, not 0.001 mm.** On `test-environment` the parking places lie 5 mm from their borders; throughput holds or gains on four of five floors.
- **Stop lines are soft under the guarantee.** They shape the preferred velocity only.
- **`unguarded_solves` is small but nonzero**, 0.03–0.07 mover-seconds per run, and none of these pairs touched.

https://claude.ai/code/session_01PNJvEkzBwMRRBjnHDSGaLK

---
_Generated by [Claude Code](https://claude.ai/code)_
