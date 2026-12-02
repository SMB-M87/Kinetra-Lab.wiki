# refactor(dotio): follow routes through kinetra::RouteFollower

*Pull request [SMB-M87/Kinetra-Lab#290](https://github.com/SMB-M87/Kinetra-Lab/pull/290), merged 2026-12-02 from `refactor/dotio-route-follower`.*

## What and why

Refs #237. Stacked on #289 (base `refactor/dotio-maze-uniform-index`). This is the issue's Dotio step after the maze shuffle: `dotio::Route` is replaced by `kinetra::RouteFollower` (SMB-M87/Kinetra#139), in a pull request of its own, as the [program decision](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-program) asks for a replacement that may change a recorded result. **Result: no recorded result changes**, bitwise, in every update of 72 runs (see *Recording change*). There is therefore no new recording to approve, only this finding. *Optimization 5* (#247, any-angle pursuit through `route_target`) is a later step and not part of this one.

Until now every enemy kept a `dotio::Route` (a vector of waypoints with a cursor), and `state.cpp` passed waypoints by hand in `steering_point`. With this change:

- **Commit 1, `test(dotio): pin how an enemy passes waypoints and keeps its route after a failed plan`** (nothing recorded changes; on the old API). Two cases for rules the recordings do not pin: *an enemy passes each waypoint within its reach and its trip ends with the last one* (it steers toward the last waypoint in the update it passes it, then has no route), and *a pursuer whose target moved where no route leads keeps the route it had* (and plans again at the next decision). Both pass before the replacement.
- **Commit 2, `refactor(dotio): follow routes through kinetra::RouteFollower`** (nothing recorded changes).
  - `Enemy::route` is a `kinetra::RouteFollower` in place of `dotio::Route path`.
  - `route.h`: `route_settings` (infinite replan interval, arrival distance 0, `ReplanGoal::kept`, `FailedReplan::keeps_route`) and the target policy `PassWithin{reach}`, Dotio's waypoint rule: the next waypoint is passed once closer than the reach and the one after it taken; waypoints in sight are not skipped. `plan_route` and `plan_shelter` return `std::vector<Vec2>`; the `Route` class goes.
  - The AI plans in its own code, as before, and starts a trip with `follow(route)` only for a route it found; `stop()` replaces `clear()`. `steering_point` calls `advance(position, delta, PassWithin{reach})` and stops the follower once the last waypoint is passed.
  - Readers (passing, inspector, presentation, tests, benchmark) read `route.following()`, `*route.goal()` and `route.route()`.
  - The two new cases are translated to the new API; the first also checks `PassWithin` alone.

## Decisions

- **Dotio's own waypoint rule as the target policy, not `route_target`.** The issue and *Optimization 5* (#247) put any-angle pursuit (skipping waypoints in sight) in a later step; Kinetra's design names "Dotio passes a waypoint within a reach on its own grid" as the policy this follower must fit. So `PassWithin` is the old `steering_point` rule exactly, and Optimization 5 swaps one policy for another on the same follower.
- **The AI keeps deciding when to plan; the follower never plans or arrives by itself.** Kinetra#139's design maps Dotio to "infinite interval" and "`follow(route)` for the shelter search". The AI plans with `plan_route`/`plan_shelter` and calls `follow(route)` only for a non-empty route, which is the old "a failed plan keeps the old route". Using `head_for(target)` + `replan()` instead would set the goal to the new target even when the plan fails, so the "target left the route's last cell" check would stop retrying: a behavior change. `replan()` is therefore not used and the replan policies never apply; the settings still say what Dotio's AI does with a failed plan.
- **An enemy follows a trip exactly while its route has a waypoint left.** Dotio's arrival is passing the last waypoint, so `arrival_distance` is 0 and the state that passes it calls `stop()`. That keeps the old meaning of "empty route" (`following()` replaces `!path.empty()`) and makes the goal always the route's last waypoint, the old `destination()`. The passing replans keep their old rule: an enemy whose passing plan ended follows its new plan even when empty, which ends its trip, as `path = plan_route(...)` did.
- **Field name `route`.** Dotio's design says `Enemy` holds "its body, AI state, bow and route"; `RouteFollower::route()` gives `enemy.route.route()` only where the waypoints themselves are read (size, drawing, inspector).
- **An enemy at a nonfinite position steers by no route.** `RouteFollower::advance` throws for a nonfinite position; one bad enemy must not stop the game loop (the rule of #287's neighbor index). Before, such an enemy steered toward a waypoint with a NaN force. No recorded run has one.

## Recording change

| Recording | Before (#289, `6cfe7aa`) | After (`bf9b456`) | Cause |
| --- | --- | --- | --- |
| Terrain, seeds 42 / 7 | `0x147bf0c5182a4869` / `0x2b222c83e697421b` | unchanged | Not touched |
| Fingerprint seed 42, Medium, 30 s | `0x554d8d0ba828357a` | unchanged | See below |
| Characterization seeds 7 / 8, Hard, PASSING + path wander (hashes routes too) | `0x6ba8cd83429dc836` / `0x8e16f4c83013cf2a` | unchanged | See below |
| Inspector traces, behavior smoke | pass | pass | Debug and Release |
| Dotio media (`dotio`, `dotio-preview`, `dotio-debug`, `dotio-settings`, `dotio-aids`, `dotio-clip`, `dotio-debug-clip`) and `launcher` | – | byte-identical after a re-render | Nothing to commit; the debug captures draw the routes |
| Behavior benchmark, 20 seeds × 120 s | steering `77c2360ca454cc48 be6e54a758884dae 45872aa5c98ada43`, path `43811e332c7f67ff 79ae597b81fc121b 165ec4bbddd33110` | unchanged | Every statistic identical; only the cornered-enemy timing lines differ |

**Why nothing changes.** Every operation maps one to one: `PassWithin` is the old pass-within-reach arithmetic (`length(next − position) < reach`), erasing the front waypoint replaces advancing a cursor, `follow(route)` on success replaces the assignment, `stop()` replaces `clear()`, and `stop()` after the last waypoint keeps "no route" meaning what it meant. No floating-point operation is added, removed or reordered.

**Measured, not assumed.** The fingerprint rounds to 1/64 px, so the comparison was bitwise: a harness hashed the raw bits of every float after **every update** (player position, velocity, health, kills, resets; every active enemy's slot, position, velocity, fear, wander heading, frozen flag, whether it follows a route, its goal, every remaining waypoint and its passing target; passing events; arrows, bolts; crates with velocity) in **72 runs**: seeds 1–12 × Easy/Medium/Hard × steering/path wander (path with PASSING), 60 s each, the fingerprint's scripted commands. Before vs after: **0 of 72 runs differ, in no update.** The runs observed 3,638,762 waypoints in 732,292 enemy-updates with a route.

Temporary instrumentation (not committed) in the same 72 runs: 729,639 steering points, 1,478 trips ended by passing the last waypoint, 4,333 pursuit/kamikaze plans, 34 replans after a passing plan ended, 325 shelter routes. **No plan failed** in these runs, so the "a failed plan keeps the trip" rule is pinned by the new case only: the mutation that drops the trip on a failed plan keeps the fingerprint and characterization and fails only the new case and *a recovering enemy and a pursuer head-on pass in agreed lanes and both arrive without contact*.

**Effect on the game:** none, since every recorded run and the benchmark are bitwise or statistically identical.

**Performance:** release benchmark, 5 seeds × 60 s, three alternating runs. Before: 21.5k / 22.8k / 22.9k UPS. After: 22.3k / 22.7k / 21.7k UPS. No measurable difference.

## Verification

- `cmake --build --preset dev` (whole tree, Lab and engine warnings on): passed, no warnings.
- `ctest --preset dev -R '(^kinetra_capture:)|(^kinetra_dotio(:|_behavior_smoke$|_inspector_trace))|(^kinetra_launcher:)|(^kinetra_math_check$)'` (verify_impact's set): 120/120 passed (118 before; two new cases). `ctest --preset dev -LE soak`: **536/536 passed**.
- After commit 1 alone (old API): `ctest --preset dev -R '^kinetra_dotio:'` 73/73.
- Release: `ctest --preset release -R '(^kinetra_dotio(:|_behavior_smoke$|_inspector_trace))'`: 76/76 passed. Repeated by the coordinating session on `bf9b456`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **457/457 passed**.
- `cmake --build --preset graphics` and `xvfb-run ctest --preset graphics -L graphics`: **59/59 passed** (software Mesa).
- `xvfb-run tools/capture/capture_media.sh build-graphics dotio dotio-preview dotio-debug dotio-settings dotio-aids dotio-clip dotio-debug-clip launcher`: all files byte-identical, nothing to commit.
- The bitwise sweep (72 runs, before vs after: identical) and the instrumentation above; harness in the worker session's scratchpad, not committed.
- `kinetra_dotio_behavior_benchmark --seeds 20 --seconds 120 --wander steering|path` before and after: identical apart from the timing lines.
- Mutation checks: without `stop()` after the last waypoint, the new first case, the characterization and *no enemy stands still…* fail; with a failed plan dropping the trip, the new second case and one passing case fail.
- `route.cpp`, `state.cpp`, `passing.cpp` and `dotio_tests.cpp` compiled at `-O3 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` with GCC, `route.cpp` also with Clang: clean (the `erase(begin())` `-Warray-bounds` false positive from Kinetra#139 does not occur; `PassWithin::operator()` is out of line).
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines (unchanged; the reach comparison moved from `state.cpp` to `route.cpp` and is not a case).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --base origin/main --term dotio::Route --term Enemy::path --term path.remaining`: no place names them; `git grep --recurse-submodules 'dotio::Route\b\|Enemy::path\b'`: nothing.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Not run locally: the soak run (`-L soak`; the 20-seed benchmark covers it) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- **The expectation of the program does not hold here:** the refactor program expected Dotio's replacement to need a new recording "since their waypoint rules differ". With Dotio's rule as the follower's target policy, it changes no bit. The rule change (any-angle pursuit) is #247's.
- **`RouteFollower` needed nothing new.** Dotio uses `follow(route)`, `advance(position, dt, target)` without a planner, `stop()`, `following()`, `goal()` and `route()`; `replan()`, `head_for()`, `arrive()` and the replan time are unused (infinite interval).
- `PassWithin` erases from the front of a `std::vector` instead of moving a cursor: linear in the route length, as Kinetra#139's review notes said; routes are short and the benchmark shows no cost.
- `Enemy` grows by about 30 bytes (settings, optional goal, replan time); 666 slots.
- Docs: Dotio's README (glossary *Route*, the file table, *Following* in *How the AI states use navigation*, a new invariant **Trips**, *Change how an enemy plans or follows a route*, the open point on waypoints in sight now pointing to `route_target` over the `WeightedGrid` and #247, the test table 61 cases). `///` contracts on `route_settings`, `PassWithin`, `plan_route`, `Enemy::route`, `steering_point`, `steer_wander`.
- Stacked on #289: once #289 merges, this pull request is retargeted to `main`.

---
_Generated by [Claude Code](https://claude.ai/code)_
