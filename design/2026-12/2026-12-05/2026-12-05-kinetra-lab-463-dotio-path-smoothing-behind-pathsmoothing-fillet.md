# Dotio: path smoothing behind pathSmoothing, fillets with pursuit (#247 step 6)

*Pull request [SMB-M87/Kinetra-Lab#463](https://github.com/SMB-M87/Kinetra-Lab/pull/463), merged 2026-12-05 from `feat/dotio-path-smoothing`.*

Step 6 of #247 ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-paths-smoothing#plan-in-pull-requests)): smoothing in Dotio for pursuers and recovery (*Smoother pursuit*), behind the `pathSmoothing` switch, off by default. No re-recording (that is step 13).

> **Decided with the user on 2026-12-05:** pursuit success and pursuit duration are gated *not worse* within 5 %, not 1 %. Their per-seed spread is about ±3 %, which no 1 % margin can pass at 30 seeds.

## Goals

- **Switch and scope:** the same form as Demo (`paths.pathSmoothing` + `pathFollowing`), on every route an enemy follows. Off, everything stays bit for bit.
- **Lessons from Demo:**
  - turning and curvature are measured on route-following ticks alone
  - smoothing starts after the departure leg
  - pursuit is used where it helps
- **Method:** Dotio's default is chosen on the figures, and every method is reported.
- **Acceptance:** `paths.json`'s gates pass (turning better beyond 5 %, peak curvature beyond 10 %, the rest not worse), and the metamorphic relations hold.

## Changes

- **`EnemyTuning::paths`** (`PathSettings`): `smoothing` (`none` by default) and `pursuit` (off by default). `validate()` checks the method.
- **`smooth_route()`** in `labs/dotio/include/dotio/navigation/route.h`:
  - smooths with `kinetra::smooth_path()` over the grid's cells (corridor `{Grid::origin, cell_size}`), samples half a cell apart
  - clearance: `WeightedGrid::clear` with the enemy's radius as half extents
  - fillet: the turn radius of the pursuit push at its settling speed
  - a start whose footprint is not clear keeps its first leg
- **`FollowRoute`:** pure pursuit one cell ahead while more than one waypoint is left; the last waypoint is passed by `PassWithin` as before, so a trip ends where it did.
- **`Enemy::smoothed()`:** wraps every `follow()` of a planned route (pursuit, kamikaze, path wander, shelter, both passing replans) and adds the fallbacks to `Simulation::smoothing_fallbacks()`.
- **Dotio's bench adapter:**
  - the `paths` variant, parsed by the same method names as Demo's, now in `kinetra_lab/testing/path_smoothing_names.h`
  - turning and peak curvature measured on route ticks alone
  - `smoothing_fallbacks` counted
- **Experiments:**
  - `paths.json`: turning gated at 5 %, pursuit success and duration within 5 %, and `smoothed` = `fillet` + pursuit
  - `paths-methods.json` (new): all 13 methods under the same gates
- **Metamorphic test:** every pursuit arena turned, moved and in reverse slots with `fillet` + pursuit.

## Results (2026-12-04, Linux, GCC, Release, 30 seeds of 180 s × 3 difficulties)

All methods against today's routes, pooled, with the 95 % interval. No run had wall overlap.

| Method | Turning on routes | Peak curvature on routes | Path length | Pursuit success | Pursuit duration | Fallbacks/run |
| --- | --- | --- | --- | --- | --- | --- |
| `shortcut` | +8.2 % [+3.0, +13.5] | +32.7 % [+23.8, +42.3] | −0.2 % [−1.7, +1.3] | −0.9 % [−3.8, +1.7] | +0.8 % [−5.4, +7.4] | 0 |
| `funnel` | +13.1 % [+9.2, +17.4] | +15.2 % [+10.6, +20.2] | −0.1 % [−1.8, +1.6] | −1.4 % [−4.0, +1.0] | +1.3 % [−4.0, +7.0] | 1847 |
| `catmull_rom` | −12.7 % [−16.2, −9.2] | −23.6 % [−26.8, −20.4] | +0.4 % [−1.1, +2.0] | −0.2 % [−3.0, +2.6] | −1.9 % [−7.6, +3.9] | 150 |
| `funnel_catmull_rom` | +6.0 % [+2.1, +10.1] | −10.2 % [−13.5, −6.7] | +0.8 % [−0.8, +2.5] | −1.2 % [−4.1, +1.8] | −1.1 % [−7.9, +5.6] | 1804 |
| `chaikin` | −19.9 % [−23.4, −16.3] | −28.2 % [−31.1, −25.1] | −1.2 % [−2.5, +0.2] | −1.4 % [−4.0, +1.4] | +0.8 % [−5.2, +6.6] | 120 |
| `fillet` | +3.8 % [+0.0, +7.7] | +17.4 % [+9.7, +25.4] | −1.4 % [−2.7, −0.1] | +0.1 % [−2.2, +2.7] | −2.2 % [−8.3, +3.9] | 23 |
| `none`, pursuit | +23.4 % [+19.2, +27.9] | +1.4 % [−2.7, +5.6] | −0.2 % [−1.5, +1.2] | −0.6 % [−2.9, +1.6] | +0.4 % [−5.1, +6.0] | 0 |
| `shortcut`, pursuit | +3.6 % [+0.0, +7.7] | +0.6 % [−5.7, +7.9] | −0.6 % [−2.1, +0.9] | −2.1 % [−4.3, +0.1] | +5.8 % [−0.4, +11.7] | 0 |
| `funnel`, pursuit | +19.2 % [+14.7, +23.9] | +4.1 % [−0.7, +9.0] | −0.6 % [−2.1, +0.8] | −0.3 % [−2.8, +2.3] | −0.7 % [−7.3, +5.8] | 1794 |
| `catmull_rom`, pursuit | −21.7 % [−24.8, −18.2] | −42.3 % [−44.5, −39.8] | +0.3 % [−1.2, +1.7] | −1.0 % [−3.5, +1.4] | +0.9 % [−5.8, +7.5] | 156 |
| `funnel_catmull_rom`, pursuit | −4.0 % [−6.8, −0.8] | −33.6 % [−35.9, −31.0] | −0.1 % [−1.6, +1.4] | −0.5 % [−3.2, +1.9] | −1.5 % [−7.3, +4.4] | 1795 |
| `chaikin`, pursuit | −25.3 % [−28.1, −22.2] | −48.1 % [−50.0, −46.1] | −1.9 % [−3.4, −0.4] | −0.3 % [−2.9, +2.3] | −0.0 % [−5.7, +6.2] | 118 |
| **`fillet`, pursuit** | −31.4 % [−33.6, −28.9] | −45.8 % [−47.3, −44.1] | −1.4 % [−2.8, +0.0] | −0.1 % [−2.8, +2.6] | −3.1 % [−9.7, +3.2] | 23 |

**Dotio's choice: `fillet` with pursuit.**
- It turns least, has the fewest fallbacks of the smoothing methods and gives the shortest paths.
- Methods that keep a corner sharp (`shortcut`, `funnel`, pursuit alone) turn more than today's `PassWithin`, which cuts each corner 0.666 cells early.
- The funnel's taut path runs inside the footprint at corners, so about 1,800 of its spans per run fall back.

Per difficulty, today → `fillet` with pursuit:

| Difficulty | Turning (rad/cell) | Peak curvature | Path length per pursuit | Pursuit success | Pursuit (s) |
| --- | --- | --- | --- | --- | --- |
| Easy | 0.338 → 0.209 | 2.066 → 1.108 | 1.126 → 1.112 | 70.9 % → 69.5 % | 4.00 → 3.89 |
| Medium | 0.383 → 0.276 | 2.259 → 1.244 | 1.183 → 1.160 | 91.5 % → 92.2 % | 2.96 → 2.88 |
| Hard | 0.418 → 0.304 | 2.483 → 1.332 | 1.160 → 1.151 | 98.6 % → 98.9 % | 2.06 → 1.97 |

`paths.json` exits 0, *every gate passes*:
- **Better:** turning −31.4 %, peak curvature −45.8 %.
- **Not worse:** path length −1.4 %, wall overlaps 0, pursuit success −0.1 % [−2.8, +2.6] (within 5 %), pursuit duration −3.1 % [−9.7, +3.2] (within 5 %).

## Verification

- `ctest --preset dev -R '^kinetra_dotio(:|_metamorphic:|_bench_adapter:|_bench_smoke$|_cornered_smoke$|_inspector_trace|_bench_standard$)|^kinetra_bench_standard:dotio|^kinetra_demo_bench_adapter:'`: every test passed. This includes Dotio's full standard experiment against its recording, so the switch off is bit for bit.
- New tests:
  - `FollowRoute` pursues and passes the last waypoint.
  - `smooth_route` by every method ends at the goal and crosses no wall; off, it is the planner's route.
  - The `paths` variant parsing and its faults.
  - `none` plays with the same fingerprint as the default, while `fillet` + pursuit changes the run and turns less without wall overlap.
  - The metamorphic relations hold with smoothing on.
- Tidy is clean, `check_math.py` finds nothing new and `check_docs.py` resolves every link.

https://claude.ai/code/session_01PNJvEkoLaz4vH8x1Wg2SX2

---
_Generated by [Claude Code](https://claude.ai/code)_
