# refactor(demo): run passing as a PassingAdapter system of the tick pipeline

*Pull request [SMB-M87/Kinetra-Lab#295](https://github.com/SMB-M87/Kinetra-Lab/pull/295), merged 2026-12-02 from `refactor/demo-passing-adapter`.*

## What and why

Refs #239. The third slice of step 3 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes), [the pipeline](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline)): passing moves out of `Scene` into `demo::PassingAdapter`, which becomes the tick pipeline's passing system in place of `Scene::CoordinatePassing`; the temporary bridge `TickContext::scene` goes. **No recorded result changes and no capture changes.** `Scene`'s public API does not change.

- **`refactor(demo): run passing as a PassingAdapter system of the tick pipeline`.** Extract Class: `passing_`, `passing_coordinator_`, `passing_events_`, `coordinate_passing`, `end_passing` and `replan_after` move into `demo::PassingAdapter` (`world/passing_adapter.h`), with the passing constants (now in `passing_adapter.cpp`'s anonymous namespace, `replan_after` beside them as a free function over the agents). Its API follows Dotio's `EnemyPassing`: `on()`, `set(on, agents)` (off ends every plan and replans), `plans()`, `events()`, `clear_events()`, `cancel(body, agents)` (a command's or the showcase's new goal), `end(agents)` (before body ids change), and `run(TickContext &)`, the system: while on, it steps the coordinator over `tick.snapshot`, keeps the events, replans the agents whose plan ended and replaces their entries in `tick.targets`; the lane check sweeps `tick.terrain.loaded_near()`, the speeds come from `tick.tuning`. `Scene`'s type list is now `Pipeline<TickContext, PrepareTick, NavigateAgents, PassingAdapter, SteerAgents, SteerPlayer, StepWorld>`; the pipeline holds the adapter by value, and `Scene` reaches it with a private `passing_adapter()` = `tick_.system<passing_system>()` (`passing_system = 2`). `Scene::update` still clears the events before the showcase. `TickContext::scene` and the forward declaration of `Scene` in `tick.h` go. Three data members leave `Scene`. One unit case. The mathematics check's raster line (`std::ceil(motion.horizon / dt)`) moves with its file (`scene.cpp` → `passing_adapter.cpp`; total unchanged).
- **Docs.** Demo's README: the structure diagram (`TickPipeline *-- PassingAdapter`, `PassingAdapter ..> Agent : replans`), the takeaway, the file table (1 new row), *A tick* names `PassingAdapter` among the systems, *Passing* says where the plans live and who ends them (and that the tuning is in `passing_adapter.cpp`), the invariant **Tick order** and the recipe **A new step in a tick** cover a system with state, the tests table (11 world-class cases). `Scene`'s class contract and `passing()`; `///` contracts on every member of the new class.
- `main` (with #294) is merged in; no conflicts.

```mermaid
flowchart LR
    U["Scene::update: validate · record.begin_tick · passing.clear_events · showcase"] --> P
    subgraph P["TickPipeline = kinetra::Pipeline&lt;TickContext, …&gt;"]
        direction LR
        A[PrepareTick] --> B[NavigateAgents] --> C["PassingAdapter (plans kept between ticks; PASSING its switch)"] --> D[SteerAgents] --> E[SteerPlayer] --> F[StepWorld]
    end
    S["Scene: set_passing · command_agent · showcase · arrange · place_agents · eviction"] -. "set / cancel / end via tick_.system&lt;2&gt;()" .-> C
```

## Decisions

The design names the class and the pipeline's rules; this slice takes the choices below, each the option closest to it.

| Decision | Choice | Why |
| --- | --- | --- |
| Who owns the plans | The pipeline: `PassingAdapter` is the system itself, held by value in `TickPipeline`; `Scene` reaches it through `tick_.system<passing_system>()` | "Becomes the pipeline's passing system", and `kinetra::Pipeline`'s contract: a system keeps its state between ticks and a copy of the pipeline runs on independently, so a copied scene stays independent. A separate member plus a thin forwarding system would put a reference to scene state back into the context, which is what this slice removes |
| Reaching the system | A private `passing_adapter()` over a named index `passing_system = 2` | Its return type `PassingAdapter &` makes a wrong index a compile error. No public access: `Scene`'s queries keep forwarding until the rename |
| API shape | Dotio's `EnemyPassing` (`on`, `set`, `end`, `clear_events`, `plans`, `events`) plus `cancel` | One vocabulary for the two passing adapters in Lab; `cancel` is Demo's new-goal case |
| Agents the adapter replans | Passed in as `std::span<Agent>` (from the scene, or `tick.agents` in `run`) | The adapter holds no reference into the scene; the population becomes `Population` in a later slice |
| Clearing the events | Stays in `Scene::update`, before the showcase (`clear_events()`) | Order unchanged; the showcase's cancels record no event, as before. It joins the pipeline's front with `ShowcaseRunner` |
| Events storage | `std::vector` replaced by each step, as before | `kinetra::EventLog` (Dotio's) would be a refactor of its own with no gain here |

Nothing in Kinetra changed.

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: **23/23 passed**, `scene_characterization_tests.cpp` untouched. `kinetra_demo_crowd_characterization`: **4/4 passed**, untouched.
- **Per-frame hashes.** A scratch harness built from the characterization's own `record`, `add_world`, `add_population`, `add_passing`, `add_showcase` and `add_recorded` (plus camera, `last_action`, `ticks_run`, camera target) writes the state's fingerprint after every frame; the same sweep as #293/#294. Release, base `519974f` against the working tree before the commit and against `fdb0626` (the one refactor commit): **276,600 per-frame hashes, byte-identical** (sha256 `663e7d1966054806…` for all three). The harness is in the worker session's scratchpad and is not committed.
- **Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes: launcher, every Demo, Dotio and i4sim screenshot and clip, Kinetra's `ui-*` clips) from a clean base worktree at `519974f` and from the head: `diff -r` finds **no difference** (4978 PNG frames).

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged.

- After the refactor commit, `release` preset: `ctest --preset release -R '^kinetra_demo(:|_terrain|_characterization|_passing|_crowd_characterization)' -j4`: **136/136 passed** (135 → 136); the hash sweep identical; the same set in `dev` (Lab warnings on, `-Werror`): 136/136, no warnings.
- On the head: `cmake --preset dev && cmake --build --preset dev` (whole tree): passed, **no warnings**; `ctest --preset dev -LE soak -j4`: **554/554 passed**. `cmake --preset graphics && cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- Repeated by the coordinating session after merging `main` (tree identical to `f7e533c`), headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **475/475 passed**.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines (one raster line moved from `scene.cpp` to `passing_adapter.cpp` with the allowlist).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --base origin/main`: 0 places. `git diff --check origin/main`: clean.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Mutations, each restored after: `PassingAdapter` after `SteerAgents` in the type list → 5 characterization cases fail; in the new unit case, dropping the target replacement, the replan on `cancel`, or the end on `set(false)` → each fails it.
- Not run locally: the soak cases (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- **Read the refactor commit as a move.** `coordinate_passing`'s body is in `PassingAdapter::run` almost verbatim: `tick.bodies[id]` → `tick.snapshot.bodies[id]`, `bodies_.moving_count()` → `tick.bodies.moving_count()`, `tuning_` → `tick.tuning`, `streamer_` → `tick.terrain`, `passing_coordinator_` → `coordinator_`, `passing_events_` → `events_`. `Scene`'s call sites become `passing_adapter().end(agents_)`, `.cancel(id, agents_)`, `.set(passing, agents_)`, `.clear_events()`.
- **The one system with state.** Every other system is stateless; the README's *Tick order* invariant now says so and that a copy of the scene copies the plans with the pipeline (as the member did before).
- **`world_classes_tests.cpp`** no longer builds a throwaway `Scene` for the context. The new case runs the systems by hand around the adapter, on two agents commanded head-on: off it leaves the targets alone; on it forms one plan with body ids 1 and 2 as movers and replaces targets; `clear_events`, `cancel` (no event, both agents replan) and `set(false)` (plans end, the next tick steps nothing).
- `scene.cpp` no longer includes `clock.h`; `scene.h` includes `passing_adapter.h`.

### Remaining slices of step 3, in order

1. **`ShowcaseRunner`.** The showcase, `advance_showcase`, `set_showcase` and the release on a command; its advance (with clearing the passing events) joins the pipeline at its front.
2. **`Population`.** `agents_`, `populated_`, `spawn`, `populate_initial`, `populate_chunks`, `place_agents`, `command_agent`/`target_agents` and eviction's agent side.
3. **The rename.** `Scene` becomes `demo::Simulation` in `demo/simulation.h` in its own commit; `stream()` and `update()` order the parts, and callers move to the component views, so the forwards go.

---
_Generated by [Claude Code](https://claude.ai/code)_
