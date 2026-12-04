# feat(demo): a local origin for arranged layouts (#244 step 9, Demo half of #381)

*Pull request [SMB-M87/Kinetra-Lab#414](https://github.com/SMB-M87/Kinetra-Lab/pull/414), merged 2026-12-04 from `fix/demo-far-origin-precision`.*

## Problem

Far from the origin Demo's float positions round by more than the gaps and slops that decide contacts: at 32,768 units floats step by 1/256 of a unit, above the 0.001 contact slop. `labs/demo/tests/metamorphic_tests.cpp` pins it (Lab #378) as `finding: 1024 chunks from the origin every scene arrives late`: the arranged scenes moved by 1,024 chunks arrive 6 to 112 ticks late, and the crossing's closest approach moves by 0.58 units ([#381](https://github.com/SMB-M87/Kinetra-Lab/issues/381), source S6 of the [numerical foundation](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#precision-far-from-the-origin)).

Goal (step 9 of #244, Demo half of #381): keep the arithmetic exact wherever a scene lies, behind a `NumericsSettings` switch that is off by default, so that the far-move relation holds with the switch on and every recorded run is unchanged with it off.

Non-goals: i4sim's half of #381 (floor coordinates; step 8 is working in `labs/i4sim`), Kinetra's precision-envelope check, and Terrain's floating origin mid-run (see *Review notes*).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Mechanism | A local origin (D8): `arrange()` simulates its layout relative to `Simulation::origin()`, the corner of the terrain chunk that holds the center of its navigation area | Subtracting a multiple of the chunk from a coordinate within half of it is exact, so a layout moved by whole chunks hands the simulation the unmoved layout's coordinates and runs bit for bit as it. Double positions were not chosen in D8 |
| Coordinates at the boundary | `arrange()` takes world coordinates; every other position the simulation holds, takes and gives is relative to `origin()` | The callers (presentation, tests, bench) already work in the simulation's coordinates; only the one place a world layout enters converts, and the simulation owns the policy |
| Origin choice | The chunk that holds the area's center, always (no hysteresis) | Every move by whole chunks becomes exact, the near move of one and two chunks too; an area around the world's origin keeps origin zero, so the authored showcases and every bench run are unchanged with the switch on |
| What `arrange()` keeps | The kept agents' points (home, goal, trip goal) and the selection move with the origin; a running showcase, whose points stay in the old frame, is removed | They stay where they were in the world |
| Kinetra | No change | `kinetra::World` rebuilds its fixed index itself when a fixed body changes, and nothing here moves a world mid-run |

The switch is `NumericsSettings::local_origin` (`"localOrigin"` in a bench variant's `numerics`), off by default; step 11 turns it on and drops the finding's mark.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| #381's far move holds with the switch on | `with a local origin, 1024 chunks from the origin every scene keeps the relation` (the former `should_fail` relation, now a passing case) | Targeted |
| A move by whole chunks is exact | `with a local origin, scenes moved by whole chunks run bit for bit as unmoved`: every scene under both models (the legacy doorway too), moved by (1, 2), (1024, 0) and (−3000, 0) chunks: positions per tick, arrivals, closest approach and passing events bit for bit | Targeted |
| `arrange()`'s contract | `terrain_tests`: the origin, every body and the navigation relative to it, kept agents moved and moved back, the showcase removed only when the origin moves | Targeted |
| Switch off changes nothing | Demo's goldens and characterizations; the finding with the switch off still fails (`should_fail` kept); Demo's standard experiment against its recording | Targeted, bench |
| Not worse with the switch on | `kinetra_bench`: on against off on Demo's standard scenarios, seeds 101–130; the convergence check with every switch on | Bench |

## What and why

`NumericsSettings::local_origin` (step 9 of #244, off by default) lets `Simulation::arrange()` simulate a layout relative to the corner of the chunk that holds its center (`Simulation::origin()`, `Terrain::chunk_of()`); `Agent`, `Population` and `Selection` get `translate()` for the points kept across an origin move. The bench adapter reads `localOrigin`, the convergence experiment turns it on with the other switches, and the Demo and bench READMEs describe it. The `finding:` case stays `should_fail` with the switch off and points at the new passing cases.

Part of #381 (the Demo half; i4sim's follows step 8). Part of #244.

## Verification

- `cmake --build --preset dev --target kinetra_demo_tests kinetra_demo_terrain_tests kinetra_demo_crowd_tests kinetra_demo_crowd_characterization_tests kinetra_demo_characterization_tests kinetra_demo_passing_tests kinetra_demo_metamorphic_tests kinetra_demo_bench_adapter_tests kinetra_bench kinetra_demo`, then `ctest --preset dev -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_metamorphic:|_bench_adapter:|_bench_smoke$|_inspector_trace)'`: 206/206 passed, soak included. The metamorphic suite: 12 cases pass, the two findings still fail as marked.
- Demo's standard experiment (Release): `kinetra_bench run labs/demo/experiments/standard.json --events --recorded labs/demo/experiments/standard.recording.csv`: *Every run equals the recording*.
- The switch on against off (Release, `kinetra_bench run` on an experiment with Demo's standard scenarios, reciprocal avoidance, seeds 101–130, 60 s, variants `off: {}` and `on: {"numerics": {"localOrigin": true}}`, baseline `off`): **equivalent**, every tier 0.0 % [0.0, 0.0] with 300/300 ties; every compared column of `runs.csv`, the event fingerprint included, is equal in all 300 pairs. As expected: no experiment arranges a layout away from the world's origin.
- Demo's convergence check with every switch on, `localOrigin` included (`kinetra_bench run labs/demo/experiments/convergence.json`, 1,200 runs, 217 s): 120 and 240 *equivalent* to 480 on every gate, 60 *worse* (legs −1.2 % [−1.9, −0.5]), the same numbers as on `main` without `localOrigin` (README's table); exit 1 from 60 alone, as on `main`.
- The standard experiments against their recordings (Release, `--events --recorded`): Demo, Dotio and i4sim each *Every run equals the recording*.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new. `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `clang-format` on the changed files.
- CI on `1a0b61e`: every check green (changes, linux build, sanitizers, fuzz, coverage, clang-tidy, windows UCRT64 and CLANG64).

## Review notes

- **Bit for bit, where the world holds the layout exactly.** The test layouts' coordinates are whole and half units, exact at every tested offset; the doorway's rows at y = ±1.8 round once moved along y, so the bit-for-bit case moves it along x only. A layout whose world coordinates already rounded keeps that rounding: the local origin cannot recover what the caller lost.
- **Moving the origin back** rounds the kept agents' points once as world coordinates there (checked within 1/512 unit at 32,768).
- **No bench run changes:** Demo's showcases are arranged in the constructor around the world's origin and Terrain arranges nothing, so the switch is a no-op in every experiment; the measurement confirms it (identical runs and fingerprints).
- **Open: Terrain's floating origin.** The design's step 9 also rebases Terrain by whole chunks when the player walks far out. Not done here: it needs the passing plans moved (their lanes are world points inside Kinetra's `PassingCoordinator`, which has no way to shift them; ending the plans at a rebase would change runs), terrain generated relative to the origin's chunk, and the ghost camera shifted in the presentation. No finding pins it today (a player reaches 32,768 units only after hours of walking). Left to the coordinator.
- **For i4sim:** the same idea is the design's floor coordinates: a floor moved by the metamorphic transform keeps its offset as the floor's origin instead of adding it to every position, so a moved floor runs bit for bit as the unmoved one; positions that enter or leave the simulation convert once at the boundary.

https://claude.ai/code/session_01PNJvEnJVnyRNnTsVELKv6j

---
_Generated by [Claude Code](https://claude.ai/code)_
