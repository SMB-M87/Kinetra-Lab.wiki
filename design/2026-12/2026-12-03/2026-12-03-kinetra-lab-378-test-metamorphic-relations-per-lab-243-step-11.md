# test: metamorphic relations per lab (#243, step 11)

*Pull request [SMB-M87/Kinetra-Lab#378](https://github.com/SMB-M87/Kinetra-Lab/pull/378), merged 2026-12-03 from `test/metamorphic-relations`.*

## Problem

Step 11 of Optimization 1 ([#243](https://github.com/SMB-M87/Kinetra-Lab/issues/243)): the metamorphic relations other than power-of-two scaling. A turned, moved or relabeled world is the same world, so a correct simulation gives the transformed result; each relation catches a class of bug no golden can (a preferred direction, an origin dependence, an order dependence). By [D13](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#d13-which-metamorphic-relations-are-exact-gates) they hold within a tolerance on short scenarios and in distribution on long runs. Plan row 11: *short scenarios within tolerance; long runs equivalent in the harness; any failure is a finding with its run.*

Goals: per lab, the relations that apply as short-scenario test cases, failing ones as findings with their replay; i4sim's long runs through `kinetra_bench`. Non-goals: fixing a finding, any change to a simulation, a recording or a golden; mirroring (needs the passing side as a parameter, #245); power-of-two scaling (step 10).

## Decisions

Settled by the design (D13) and the coordinator's brief; the choices below are this change's own, inside them.

| Decision | Choice | Why |
| --- | --- | --- |
| Short scenarios | i4sim: the five pressure scenarios. Dotio: authored arenas of pursuers. Demo: arranged scenes of the passing suite (head-on, column, crossing, doorway) | Each has a known outcome and a tolerance already in use (the convergence checks' 0.05 s and 2 mm); Dotio's path wander draws a random sway every update, so only pursuit is deterministic |
| Tolerances | Arrival within 0.05 s (10 i4sim steps, 3 Dotio updates, 6 Demo ticks); the same passing plans and ends; no contact; closest approach within 2 mm, 2 legacy pixels, 0.02 units | The convergence checks' tolerances, in each lab's units |
| Translation in i4sim | The floor grows by the offset, a whole number of cells, and the added strips along the top and left become forbidden zones | i4sim has no floor origin; whole cells keep the route grid on itself, and the zones put walls where the floor's edges were |
| Quarter turns in i4sim | Only with square movers | A mover model's footprint does not turn; the APM4230 and APM4350 floors take the half turn only |
| Translation in Dotio | Arenas moved by a 16-cell step and by 64 × 80 cells | A shift of the resident window moves every position an enemy sees by whole 16-cell steps, so it is the design's window shift |
| Findings | `finding:` cases marked `should_fail`, as Kinetra#164 did | CI stays green, the fix drops the mark, and the case is the replay |
| Long runs | i4sim variants may carry a `transform` (`rotate`, `translate`, `relabel`: `reverse` or `shuffle` from the seed); two experiments compare it with the floor itself | The harness's pairing and verdict judge it as any candidate; Dotio's streamed world and pool order and Demo's showcase scripts cannot be transformed without changing the game or its logic (open below) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Transforms are right | `kinetra_i4sim_metamorphic:the blueprint transforms…`: four quarter turns give the floor back, corners and centers map, moves add the strips, faults refused; Dotio's and Demo's transform cases | Targeted |
| Short relations per lab | `kinetra_i4sim_metamorphic`, `kinetra_dotio_metamorphic`, `kinetra_demo_metamorphic` | Targeted |
| Long relations for i4sim | `kinetra_bench run labs/i4sim/experiments/metamorphic.json` and `metamorphic-quarter.json` (report below) | By hand (D15) |
| The adapter reads and applies a transform | `kinetra_i4sim_bench_adapter`: faults, an empty transform equal to none, a half-turned run equal to `run_motion()` on the turned floor, a shuffle drawn from the seed | Targeted |
| No behavior change | i4sim, Dotio and Demo standard experiments equal their recordings; the golden, pressure and characterization suites unchanged | Full |

## What and why

- **i4sim.** `transform.h` turns a blueprint by quarter turns, moves it by whole cells and relabels its movers; `pressure.h` shares the pressure scenarios with a new suite, `kinetra_i4sim_metamorphic`, that runs them transformed under Reciprocal and Improved. The adapter reads an optional `transform` in a variant; `metamorphic.json` and `metamorphic-quarter.json` run the long relations.
- **Dotio.** `kinetra_dotio_metamorphic`: arenas of pursuers turned about the grid's center, moved by a window step and far, and with their enemies in reverse pool slots.
- **Demo.** `kinetra_demo_metamorphic`: arranged scenes turned about the arena's center, moved by whole chunks, and with their agents added in reverse order.
- Docs: each lab's test guide, the harness's README, the impact table.

Part of #243 (step 11).

### Findings

Each is a `finding:` case marked `should_fail`; replay with `KINETRA_PRINT_GOLDEN=1 ./build-release/<suite> -tc='finding: …'`, which prints each run's arrivals, closest approach and the tick where the transformed run parts from the base.

| Lab | Finding | Replay |
| --- | --- | --- |
| i4sim | A head-on pair's passing side depends on the floor's orientation: under a quarter or a half turn every pair passes on the other side from the second tick (its movers up to 200 mm, the two mirrored lanes, from their turned paths); three quarter turns keep the side. Plans and arrivals hold in the symmetric scenarios | `kinetra_i4sim_metamorphic_tests -tc='finding: a quarter or a half turn passes a head-on pair on the other side'` |
| i4sim | Hence lane intrusion and lane stop end otherwise under a quarter and a half turn: the plan ends obstructed instead of completed (and the reverse), arrivals up to 2.2 s apart, both profiles | `-tc='finding: a quarter turn changes how*'`, `-tc='finding: a half turn changes how*'` |
| i4sim | 2^20 mm from the origin (floats step by 1/8 mm) movers arrive up to 10 steps late in every scenario; the lane stop 13–51 steps late along x; lane intrusion, lane stop and the narrow aisle 13–88 steps late along y | `-tc='finding: 2^20 mm*'` |
| i4sim, long | Turned by a half, `8640x4800` makes 1.9 % fewer products [-2.4, -1.5], 27 losses of 30, with 42 % fewer cuts | `kinetra_bench run labs/i4sim/experiments/metamorphic.json --variant half-turn --scenario 8640x4800` |
| i4sim, long | Moved 2^20 mm, `4320x2400` cuts 57 % less [-63.1, -51.2] (d_z -3.3); pooled, the far move cuts 44 % less [-69.2, -24.1] | `… --variant far-move --scenario 4320x2400` |
| i4sim, long | Moved by 960 mm, `3840x2400` cuts 277 % more [+3.6, +772]; seven runs of 150 end with a stuck mover against three of the floor's | `… --variant near-move --scenario 3840x2400` |
| Dotio | A path wanderer aims at a random point around its waypoint every update, 100 legacy pixels across and 40 high whatever its heading, from one stream in pool order: a turned arena of wanderers parts from the third update. A rule of the original game | `kinetra_dotio_metamorphic_tests -tc='finding: path wanderers*'` |
| Demo | The doorway under legacy steering parts under every turn (arrivals up to 425 ticks apart, other plans), a move by a chunk (16 ticks) and a reorder (8 ticks); every other scene keeps to its turned path within 0.003 units, under reciprocal avoidance within 0.0001 | `kinetra_demo_metamorphic_tests -tc='finding: the doorway*'` |
| Demo | 32,768 units from the origin (floats step by 1/256 unit, more than the 0.001 contact slop) every scene arrives 6 to 112 ticks late; the crossing's closest approach is 0.58 units nearer | `-tc='finding: 1024 chunks*'` |

What holds: i4sim's three quarter turns, near moves and reversed movers to within 0.1 mm of the path; Dotio's pursuits under every turn and move within 3 legacy pixels and reversed slots within 0.001; Demo's scenes but the legacy doorway under every turn, a near move and a reorder.

### Long runs (i4sim)

Default profile, 30 seeds of 600 s after 60 s of warm-up, five floors (`metamorphic.json`, 750 runs, 397 s on 4 threads) and the two floors of square movers (`metamorphic-quarter.json`, 180 runs, 8 s), pooled over the floors:

| Candidate | Tier 1, cuts | Tier 2, products per hour | Tier 3, waiting | Verdict |
| --- | --- | --- | --- | --- |
| Half turn | -21.6 % [-47.0, -2.1] | -0.6 % [-1.0, -0.1], equivalent | -12.8 % [-61.3, +12.3] | better (tier 1) |
| Move by 960 mm | +15.8 % [-22.4, +59.7] | -0.5 % [-1.5, +0.3] | +23.9 % [-76.4, +119.3] | inconclusive |
| Move by 2^20 mm | -44.0 % [-69.2, -24.1] | -0.2 % [-0.6, +0.2], equivalent | -29.9 % [-81.2, +2.7] | better (tier 1) |
| Shuffled movers | -16.7 % [-41.6, +2.3] | +0.1 % [-0.3, +0.5], equivalent | -21.7 % [-92.3, +11.9] | inconclusive |
| Quarter turn | +82.3 % [-17.4, +343.0] | +0.1 % [-0.4, +0.8], equivalent | +6.0 % [-21.9, +43.6] | inconclusive |
| Three quarter turns | +84.3 % [-3.0, +317.9] | -0.2 % [-0.9, +0.6], equivalent | -4.7 % [-29.4, +12.1] | inconclusive |

Throughput is equivalent within its 1 % margin under every transform but the near move; cuts and waiting are heavy-tailed over seeds and decide nothing at 30 seeds, except where a floor differs beyond chance (the findings). No run violated an invariant.

## Verification

- Build and tests, Release: `cmake --build --preset release --target <every target of verify_impact.py>` and `ctest --preset release -LE soak -R '<its regex>'`: 614 tests, all pass.
- Safety nets, Release: `kinetra_bench run labs/i4sim/experiments/standard.json --output DIR --events --recorded labs/i4sim/experiments/standard.recording.csv` ends with *Every run equals the recording*; Dotio's and Demo's standard experiments likewise: all three end with *Every run equals the recording*.
- `python3 external/Kinetra/tools/check_docs.py`, `check_copies.py --base origin/main`, `tools/math_check/check_math.py --base origin/main`, `check_test_input.py` on the test directories, `ctest -R '^kinetra_verify_impact$'`: pass.
- CI: pending on this head.

## Review notes

- The refactor of `pressure_tests.cpp` moves its scenarios, `at_goal` and `plan_summary` into `pressure.h` unchanged; its recorded lines still compare equal.
- A variant's `transform` is split off before `parse_motion_settings()`, which reads the rest as before; the standard recording still compares equal.
- **Open for the user** (not decided here): the margins of an equivalence on long runs, since tier 1 has none and tiers 1 and 3 are heavy-tailed; whether Dotio's anisotropic path-wander sway stays; whether Dotio and Demo get long-run relations (a turned terrain generator or slots filled in another order for Dotio; a showcase rebuilt from its stops in Demo's adapter, plus a Demo metrics type); which findings become issues.

---
_Generated by [Claude Code](https://claude.ai/code)_
