# Evo: a speed table, and a tick that costs the population, not its square

*Pull request [SMB-M87/Kinetra-Lab#661](https://github.com/SMB-M87/Kinetra-Lab/pull/661), merged 2026-12-09 from `ccr-22ffa237-lyup3j`.*

## Problem

A tick of Evo cost about the square of the population: each creature's senses, attractor, model to imitate and catch passed over every other creature, each meal over all the food, each move over every rock, and in a settling world each grazer's demand over every creature of its tribe. A world of 1,000 creatures ran 12 times real time, one of 3,000 barely in real time. Steps 1 and 2 of #649: measure it, then make the cost grow with the population.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to measure | `kinetra_evo --speed-table`: the meadow and a settling open world at 100, 300, 1,000 and 3,000 creatures, grown at the lab's density (`evo::crowd_settings()`: area, rocks, food and material scale with the population) | A crowd packed into the 64 × 40 meadow would measure another game; at constant density each creature meets as many neighbors as in the lab's own |
| What the index may change | Nothing: every lookup visits its matches in index order with the same distance test as the pass it replaces (`each_near()` in `world.cpp`) | Speed alone should not change every recorded fingerprint and stored world; keeping them proves the change |
| The index | Kinetra's `SpatialGrid`, rebuilt at each decision (creatures, food, obstacles) and each tick (food, rocks, creatures when there are hunters) | It returns sorted indices, which is what an order-preserving lookup needs; no engine change |
| The nearest point smelled | Searched in squares that double from one cell, started again when nothing lies within the distance looked | Most creatures smell something close; the answer is the same because every point at most as near lies in the square |
| Eating while food is eaten | Pieces are found in the food of the tick's start and followed to where they lie now, then eaten in the order the pass would eat them | The pass fills an eaten piece's place with the last one and looks at it next; the order of `food_` stays exactly as it was |
| A hunter's catch while creatures move | The grazers where the tick found them, widened by the farthest any creature moved so far in it | Exact without assuming a bound on how far a rock or a wall pushes a creature |
| Settling demand | What each tribe's grazers carry, counted once per decision; the grazer that settles is left out and read as it stands | Only that grazer's load changes while it settles |
| Scope of this pull request | Steps 1 and 2 of #649; #649 stays open for parallel worlds, experiments as files and distillation | Those steps share their runner with the observatory (#634) and are a step of their own |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No result changes | Every recorded fingerprint of `world_tests.cpp` and `settling_tests.cpp` (meadow, settling, village, industry, drifting), the stored worlds and the release's world, unchanged | Targeted |
| No result changes in a crowd, where the index does most | New: a hunted crowd with imitation and a settling open crowd (300 each, 1,200 ticks) keep fingerprints recorded with the code before the index | Targeted |
| The decision's lookups equal a pass over all | New: at 12 decisions of a mute crowd of 400 with hunters and rocks, each creature's senses equal `senses_of()` bit for bit, with smell, neighbors and rocks all seen | Targeted |
| A crowd's settings | New: area, food, rocks and material scale; other rules stay; invalid input refused | Targeted |
| The cost grows with the population | `kinetra_evo --speed-table` before and after, in a Release build | Measurement |

## What and why

Part of #649 (steps 1 and 2): a speed table, and an index of places that makes a tick cost about the population instead of its square, without changing any result.

- `kinetra_evo --speed-table [--seed N] [--seconds N]` and `evo::crowd_settings()` in the new `evo/crowd.h`.
- `World` looks up neighbors, attractors, models, sensed obstacles, food to eat, rocks that stop a creature and prey through `SpatialGrid`s, and counts carried loads once per decision.
- Findings, decisions, reference, README and the tests guide describe the table, the index and the measurement.

| World | Creatures | Before: x real time | After: x real time |
| --- | ---: | ---: | ---: |
| meadow | 1,000 | 12.0 | 32.2 |
| meadow | 3,000 | 1.3 | 9.5 |
| open, settling | 1,000 | 12.0 | 28.8 |
| open, settling | 3,000 | 0.8 | 7.8 |

The issue's target, 50 times real time at 1,000 creatures on one core, is not reached yet; the rest of the time is the lookups themselves, the senses and the brains. It stays an open point of #649.

## Release video

- **Title card** A world that can grow
- **Plain narration** A thousand creatures now live thirty times faster than real time, almost three times faster than before, and the world turns out exactly the same.
- **Programmer narration** Every search for neighbors, food, rocks and prey goes through a spatial grid that keeps the order of a full pass, so a tick costs about the population instead of its square, and every recorded fingerprint holds.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '(^kinetra_evo)|(^kinetra_math_check$)' -LE 'soak|slow' -j4`: 204 of 204 passed.
- The crowd fingerprints were computed with the code before the index (the three changed files checked out from `main`) and are the same with it.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new; the two cases of `crowd.cpp` are `exception` lines (a rounded count, a side's square root).
- `python3 tools/tidy/tidy_changed.py --base origin/main` after `cmake --preset tidy`: clean.
- `python3 external/Kinetra/tools/check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py labs/evo/tests`: clean.
- `kinetra_evo --speed-table` in the `release` preset, before and after: the table above and in the findings.
- Not run locally: the graphics suite (no presentation change) and the Windows builds; CI's gate runs both builds.

## Review notes

- Reviewed the final diff against `main`: each lookup's superset (a square widened by a margin for rounding) and the unchanged distance test; the per-tick indices are built after `decide()` and only food is removed during the moves; the carried count holds only from the settle loop to the end of the senses.
- `senses_of()` and `attractor_of()` stay passes over everything, for the window and the tests; a decision uses the index.

Sessions: https://claude.ai/code/session_01X7aQDFE11RVg3Ze6gm7Ay3

---
_Generated by [Claude Code](https://claude.ai/code)_
