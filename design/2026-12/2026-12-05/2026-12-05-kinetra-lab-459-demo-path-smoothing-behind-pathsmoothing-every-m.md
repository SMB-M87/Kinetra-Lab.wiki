# Demo: path smoothing behind pathSmoothing, every method reported (#247 step 5)

*Pull request [SMB-M87/Kinetra-Lab#459](https://github.com/SMB-M87/Kinetra-Lab/pull/459), merged 2026-12-05 from `feat/demo-path-smoothing`.*

Step 5 of #247 ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-paths-smoothing#plan-in-pull-requests)): smoothing in Demo, behind the `pathSmoothing` switch, off by default. No re-recording (that is step 13).

## Decisions (settled with the user on 2026-12-04)

- **C:** turning and peak curvature are measured on routes alone, over the agent-ticks of agents whose trip had waypoints left. This amends step 4's measure. Terrain's agents wander by steering and have no routes, so these two metrics pool by log ratio where defined, with a continuity of 0.001 rad per unit.
- **B:** Demo's choice under the switch is `funnel_catmull_rom` followed by pure pursuit. `paths.json`'s candidate runs it.
- **Turning gate:** turning per unit on routes is gated *better* beyond 5 %, and peak curvature stays at 10 %.
- **Bottleneck:** find the cause of +8 % turning and +26 % contacts and fix it here; contact episodes may rise nowhere.

## Bottleneck, and what came up on the way

- **Bottleneck's cause:** Demo's `route_target()` skips every waypoint in sight. On a sampled spline it cut towards the corners of the gap. Pure pursuit follows the curve instead, and fixes it: Bottleneck turning −33 %, contact episodes 8.07 → 5.13 per run [−4.23, −1.53].
- **A new contact source in Corridor (+0.27 per run, significant):**
  - Cause: an agent pushed into a wall's clearance envelope gets an outward departure from `Navigation::path()`. The Catmull-Rom spline through that small kink bowed the whole 28-unit leg, and pursuit held the agent against the wall, where it could not give way.
  - Fix: the departure leg stays as planned and smoothing starts where it ends, so a curve never bends back towards the surface the mover leaves. Corridor is back to 0.

## Changes

- **`RoutePlanning`** in `labs/demo/include/demo/world/route.h`:
  - plans with `Navigation::path()`, then smooths with `kinetra::smooth_path()` unless the method is `none`
  - corridor: the navigation's grid points as cell centers (`TerrainStreamer::corridor_grid()`)
  - samples half a resolution apart; fillet radius `turn_radius(max_speed, max_acceleration)`
  - clearance test: `Navigation::clear`; a departure leg is kept as planned
  - follows the route by `route_target()`, or by pure pursuit when `pursuit` is set
  - adds each plan's fallbacks to a counter
- **Where it applies:** `Agent` (commanded travel and route-wander legs) and `PlayerWalker` get overloads on `RoutePlanning`. The tick builds the planning from `Tuning::paths`, and `Simulation::smoothing_fallbacks()` adds the fallbacks up.
- **`Tuning::paths`** (`PathSettings`): `smoothing` (`none` by default) and `pursuit` (off by default). Like #245's geometry switches, only a bench variant sets them.
- **Bench variant:** `{"paths": {"pathSmoothing": "<method>", "pathFollowing": "visible"|"pursuit"}}`.
- **Demo's bench metrics:** turning and peak curvature are measured on routes alone and pool by log ratio where defined.
- **Experiments:** `paths.json` (`smoothed` = funnel_catmull_rom + pursuit); `paths-methods.json` (every method, with and without pursuit).
- The Kinetra pointer already records Kinetra main (`d03eb7d`), so it does not change.

## Results (2026-12-04, Linux, GCC, Release, 30 seeds of 60 s)

`paths.json`, today's routes against Demo's choice: every gate passes, exit 0, *equivalent*, *every gate passes*.

| Gate | Change [95 %] | Verdict |
| --- | --- | --- |
| Turning on routes, better beyond 5 % | −8.7 % [−9.3, −8.2] | better |
| Peak curvature on routes, better beyond 10 % | −12.4 % [−13.1, −11.7] | better |
| Path length per leg | −0.9 % | not worse |
| Tier 1 | 0 against 0 | not worse |
| Contact episodes | −6.8 % [−17.4, +3.3] | not worse |
| Legs per minute | +6.5 % [+5.9, +7.0] | not worse |

Waiting falls 76 %. Per scenario, today → Demo's choice:

| Scenario | Turning | Peak curvature | Contact episodes [interval of difference] | Legs/min |
| --- | --- | --- | --- | --- |
| Maze | 0.297 → 0.240 | 1.264 → 0.802 | 0.90 → 1.33 [−0.13, +0.97] | 22.5 → 24.0 |
| Doorway | 0.056 → 0.048 | 0.317 → 0.190 | 0 → 0 | 42 → 42 |
| Corridor | 0.033 → 0.028 | 0.095 → 0.122 | 0 → 0 | 48 → 60 |
| Crossing | 0.009 → 0.009 | 0.027 → 0.027 | 0 → 0 | 66 → 66 |
| Circle | 0.060 → 0.060 | 0.340 → 0.340 | 0 → 0 | 96 → 96 |
| Bottleneck | 0.159 → 0.107 | 1.194 → 0.729 | 8.07 → 5.13 [−4.23, −1.53] | 68.0 → 79.9 |
| Chaos | 0.139 → 0.148 | 1.129 → 1.165 | 1.43 → 1.63 [−0.43, +0.80] | 433.8 → 434.2 |
| Fleet | 0.419 → 0.424 | 1.912 → 1.877 | 0 → 0 | 2021 → 2065 |
| Swarm | 0.250 → 0.261 | 1.036 → 1.038 | 8.40 → 9.23 [−0.80, +2.27] | 3178 → 3492 |
| terrain-24 | no routes | no routes | 2.67 → 2.67 | no legs |

**Notes:**
- **Turning stays below the design's 10 %, so the gate asks 5 %.** It falls where the route decides it: Maze −19 %, Doorway −15 %, Corridor −15 %, Bottleneck −33 %. It does not fall in Crossing and Circle (straight routes) or in Fleet, Swarm and Chaos, where agents on routes turn because of avoidance and quarter-second formation legs.
- **Contacts rise on average, within their intervals.** No scenario has more contact episodes beyond its interval, but Maze, Chaos and Swarm have more on average.

All methods (`paths-methods.json`, 3,900 runs) are tabled in Demo's README under *Paths*. Pursuit alone, without smoothing, gives turning −6.1 %, peak −10.0 % and contacts −21.6 % [−36.5, −7.8]; `catmull_rom` with pursuit is the only one past −10 % on turning (−10.3 % [−10.8, −9.8]), but Maze's contact episodes rise beyond their interval.

## Verification

- `ctest --preset dev -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_metamorphic:|_bench_adapter:|_bench_smoke$|_inspector_trace)|^kinetra_bench_standard:demo'`: 214/214 passed. This includes the characterizations and the standard recording, so the switch off is bit for bit.
- New tests:
  - `paths` variant parsing and its faults.
  - `none` plays with the same fingerprint as the default, while smoothing changes the run and turns less in Maze.
  - Every method over a `Navigation` ends at the route's goal with every segment clear; a start inside the envelope keeps its departure; the player's walk follows by pursuit.
  - The pooling and continuity of the route metrics.
- Tidy is clean, `check_math.py` finds nothing new and `check_docs.py` resolves every link.
- `paths.json` and `paths-methods.json` were run in Release.

https://claude.ai/code/session_01PNJvEkoLaz4vH8x1Wg2SX2

---
_Generated by [Claude Code](https://claude.ai/code)_
