# fix(i4sim): Reciprocal's seek stays linear under the exact relaxation (#244)

*Pull request [SMB-M87/Kinetra-Lab#417](https://github.com/SMB-M87/Kinetra-Lab/pull/417), merged 2026-12-04 from `fix/reciprocal-seek-linear`.*

Part of *Optimization 2: the numerical foundation* (#244), the user's decision (6) of 2026-12-04: Reciprocal's passing distance under `exactRelaxation` must converge through a fix of its cause, not a wider tolerance. It also answers (3): S1+S3 waited longer at 400 and 800 than at 1600. That came from the same cause. Behind the existing switch `NumericsSettings::exact_relaxation`, which is off by default. With it off, every recording is unchanged.

## What and why

**Cause.** Step 7 (#407) relaxed two of Reciprocal's time constants exactly: seek's response time and the overlap escape's reaction time. Switching each off on its own shows the passing distance comes from seek alone. Closest approach of the three oncoming movers, at 200 / 400 / 800 / 1600 steps per second:

| Exact relaxation of | Three oncoming, mm | Narrow aisle, mm |
| --- | --- | --- |
| seek and overlap escape (step 7) | 143.09 / 140.33 / 139.06 / 138.47 | 168.13 / 164.51 / 162.92 / 162.17 |
| overlap escape only (this change) | 137.91 / 137.92 / 137.93 / 137.90 | 161.46 / 161.48 / 161.46 / 161.44 |
| seek only | 143.09 / 140.33 / 139.06 / 138.47 | 168.13 / 164.51 / 162.92 / 162.17 |

**Mechanism.**
- i4sim's Reciprocal uses seek only for its preferred velocity, `v + seek`, one step on. The avoidance replaces that velocity with one of its own every step.
- So the path depends on how fast seek pulls the velocity back toward the desired one, per second.
- Linear relaxation pulls by `dt / τ` of the gap per step: 1/τ per second at every step up to τ.
- Exact relaxation pulls by `1 − e^(−dt/τ)`: per second 37 % weaker than 1/τ at 200, 21 % at 400, 12 % at 800 and 6 % at 1600.
- The weaker pull lets the avoidance's sidestep persist longer: a wider pass, converging at first order. It also explains the waiting at 400 and 800.

**Fix.** Under the switch, Reciprocal's seek stays linear, and its overlap escape still relaxes exactly; Improved is unchanged. Exact relaxation is right where the relaxation integrates the velocity itself (Improved's seek, the overlap escape). It is not right for the input of a solver that replaces the velocity every step. ([mover_steering.cpp](labs/i4sim/src/simulation/mover_steering.cpp))

**Tests.**
- The pressure suite's `finding:` case (`should_fail`) is gone. Reciprocal's step cases, alone and with S1+S3, now check the closest approach at the ordinary 2 mm tolerance and pass.
- The case "the exact relaxation reaches…" checks Improved's run changes and Reciprocal's does not in the pressure scenarios. None of them reaches the overlap escape.
- A new case in `simulation_tests.cpp` shows the switch still changes Reciprocal on a factory (4320x2400, 20,000 ticks), where the overlap escape acts.

**Docs:** the `NumericsSettings` contract, and i4sim's test guide (pressure suite, convergence results).

Part of #244. Does not close it.

## Verification

### Convergence of Reciprocal

`convergence-reciprocal.json` with the switches on every variant. Five floors, 30 seeds, 600 s after 60 s, Kinetra `29b3359`. Tier 1 is also given against the user's new rule, *not worse*: the upper end of the interval within max(0.05 mover-seconds per run, 10 % of the baseline).

| Switches, step | Cuts, mover-s per run | Tier 1 *not worse* | Products per hour (1 %) | Waiting (20 %) | Before (exact seek, #407 / #411) |
| --- | --- | --- | --- | --- | --- |
| S1, 200 | 0.135 against 0 [0.126, 0.145] | no | −0.3 % [−0.9, +0.3], equivalent | −23.2 % [−42.2, −6.8], inconclusive | 0.076; −23.6 % |
| S1, 400 | 0 | yes | −0.4 % [−1.0, +0.1] | +1.3 % [−17.3, +20.0] | −8.0 % |
| S1, 800 | 0 | yes | +0.1 % [−0.6, +0.7], equivalent | −1.4 % [−19.7, +18.2], equivalent | +4.5 % |
| S1+S3, 200 | 0.007 against 0 [0.005, 0.010] | **yes** | −0.1 % [−0.6, +0.3], equivalent | −14.4 % [−31.9, +2.8], inconclusive | 0.007; −2.6 % |
| S1+S3, 400 | 0 | yes | −0.5 % [−1.1, +0.1] | +9.4 % [−7.6, +27.8], inconclusive | **+43.5 %, worse** |
| S1+S3, 800 | 0 | yes | −0.2 % [−0.8, +0.4], equivalent | +8.5 % [−5.8, +23.7], inconclusive | **+49.3 %, worse** |

- **(3) is resolved.** S1+S3 no longer waits longer at 400 and 800.
- **Tier 1** passes the new rule at every step with S1+S3. With S1 alone it fails at 200, because the cuts there need S3.
- **The cost:** with S1+S3, waiting at 200 is −14.4 % against 1600, *inconclusive* on 30 seeds, where with exact seek it was equivalent (−2.6 %). The interval is wide, as for every waiting gate on this heavy-tailed metric. 400 is just short of the throughput margin (lower end −1.1 %).
- **Not yet met:** #244's acceptance for Reciprocal needs every gate *equivalent*; waiting at all three steps and throughput at 400 are not yet equivalent on this sample.

Wall times: 1,465 and 1,663 s on four threads.

### Tests and checks

- **Switch off:** `kinetra_bench run labs/i4sim/experiments/standard.json --events --recorded …standard.recording.csv` ends with *Every run equals the recording*.
- **Release suites:** `kinetra_i4sim_tests` 164 of 164, `kinetra_i4sim_golden_tests` 13 of 13, `kinetra_i4sim_metamorphic_tests` 22 of 22 (the exact relaxation's scaling cases included), `kinetra_i4sim_pressure_tests` 26 of 26. The suite has no expected failure left.
- **Linters:** `check_math.py --base origin/main`, `check_docs.py`, and clang-format on the changed sources: clean.
- **CI:** see the checks.

## Review notes

- Reciprocal's seek is linear under the switch even where `dt > τ`: linear relaxation then closes the whole gap in a step, as it does at 200 today. Steps coarser than 200 are not in the convergence check.
- The waiting at 200 is the remaining open point for Reciprocal. It is not the passing distance, which now matches at every step. Where it comes from is the next diagnosis.

https://claude.ai/code/session_01PNJvEnT7xuhvgTnFUpqAL2

---
_Generated by [Claude Code](https://claude.ai/code)_
