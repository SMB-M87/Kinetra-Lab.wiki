# refactor(demo): split Scene's state into BodyStore, TerrainStreamer, PlayerWalker and Selection

*Pull request [SMB-M87/Kinetra-Lab#293](https://github.com/SMB-M87/Kinetra-Lab/pull/293), merged 2026-12-02 from `refactor/demo-scene-split-1`.*

## What and why

Refs #239. This is the first slice of step 3 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes)): `Scene` into its classes. Step 3 is too large for one reviewable pull request, so this slice moves out the four parts that own state and depend least on the rest. Each one gets a class, a commit and tests of its own. **No recorded result changes and no capture changes.**

`Scene` had 29 data members. 10 of them move into 4 classes, so 23 remain. `Scene`'s public API does not change: its queries forward to the new parts, and no caller changes.

- **`refactor(demo): hold the world's bodies and their rebuild in a BodyStore`.** `demo::BodyStore` (`world/body_store.h`) now holds what was `world_`, `moving_body_count_` and `player_`, together with the rebuild that streaming and `arrange` use:
  - `keep_only(movers)` drops the terrain.
  - `load_terrain(terrain)` makes every body so far a mover and appends the terrain.
  - `remove(discard)` compacts the movers, remaps the player and returns the remap for the agents.
  - `arrange(movers, player, terrain)` replaces every body.
  - Also: `movers()`, `body(id)`, `moving_body(id)` (still throws `std::out_of_range` for terrain), `add`, `set_player`, `set_gravity`, `step`.
  - The design says to keep the rebuild "isolated in a body store" until stable handles replace it.
- **`refactor(demo): walk the player through a PlayerWalker around its RouteFollower`.** `demo::PlayerWalker` (`world/player_walker.h`) holds the player's `RouteFollower` with its settings (`{2 s, 0.4, kept, drops_route}`), `walk_to`'s check for a point that is not finite, the rule that input ends the walk (`yield_to(control)`), and the planner and target policy over the navigation (`advance`). `Scene::steer_player` keeps the steering itself, which belongs to the steering systems of a later slice.
- **`refactor(demo): keep the selected agent in a Selection`.** `demo::Selection` (`world/selection.h`) holds the selected agent's home: `pick(agents, bodies, point)` (the first awake agent within one unit of a click), `index(agents)` (the lookup by home within 0.001 units, which `select_or_target` and `selected_body` use), `holds(agent)` (eviction's exact comparison) and `clear()`.
- **`refactor(demo): stream the terrain and plan over it through a TerrainStreamer`.** `demo::TerrainStreamer` (`world/terrain_streamer.h`) holds `terrain_`, `preview_`, `navigation_`, `loaded_terrain_` and `terrain_index_`. `load(retained, active_view, bodies)` puts the resident terrain behind the movers in the `BodyStore` and rebuilds the index and the navigation (24-unit margin); `arrange(obstacles, area)` validates the area before it changes anything, as before; `loaded()` and `loaded_near(area)` serve the steering and the passing lanes; `sample_preview` and `update` cover the preview and the chunks.
- **Tests.** The new `tests/world_classes_tests.cpp` in `kinetra_demo` has 8 cases, one or more per class, on each class without a scene around it. The characterizations still cover them in use.
- **Docs.** Demo's README: the structure diagram; the file table (4 new rows, the `scene.h` row narrowed); streaming's *Evict* and *Rebuild indexes* steps; the invariant **Mover-first layout**, which `BodyStore` now holds; the tests table. `///` contracts on every new class and member; `Scene`'s class contract names its parts.
- `main` (with #292) is merged in; its tree equaled this branch's base, so the merge changed nothing.

## Decisions

The design settles the classes. This slice takes the choices below, each the option closest to it:

| Decision | Choice | Why |
| --- | --- | --- |
| The cut of this slice | `BodyStore`, `PlayerWalker`, `Selection`, `TerrainStreamer`. Left for later slices: the steering systems, `PassingAdapter`, `ShowcaseRunner`, `Population` and the rename | Each of the four owns its state and calls nothing else in `Scene`. The parts left behind call each other: steering reads passing's targets, passing replans agents' routes, the showcase cancels passing plans, the population is read by all three. Moving them later keeps every commit here a plain Extract Class |
| `Scene`'s public API in this slice | Unchanged: its queries forward to the parts, and no caller changes | The hundreds of uses of `scene.world()`, `scene.agents()` and the rest across tests, the renderer, the inspector and the capture tool move once, with the rename to `demo::Simulation`. At that point the views (as in i4sim's #286) replace the forwards. Changing callers twice would double the review |
| Where the player's body id lives | In `BodyStore` | It is a body id that the store's rebuild remaps, so `remove()` keeps it correct alone. The other holders of body ids (agents) apply the returned remap |
| Where the navigation lives | In `TerrainStreamer` | It is rebuilt only from the loaded terrain, in `load()` and `arrange()`, so it changes with the terrain and with nothing else |
| `populated_`, `view_` and `following_` | Stay in `Scene` | `populated_` records which chunks spawned agents, which is population state and moves with `Population`. `view_` and `following_` are the camera's and stay with `stream()` and `follow()` |
| Who orders streaming | `Scene::stream()` still runs evict → forget chunks → update → populate → load → wake | It reaches every part: bodies, agents, selection, passing, the walk. It moves when `Scene` becomes `demo::Simulation` |
| Recorded forces and aids on a rebuild | `Scene` clears them wherever the bodies are rebuilt, exactly where it did | They belong to the steering, not to the store. The steering systems take them with them |

Nothing in Kinetra changed; `Navigation`, `RouteFollower`, `SpatialGrid` and `World` were enough.

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: **23/23 passed**, `scene_characterization_tests.cpp` untouched.
- `kinetra_demo_crowd_characterization`: **4/4 passed**, untouched.
- **Per-frame hashes.** A scratch harness, built from the characterization's own `add_world`, `add_population`, `add_passing`, `add_showcase` and `add_recorded`, plus the camera, `last_action`, `ticks_run` and the camera target, writes the state's fingerprint after every frame. The runs, in both `WanderMode::steering` and `WanderMode::route`: all 10 authored scenarios and Terrain (32 agents) with seeds {42, 7, 2026}, under reciprocal avoidance (1500 frames) and legacy steering (1200 frames); with seeds {42, 9}: the legacy Terrain script (48 agents, 2400 frames), Terrain passing (48 agents, 2400), the Terrain player route with teleports, selection and lock (24 agents, 2400), the Maze route (2400), and PASSING on Corridor, Crossing, Chaos, Doorway and Circle, each under reciprocal avoidance and legacy steering (1500). Release, base `099ed64` against the branch after **every** refactor commit: **276,610 per-frame hashes, byte-identical** (sha256 `966178ed750c690c…` for both). The harness is in the worker session's scratchpad and is not committed.
- **Captures.** `kinetra_capture` rendered 23 scenes (`launcher`, `launcher-demo-scenarios`, every `demo*` scene and Kinetra's five `ui-*` clips) from the base `099ed64` and from this branch: `diff -r` finds **no difference** (2962 PNG frames).

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged.

- After each refactor commit, in the `release` preset: `cmake --build --preset release --target kinetra_demo_tests kinetra_demo_characterization_tests kinetra_demo_terrain_tests kinetra_demo_passing_tests kinetra_demo_crowd_characterization_tests` and `ctest --preset release -R '^kinetra_demo(:|_terrain|_characterization|_passing|_crowd_characterization)' -j8`: all passed (130 → 133 cases as the unit tests grew); the per-frame hash sweep: identical; `cmake --build --preset dev --target kinetra_demo_logic kinetra_demo_tests` with Lab warnings on: no warnings.
- On the head: `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on): passed, **no warnings**. `ctest --preset dev -LE soak -j6` (whole tree): **551/551 passed** (Demo's share 141). `cmake --preset graphics && cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- Repeated by the coordinating session on `3aab502`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **472/472 passed**.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines (`scene.cpp`'s two raster lines stay in `scene.cpp`).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --base origin/main`: 0 places. `git diff --check origin/main`: clean.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Not run locally: the soak cases (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- **Read the four refactor commits one by one.** Each moves one class; its `scene.cpp` diff is a mechanical rewrite plus one or two functions moved into the class, and its `scene.h` diff swaps the members for the part.
- **`BodyStore::moving_count()` between rebuilds.** After `keep_only()` or `remove()`, and before the next `load_terrain()`, the count is that of the movers that stayed; agents that `add()` appends count only from `load_terrain()` on. This is the old `moving_body_count_` exactly (`populate_chunks` spawns between the two); the contract and a test say so.
- **Order inside `arrange`.** The streamer now takes the obstacles, index and navigation before `end_passing()`, where the old code built the index after the world. `end_passing()` only invalidates routes and reads no terrain, and the area is still validated first, so a throw still changes nothing.
- **Order inside eviction.** The recorded forces and aids are cleared just after the store compacts, no longer after the agents are remapped. Nothing reads them in between.
- **Two comparisons of the selection, kept as they were.** `index()` matches a home within 0.001 units, while `holds()` (eviction) compares exactly. A test pins both; unifying them is a behavior change, left for a later step.
- `scene.h` no longer includes `route_follower.h` or `spatial_grid.h`; `scene.cpp` includes `spatial_grid.h` for the tick's neighbor grid.
- The `BodyStore` contract links the design's stable handles, which replace the rebuild after the split with a new recording (#237).

### Remaining slices of step 3, in order

1. **Steering systems in the pipeline.** `prepare_tick`, `local_acceleration`, `steer_agents` and `steer_player`, with the recorded forces and aids and `avoidance_limited_`, as systems on `kinetra::Pipeline` with a tick context.
2. **`PassingAdapter`.** `passing_`, the coordinator, the events, `coordinate_passing`, `end_passing` and `replan_after`, as a system of that pipeline.
3. **`ShowcaseRunner`.** The showcase, `advance_showcase`, `set_showcase` and the release on a command.
4. **`Population`.** `agents_`, `populated_`, `spawn`, `populate_initial`, `populate_chunks`, `place_agents`, `command_agent`/`target_agents` and eviction's agent side.
5. **The rename.** `Scene` becomes `demo::Simulation` in `demo/simulation.h` in its own commit; `stream()` and `update()` order the parts, and callers move to the component views, so the forwards go.

---
_Generated by [Claude Code](https://claude.ai/code)_
