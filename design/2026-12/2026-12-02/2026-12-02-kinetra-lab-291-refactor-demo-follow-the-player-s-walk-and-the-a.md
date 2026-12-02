# refactor(demo): follow the player's walk and the agents' trips through kinetra::RouteFollower

*Pull request [SMB-M87/Kinetra-Lab#291](https://github.com/SMB-M87/Kinetra-Lab/pull/291), merged 2026-12-02 from `refactor/demo-route-follower`.*

## What and why

Refs #239. This is step 1 of the Demo lane ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo)). Kinetra's half, `kinetra::RouteFollower`, merged in SMB-M87/Kinetra#139 and is already in Lab's pointer. This pull request is Demo's half: both route followers that Demo wrote by hand now run on it. **No recorded result changes**: all 23 characterization lines are the same, and 234,600 per-frame state hashes are bitwise identical before and after.

Until now `Scene` kept the player's walk as `player_path_`, `player_goal_` and `player_replan_`, and `Agent` kept `route_`, `goal_` and `replan_in_`. Both replanned, passed waypoints and checked arrival by hand around `route_target`.

- **Commit 1, `test(demo): pin how the player's walk and an agent's trip keep their goal and replan time`.** Nothing recorded changes, and the cases are written against the old API. Three cases pin rules the characterization does not:
  - A dormant agent keeps its goal and replan time, and plans its trip again on waking.
  - An agent that found no wander leg tries again after the replan time, or at once when invalidated.
  - The player's walk keeps its goal through a replan, and a walk to a nonfinite point returns false and ends the walk.
  - All three pass before the replacement.
- **Commit 2, `refactor(demo): follow the player's walk and the agents' trips through kinetra::RouteFollower`.** Nothing recorded changes.
  - New `demo/world/route.h` holds `route_planner(navigation)` (`Navigation::path`) and `visible_route_target(navigation)` (`route_target`). These are the planner and the target policy that both followers pass in.
  - `Scene::player_walk_` is a `RouteFollower` with `{2 s, 0.4, ReplanGoal::kept, FailedReplan::drops_route}`:
    - `walk_to` → `follow(position, destination, planner)`.
    - The tick → `advance(...)`, then `arrive()`, so the player still steers in the tick it arrives.
    - Player input, teleport and `arrange` → `stop()`; `stream` → `invalidate()`.
    - `player_path()` and `player_goal()` read `route()` and `goal()`.
  - `Agent::trip_` is a `RouteFollower` with `{2 s, 0.6, ReplanGoal::route_end, FailedReplan::drops_route}`. Commanded travel and each wander leg are trips:
    - `retarget` → `head_for` (the displayed route stays).
    - A chosen wander leg → `follow(route)`.
    - Arrival → `arrive()` before the step.
    - Sleep → `drop_route()`; `invalidate_route` → `invalidate()`.
    - Holding, steering wander and a failed leg choice end the trip (`leave_trip`).
    - The tick → `advance(position, dt, planner, target)`. In the tick a leg is chosen it is `advance(position, 0, target)`, so the new leg's 2 s are not counted down twice.
  - A new case: an agent ignores a command to a point that is not finite.
  - Docs: Demo's README (glossary *Trip / walk*, file table, the player's walk, *Replan* and *Arrival* rows, a new invariant **Trips**, terrain test table now 31 cases). `///` contracts on `Agent` (class, `goal`, `route`, `replan_in`, `retarget`, `invalidate_route`, `update_visibility`, `leave_trip`, settings), on `Scene::walk_to` and the walk's settings, and on `route.h`.

## Decisions

- **Two followers with Demo's own settings and the planner and policy passed in, as Kinetra#139 mapped Demo.** The player's walk matches the Kinetra test "a follower with arrival after the step matches a walk written by hand". An agent's trip matches "…arrival before the step matches travel written by hand". Both use `route_target` over `Navigation`. Nothing Demo-specific moved into Kinetra.
- **Agent still reports the replan time outside a trip (`idle_replan_in_`).** The characterization fingerprints `Agent::replan_in()` in every frame for every agent. Before this pull request one timer kept counting in every active tick, also while an agent holds, steers or failed to choose a leg. A `RouteFollower` has a replan time only while it follows a trip, and `stop()` freezes it. To keep every line unchanged, `Agent` keeps that value outside a trip and sets it on each trip end (`leave_trip`). This is the option closest to the design that changes no recording:
  - Inside a trip, the goal, route, replan time and arrival are the follower's alone.
  - The idle value also drives "a failed leg choice retries at once after invalidation", as before.
  - Behavior depends on it only through that retry. Its other values are reported, never read.
  - The alternatives were a recording change (needs approval and its own pull request) or a Kinetra change (a follower that counts time while it follows nothing), which no other consumer needs. Step 4's `Agent` rewrite (five flags → one enum) can drop it together with a deliberate recording change.
- **Nonfinite destinations.** `RouteFollower` throws on a nonfinite point.
  - `walk_to` checks first and returns false, as before (the old planner returned no route), and ends the walk.
  - `Agent::retarget` now ignores such a destination, as a dormant agent ignores any command. Before, the agent stopped wandering and stood for 20 s heading for NaN, with `goal()` NaN. No input path reaches this (clicks come from `Camera2D::screen_to_world`, showcases use finite stops). This is the one contract change, pinned by the new case.
- The waypoint rule stays `route_target`'s, and arrival distances, intervals and the order of operations are unchanged, so no float result moves.

## Recording

All 23 lines of `kinetra_demo_characterization` are unchanged. `ctest --preset dev -R '^kinetra_demo_characterization:'` gives **23/23 passed**, and `scene_characterization_tests.cpp` is not touched. `kinetra_demo_crowd_characterization` passes unchanged as well.

The fingerprint does not round: floats enter by `bit_cast`. To go beyond the 23 lines, a scratch harness hashed the whole recorded state after every frame:

- What was hashed: `add_world`, `add_population`, `add_passing`, `add_showcase`, `add_recorded`, the camera, `last_action`, `ticks_run` and the camera target. Each agent's `goal`, `replan_in`, flags and route are included, as are the player's route and goal.
- The runs, 160 in total, each in both `WanderMode::steering` and `WanderMode::route`:
  - All 11 scenarios × seeds {42, 7, 2026}, with reciprocal avoidance (1500 frames) and under legacy steering (1200 frames). Terrain has 32 agents.
  - With seeds {42, 9}: the legacy Terrain script (48 agents, 2400 frames), the Terrain player route with teleports, selection and lock (24 agents, 2400), Terrain passing (32 agents, 2400), the Maze route (2400), and PASSING on Corridor, Crossing and Chaos (1500).
- Release build of `origin/main` vs this branch: **234,600 per-frame hashes, byte-identical files** (sha256 prefix `4ddefce241eab4bf` for both).
- The harness lives in the worker session's scratchpad and is not committed.

**Performance:** Release, the 160-run sweep, three alternating runs. Before: 25.2 / 25.1 / 27.0 s. After: 26.3 / 25.9 / 26.8 s. The ranges overlap, so there is no measurable difference.

## Verification

- `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on): passed, no warnings.
- verify_impact's set: `cmake --build --preset dev --target kinetra_demo_tests kinetra_demo_terrain_tests kinetra_demo_crowd_tests kinetra_demo_crowd_characterization_tests kinetra_demo_characterization_tests kinetra_demo_passing_tests kinetra_demo` and `ctest --preset dev -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_inspector_trace)' -LE soak`: **129/129 passed** (before the nonfinite-retarget case was added; the terrain suite rerun with it: `ctest --preset dev -R '^kinetra_demo_terrain:'` **31/31**).
- `ctest --preset dev -LE soak -j4` (whole tree): **540/540 passed**.
- After commit 1 alone, on the old code: `ctest --preset dev -R '^kinetra_demo_terrain:'` **30/30**.
- Repeated by the coordinating session on `e83310b`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **461/461 passed**.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places. `git grep --recurse-submodules 'player_replan_\|player_path_\|player_goal_'`: nothing.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Not run locally: the soak cases alone (`-L soak`), the graphics build and `presentation_tests` (`-L graphics`; the renderer only reads `player_path()` and `agent.route()`, whose types are unchanged), media capture (the motion is bitwise identical, so the captures cannot change), and the Windows builds. CI covers Ubuntu (incl. graphics tests and smoke runs) and Windows GCC/Clang.

## Review notes

- `idle_replan_in_` is the one piece of the old timer that stays; see *Decisions*. Check the transitions in `advance_navigation`:
  - `replan_left = replan_in() - dt` is the old `replan_in_ -= dt`. Outside a trip it is committed to the idle value; inside one `advance()` computes the same `replan_in_ - dt`.
  - Arrival reads the goal before `arrive()` stops the trip.
  - A hold started by the time limit leaves the trip in the hold branch.
- Equal floats by construction: `distance(goal, position)` is `length(goal - position)`; `advance(position, 0, target)` after choosing a leg keeps its replan time exactly 2; `route_target` of an empty route is the position, which is what `advance()` returns for an empty route or no trip.
- Kinetra's `docs/engine/navigation.md` and `tests/route_follower_tests.cpp` still say Demo's followers are "written by hand". The tests are the hand-written models; a Kinetra docs touch-up could note Demo now uses the follower. Left alone here (Kinetra repository).
- The `RouteFollower` API was enough: `follow(route)`, `follow(position, destination, planner)`, `head_for`, `advance` (both forms), `arrive`, `stop`, `drop_route`, `invalidate`, `goal`, `route`, `replan_in`, `following`. Only `replan()` and `replan_due()` are unused.
- `Agent` grows by a `RouteFollower` (settings, optional goal, vector, float) in place of vector + float.

---
_Generated by [Claude Code](https://claude.ai/code)_
