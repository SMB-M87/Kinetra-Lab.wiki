# refactor(demo): steer a scene tick through systems on kinetra::Pipeline

*Pull request [SMB-M87/Kinetra-Lab#294](https://github.com/SMB-M87/Kinetra-Lab/pull/294), merged 2026-12-02 from `refactor/demo-steering-pipeline`.*

## What and why

Refs #239. The second slice of step 3 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes), [the pipeline](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline)): the steering of `Scene` becomes systems on `kinetra::Pipeline` with a tick context, as Dotio's `GameTick` did in #280. **No recorded result changes and no capture changes.** `Scene`'s public API does not change.

- **`refactor(demo): record the steering's forces and aids in a SteeringRecord`.** Extract Class: `records_forces_`, `forces_`, `aided_`, `aided_body_`, `aids_` and `avoidance_limited_` move into `demo::SteeringRecord` (`world/steering_record.h`): `record_forces`, `record_aids`, `begin_tick(moving_count, selected)` (was the head of `update`), `forget()` (the two clears on a renumbering), the queries, and for the steering `aided(id)`, `start_aids(id)`, `set_forces(id, …)`, `count_limited()`. `Scene`'s queries and setters forward to it. One unit case.
- **`refactor(demo): run a scene tick as systems on kinetra::Pipeline`.** `world/tick.h` holds `TickSnapshot` (was the private `Scene::Tick`), `TickContext` (the tick's `dt`, control, tuning, avoidance model and references to the scene's parts: `BodyStore`, `TerrainStreamer`, the agents, `PlayerWalker`, `SteeringRecord`; plus the snapshot, the agents' targets and the sleeping bodies that the systems hand each other) and five systems: `PrepareTick` (was `prepare_tick`), `NavigateAgents` and `SteerAgents` (`steer_agents`, split at the passing call), `SteerPlayer` (`steer_player`) and `StepWorld` (`World::step` and the sleepers' restore, which were in `update`). `local_acceleration`, `append_avoidance_circles`, `heading_turn_rate` and their constants move to `tick.cpp`'s anonymous namespace. `Scene` holds `TickPipeline = kinetra::Pipeline<TickContext, PrepareTick, NavigateAgents, CoordinatePassing, SteerAgents, SteerPlayer, StepWorld>`; `Scene::update` validates, begins the record, clears the passing events, advances the showcase, then makes a context and runs the pipeline. One unit case runs the systems (except passing) on a hand-built world. The mathematics check's raster line of the avoidance circles moves with its file (`scene.cpp` 2 → 1, `tick.cpp` 1; total unchanged).
- **Docs.** Demo's README: the structure diagram (`SteeringRecord`, `TickPipeline`), the file table (2 new rows), *A tick* names the systems in order, a new invariant **Tick order**, a recipe **A new step in a tick**, the tests table (10 world-class cases). `Scene`'s class contract and `update`'s; `docs/performance.md` names the systems that replaced `Scene::steer_agents` in its profile row. `///` contracts on every new type and member.

```mermaid
flowchart LR
    U["Scene::update: validate · record.begin_tick · clear passing events · showcase"] --> P
    subgraph P["TickPipeline = kinetra::Pipeline&lt;TickContext, …&gt;"]
        direction LR
        A[PrepareTick] --> B[NavigateAgents] --> C["CoordinatePassing (Scene's, PASSING on)"] --> D[SteerAgents] --> E[SteerPlayer] --> F[StepWorld]
    end
    D -. forces, aids, limited .-> R[SteeringRecord]
    E -. forces, aids .-> R
```

## Decisions

The design settles the pipeline and its rules; this slice takes the choices below, each the option closest to it.

| Decision | Choice | Why |
| --- | --- | --- |
| Passing in this slice | Stays in `Scene`; its step is a system of the pipeline, `Scene::CoordinatePassing`, a nested type that calls `coordinate_passing` through `TickContext::scene`. That field is the only bridge and goes when `PassingAdapter` becomes the system (next slice) | Passing runs between the agents' navigation and their steering, so the pipeline needs it as a system now; moving its state and `coordinate_passing` is the `PassingAdapter` slice. A nested type reaches the scene's private passing without a `friend` or a public function, and no type-erased callback enters the context (static polymorphism rule) |
| Where the recorded forces, aids and `avoidance_limited_` live | In a `SteeringRecord` the scene owns; the context references it | Both `SteerAgents` and `SteerPlayer` write it and the views read it between ticks, so it is neither one system's state nor per-tick data |
| What the pipeline covers | The snapshot to physics (six systems); validation, `begin_tick`, clearing the passing events and the showcase stay before `run` in `update` | Those steps belong to the showcase and passing slices (`ShowcaseRunner` then joins the pipeline at its front); `begin_tick` reads the selection before the showcase, as before |
| Physics in the pipeline | `StepWorld`, the last system | The sleepers that `NavigateAgents` fixes are restored after physics; holding both ends of that in the context keeps the tick in one type, as Dotio's pipeline does |
| Holding the pipeline | A member of `Scene` (`tick_`), the context made anew per tick | As Dotio (`Application` holds `GameTick`); the systems hold no state, so a copied scene stays independent |
| Switches | Every system on; Demo offers no way to switch one off; PASSING's setting stays passing's switch | The design's rules; Dotio decided the same. Rows in the debug menu would change captures |
| `reciprocal_avoidance_` | Stays a setting in `Scene`; the context carries its value | It is a setting of the scene the debug menu changes, read by the steering |

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: **23/23 passed**, `scene_characterization_tests.cpp` untouched. `kinetra_demo_crowd_characterization`: **4/4 passed**, untouched.
- **Per-frame hashes.** A scratch harness built from the characterization's own `record`, `add_world`, `add_population`, `add_passing`, `add_showcase` and `add_recorded` (plus camera, `last_action`, `ticks_run`, camera target) writes the state's fingerprint after every frame, the same sweep as #293: `WanderMode::steering` and `route`; all 10 authored scenarios and Terrain (32 agents) with seeds {42, 7, 2026} under reciprocal avoidance (1500 frames) and legacy steering (1200); with seeds {42, 9}: legacy Terrain (48 agents, 2400), Terrain passing (48, 2400), Terrain player route (24, 2400), Maze route (2400), and PASSING on Corridor, Crossing, Chaos, Doorway and Circle, each reciprocal and legacy (1500). Release, base `d3c9b13` against the branch after **every** refactor commit (`62b9765`, and `504381c` before and after formatting): **276,610 per-frame hashes, byte-identical** (sha256 `7bc749b89c9b0354…` for all). The harness is in the worker session's scratchpad and is not committed.
- **Captures.** `kinetra_capture <dir>` (all scenes: launcher, every Demo, Dotio and i4sim screenshot and clip, Kinetra's `ui-*` clips) from a base worktree at `d3c9b13` and from the head: `diff -r` finds **no difference** (4978 PNG frames).

## Verification

Ubuntu 24.04, GCC 13.

- After each refactor commit, `release` preset: `cmake --build --preset release --target kinetra_demo_tests kinetra_demo_characterization_tests kinetra_demo_terrain_tests kinetra_demo_passing_tests kinetra_demo_crowd_characterization_tests` and `ctest --preset release -R '^kinetra_demo(:|_terrain|_characterization|_passing|_crowd_characterization)' -j4`: all passed (133 → 134 → 135 cases); the hash sweep identical; `cmake --build --preset dev --target kinetra_demo_logic kinetra_demo_tests` (Lab warnings on, `-Werror`): no warnings.
- On the head: `cmake --preset dev && cmake --build --preset dev` (whole tree): passed, **no warnings**; `ctest --preset dev -LE soak -j4`: **553/553 passed**. `cmake --preset graphics && cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- Repeated by the coordinating session on `519974f`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **474/474 passed**.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines (one raster line moved from `scene.cpp` to `tick.cpp` with the allowlist).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places. `git diff --check origin/main`: clean.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Mutations of the pipeline's type list, each restored after: `CoordinatePassing` after `SteerAgents` → 5 characterization cases fail; `SteerPlayer` before `SteerAgents` → survives (see review notes).
- Not run locally: the soak cases (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- **Read the two refactor commits one by one.** The first is a plain Extract Class (`scene.cpp` rewrites `forces_[id] = …` into `record_.set_forces(id, …)` and so on). The second moves four functions into `tick.cpp` almost verbatim: `bodies_` → `tick.bodies`, `agents_` → `tick.agents`, `streamer_` → `tick.terrain`, `tuning_` → `tick.tuning`, `tick.snapshot[...]` → `tick.snapshot.bodies[...]`.
- **`TickContext::scene` is a temporary bridge** for `CoordinatePassing` alone, documented as such; the unit case builds a throwaway `Scene` to fill it. The `PassingAdapter` slice replaces the field with the adapter.
- **`SteerAgents` and `SteerPlayer` commute.** Both read only the snapshot and write different bodies and record entries, so swapping them fails no case; the type list keeps the old order.
- **`begin_tick` still reads the selection only under `AidedBodies::selected`**, as before (the caller passes `selected_body()` only then).
- `scene.cpp` no longer includes `avoidance.h`, `spatial_grid.h` or `steering.h`; `scene.h` includes `tick.h` and `pipeline.h`.
- The timing hook (`SystemTimes`) is not used; it fits when a view asks for a time per system.

### Remaining slices of step 3, in order

1. **`PassingAdapter`.** `passing_`, the coordinator, the events, `coordinate_passing`, `end_passing` and `replan_after`, as the pipeline's passing system in place of `Scene::CoordinatePassing`; `TickContext::scene` goes.
2. **`ShowcaseRunner`.** The showcase, `advance_showcase`, `set_showcase` and the release on a command; its advance joins the pipeline at its front.
3. **`Population`.** `agents_`, `populated_`, `spawn`, `populate_initial`, `populate_chunks`, `place_agents`, `command_agent`/`target_agents` and eviction's agent side.
4. **The rename.** `Scene` becomes `demo::Simulation` in `demo/simulation.h` in its own commit; `stream()` and `update()` order the parts, and callers move to the component views, so the forwards go.

---
_Generated by [Claude Code](https://claude.ai/code)_
