# feat(i4sim): Improved's bounded escape behind a switch (#244)

*Pull request [SMB-M87/Kinetra-Lab#427](https://github.com/SMB-M87/Kinetra-Lab/pull/427), merged 2026-12-04 from `feat/bounded-escape`.*

Part of *Optimization 2: the numerical foundation* (#244): Improved's convergence (decision 4). This is the i4sim side of SMB-M87/Kinetra#188 and SMB-M87/Kinetra#189. It moves Kinetra to `7275310`, which holds both. The switch is off by default, so every recording stays as it is.

**In short:** the bounded escape ends Improved's chatter and cuts SAFETY STOP's ticks by about 90 % at the default step. It does **not** yet make Improved converge, though, and movers wait longer with it. Leave the switch off; what is still needed is under *What remains*.

## What and why

**The cause.** At the default step, Improved waits about four times as long as at 1600 steps per second. Kinetra's plain escape in `steer()` switches on and off at the edge of its look ahead. At 200 steps per second, one step's velocity change (120 mm/s) is larger than a slow approach (30 to 60 mm/s), so the mover overshoots that edge and turns back every few steps.

**The switch.** `NumericsSettings::bounded_escape` (`boundedEscape` in a bench variant's `numerics`, off by default) gives Improved's `steer()` `kinetra::SteerAvoidance::bounded_escape`. ([mover_steering.cpp](labs/i4sim/src/simulation/mover_steering.cpp), [model.h](labs/i4sim/include/i4sim/simulation/model.h)) With it:
- no step carries the velocity across the edge of a look ahead;
- a mover inside a neighbor's clearance slides out (#189, case 1);
- two moving movers each take half of a correction (#189, case 2);
- a mover passes a neighbor in front of its goal at top speed.

Reciprocal's seek has no obstacles, so the switch does not affect it.

**Pointer.** `external/Kinetra` moves from `326e10a` to `7275310` (#188 and #189). With its defaults that change touches no run: the i4sim, Dotio and Demo standard experiments each end with *Every run equals the recording*.

**Tests:**
- `simulation_tests.cpp`: a 30 s factory run on `4320x2400` at 200 and 1600 steps per second differs with the switch and stays free of contacts. The fixture's head-on and crossing encounters are planned apart, so the escape never fires there and they cannot show it.
- `bench_adapter_tests.cpp`: the adapter reads `boundedEscape` and refuses a non-boolean.

**Docs:**
- i4sim's README: the open point on Improved's waiting, with these findings.
- Its test guide.
- The bench README's switch list.

Part of #244. Does not close it.

## Verification

### Convergence of Improved (`convergence.json` with the switch, 5 floors, 30 seeds, 600 s after 60 s of warm-up)

*Tier 1* below is the gate on SAFETY STOP cuts that are not negligible, plus contacts, in mover- and pair-seconds (`steering_contact_s`). It is judged one-sided, "not worse": it passes if the upper bound of the difference stays below max(0.05 mover-s per run, 10 % of the baseline).

`boundedEscape` alone, against 1600 steps per second (baseline tier 1 0.171 mover-s, products 936.8 per hour, waiting 21.48 s per goal-hour):

| Step | Tier 1 | Products per hour | Waiting per goal-hour | Verdict |
| --- | --- | --- | --- | --- |
| 200 | 0.591 (+246 %, [+153, +348]), fails | −0.5 %, equivalent | 19.18 (−10.7 %, [−30.9, +6.4]), inconclusive | worse |
| 400 | 0.145 (−15 %, [−85, +43]): upper bound +0.073, fails | −0.3 %, equivalent | 19.04 (−11.4 %, [−29.6, +3.1]), inconclusive | inconclusive |
| 800 | 0.264 (+55 %, [−78, +221]), fails | −0.5 %, equivalent | 22.22 (+3.4 %, [−26.5, +49.8]), inconclusive | inconclusive |

With `exactRelaxation`, `pairTimeOfImpact`, `flushExitAtTouch` and `recedingKeepsMove` as well (baseline tier 1 0.083, products 934.7, waiting 20.45):

| Step | Tier 1 | Products per hour | Waiting per goal-hour | Verdict |
| --- | --- | --- | --- | --- |
| 200 | 0.572 (+586 %), fails | worse ([−9.5 %, −0.4 %]) | 17.45, inconclusive | worse |
| 400 | 0.176 (+111 %, [+20, +202]), fails | inconclusive | 18.82, inconclusive | worse |
| 800 | 0.295 (+253 %), fails | equivalent | 23.98 (+17.2 %, [−5.4, +45.1]), inconclusive | worse |

For comparison, the plain escape on `main` waits about 5.5 s per goal-hour at 1600 steps per second and about four times that at 200. The bounded escape closes the gap in waiting mostly by waiting longer at the fine step.

### Switch on against off (seeds 11–40, five floors, 250 s, 150 pairs each)

| Variant | Tier 1 (ticks) | Products per hour | Waiting | Verdict |
| --- | --- | --- | --- | --- |
| improved | 324.5 → 32.5 (−90 %, [−113, −70]), better | +0.3 %, equivalent | 11.2 → 17.95 (+60 %, [+29, +91]), **worse** | better (decided by tier 1) |
| improved-passing | −92 %, better | +0.4 %, equivalent | +7.7 % [−25, +35], inconclusive | better |
| improved-no-stop | −55 % [−186, +63], inconclusive | −1.6 %, inconclusive | 9.9 → 21.0 (+113 %, [+70, +161]), **worse** | **worse** |
| reciprocal | bit for bit equal | equal | equal | equivalent |

No contact or invariant violation with SAFETY STOP on. Improved-no-stop has contacts in both arms, as without SAFETY STOP it always does.

### What remains (traced)

I traced every waiting window (0.1 s, net displacement at most 1 mm, more than 10 mm from the goal) of `4320x2400`, seed 1, with the switch on. Waiting totals 61.1 s at 1600 steps per second (4.6 s with the plain escape) and 94.8 s at 200 (76.4 s). In both cases more than three quarters of it is windows in which the escape is active and the mover stands. The longest ones share one cause: **`steer()` sees no walls.**
- **1600 steps per second, t ≈ 539–550 s.** Mover 18 stands for 11 s exactly at the clearance (2.000 mm) of parked mover 22.
  - Its top face is flush with a producer's block (border 31, y = 2160, from x = 3120), and it reaches past that block's corner.
  - Its only way past 22 is up, which the wall closes. The escape keeps choosing that side; i4sim's border constraint takes the move away.
- **200 steps per second, t ≈ 485–503 s.** Movers 11 and 3 meet head-on in the 240 mm between a block (border 3, y = 240) and the floor's edge.
  - The two are 155 and 113 mm tall, so they can never pass each other there.
  - Each escapes toward its own wall and stands, for 18 s.
- **The same pocket again.** Mover 28 waits about 6 s against mover 22 at the place of the first case, in an aisle where two 127 mm movers cannot pass.

The plain escape aims away from the obstacle at top speed and so backs one mover off; the bounded escape stands where it finds every side closed.

**Tried and dropped:** listing the borders as fixed boxes among `steer()`'s obstacles (a scratch build, not committed). At 1600 steps per second waiting rises to 733 s per goal-hour and throughput falls to 857 per hour: a mover running flush along a wall (0.001 mm) is then inside the wall's 2 mm clearance, and the escape fights it.

### Tests and checks

- **Switch off:** at this head, the standard experiments of i4sim, Dotio and Demo each end with *Every run equals the recording*.
- **Release suites:** `ctest` 749 of 749 passed. Among them `kinetra_i4sim_tests` 169 of 169, `kinetra_i4sim_pressure_tests` 26 of 26, `kinetra_i4sim_metamorphic_tests` 26 of 26, `kinetra_i4sim_bench_adapter_tests` 13 of 13 and `kinetra_i4sim_golden_tests` 13 of 13.
- **Linters:** `check_math.py --base origin/main`, `check_docs.py` and clang-format on the changed sources are clean.
- **CI:** see the checks.

## Review notes

- **The switch's state:** it stays off, and turning it on at step 11 would make waiting worse. It is here so that the Kinetra side can be measured as it improves.
- **What it needs in Kinetra:** the bounded escape must not stand where the plain escape would back off. Where every side it can take is closed, whether by a neighbor, by a wall the caller does not list, or by an aisle too narrow for both, it must back away from the obstacle. Walls should count as closed sides when choosing the side, without a clearance of their own. The aisle head-on, where two movers can never pass, needs one of the two to give way.
- **Measured at:** Lab `0a80048` and Kinetra `7275310`. The later commits change only tests and docs.

https://claude.ai/code/session_01PNJvEnT7xuhvgTnFUpqAL2

---
_Generated by [Claude Code](https://claude.ai/code)_
