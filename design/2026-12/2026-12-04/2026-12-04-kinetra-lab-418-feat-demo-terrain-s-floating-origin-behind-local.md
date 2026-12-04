# feat(demo): Terrain's floating origin behind localOrigin (#244 step 9, #381)

*Pull request [SMB-M87/Kinetra-Lab#418](https://github.com/SMB-M87/Kinetra-Lab/pull/418), merged 2026-12-04 from `feat/demo-terrain-floating-origin`.*

## Problem

#414 gave Demo a local origin for arranged layouts. Terrain still computes in world coordinates. A player who travels far out simulates there, and 32,768 units out floats step by 1/256 of a unit, more than the 0.001 contact slop ([#381](https://github.com/SMB-M87/Kinetra-Lab/issues/381), S6 of the [numerical foundation](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#precision-far-from-the-origin)). The design's D8 calls for a floating origin that rebases by whole chunks. This is parts (b) and (c) of step 9, on Kinetra #186 (`PassingCoordinator::translate`, `RouteFollower::translate`, merged, pointer at c9d7f26).

Goal: in Terrain, behind `NumericsSettings::local_origin` (off by default), the simulation computes near its own origin wherever the player goes. The coordinator asked for a metamorphic case for a Terrain run in which the player travels far. With the switch off, every recorded run stays unchanged.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| When | In `stream()`, before eviction, when the player is more than `Simulation::rebase_chunks` = 16 chunks (512 units) from the origin on an axis. The new origin is the player's chunk | Rare (every 16 chunks of travel). At 512 units a float steps by at most 1/32,768 of a unit |
| What moves | Movers by the difference of the two corners. Every loaded terrain body becomes `local()` of its chunk's body in the new frame (`TerrainStreamer::rebase()`), so it equals what a load there gives and keeps its handle. The agents' homes, goals and trips, the walk, the selection, the passing plans and the view are translated (Kinetra's `translate()`). The terrain loads again, which plans every route again, as any load does | A point near the new origin moves exactly; one nearer the old origin rounds once |
| The world boundary | Chunks, the preview and the spot kept free at the start stay in world coordinates, which seed the terrain. The streamer converts areas and bodies (`world()`, `local()`, `blocked()`); the population draws and checks spawn points in world coordinates and places agents relative to the origin | Terrain generation, and so every recording, is unchanged |
| Kinetra | No `World::shift_origin`: the movers and the terrain move through `BodyStore` and `World::body()`, and the world rebuilds its fixed index on the next step | As described to the coordinator; nothing else needed |
| Presentation (c) | `Application::stream()` moves the camera by the same difference and restarts the drawn poses and trails. The renderer draws the ghost preview's chunk bodies through `TerrainStreamer::local()` | A ghost camera keeps looking at the same world |
| `Agent::translate` (from #414) | Now `RouteFollower::translate()`: the route and the replan time stay, instead of a replan | Exact, and arrange() plans every route again anyway |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A rebase keeps the world where it was | `terrain_tests`: `a floating origin moves to the player's chunk and keeps the world where it was`. The player 12 units short of the limit, then 4 past it. By handle, every body the stream kept, mover or terrain, every agent's home and goal, and the walk's goal lie at their world point rounded once in the new frame. The origin is the player's chunk and the view moved | Targeted |
| A run far out that rebased on its way equals one that did not (metamorphic, the player travels far) | `metamorphic_tests`: `with a local origin, a Terrain run far out that rebased on its way runs bit for bit as one that did not`. The player is taken 1,024 chunks out at once, or by way of (600, −18) and (−20000, 5000), with the origin moving at each stop. The last 240 ticks match bit for bit (positions and velocities of every mover). Every coordinate stays below 512 units, against more than 32,768 without the local origin | Targeted |
| The camera follows (c) | `application_tests`: `a floating origin moves the ghost camera with the world it looks at`. The ghost camera pans 600 units, a teleport click there moves the origin, the camera looks at the same world point exactly, and the drawn pose is the exact one | Targeted |
| Switch off: nothing changes | Every Demo suite and characterization; Demo's standard experiment against its recording | Targeted, bench |
| Not worse with the switch on | On against off on seeds 101–130; the convergence check with every switch on | Bench |

## What and why

`NumericsSettings::local_origin` now also gives Terrain a floating origin. Changes:
- `Simulation::rebase()` and `rebase_chunks`; the origin lives in `TerrainStreamer` (`origin()`, `origin_chunk()`, `local()`, `blocked()`, `set_origin()`, `rebase()`).
- `Population` spawns in world coordinates and places agents relative to the origin.
- `translate()` on `Agent`, `PlayerWalker`, `Selection`, `PassingAdapter`, and `BodyStore::translate_movers()`.
- `Application` moves its camera with the origin; the renderer draws the preview in the simulation's coordinates.
- Kinetra pointer at c9d7f26 (Kinetra #186).

Docs: Demo's README (Streaming, relations, invariants, open points, tests) and the bench README.

Part of #381. Part of #244 (step 9).

## Verification

- `ctest --preset dev -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_metamorphic:|_bench_adapter:|_bench_smoke$|_inspector_trace|_arguments:)'` after building every Demo target and `kinetra_demo`: 212/212 passed. The new Terrain metamorphic case takes 3 s in Debug.
- Release, `kinetra_bench`:
  - `standard.json --events --recorded standard.recording.csv`: *Every run equals the recording*.
  - On against off (Demo's standard scenarios, seeds 101–130): *equivalent*; all 300 pairs equal in every compared column, the event fingerprint included.
  - `convergence.json` with every switch on: 120 and 240 *equivalent* to 480, 60 *worse* (legs −1.2 % [−1.9, −0.5]); all 1,200 runs equal to those of #414 in every compared column.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new. `check_docs.py`: all links resolve. `clang-format` on the changed files.
- CI: pending on the head. The renderer change is presentation (Full): CI's graphics build covers it, not built locally.

## Review notes

- **Not bit for bit against the run without the local origin.** A run that rebases near the world's origin rounds differently from the move on: the run without the local origin computes at a few hundred units, this one near zero. Measured with a probe (Release, 22 teleport stops of 30 units, one second apart): one agent is 1e-4 apart one tick after the rebase, more than 0.01 after 76 ticks, and at most 0.30 units apart. That is Terrain's crowd parting as under any change of rounding, so it is not a test. The exact relation is the one far out, where both runs evicted everything.
- The coordinate on the old side of the origin rounds once at a rebase (a y of 0.65 becomes 32.65 when the origin moves to −32). The test checks within half a float step.
- No experiment takes the player far enough, so the switch changes no bench run (measured). A bench variant that walks far would need a scripted player in Terrain.
- `TerrainStreamer::rebase()` looks each loaded body's chunk up again; if a chunk had been evicted without a load in between, the body moves by the offset instead. `stream()` rebases before it updates the chunks, so that path is not reached.
- The renderer change is not built locally (the graphics preset needs a display); CI covers it.

---
_Generated by [Claude Code](https://claude.ai/code)_
