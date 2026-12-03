# refactor(i4sim): follow waypoints through kinetra::RouteFollower

*Pull request [SMB-M87/Kinetra-Lab#342](https://github.com/SMB-M87/Kinetra-Lab/pull/342), merged 2026-12-03 from `refactor/i4sim-route-follower`.*

## What and why

Refs #237. The last step of the issue: i4sim's waypoints through `kinetra::RouteFollower`, after i4sim's split (#241: #336, #339, #340). As in Dotio (#290), i4sim's own waypoint rule becomes the follower's target policy, and the simulation keeps deciding when a mover plans and when it arrives. **Result: no recorded result changes**, bitwise, in every tick of 924 runs (see *Recording change*). There is no new recording to approve.

Until now `Mover::route` was a `std::vector<Vec2>`, and `follow_route` (a mover) and `steer_corridor_recovery` (corridor recovery's retreat) each passed waypoints in a loop of their own. With this change:

- **Commit 1, `test(i4sim): pin how a mover passes the waypoints of its route`** (old API). The recordings show the effect of the rule, not the rule: alone on the h-crossing floor a mover passes each waypoint within `waypoint_reach_mm` of where it stood with the leg beyond it clear, one at a time, never its last and never one merely in sight, and its trip ends at its goal. Passes before the replacement.
- **Commit 2, `refactor(i4sim): extract the waypoint rule into the target policy PassWithinReach`.** `PassWithinReach<Shortcut>` in `routing.h` states the rule once, in the shape of a `RouteTargetPolicy`, with the shortcut check that a mover on a MAKE WAY trip adds (`MakeWay::shortcut_clear`) as a parameter; both loops call it. The conditions keep their order.
- **Commit 3, `refactor(i4sim): follow a mover's route through kinetra::RouteFollower`.**
  - `Mover::route` is a `kinetra::RouteFollower` with `route_settings` (model.h): infinite replan interval, arrival distance 0, `ReplanGoal::kept`, `FailedReplan::keeps_route`.
  - Writers: every `m.route = plan` is `m.route.follow(plan)` (goals, replan after sustained lack of progress, passing's restore, MAKE WAY's install, route recovery's detour); `follow(empty)` stops, which is the old empty route, so the lifecycle reads `following()`. A replan and a recovery still assign only a route they found, so a failed replan keeps the route. `m.route.clear()` at arrival and after a make-way brake is `stop()`.
  - Passing waypoints: `m.route.advance(position, 1, PassWithinReach{...})` at the end of `follow_route`, where the loop was. A position that is not finite skips it: no waypoint was within reach of one before either, and `advance` would throw.
  - Readers (traffic, passing, MAKE WAY, stall and right-of-way observation, steering target and arrival, inspector, drawing, tests) read `route.route()`.
- **Commit 4, `refactor(i4sim): follow corridor recovery's retreat through kinetra::RouteFollower`.** `CorridorRecovery::route` is a follower too: `follow(route)` when the recovery starts, `advance(position, 1, PassWithinReach<>{...})` each tick, target and arrival from `route()`.
- **Commit 5, docs**: i4sim's README (concept *Route, trip*, `PrepareRoutes`, invariant **Trips**, a row in *Changing this module*), the architecture's Routing row, the test guide (152 cases, a *Routes* area).

## Decisions

- **i4sim's waypoint rule as the target policy, not `route_target`.** Skipping waypoints in sight would change routes and recordings; this step is bit for bit. Another policy on the same follower can change it later, with a new recording.
- **The simulation keeps deciding when to plan and arrive; the follower never plans or ends a trip.** i4sim replans after `replan` steps only when the mover also made no progress for `obstruction` steps, skips that on a detour or a MAKE WAY trip, and its counter is compared with the *current* `PerTickSettings::replan`, which `configure_motion` can change mid-trip. A follower's `replan_interval` is fixed at construction and counts down unconditionally in `advance`, so using it would differ after a step change. Hence an infinite interval and i4sim's own counter (`RouteProgress::replan`), as Kinetra's design names it: "i4sim plans again only once a mover is blocked". `replan()`, `head_for()`, `arrive()` and the replan time are unused; the replan policies document what the simulation does.
- **`Mover::destination` and `MoverLifecycle` stay.** The destination outlives a trip (idle, unreachable, parking checks read it) and after a route-recovery detour the route ends within `same_point_mm` of it, not on it; the arrival snaps to the destination. The follower's goal is the route's last waypoint and is not read. A mover follows a trip exactly while it is `moving()` (invariant *Trips*).
- **Corridor recovery's retreat is a follower too**: it is a trip along waypoints with the same rule; one policy for both.
- **Field name `route`**, as in Dotio (`enemy.route.route()` where the waypoints are read).
- **`recover_route` and the Navigation cell are untouched** but for `m.route = route` → `m.route.follow(route)` and the reader of the progress measurement; Kinetra#152's adoption is a separate step awaiting approval.

## Recording change

None. Measured, not assumed:

| Check | Result |
| --- | --- |
| 12 golden lines, pressure lines (Debug and Release) | unchanged |
| `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --events --recorded labs/i4sim/sweeps/standard.recording.csv` (Release) | `Every run equals the recording` |
| Standard sweep vs a sweep of `main` (`--compare`, with event logs) | `Every run equals the earlier sweep's, but for the times` |
| **Per-tick bitwise harness**, `main` (`7cd4bb9`) vs this branch: every tick, every mover's position, velocity, acceleration, destination, lifecycle, goal source, hold, detour, contact, coordination flags, product, distance and every waypoint of its route, plus completed products; runs of `standard`, `head-on`, `make-way`, `convergence` and `convergence-profiles` | **924 runs, 151,850,000 ticks, 6.96 × 10⁹ waypoint-ticks: 0 runs differ in any tick** |
| i4sim captures (`i4sim`, `-debug`, `-aids`, `-preview`, `-clip`, `-debug-clip`, six showcase clips) and `ui-inspector`, `ui-debug-layers`, `ui-debug-menu`, `ui-settings`, rendered from `main` and from this branch | byte-identical, nothing to commit |

**Why nothing changes.** Every operation maps one to one: `PassWithinReach` is the old loop with its conditions in their order; erasing the front waypoint inside the follower is the old erase; `follow(plan)` replaces an assignment (and an empty plan stops, the old empty route); `stop()` replaces `clear()`. No floating-point operation is added, removed or reordered.

**Performance:** standard sweep, 400 runs, Release, four threads: 384.5 s of runs on `main`, 375.8 s on this branch (wall 100.6 s / 98.5 s). No measurable difference.

## Verification

- `cmake --build --preset dev` (whole tree, Lab and engine warnings on): no warnings.
- `ctest --preset dev -LE soak`: **584/584 passed**. After commits 2, 3 and 4 each: `ctest --preset dev -R '^kinetra_i4sim' -LE soak` 275/275. After commit 1 alone (old API): the new case passes.
- `cmake --build --preset graphics` and `xvfb-run ctest --preset graphics` (soak and graphics included): **644/644 passed**.
- The changed `.cpp` files at `-O3 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` with GCC, four of them also with Clang 18: clean.
- Mutation: `PassWithinReach` without the reach condition fails the new case (6 assertions).
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 60 allowlisted lines. `check_docs.py`: all links resolve. `check_copies.py --base origin/main`: nothing. `check_test_input.py` over the test directories: clean. `clang-format --dry-run --Werror` on the changed files: clean.
- Not run locally: the Windows builds; CI covers them.

## Review notes

- **`RouteFollower` needed nothing new.** i4sim uses `follow(route)`, `advance(position, dt, target)` without a planner, `stop()`, `following()` and `route()`.
- `PassWithinReach` is a template in a header (the MAKE WAY shortcut is a lambda); Dotio's `-Warray-bounds` false positive for `erase(begin())` does not occur at `-O3` with GCC.
- `Mover` and `CorridorRecovery` grow by the follower's settings, optional goal and replan time (about 30 bytes each).

---
_Generated by [Claude Code](https://claude.ai/code)_
