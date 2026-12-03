# feat(i4sim,demo): relative rounding guards behind a numerics switch (#244, step 4)

*Pull request [SMB-M87/Kinetra-Lab#394](https://github.com/SMB-M87/Kinetra-Lab/pull/394), merged 2026-12-03 from `feat/relative-rounding-guards`.*

## What and why

Step 4 of the numerical foundation (#244; design D7 and D10, plan row 4): Lab's half of the relative rounding guards that Kinetra's #178 added behind `ToleranceMode::relative`. Off by default, so with the switch off this is a refactor: every standard recording and golden unchanged.

- **The switch.** `NumericsSettings::relative_guards` in i4sim (`MotionSettings::numerics`) and Demo (`MotionTuning::numerics`), set only by a bench variant's `{"numerics": {"relativeGuards": true}}`; both adapters read it and refuse a non-boolean or an unknown switch.
- **Kinetra's guards.** With it on, i4sim and Demo pass `tolerances = ToleranceMode::relative` on every `Steering`, `TangentSteering`, `AvoidanceSettings` and `ContactSettings` (Demo: `World::contact_settings`, set in `PrepareTick`), and no longer scale those guards by `length_scale`. Model thresholds (penetration slop, bounce speed, push gain, slow radii, clearance) keep their scaled world units.
- **SAFETY STOP's flush.** `safety_stop.cpp` calls `clear_box_move(center, position, wanted, extent, gap)`, so Kinetra derives the flush from both centers and the extent; `flush_mm` is used only with the switch off.
- **`same_point_mm`.** Where it compares two places (goals, holding and staging places, a parking place, a recovery route's end), it becomes `PerTickSettings::same_point(a, b)`: with the switch on `rounding_guard(32, M)`, M the largest coordinate of both places. 32 is #178's factor rule: the largest power of two whose guard on the largest floor, 8640 mm, stays within 0.05 mm (0.033 mm).
- **Reciprocal's border-correction guard.** The 0.00001 mm per step² above which the border correction counts as acting (`avoidance_limited()`, a diagnostic) becomes, with the switch on, `rounding_guard(128, M)` of the two accelerations it is the difference of: the largest power of two within the absolute value at the default 0.6 mm per step².
- Includes the Kinetra pointer at 42b3080 (#178) as its own commit, and is based on step 2's branch (`feat/optimization-gates`, gates as a list and the empty `NumericsSettings`), which this adds the first switch to; once step 2 merges, main is merged in here.

Part of #244.

## Decisions

Taken here under the coordinator's brief; the open ones are below.

| Decision | Choice | Why |
| --- | --- | --- |
| Which scene fixes the factor of i4sim's own guards | The largest floor, 8640 mm | The constants' comments size them to "the rounding of a position on the largest floor"; on every catalog floor the relative guard is then at most today's |
| `border_gap_mm` (0.001 mm) | **Stays absolute**, a model threshold | Derived as half an epsilon of the coordinates (the rule's factor, 0.0005 mm on 8640 mm), it cost Improved 4 % of its products on `4320x2400` (−4.0 % [−7.0, −1.1], 7 losses of 10). With it absolute and every other guard relative, Improved's runs on `4320x2400` and `8640x4800` are bit for bit those of the switch off. The gap decides results beyond rounding |
| The wall proxy's 0.001 mm skin (`floor_plan.cpp`) and the 0.0011 mm penetration the contact resolver counts | **Stay absolute**, model thresholds | Sized with the border gap: a mover stopped at the gap rests on the skin. Documented at both |
| `same_point_mm` where it compares a mover's **position** with its parking place (`at_parking`, make-way's `home_tolerance`) | **Stays absolute**, a model threshold | A mover whose snap onto its destination was blocked stands up to `arrival_distance_mm` (0.1 mm) off it; 0.05 mm then decides whether it counts as home. Between two computed places only rounding separates the same place, so there it is a guard |

## Verification

All on GCC 13.3, `release` preset.

- **Switch off, recordings.** `kinetra_bench run labs/<lab>/experiments/standard.json --output DIR --events --recorded labs/<lab>/experiments/standard.recording.csv` for i4sim, Dotio and Demo: *Every run equals the recording* (i4sim again after merging main). No golden or recording edited.
- **Tests.** `ctest -R` over the Demo, i4sim, bench and Dotio-adapter rows of `verify_impact.py`, plus the i4sim arguments, inspector-trace and benchmark-CLI cases and Demo's inspector traces: 538 passed, 0 failed. `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py`, `check_test_input.py`, clang-format: clean.
- **New and extended cases.** SAFETY STOP on `4320x2400` for 20,000 ticks runs again with relative guards and never touches; the scaling suites also compare `avoidance_limited()`, in both modes.
- **Scaling suites with the guards unscaled.** New cases with the switch on: i4sim's pressure scenarios under every profile and `3840x2400` with every policy for 120 s; Demo's four scenes with mixed shapes under both models and the doorway with route wander; each at 2^-2, 2^3 and 2^10, bit for bit.
- **Switch on against off**, at Kinetra 0289d25 (#179, velocity tolerance of 4 epsilons). For each standard variant, an experiment with `off` (the variant) as baseline and `on` (the same with `relativeGuards`), the standard floors and seeds, judged by `kinetra_bench`'s verdict rule:

| Variant | Tier 1 (cuts, contacts) | Tier 2 (products/h) | Tier 3 (waiting) | Verdict |
| --- | --- | --- | --- | --- |
| improved, improved-no-stop, original, rvo | [0, 0] | [0, 0] | [0, 0] | equivalent: every run bit for bit |
| improved-passing | +13.6 % [−8.2, +49.2] (2 / 47 / 1) | [−0.1 %, 0.0 %] | [0.0 %, +1.0 %] | inconclusive |
| reciprocal | −2.9 % [−21.9, +14.8] | [−1.6 %, +0.8 %] | [−2.6 %, +23.7 %] | inconclusive |
| reciprocal-traffic | −2.2 % [−11.8, +8.2] | −1.0 % [−2.2, 0.0] | [−16.9 %, +1.9 %] | worse, by an interval that ends at zero |
| reciprocal-relief | +8.9 % [−15.3, +31.5] | [−1.1 %, +0.8 %] | [−5.9 %, +11.1 %] | inconclusive |
| Demo, reciprocal (300 pairs) | [0, 0] | contacts +4.0 % [−4.6, +12.3] | legs/min [−1.0 %, +0.1 %]; tier 4 waiting [−4.5 %, +12.7 %] | inconclusive |

- **Independent seeds 11–40** (150 pairs each, Kinetra 0289d25): reciprocal-traffic tier 1 −3.4 % [−11.7, +5.0], products −0.1 % [−0.6, +0.4] *equivalent*; reciprocal-relief tier 1 0.0 % [−10.0, +10.7], products +0.1 % [−0.4, +0.6] *equivalent*. Traffic's −1.0 % on seeds 1–10 is not repeated. Before #179 (2 epsilons) the same seeds gave relief tier 1 +17.8 % [+7.0, +28.5] *worse* and traffic products −1.0 % [−1.7, −0.4] *worse*.
- **Before #179, on independent seeds** (11–40, five floors, 150 pairs each): `reciprocal-relief` tier 1 +17.8 % [+7.0, +28.5] *worse*, products +0.1 % *equivalent*; `reciprocal-traffic` tier 1 +8.6 % [−0.5, +18.0], products −1.0 % [−1.7, −0.4] *worse*. Not chance.
- **Why.** Instrumented on one run (`8640x4800`, seed 11, relief), avoidance with the relative guards and with the absolute ones on the same state: 1.2 % of calls differ, some by 0.18 mm per step. Varying one guard at a time: `velocity_tolerance` 1.1 % of calls, `disc_line_tolerance` 0.09 %, `feasibility_tolerance` none; Lab's other guards relative (steering, contact, flush, same point) leave every run bit for bit. The velocity tolerance is not only a rounding guard in the solver: it widens the discs, the half-plane test and the start of the infeasible bisection, so the result depends on its size, smaller or larger (4 ε and 8 ε each change about 1 % of calls too). At i4sim's default step, 2 mm per step, the absolute 1e-6 is 4.2 ε of the speed, Kinetra's relative one 2 ε (#178's factor rule fixes 2 at Kinetra's default `max_speed` of 4, where 1e-6 is 2.1 ε). Locally with Kinetra's `velocity_epsilons = 4`, about the absolute guard at i4sim's step: `reciprocal-relief` on seeds 11–40 tier 1 0.0 % [−10.0, +10.7], products +0.1 % *equivalent*, waiting −7.5 % [−13.9, −1.2]: no longer worse.
- Full `ctest -LE soak` in the `release` tree at 0289d25: 688 passed. Standard recordings of i4sim, Dotio and Demo equal at 0289d25. Changed sources compile with CI's warning flags under GCC and Clang.
- Pending: CI (checks, linux, windows UCRT64 and CLANG64, changes).

## Review notes

- **Decided by the coordinator** (under the user's delegation): Kinetra's `velocity_epsilons` 2 → 4, Kinetra #179, merged; this pull request records Kinetra main at 0289d25 (also #180, whose `footer_center` callers in Lab already pass the place).
- **Decided by the coordinator:** the border gap, the wall skin and `same_point` between a mover and its place stay absolute model thresholds; the design page's tolerance table says so with the evidence (`docs/wiki/2026-12-03-optimization-numerical-foundation.md`, back in the outbox so that the merge republishes it).
- CI's first run failed on a `-Wshadow` in Demo's bench adapter (a switch's name shadowed the variant's), fixed.
- The diff against main includes step 2's commits until that branch merges.

https://claude.ai/code/session_01PNJvEoKaKPjXu5BzDhFq2t

---
_Generated by [Claude Code](https://claude.ai/code)_
