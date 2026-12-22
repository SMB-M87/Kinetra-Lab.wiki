# feat(i4sim): let routes break ties by the direction of travel (#380)

*Pull request [SMB-M87/Kinetra-Lab#1461](https://github.com/SMB-M87/Kinetra-Lab/pull/1461), merged 2026-12-22 from `feat/380-turning-routes`.*

## Problem

A turned floor does not give turned paths in i4sim. The scenarios start their movers on a cell's edge, and `WeightedGrid::path` gives such a point, and every choice between routes of equal cost, to a cell by its index. On a floor turned by a quarter or a half, a head-on pair therefore passes on the other side, 200 mm from the turned path. Three `finding:` cases of `kinetra_i4sim_metamorphic` pin this.

Kinetra now offers `RouteTies::travel`, which breaks these ties by the direction of travel. This pull request lets i4sim use it, without changing a recording: turning it on belongs to #245.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The switch | `numerics.route_ties_by_travel` in `MotionSettings`, off by default; `routeTiesByTravel` in a bench variant's `numerics` object | The name says what changes; `NumericsSettings` already reaches the bench and the relations' tests |
| Which searches use it | Every `path` and `clear` on the floor's grid, through one function `route_ties(settings)`: the two in `routing.cpp`, and those for accepting a goal, picking a waiting place, retreating from a corridor, following a route, arriving, passing lanes and the space beyond a zone | One rule for finding, checking and following a route |
| Which other choices use it | The heatmap, the refuge of a corridor retreat and the waiting place, see the table below | Each let the cell index or the coordinate decide between equals, so a route on a turned floor had another goal or other weights |
| A change of the switch during a run | Rebuilds the heatmap and replans every moving mover, as a change of the heatmap does; a mover that makes way keeps its route, as before, and a mover marked `unreachable` stays so until its next goal or `reroute_for_aisles`. Nothing in the application changes the switch during a run | No mover follows a route found by the other rule |
| Snapshots | `snapshot_version` 4 → 5 and `i4sim-state` 5 → 6; the switch is the last word of the `motion` line | Today's convention: a changed state raises both numbers, and only the current one is read |
| Lane intrusion under Improved, turned by a half or three quarters | One `should_fail` finding that names #546 | It still parts by 463 mm with the switch on, by #546's sensitivity to a rounding difference |

**An older snapshot is refused** with the message `i4sim snapshot version 4 is not supported, only 5`; it is not converted.

**What uses the switch**

| Choice | With the switch on |
| --- | --- |
| Routes: `path` and `clear` on the floor's grid | Kinetra's `RouteTies::travel` |
| Heatmap: a mover's corner on a cell's edge | It weighs on the cell on the side where the mover's own body lies. A corner counts as on the edge within `same_point`'s rounding tolerance for this floor's size (0.03 mm on 8640x4800); a corner farther over the edge weighs on the next cell, as before |
| Corridor retreat: two refuges of equal cost | The one on the right of the direction of the retreat |
| Waiting place (`Goals::holding_position`): equal scores within the same tolerance | The place least far along the direction of travel, so on the mover's own side of its goal; of two equally far, the one on the right. The direction is from the mover to its goal, or from its parking place when it stands on its goal |

**What stays by index**

| Choice | Why |
| --- | --- |
| The enclosed parking places | Computed before a run has settings; a half turn changes none of them on the five floors measured |
| The check for closed aisles | Asks which cells belong to an aisle |
| `route_around_boxes` | Has no option for it in Kinetra |
| The refuge of a mover that makes way, when two are equally near | Kinetra's `MakeWay` keeps the first of the list, and `refuge_candidates` lists them by index. Read in the code, not measured; not one of the test's findings. `make_way` is off by default |
| A waiting place for a mover that stands on its goal while that goal is its own parking place | There is no direction to go by |
| Whether a goal and a parking place share a cell (`Goals::holding_position`), and a mover's own cell in the departure check (`production.cpp`) | Can differ after a turn only for a point on a cell's edge; the reviewer found no such goal or parking place on the six floors checked |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| With the switch on, a turned floor gives the turned paths and ends | Four ordinary cases in `metamorphic_tests.cpp`, beside the existing ones: head-on pairs by path, and lane intrusion and lane stop by how they end | integration |
| The route around other movers, and the one after a mover made way, turn too | Two cases on `clearance_route` and on a make-way run past a pillar | integration |
| What still fails | One `finding:` case that names #546 | integration |
| A change of the switch, the heatmap, the corridor's refuge and the waiting place turn too | The tester's cases for the first three; new cases for a corner on an edge, for equally good waiting places, and for the waiting places of test-environment, 3840x2400 and 8640x4800 | integration |
| With the switch off nothing changes | The golden, pressure, metamorphic and standard-recording tests, untouched | integration |
| The snapshot and the bench read the switch | The pinned snapshot, the switch's own place on the `motion` line, refused older versions, a value that is no boolean | unit |

Tried by hand: with the rule by index put back in `grid_route`, `clearance_route` or make-way's call, at least one of the new cases fails each time. The same holds for each fix after the test:

| Taken out | Cases that fail |
| --- | --- |
| The switch in `configure_motion`'s comparison | The change of the rule; the routes of 8640x4800 under the heatmap |
| The heatmap's rule | The corner on an edge; the routes of 8640x4800 under the heatmap |
| The side of the retreat | The corridor's refuge |
| The waiting place's rule | The equally good places; the waiting places of a factory (688 of its comparisons) |
| The waiting place's tolerance | The equally good places |
| That tolerance taken from the floor's size instead of the coordinates (after the review) | A weighed waiting place on every turned floor |

## What and why

Adds a switch, off by default, that makes i4sim's routes turn with the floor, and turns the relations of the three `finding:` cases into ordinary cases with the switch on. The three findings themselves stay, because they describe the default.

Closes #380

### For #245: a half-turned 8640x4800

Seeds 1 to 24 of 600 s, measured after 60 s of warm-up, release build; 24 instead of 30 to keep the measurement near 20 minutes. Half turn against the unturned floor, with the interval at 95 %:

| Switch | Lab, Kinetra | Products per hour, floor → half turn | Change | Seeds won / tied / lost | SAFETY STOP cuts, mover-ticks | Change | SAFETY STOPs | Change |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Off | `e86fab96` with this branch's first commit still uncommitted, `1346b757` | 2238 → 2202 | −1.6 % [−2.0, −1.1] | 3 / 0 / 21 | 573 → 518 | −9.6 % [−29.9, +11.0] | 20.8 → 15.1 | −27.3 % [−45.7, −9.0] |
| On, routes only (old) | `e86fab96` with this branch's first commit still uncommitted, `90f28055` | 2232 → 2205 | −1.2 % [−1.5, −0.9] | 1 / 2 / 21 | 455 → 656 | +44.2 % [+11.4, +75.3] | 18.3 → 15.9 | −13.4 % [−31.6, +5.2] |
| **On, with the fixes after the test (new)** | `4b9e1be5`, `5ca6725a` | 2232 → 2243 | **+0.5 % [−0.0, +0.9]** | 15 / 3 / 6 | 486 → 493 | +1.6 % [−20.5, +23.6] | 19.6 → 15.8 | −19.5 % [−34.2, −4.7] |

**The gap of 1.2 % is gone with the switch on.** The half-turned floor no longer makes measurably fewer products, and the difference lies within the experiment's margin of 1 %. SAFETY STOPs still differ between the two floors: 19.5 % fewer on the half-turned one. Which change closes the gap was not measured.

What turning the switch on does to the products of each floor, on the same seeds, as a paired bootstrap over the raw runs:

| Floor | Off → on, with the fixes | Seeds won / tied / lost |
| --- | --- | --- |
| Unturned | −0.26 % [−0.52, −0.01] | 7 / 5 / 12 |
| Half-turned | +1.83 % [+1.43, +2.21] | 22 / 2 / 0 |

At `4b9e1be5` seeds 1 and 2 with the switch off give the same value as the first row's runs in every result column; only the timings differ. The last row was measured before the review's fix: the head (`59e71bfc`) also takes the waiting place's tolerance from the floor's size when the switch is on, and was not measured again. `metamorphic-ties.json` repeats the runs with the switch on, `metamorphic.json` those with it off (`--scenario 8640x4800 --variant floor --variant half-turn`).

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/i4sim-fixes`)

This branch moves the pointer to Kinetra `main` at `5ca6725a`, which holds SMB-M87/Kinetra#806; Lab `main` moves to the same commit in the step for SMB-M87/Kinetra#731. The distances below were measured at `2f9a59da`, the last commit of SMB-M87/Kinetra#806, before the fixes after the test; the tests that bound them pass on the head.

| Relation, switch on, Kinetra `2f9a59da` | Farthest apart |
| --- | --- |
| Head-on pairs, quarter and half turn | 0.000 mm, 200 mm with the switch off |
| Lane intrusion and lane stop, quarter turn | at most 1.697 mm |
| Lane intrusion under Reciprocal and lane stop, half and three-quarter turn | at most 1.697 mm |
| Lane intrusion under Improved, half and three-quarter turn | 463.016 mm, over 1 mm from tick 307; arrivals 209 and 54 ticks apart |

| Check | Result |
| --- | --- |
| The dev build and `ctest --preset dev` that `verify_impact.py` names for Lab, on `daeb8f12`: i4sim, the bench and its adapters, Dotio's end screen | 638 of 638 passed, the golden, pressure, metamorphic and standard-recording tests among them; built without `CCACHE_BASEDIR`, see below |
| Kinetra's own suites, which `verify_impact.py` also names | not run here; they passed in CI of the engine train SMB-M87/Kinetra#813, whose merge is `5ca6725a` |
| After the review, on `59e71bfc`: `ctest --preset dev -R 'i4sim\|kinetra_bench'` | 551 of 551 passed; Dotio's end screen and the graphics tests were not run again on this commit, they run on the merged train |
| `ctest --preset graphics -L graphics -R 'kinetra_i4sim_graphics\|kinetra_smoke:i4sim'` on `daeb8f12` | 81 of 81 passed |
| `tidy_changed.py`, clang-format | clean |
| `check_math.py`, `check_logic_io.py`, `check_copies.py`, `check_comments.py`, `check_docs.py` | passed |
| CI | only light checks on this base; the train's pull request into `main` runs everything |

## Review notes

- The pinned snapshot changes in its version numbers and its `motion` line only; no golden line and no recording changes.
- The passes of the rule to `clear` in `mover_motion.cpp`, `motion_step.cpp`, `predictive_passing.cpp` and `traffic.cpp`, and to the `path` call in `traffic.cpp`, have no test that fails without it. A mover has a size, so its `clear` answers the same by both rules; that `path` call can differ.
- The tester's helper `waiting_place` now builds its floor through `ParkedFloor`, so that a test can ask many places of one floor; its cases are unchanged.
- After the merge i4sim's wiki pages need the switch and the snapshot version.

### For the next worker

- With the switch on, head-on movers keep right by their routes, so these scenarios form no passing plans. A test that counts plans needs starts away from an edge.
- For #245's step 10: with the switch on, the half turn of 8640x4800 passes the gate of 1 %; the unturned floor makes about 0.3 % fewer products than with it off. Only this floor was measured again.
- With `CCACHE_BASEDIR` set, `__FILE__` in `pressure_tests.cpp` becomes a relative path and all `kinetra_i4sim_pressure` tests fail under ctest; build that target without it.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoPEak4MfEbHdtvxLq) · [tester](https://claude.ai/code/session_01PNJvEoWsDuHCH4zynrTxuS) · [reviewer](https://claude.ai/code/session_01PNJvEmg9GkxjkRVJEhgR5y) · [manager since the review](https://claude.ai/code/session_01PNJvEp5UXQtMfa3UdsXhkr) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
