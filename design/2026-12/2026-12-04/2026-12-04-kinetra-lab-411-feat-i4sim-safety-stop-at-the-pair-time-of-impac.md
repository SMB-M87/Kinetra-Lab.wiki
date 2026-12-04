# feat(i4sim): SAFETY STOP at the pair time of impact (#244, step 8)

*Pull request [SMB-M87/Kinetra-Lab#411](https://github.com/SMB-M87/Kinetra-Lab/pull/411), merged 2026-12-04 from `feat/pair-time-of-impact`.*

Step 8 of *Optimization 2: the numerical foundation* (#244), the Lab half of D6. It follows the accepted [design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#plan-in-pull-requests). i4sim's SAFETY STOP cuts every pair of movers at the time of impact of its relative move, through Kinetra's `box_pair_time_of_impact` (SMB-M87/Kinetra#184, merged; `main` already records it at `4858d9b`, #409). The new behavior sits behind `NumericsSettings::pair_time_of_impact`, which is off by default. With it off, every recording and golden is unchanged.

> **Acceptance of #244 not met; two findings for the user.**
> 1. **Reciprocal.** S1+S3 (`exactRelaxation` and `pairTimeOfImpact`) makes the default step *equivalent* to 1600 on throughput and on waiting (−2.6 % [−17.5, +12.1]). Only tier 1 still fails: 0.007 cut mover-seconds per run, where 1600 has none, and the gate has no margin. The user still decides that margin. With both switches, 400 and 800 are decided *worse* on waiting (+43.5 %, +49.3 %) against a 1600 baseline that waits less than with S3 alone.
> 2. **Improved's waiting gap is not numerical in Lab.** It is the on/off avoidance of Kinetra's `steer()` chattering at the default step, and it accounts for the whole gap. Fixing it needs a Kinetra change ([below](#improveds-waiting-gap-the-cause)).

## Problem

Today SAFETY STOP cuts mover after mover: each against its neighbors where they stand when its turn comes, those earlier in the fleet already moved (S3 of the design). A pair is judged on one mover's sweep against the other's endpoint. That depends on mover order and errs by up to one step's travel. At the default step, 2 mm of travel is the whole clearance. The step-2 prototype (#397, `proto/numerics-diagnosis` at `4040730`) closed 99.8 % of Reciprocal's cut gap. But it cut a pair's whole move, which stopped a mover sliding along a face. That locked Improved (40,142 SAFETY STOP mover-seconds against 1,189), and one run overlapped (`improved-s3`, 1600, `8640x4800`, seed 25).

Goals: the cut at the shared time of impact, order-free, keeping the slide, behind a switch; the measurements the coordinator asked for; the cause of Improved's waiting gap. Non-goals: turning the switch on (step 11); Demo (step 10).

## Decisions

The design's D6 stands as settled with the user: both movers are cut to the shared time of impact, borders stay fixed boxes, the rounds run until nothing changes, and a mover still changing after the last round gets no move. Implementation choices made here:

| Decision | Choice | Why |
| --- | --- | --- |
| Order of a tick with the switch | `MoveMovers` runs the mover steps in phases across the fleet: every mover up to `Accelerate`, then `SafetyStop::plan()` over every move at once, then every cut and `Advance`, then every `TrackProgress` and `Arrive` | The plan needs every wanted move. `Arrive`'s snap checks its neighbors where they ended the tick, so a snap cannot reach into a neighbor's planned move. With SAFETY STOP off, the old order stays, so `improved-no-stop` is bit for bit unchanged |
| Combining a mover's pairs | Per axis the smallest share, in rounds that each read only the last round's moves (the Kinetra worker's advice 1) | Order-free. The pair cut is a fixed point, so a round without change leaves every pair clear |
| The corner rule | Kept: where the combined cut shortens a mover, it takes the farthest of that and its move along each axis alone, each cut so | Without the rule, Original's border stops rose from 15 to 105 ticks on `4320x2400` seed 11 (on: 0). A mover flush against a wall that steers −0.0005 mm into it was cut on y at the corner of the next border, because of an x component the wall already zeroed, and it then stood. The old cut avoided this through the same rule |
| Pairs from both sides | Each stepping mover cuts against its neighbors and against every stepping mover that lists it | A round ends with every pair checked from both sides, also where neighbor lists differ, so the fixed point proves every pair clear |
| Rounds | At most 16 (`most_pair_rounds`). After that, still-changing movers stand, together with every mover that would then be cut | A cut travels one pair per round, so a queue of n movers needs about n rounds. Standing is always clear from a clear start. In the measured runs nearly every tick needed one round (53,610 rounds in 50,000 ticks on `4320x2400`, never the cap) |
| The fleeing leader (Kinetra worker's advice 2) | Kept as D6 says: a follower faster than its leader cuts both to the shared time of impact | Measured below: Improved's throughput is unchanged (−0.1 % [−0.5, +0.3]). About a third of the pair cuts under Improved shorten a mover that moves away from its blocker |

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| Time of impact exact and order-free | `simulation_tests.cpp`: two movers head-on, crossing, oblique and corner to corner, at 200 and 1600 steps per second. With the switch they stop together (both start a stop in the same tick) at 0.049–0.051 mm, and the same scene with the movers listed in reverse moves bit for bit alike. Without it the paths differ by order | Targeted |
| Rounds read only the last round | A column of five movers 1 mm apart, each 1.5 mm per step faster than the one ahead, on a `MotionBench`: forward and reversed bit for bit, every gap ≥ 0.049 mm. **It fails (9 assertions) on the bug this review found** (below) | Targeted |
| Pressure suite within its tolerances | Every scenario's step case with the switch, under Improved and Reciprocal, and with S1+S3 | Targeted |
| Reverse-order relation as before or better | `metamorphic_tests.cpp`: every pressure scenario in reverse order with the switch | Targeted |
| Power-of-two scaling | Every pressure scenario under every profile, and `3840x2400` with every policy, with the switch and with it plus relative guards, bit for bit scaled | Targeted |
| The switch is read | `bench_adapter_tests.cpp`: `pairTimeOfImpact` alone and with `exactRelaxation`; a non-boolean is refused | Targeted |
| Off changes nothing | The standard experiments of i4sim, Dotio and Demo against their recordings | Release, by hand |

## What and why

- **`NumericsSettings::pair_time_of_impact`** (`{"numerics": {"pairTimeOfImpact": true}}`).
- **`SafetyStop::plan()`** ([safety_stop.cpp](labs/i4sim/src/simulation/safety_stop.cpp)): the rounds described above, with `box_pair_time_of_impact` on its offset overload (flush scaled, as before) or its centers overload under `relativeGuards`. `run()` applies the planned cut and counts and logs as before. The blocker of an event is the obstacle that last shortened the move.
- **`MoveMovers`** ([motion_step.cpp](labs/i4sim/src/simulation/motion_step.cpp)): the phases, through a small `run_steps<First, Last>`. The steps of the tick's movers are kept in a buffer that a copy of the simulation does not take, because a `MoverStep` refers to its tick.
- **Tests** as in the plan. **Docs:** i4sim's README (the phased tick, SAFETY STOP at the pair time of impact, and Improved's chatter as an open point), its test guide (coverage, pressure, metamorphic, the convergence results and the diagnosis), and the bench README.

Part of #244 (step 8). Does not close it.

## Verification

All runs on GCC 13.3, four threads. Experiments use the `release` preset at this branch's code (Lab `f0b3cf0` + docs, Kinetra `4858d9b`).

### Switch off: recordings unchanged

`kinetra_bench run labs/<lab>/experiments/standard.json --events --recorded labs/<lab>/experiments/standard.recording.csv` for i4sim, Dotio and Demo: each ends with *Every run equals the recording*. No golden or pressure line changed.

### The prototype's overlap run is clean

`8640x4800`, seed 25, 1600 steps per second, 600 s:

| Variant | Contacts | Invariant violations | SAFETY STOP mover-s | Products per hour | Stuck |
| --- | --- | --- | --- | --- | --- |
| off | 0 | 0 | 10.7 | 1920 | 0 |
| S3 | 0 | 0 | 21.3 | 1920 | 0 |
| S1+S3 | 0 | 0 | 5.7 | 1944 | 0 |

The prototype overlapped here from tick 329,587 and locked Improved; this version does neither. An earlier 1,800 s run of the same seed with S3 alone also ended with 0 contacts and 0 violations.

### Switch on against off, standard variants

Seeds 11–40, five standard floors, 250 s, 150 pairs each. No run has a contact or an invariant violation.

| Variant | Tier 1 (cuts, contacts) | Tier 2 (products/h) | Tier 3 (waiting) | Verdict |
| --- | --- | --- | --- | --- |
| improved | +32.7 % [−26.6, +109.7] | −0.1 % [−0.5, +0.3], equivalent | −2.8 % [−16.8, +10.9] | inconclusive |
| original | +24.6 % [−37.8, +105.7] | −0.1 %, equivalent | −0.7 % | inconclusive |
| rvo | +31.3 % [+27.1, +35.6], worse | −0.6 % [−3.0, +1.7] | +5.8 % [+3.8, +7.9], worse | **worse** |
| reciprocal | −99.5 %, better | −0.2 %, equivalent | −0.1 % | **better** |
| reciprocal-traffic | −99.9 %, better | −0.2 %, equivalent | +0.3 % | **better** |
| reciprocal-relief | −99.4 %, better | −0.2 %, equivalent | +1.4 % | **better** |
| improved-passing | +15.6 % | 0.0 %, equivalent | +1.3 % | inconclusive |
| improved-no-stop | 0 | 0 | 0 | equivalent, bit for bit |

The RVO experiment leans on SAFETY STOP (about 20,000 cut mover-ticks per run). With both movers of a pair cut, tier 1 counts more; the design named that risk under D6.

### Convergence, S3 and S1+S3

`convergence-reciprocal.json` and `convergence.json` with the switches on every variant. Five floors, 30 seeds, 600 s after 60 s, D1's gates, each step against 1600 with the same switches. The raw tier-1 figures are given for the user's decision on its margin.

| Profile, switches, step | Cuts, mover-s per run (gate, no margin) | Products/h (1 %) | Waiting (20 %) | Verdict |
| --- | --- | --- | --- | --- |
| Reciprocal, S3, 200 | 0.003 against 0 [0.001, 0.005], worse | +0.6 % [−0.3, +1.4] | −48.1 % [−69.0, −29.7], better | **worse** |
| Reciprocal, S3, 400 | 0 against 0 | −0.1 % [−1.0, +0.7] | +9.7 % [−13.5, +33.3] | inconclusive |
| Reciprocal, S3, 800 | 0 against 0 | +0.4 % [−0.3, +1.1] | −1.0 % [−21.5, +22.3] | inconclusive |
| Reciprocal, S1+S3, 200 | 0.007 against 0 [0.005, 0.010], worse | 0.0 % [−0.7, +0.7], equivalent | −2.6 % [−17.5, +12.1], equivalent | **worse** (tier 1 alone) |
| Reciprocal, S1+S3, 400 | +0 [0, 0], inconclusive (a cut in a few runs) | −0.7 % [−1.6, +0.1] | +43.5 % [+16.7, +74.8], worse | **worse** |
| Reciprocal, S1+S3, 800 | 0 against 0 | −1.2 % [−3.0, +0.1] | +49.3 % [+16.0, +98.7], worse | **worse** |
| Improved, S3, 200 | 8.45 against 9.04, −6.6 % [−198, +92] | −0.7 % [−1.2, −0.3], worse | +217 % [+87, +407], worse | **worse** |
| Improved, S3, 400 | 6.59, −27.1 % | −1.0 % [−2.4, −0.2], worse | +183 % [−81, +657] | **worse** |
| Improved, S3, 800 | 4.07, −55.0 % | +0.1 % | −46.8 % [−112.8, −1.5] | inconclusive |
| Improved, S1+S3, 200 | 5.47 against 13.57, −59.7 % [−181, +9] | −2.0 % [−5.0, −0.7], worse | +150 % [+85, +201], worse | **worse** |
| Improved, S1+S3, 400 | 5.59, −58.8 % | +0.3 % | −37.4 % | inconclusive |
| Improved, S1+S3, 800 | 2.79, −79.4 % [−210, −8], better | 0.0 % | −49.7 % | **better** |

Against `main` (#397) and step 7 (#407):
- **Reciprocal at 200, cuts.** 1.06 mover-seconds per run on `main`, 0.076 with S1, 0.003 with S3 (99.7 % of the gap closed; prototype 99.8 %), 0.007 with S1+S3 (99.3 %; prototype 99 %).
- **Reciprocal at 200, waiting.** −49.1 % on `main`, −48.1 % with S3, −2.6 % with S1+S3 (prototype −4.5 %).
- **Reciprocal's 1600 baseline** waits 99.7 per goal-hour with S1+S3 against 123.1 with S3 alone. That is why 400 and 800 are decided *worse* with both switches (143.1 and 148.9). Whether the cause is the baseline or the finer steps is open.
- **Wall times:** 1,333, 1,355, 809 and 819 s.

### Improved's waiting gap: the cause

**Method.** A scratch program, not committed, classified each waiting window by what the mover's steering did in it. The window is the harness's: 0.1 s, net displacement at most 1 mm, more than 10 mm from the goal, the same goal throughout. A window counts as *chatter* when `steer()`'s avoidance (`SteeringForces::predictive`) switched on and off at least four times in it. Diagnostics were on, which changes no run: the same 60.8 waiting seconds on a checked run. Data: Improved on `main`, five standard floors, seeds 1–10, 600 s after 60 s.

| Steps per second | Waiting, mover-s | Of it in chatter | Products |
| --- | --- | --- | --- |
| 200 | 1,364 | 827 | 7,132 |
| 1600 | 603 | 46 | 7,159 |

**Chatter accounts for the whole gap:** 781 mover-seconds of chatter against a 761-second gap.

**The mechanism**, from a traced episode on `4320x2400`, seed 1, t = 89.2 s: mover 15 is 11 mm from its goal, and mover 28 comes head-on 9 mm away.
- `steer()` switches its avoidance on when a ray along the mover's velocity meets the neighbor's box widened by the 2 mm clearance. It then targets an escape velocity at top speed (400 mm/s).
- The acceleration limit (24,000 mm/s²) moves the velocity 120 mm/s in a default step. That is more than the 30–60 mm/s of the approach.
- The velocity therefore overshoots the ray's edge, the avoidance switches off, seek turns the mover back, and the cycle repeats every three steps. The acceleration alternates between +24,000 and −24,000 mm/s², and the speed between +54 and −69 mm/s.
- The mover never gets below the 10 mm/s it needs to snap onto its goal, and the neighbor chatters alike.
- At 1600 steps per second the change is 15 mm/s per step, and the mover slides along the edge.

**Why S1 and S3 do not touch it.** The limit binds, not the time constant, so S1 cannot help, and S3 is not involved. On `4320x2400`, seeds 1–3, chatter is 194 of 237 waiting mover-seconds on `main`, 158 of 216 with S1, 81 of 128 with S3 and 118 of 161 with S1+S3.

**Throughput.** The −2.1 % has the same source plus slower final approaches: within 10 mm of the goal, Improved spends 5–10 % longer at 200 than at 1600 on `3840x2400` and `4320x2400`, seeds 1–3. Of that, 4–28 mover-seconds per run fall under chatter, against 1–6 at 1600.

**What it needs: a change to `steer()` in Kinetra**, behind a Kinetra setting off by default, and a Lab switch in `NumericsSettings`. The avoidance's output must be continuous across the hit/miss edge of its ray test, so that one step's velocity change cannot overshoot the edge. Two ways:
- **(a)** Project the seek velocity out of the neighbor's velocity obstacle onto its edge, instead of targeting a fixed escape velocity at top speed.
- **(b)** Limit the avoidance's velocity change in a step to the change that just clears the widened box.

Either turns the chatter into the sliding at the edge that 1600 already shows, at every step. A relaxation in seconds would not do: the gap to a top-speed escape velocity is so large that the acceleration limit binds for any time constant short enough to avoid at all. This is outside step 8's scope, and Lab cannot change Kinetra; it goes to the coordinator, with this diagnosis, as the input for a Kinetra step.

### Pressure suite: raw figures

The scenarios' moves never reach the safety gap, so SAFETY STOP never cuts there. With the switch, every closest approach and arrival equals the run without it. Spread over 200–1600 steps per second:

| Scenario | Improved: arrival spread, closest-approach spread | Reciprocal: arrival spread, closest-approach spread |
| --- | --- | --- |
| three oncoming | 0.010 s, 0.05 mm | 0.012 s, 0.03 mm |
| lane intrusion | 0.016 s, 0.05 mm | 0.016 s, 0.10 mm |
| lane stop | 0.152 s, 0.15 mm (tolerance 0.5 s) | 0.295 s, 0.88 mm (tolerance 0.5 s) |
| simultaneous | 0.007 s, 0.05 mm | 0.012 s, 0.03 mm |
| narrow aisle | 0.016 s, 0.03 mm | 0.009 s, 0.05 mm |

With S1+S3 the figures equal those with S1 alone (#407). Reciprocal's closest approach stays the `should_fail` finding of step 7.

### Tests and checks

- **Dev build and tests.** `cmake --build --preset dev` of every target `tools/verify/verify_impact.py` lists for i4sim and bench: no warnings. `ctest --preset dev -LE soak -R '^kinetra_(i4sim|bench)'`: **352 of 352 passed**.
- **The new release-built cases** (pressure, metamorphic, adapter, simulation) pass. The pressure suite's only failures are the existing `should_fail` finding.
- **Linters.** `check_math.py --base origin/main`, `check_docs.py`, and clang-format on the changed sources: clean.
- **Merged `origin/main`**, which recorded the same Kinetra pointer (#409); no code changed with it.
- **CI:** see the checks.

## Review notes

- **Found in review and fixed before measuring.** `PairCuts` held a span on `planned_`'s storage, and `plan()` swaps `planned_` with the round's buffer. From the second round on, a round read moves it was writing, so the result depended on mover order. The column test catches it (9 assertions fail with the span restored). Every measurement above ran after the fix, and the earlier runs were discarded.
- **Also fixed during measurement:** the corner rule (Decisions). Without it, combining per axis stopped movers that slide along a wall at the corner of the next border.
- Running the steps in phases changes two orders with the switch on: a mover that follows its route in its own step replans around the fleet as it stood at the start of the tick, and arrivals check their neighbors after every mover moved. Both read no mover order any more.
- **Not changed:** `ContactResolver` stays after the move. Borders keep their 0.001 mm gap. The flush is the same guard as before, or derived by Kinetra under `relativeGuards`.
- **Open for the user:** tier 1's margin (Reciprocal S1+S3 fails on 0.007 mover-seconds per run); Reciprocal S1+S3 at 400 and 800 against its lower 1600 baseline; and the Kinetra change for Improved's chatter (above).

https://claude.ai/code/session_01PNJvEnT7xuhvgTnFUpqAL2

---
_Generated by [Claude Code](https://claude.ai/code)_
