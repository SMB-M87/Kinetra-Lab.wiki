# test(demo): one helper header and a recorded characterization of the scene

*Pull request [SMB-M87/Kinetra-Lab#274](https://github.com/SMB-M87/Kinetra-Lab/pull/274), merged 2026-12-01 from `refactor/demo-safety-net`.*

Step 0 of the Demo lane of the [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo): the safety net. Part of #239; the issue stays open for the next steps.

## Problem

`demo::Scene` (29 data members, 45 public functions) is about to be split into `BodyStore`, `TerrainStreamer`, `Population`, `PlayerWalker`, `Selection`, the steering systems, `PassingAdapter` and `ShowcaseRunner`. The split may change no recorded result, and today's recordings cannot show that:

- `kinetra_demo_crowd_characterization` pins only Terrain's crowd under reciprocal avoidance, and hashes only the motion of the moving bodies. Legacy steering, PASSING, the player's route, teleports, the selection and all ten authored scenarios with their showcases have outcome tests, but no recording.
- The suites each kept their own copy of the tick, the overlap limit, the session camera, the arena and the overlap loop, so a split would have to edit every case.

Goals: every part the split moves is pinned by a recorded line that fails when its arithmetic or order changes, and the suites reach the scene through one header. Non-goals: any change to Demo's logic, and the split of `Scene` itself.

## Decisions

The design settled the scope with the user on 2026-11-30: *a characterization of all ten authored scenarios (Gravity included), legacy steering, passing on and the player's route with teleport, each for a fixed number of ticks, and the test helpers in one header, as Dotio's step 0*. The choices below fill that in; none is load-bearing.

| Decision | Choice | Why |
| --- | --- | --- |
| What a line pins | A 64-bit fingerprint of the whole state after every frame: every body of the world with the terrain, every agent with its route and flags, the player's route and goal, the selection, the passing plans and events, the showcase's stops, slots and lure, the recorded forces and aids, the camera, the last action | Each class of the split owns one of these parts; the crowd fingerprint covers only the movers' motion |
| Counts in the line | Before the fingerprint stand counts of what the run exercised (waypoints, plans formed and ended, frames walked, teleports, frames selected and locked, forces and aids), and each case requires the counts it is about | A line cannot pin a run in which its subject never occurred, as in Dotio's step 0 (#216). A changed fingerprint behind unchanged counts points at arithmetic or order |
| Legacy steering | Terrain with a walking player and commanded agents, and Maze, Doorway, Crossing, Chaos and Fleet, with every force and aid recorded | One scenario per kind of showcase (shuttle alone and together, roam, follow), plus streaming; recording covers `steer_forces()` and the aids, which the default runs leave out |
| PASSING | Corridor, Doorway and Circle, Corridor under legacy steering, and Terrain with pairs of agents sent to each other's place while the player walks | Crossing and Bottleneck form no plan in 20 seconds, so they would pin nothing. Terrain covers plans that are active while streaming renumbers the bodies, which is where `BodyStore` and `PassingAdapter` meet |
| The player's route | Through streamed Terrain with teleports from the ghost camera, a second walk, a teleport from the middle of a walk, a cancelled walk, a selected and commanded agent and the camera lock; and through the Maze with a teleport | `PlayerWalker` and `Selection`, with and without streaming |
| The helper header | `demo/testing/scenes.h` replaces `bodies.h`; the target stays `kinetra_demo_testing` | One header, named after what the suites build, as Dotio's `worlds.h` |

The lane's steps after this one, each its own pull request: 1. `RouteFollower` in Kinetra with Demo's two followers on it. 2. `LayerSet` and one gravity. 3. `Scene` into its classes, renamed `demo::Simulation`, the steering as a pipeline. 4. `Showcase`, `Agent`, `DebugPanel`, `Application`.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The new lines repeat | The suite recorded twice gives the same 23 lines; CI runs them on Ubuntu and on Windows with GCC and Clang | Targeted, then CI |
| A line fails when its part changes, where the crowd characterization does not | Five temporary mutations of the logic, each against both suites | Targeted |
| Moving the helpers changes no test | Every Demo suite passes, the four crowd lines unchanged | Targeted |

## What and why

- `labs/demo/tests/include/demo/testing/scenes.h` (replaces `bodies.h`): `tick`, `frame_seconds`, `max_penetration`, `session_camera()`, `wall()`, `mover()`, `arena()`, `position()`, `player_position()`, `deepest_overlap()`, `require_crowd_invariants()`, `add_motion()`, `print_golden()` and `check_recorded()`. The crowd, passing, showcase, scenario and application suites use them instead of their own copies.
- `labs/demo/tests/scene_characterization_tests.cpp`, suite `kinetra_demo_characterization`, 23 cases: the ten authored scenarios, six under legacy steering, five with PASSING, two for the player's route. Each drives a seeded `Application` for 2400 frames of one tick and checks the crowd invariants after every frame.
- Demo's README (the header, the suite, how a refactor reads a line) and the Demo row of `tools/verify/impact.md`.

The logic does not change: the diff touches no file under `labs/demo/src` or `labs/demo/include`.

## Verification

- `ctest --preset dev -R '(^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_inspector_trace))|(^kinetra_verify_impact$)' -j4`: 127 of 127 pass, the five soak cases included, with no warnings. The four crowd lines are unchanged.
- The 23 lines were recorded twice and compared; they are identical. Before recording, every case failed against an empty line.
- Mutation check, each change made temporarily and reverted. In all five the crowd characterization passes 4 of 4:

  | Mutation | Cases of the new suite that fail |
  | --- | --- |
  | `legacy_neighbor_range` 6 to 7 | 8: the six legacy cases, Corridor with passing under legacy steering, and Terrain with passing |
  | `teleport()` keeps the player's velocity | 2: both route cases |
  | The player's route is planned again every 3 seconds instead of 2 | 1: the Maze route |
  | `Showcase::follow_lead` 0.5 to 0.6 | 3: Fleet, Swarm, Fleet under legacy steering |
  | No replan after a passing plan ends | 5: all five passing cases |

- `check_docs.py`, `check_copies.py --base origin/main` and `git diff --check` are clean.
- Cost: the suite runs in about 50 seconds in the Debug `dev` preset on four cores when run alone, the two Terrain cases with recorded aids being the longest.
- Pending: the pull request's CI, which is the Full level and shows the lines on Windows.

## Review notes

- The Terrain route replan mutation is caught only by the Maze case: in Terrain the walks end or are replaced before the two-second replan changes the path. The Maze case covers the timer.
- `add_showcase` reads `slot_target()` and `lure_position(0)` only for Fleet and Swarm, by scenario, because `Showcase` does not say which script it holds. When step 4 turns the three scripts into a `std::variant`, the helper can ask the script instead.
- The passing lanes of a plan are not mixed, only its id, movers, crossing and waiting flags and its events; the agents' routes and motion, which the lanes decide, are.
- Nothing in this change touches the work of the other lanes (`StateMachine`, `EventLog`, `ContactTracker`, `LayerSet`, `Runtime::Impl`).

https://claude.ai/code/session_01X7aQDDRtq2KPQrPqYSgdQF

---
_Generated by [Claude Code](https://claude.ai/code)_
