# feat(i4sim): exactRelaxation behind a numerics switch, integration through Kinetra (#244, steps 6-7)

*Pull request [SMB-M87/Kinetra-Lab#407](https://github.com/SMB-M87/Kinetra-Lab/pull/407), merged 2026-12-04 from `feat/exact-relaxation`.*

Step 7 of *Optimization 2: the numerical foundation* (#244), per the accepted [design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#plan-in-pull-requests) (D3, D4, D10). It records Kinetra `main` at `7d8e833`, the merge of SMB-M87/Kinetra#183 (step 6: `integrate_velocity`, `Relaxation`, the `kinetra_convergence` suite); the pointer range `0289d25..7d8e833` also brings Kinetra #181 and #182 (tools only). With the switch off, every recording and golden is unchanged.

> **Finding, for the user:** with `exactRelaxation`, Reciprocal's pairs in the pressure scenarios pass **up to 6 mm wider at the default step** than at 1600 steps per second. The closest approach converges at first order: 143.1, 140.3, 139.1 and 138.5 mm at 200, 400, 800 and 1600 steps per second for the three oncoming movers. The linear relaxation keeps it at 137.9 mm at every step. Arrivals and passing plans agree within their tolerances. The step case is a `finding:` marked `should_fail` (below).
>
> **Acceptance not fully met:** step 7 asks that Improved's convergence experiment pass with the switch on. It does not. Improved at 200 steps per second stays *worse* on throughput (−2.1 %) and waiting (+298 %), as on `main`. The step-2 prototype predicted this: Improved's gap does not come from S1.

## What and why

- **Refactor, always on:** i4sim's `Accelerate` takes the velocity half of Kinetra's semi-implicit Euler, `integrate_velocity(v, a, 1, speed)`. `Advance` already was the position half (`kinetra::advance`). Same bits: the standard recordings are unchanged.
- **`NumericsSettings::exact_relaxation`** (`{"numerics": {"exactRelaxation": true}}` in a bench variant, off by default). Improved's and Reciprocal's steering relax their time constants exactly over one step (`kinetra::Relaxation::exact`): seek's `response_seconds` through `Steering::relaxation` with `step = 1`, and Reciprocal's overlap escape (`reaction_seconds`) through `AvoidanceSettings::relaxation`. Both time constants last one step at 200 steps per second. There the linear relaxation closes a whole gap in a step and the exact one 63 %, as the continuous model does. Original and Experimental RVO keep their linear relaxation, which their standard runs confirm bit for bit.
- **Tests**
  - Adapter: `exactRelaxation` is read alone and together with `relativeGuards`, and non-booleans are refused.
  - Pressure suite: every scenario's step case runs again with the switch. Improved runs at the usual tolerances. Reciprocal is checked for plans and arrivals, while its closest approach is the `finding:` case. One more case checks that the switch reaches both profiles.
  - Scaling: every pressure scenario under every profile, and `3840x2400` with every policy, scale bit for bit with the switch. Velocity components whose square is subnormal (below 2^-63) are compared barring rounding, since the exact relaxation lets a gap decay into that range by e^-1 per step, where power-of-two scaling is not exact. Positions and events are compared in full.
- **Docs:** the switch in the bench README and i4sim's test guide, and the convergence results.
- **Merged `main`** (no rebase), which brought `arrivalResetsProgress` (#363) into `NumericsSettings` beside this switch; both are read by the adapter and listed in the docs.

Part of #244 (step 7). Does not close it.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Which profiles the switch covers | Improved and Reciprocal: `Steering` (seek, and Improved's avoidance) and Reciprocal's `AvoidanceSettings` | S1 names `response_seconds` and `reaction_seconds` as passed to `Steering::response_time` and `overlap_horizon`; the step-2 prototype (#397, `proto/numerics-diagnosis`) measured exactly that. Original (`priority_steer`) and Experimental RVO (`tangent_steer`) keep linear, as Kinetra gives those no setting |
| Reciprocal's closest approach | A `finding:` case marked `should_fail`; its plans and arrivals are checked strictly | Decided by the coordinator: the approach converges at first order, a model property, not a bug this pull request can fix without another model change. The mark is dropped when a later step makes it converge |
| Subnormal velocities in the scaling relation | Exempt components whose square is subnormal; positions and events stay exact | Kinetra's relation holds barring subnormals, and `length()` squares components. A velocity that small moves no position by a bit |

## Verification

All on GCC 13.3. The `release` preset (runtime off) for the experiments, `dev` for the tests.

### Switch off: recordings unchanged

`kinetra_bench run labs/<lab>/experiments/standard.json --events --recorded labs/<lab>/experiments/standard.recording.csv` for i4sim, Dotio and Demo: each ends with *Every run equals the recording*. No golden, pressure line or recording is edited.

### Convergence with the switch on

`convergence-reciprocal.json` and `convergence.json` with `{"numerics": {"exactRelaxation": true}}` on every variant. Five floors, 30 seeds, 600 s with 60 s warm-up, D1's gates, against 1600 steps per second:

| Profile, step | Cuts, mover-s (gate) | Products/h (gate, 1 %) | Waiting (gate, 20 %) | Verdict | On `main` (#397) |
| --- | --- | --- | --- | --- | --- |
| Reciprocal, 200 | 0.076 against 0 [0.071, 0.081], worse | −0.3 % [−1.2, +0.9], inconclusive | −23.6 % [−62.4, +0.8], inconclusive | **worse** (tier 1 alone) | 1.06 cuts, waiting −49.1 % |
| Reciprocal, 400 | [0, 0], inconclusive (2 of 150 pairs cut) | −0.2 % [−1.0, +0.9] | −8.0 % [−44.9, +16.3] | inconclusive | waiting +7.6 % |
| Reciprocal, 800 | 0 against 0, equivalent | −0.2 % [−1.0, +0.9], equivalent | +4.5 % [−33.2, +32.9], inconclusive | inconclusive | equivalent |
| Improved, 200 | −5.1 % [−74.6, +49.3], inconclusive | −2.1 % [−5.1, −0.7], **worse** | +297.9 % [+239.2, +361.4], **worse** | **worse** | worse on every gate |
| Improved, 400 | −4.6 % [−88.2, +73.5] | +0.3 % [−0.1, +0.6], equivalent | −9.0 % [−38.6, +19.5] | inconclusive | inconclusive |
| Improved, 800 | +45.9 % [−84.4, +260.4] | +0.2 % [−0.1, +0.5], equivalent | +0.1 % [−42.8, +58.5] | inconclusive | inconclusive |

Reciprocal: of the gap between 200 and 1600, the switch closes 93 % on cuts (1.06 → 0.076 mover-s per run) and 60 % on waiting (log scale). This reproduces the S1 prototype of #397. Tier 1 without a margin still fails on any cut (#397's open point). Improved is not helped. Wall time: 1,587 s and 957 s on four threads.

### Switch on against off, standard variants, independent seeds

Each standard variant as `off` (baseline) against `on`, five standard floors, seeds 11–40 (150 pairs), 250 s:

| Variant | Tier 1 (cuts, contacts) | Tier 2 (products/h) | Tier 3 (waiting) | Verdict |
| --- | --- | --- | --- | --- |
| original, rvo | [0, 0] | [0, 0] | [0, 0] | equivalent: every run bit for bit |
| reciprocal | −92.9 % [−98.8, −86.9], better | −0.4 % [−1.3, +0.5] | +39.5 % [+16.4, +67.2], worse | **better** |
| reciprocal-traffic | −92.5 % [−99.2, −85.6], better | −1.3 % [−2.0, −0.6], worse | +48.9 % [+30.8, +69.0], worse | **better** |
| reciprocal-relief | −92.7 % [−101.3, −84.2], better | +0.3 % [−0.3, +0.8], equivalent | −4.4 % [−11.4, +2.5] | **better** |
| improved | +6.3 % [−20.1, +31.1] | −0.4 % [−1.3, +0.3] | +26.3 % [−3.0, +55.3] | inconclusive |
| improved-passing | −61.2 % [−111.2, −19.8], better | −0.7 % [−1.6, +0.1] | −15.3 % [−46.3, +10.1] | **better** |
| improved-no-stop | −13.3 % [−165.2, +167.7] (contacts) | −0.7 % [−1.7, 0.0] | +50.5 % [+10.1, +97.9], worse | **worse** |

At the default step, Reciprocal's movers wait longer with the switch. That is the direction of the finer steps, where Reciprocal waits longer too ([convergence checks](labs/i4sim/tests/README.md#convergence-checks)). The objective counts it on tier 3, and tier 1 decides first. Ticks per wall-clock second ranged from −6 % to +4 %, measured while a build ran alongside, so noisy.

### Tests and checks

- **At the merged head** (`b00899f`, main merged, pointer `7d8e833`): the standard experiments of i4sim, Dotio and Demo end with *Every run equals the recording*; `ctest --preset dev -LE soak -R '^kinetra_(i4sim|bench|demo|dotio)'` passes 648 of 648; the dev build has no warnings.

- `ctest --preset dev -LE soak`: 711 of 713 at the first run. The two failures were this branch's new cases: the scaling case (subnormal velocities) and Reciprocal's closest approach. Both are resolved as above, and the pressure and metamorphic suites then pass in full (the finding as an expected failure).
- Kinetra (`kinetra_convergence` and every suite, 769 of 769) at the step-6 code. SMB-M87/Kinetra#183 is green on Ubuntu and both Windows builds.
- `tidy_changed.py --base origin/main` (8 files clean), `check_math.py`, `check_docs.py`, `check_copies.py`, `check_test_input.py`, clang-format: clean.
- CI of this pull request: see its checks.

## Review notes

- **For the user:** the two boxes at the top. Reciprocal's closest approach is a step dependence that the exact relaxation introduces (first order, up to 6 mm at 200 steps per second), and Improved's convergence is not reached by this step.
- The scaling relation exempts subnormal-square velocity components. This is a consequence of the exact relaxation's geometric decay, which the linear one (closing a gap in one step at 200 steps per second) never reached at the default step. At finer steps linear decays too.
- Not touched, as instructed: DEPARTURE CHECK, the no-progress count and arrival (#374/#363), step 5 (D5) and step 8.

---
_Generated by [Claude Code](https://claude.ai/code)_
