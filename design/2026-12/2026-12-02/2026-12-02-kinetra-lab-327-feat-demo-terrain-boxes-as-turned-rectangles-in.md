# feat(demo): terrain boxes as turned rectangles in reciprocal avoidance (recording change)

*Pull request [SMB-M87/Kinetra-Lab#327](https://github.com/SMB-M87/Kinetra-Lab/pull/327), merged 2026-12-02 from `feat/demo-avoidance-rotated-obstacles`.*

## What and why

Refs #237. Demo's adoption of *rotated obstacles in reciprocal avoidance*, the Lab half of SMB-M87/Kinetra#148 (merged, `fde0b30`, which Lab `main` already records). Until now Demo covered every terrain box by hand before reciprocal avoidance saw it: `append_avoidance_circles` turned a rotated box into a row of up to six circles along its long side, each large enough to reach the corners of its part, so the cover bulged out beyond the box's sides and ends. That is geometry without a game rule in an application ([ADR 0019](https://github.com/SMB-M87/Kinetra/wiki/2026-11-29-decision-0019-mechanisms-without-game-rules)); Kinetra's avoidance now takes a turned rectangle as one agent and lets a circle meet it as its shape. *Which* terrain an agent avoids, and when, stays Demo's rule.

Following *Lab's adoption* of Kinetra#148 step by step:

- **`feat(demo): give terrain boxes to reciprocal avoidance as turned rectangles`** (`6cc1e6f`).
  - `PrepareTick::run`: `avoidance.mixed_pairs = MixedPairs::shapes`. Demo's movers stay circles (`bounding_radius`), so only the pairs of a mover and a terrain box change.
  - `local_acceleration`, the reciprocal terrain branch: one non-cooperative `AvoidanceAgent` per terrain body, id `terrain_avoidance_ids + index`, radius `bounding_radius(obstacle)`, and for a box its `half_extents` and `angle`; any other shape stays its bounding circle.
  - Removed: `append_avoidance_circles`, `max_box_circles`, `TickSnapshot::terrain_circles` (`tick.h`), `<cmath>` in `tick.cpp`, and the line `current labs/demo/src/world/tick.cpp raster 1` from `tools/math_check/allowlist.txt` (its `std::ceil` is gone).
  - AIDS: the encounter outline of a terrain box is the box (`Shape::box` with its half extents and angle) instead of a circle of its radius. SENSING keeps a ring per body it took, as under legacy steering: one ring per terrain body (its bounding circle) instead of one per cover circle.
  - Docs: Demo's README (*Steering*), the `EncounterAid::other` contract in `motion_aids.h`.
  - `local_acceleration` also serves `record_steering` (Lab #320) while paused; nothing there changed, and the case *while paused, AIDS and FORCES show the last tick…* passes.
- **`test(demo): record the characterizations with terrain boxes as rectangles (recording change)`** (`7782cc9`). The 14 recorded lines below, nothing else.
- **`docs(media): refresh Demo's captures for terrain boxes in reciprocal avoidance`** (`eed5c32`).

## Recording change

Approved by the user on 2026-12-02. Every one of the 14 runs uses reciprocal avoidance with terrain in range of an agent that avoids terrain itself (one without a route, or holding). There the terrain a mover avoids changes shape: from a row of circles bulging beyond the box to the box itself, rounded by the mover's radius plus the clearance. Movers pass closer to walls and through gaps the cover narrowed, so their trajectories, waypoint counts and `limited` counts move. Agent and body counts are the same in all 14; every state hash changes with its trajectory.

**Every value equals the trial in Kinetra#148's *Lab's adoption* table; none deviates.**

| Recording | Before (`main`) | After (this branch) | Equal to Kinetra#148's trial |
| --- | --- | --- | --- |
| Maze | waypoints 97339, limited 320 | waypoints 96189, limited 187 | yes |
| Corridor | waypoints 25444, limited 724 | waypoints 25388, limited 197 | yes |
| Crossing | waypoints 20218, limited 1432 | waypoints 20302, limited 127 | yes |
| Circle | waypoints 30686, limited 228 | waypoints 30688, limited 20 | yes |
| Chaos | waypoints 119758, limited 2096 | waypoints 112597, limited 1225 | yes |
| Fleet | waypoints 24049, limited 655 | waypoints 24087, limited 208 | yes |
| Swarm | waypoints 61673, limited 8014 | waypoints 61861, limited 5514 | yes |
| Corridor with passing | waypoints 25462, limited 608, plans 28 | waypoints 25290, limited 985, plans 34 | yes |
| Circle with passing | waypoints 27455, limited 2094, formed/ended 14, plans 30 | waypoints 28097, limited 1965, formed/ended 21, plans 44 | yes |
| Terrain with passing | renumbered 69, waypoints 19177, limited 807, formed 5, plans 338, forces/aids 187313 | renumbered 68, waypoints 17507, limited 1515, formed 2, plans 141, forces/aids 187677 | yes |
| The player's route through streamed Terrain with teleports | waypoints 67272, limited 564 | waypoints 68151, limited 834 | yes |
| The player's route through the Maze with a teleport | waypoints 97355, limited 334 | waypoints 96211, limited 187 | yes |
| A dense idle crowd that wanders by steering (crowd summary) | avoidance_limited 3048 | avoidance_limited 3017 | yes |
| A player walking through streamed chunks of steering wanderers (crowd summary) | avoidance_limited 2623 | avoidance_limited 3793 | yes |

The other 9 scene lines (Gravity, Doorway, Bottleneck, the five legacy lines, Doorway with passing, Corridor with passing under legacy steering) and the 2 route-wander crowd summaries are unchanged.

## Media

A full capture (`kinetra_capture <dir>`, every scene, Release, this machine) of `main` (`5b472b1`) and of this branch, compared with `diff -r`:

| Scene | Result |
| --- | --- |
| `demo`, `demo-debug`, `demo-aids`, `demo-clip`, `demo-debug-clip`, `demo-maze-clip`, `demo-corridor-clip`, `demo-crossing-clip`, `demo-circle-clip`, `demo-chaos-clip`, `demo-fleet-clip`, `demo-swarm-clip` | Differ; refreshed with `tools/capture/capture_media.sh build-graphics <these scenes>` and looked at (old against new) |
| `demo-preview` (so `launcher`), `demo-gravity-clip`, `demo-doorway-clip`, `demo-bottleneck-clip`, `launcher-demo-scenarios` | Byte-identical; not refreshed |
| Dotio (all 7), i4sim (all 6 plus the 6 showcase clips), `launcher`, `launcher-difficulty`, `ui-launcher`, `ui-settings`, `ui-inspector` | **Byte-identical** |
| `ui-debug-menu`, `ui-debug-layers` (Kinetra's shared-UI GIFs, recorded in Demo's Doorway and Terrain) | Differ (111 and 167 frames). They live in `external/Kinetra/docs/media`, in Kinetra's repository, so this Lab pull request cannot refresh them; reported to the coordinator, who refreshes them in a Kinetra pull request after this merges |

`demo-aids.png` still shows the agent answering the player; only bystanders near terrain moved. In the Maze clip the player gets further in the same time, since the walls no longer bulge into the corridors.

## Verification

Ubuntu 24.04, GCC 13. Level: Full (Demo logic, media read by `kinetra_capture_tests`, the mathematics allowlist).

- `cmake --preset graphics && cmake --build --preset graphics`: no warnings. `xvfb-run -a ctest -j3` (every test, soak included): 639/640 at the first run; the one failure, `kinetra_i4sim_graphics:the session renders its overlays and handles input and catalog recovery`, passed three times in a row alone (i4sim is untouched by this change, and its captures are byte-identical; it failed under the load of the parallel capture run).
- Before updating the recordings: `ctest -R '^kinetra_demo' -LE soak -E graphics`: exactly the 14 lines above failed, 147/161 passed.
- `cmake --preset dev` (Debug, Lab and engine warnings) and the commands of `python3 tools/verify/verify_impact.py`: built with **no warnings**; `ctest --preset dev -R '(^kinetra_capture:)|(^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_inspector_trace))|(^kinetra_math_check$)'`: **200/200** (one capture case needs `i4sim-blueprints` in the build directory, which only an i4sim target copies; it passed after `ninja kinetra_i4sim_blueprints`)
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 66 allowlisted lines (one fewer).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places. `git diff --check origin/main HEAD`: clean. `clang-format --dry-run --Werror` on the changed `.h`/`.cpp`: clean.
- The capture comparison above.

## Review notes

- **Read the commits one by one.** `6cc1e6f` is the code; `7782cc9` changes only the 14 recorded lines; `eed5c32` only media.
- **Ids.** Terrain bodies now take `terrain_avoidance_ids + index` instead of `+ index * 6 + part`. Ids order the constraints, but terrain ids still sort after every mover's and in loaded order, as before.
- **Why some `limited` counts rise.** In the closed scenes far fewer updates are limited, since the walls no longer bulge into the space the movers use; in the streamed-terrain and passing scenes some rise, where movers now walk close along walls among other movers. Both as Kinetra#148 predicted.
- **SENSING** draws a terrain box as its bounding ring, the convention legacy steering already has; drawing sensed boxes as boxes would be a presentation change of its own.
- **Not here:** Kinetra's `ui-debug-menu.gif` and `ui-debug-layers.gif` (above); `steer` combined with `avoid_collisions` (Kinetra#149) follows in its own pull request.
- Not run here: the Windows builds (CI covers Ubuntu and Windows GCC/Clang).

---
_Generated by [Claude Code](https://claude.ai/code)_
