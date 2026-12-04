# feat(demo): replan off a route behind replanOffRoute, so Doorway converges at 60 (#244)

*Pull request [SMB-M87/Kinetra-Lab#421](https://github.com/SMB-M87/Kinetra-Lab/pull/421), merged 2026-12-04 from `feat/demo-route-terrain-avoidance`.*

## Problem

Demo's convergence check fails at 60 ticks per second through Doorway alone. Doorway completes 36 legs a minute against 42 at 120 to 480, in every seed. At 60, reciprocal avoidance pushes agent 3 off its route before the door. An agent on a route avoids only movers (the route keeps its own clearance from terrain), so it steers straight at its next waypoint, runs into the door frame and needs about a second to come free ([Demo's convergence](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/demo/README.md#convergence)).

The user decided (2026-12-04, #244): route agents get local terrain avoidance, or replan after avoidance pushed them off their route. It is a model change behind a `NumericsSettings` switch, off by default, which step 11 turns on in the re-recording.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Which of the two | **Replan off a route** (`NumericsSettings::replan_off_route`, bench `replanOffRoute`) | Measured both on Doorway (30 seeds, every other switch on). Local terrain avoidance for every route agent made 60 equal to 480 by slowing **every** rate to 36 legs: the door frame narrows the opening for avoidance. Replanning keeps 42 at 120 and 480 and brings 60 to 41.97 |
| When an agent is off its route | Terrain blocks a circle of its bounding radius plus the motion's clearance, swept straight from where it stands to its next waypoint (`sweep_circle` against the loaded terrain near the sweep), checked in `NavigateAgents` before its navigation | A first version used `Navigation::clear`, whose 0.85 planning envelope is stricter than the body. It replanned agents passing close to the frame and cost 120 a leg in some seeds (−1.0 %) |
| How often | At most every `Agent::off_route_replan_seconds` = 0.25 s after the trip's last plan (`Agent::replan_off_route()` invalidates the route only then) | An agent pressed off its route for several ticks does not plan every tick. In seconds, so the same at every tick rate. Gaps of 0 and 0.1 s measured worse at 120 or 60 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Pushed off its route behind a wall, the agent plans again in that tick; pushed back every tick, it plans again only a quarter second later; off, it does not | `terrain_tests`: `an agent pushed off its route plans again once terrain blocks its way, at most every quarter second` | Targeted |
| Doorway at 60 ticks per second completes the rounds of 480 | `bench_adapter_tests`: `with replanning off a route, Doorway at 60 ticks per second completes the rounds of 480`. Seed 1: 36 legs without, 42 with, 42 at 480 | Targeted |
| Switch off: nothing changes | Every Demo suite and characterization; Demo's standard experiment against its recording | Targeted, bench |
| The convergence check with every switch on | `convergence.json` (now with `replanOffRoute`), plus 100 independent seeds of 120 against 480 | Bench |
| The model change elsewhere | On against off at 120, Demo's standard scenarios, seeds 101–130 | Bench |

## What and why

- `NumericsSettings::replan_off_route` (off by default).
- `way_clear()` and the check in `NavigateAgents`; `Agent::replan_off_route()` and `Agent::off_route_replan_seconds`.
- The bench key `replanOffRoute`, on in `convergence.json`.
- Docs: Demo's README (a tick, the Doorway finding, the convergence table with the switch, open points, tests) and the bench README.

Part of #244.

## Verification

- `ctest --preset dev -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_metamorphic:|_bench_adapter:|_bench_smoke$|_inspector_trace)'`: 208/208 passed (after the fix to `every_switch`).
- `kinetra_bench` (Release):
  - `standard.json --events --recorded standard.recording.csv`: *Every run equals the recording*.
  - Doorway alone, 30 seeds, against 480 with every switch on: 60 *equivalent* (41.97 against 42 legs, −0.1 % [−0.3, 0.0]); 120 *equivalent* (42); 60 without the switch *worse* (36, −14.3 %).
  - `convergence.json` with every switch on: 60 *inconclusive* (legs +0.5 % [−0.3, +1.4], Fleet's +4.2 % formation race; contact episodes −23.6 % [−33.6, −13.4]; before: *worse*, legs −1.2 %); 120 *inconclusive* on contact episodes (−15.6 % [−25.5, −6.0]; legs −0.2 % [−0.9, +0.6]); 240 *equivalent*.
  - 120 against 480 on 100 independent seeds (101–200): *equivalent* on every gate, contact −0.3 % [−5.0, +4.5]. Without the switch: −5.2 % [−9.8, −0.6]. The 30-seed *inconclusive* at 120 is the gate's noise in Maze, Bottleneck and Chaos, with one or two episodes a run.
  - On against off at 120 (standard scenarios, seeds 101–130): **better**; tier 1 equivalent, contact episodes +4.0 % [−3.0, +10.7] inconclusive, legs −0.4 % [−0.9, 0.0] equivalent, waiting −26.5 % [−42.0, −13.3] better.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`: all links resolve. `clang-format` on the changed files.
- CI: pending on the head.

## Review notes

- Waiting at 60 against 480 grows with the switch (+44.8 % [+19.1, +68.7], reported, not a gate); at 120 and 240 it is inconclusive.
- The check costs a circle sweep per awake agent on a route per tick, against the terrain near the sweep only.
- The branch is named after the first option; the change is the second.
- Independent of #418 (floating origin): it touches other lines of the README and the bench README's switch list, which conflict in one line at most.

---
_Generated by [Claude Code](https://claude.ai/code)_
