# refactor(demo): run the showcase as a ShowcaseRunner system at the tick pipeline's front

*Pull request [SMB-M87/Kinetra-Lab#296](https://github.com/SMB-M87/Kinetra-Lab/pull/296), merged 2026-12-02 from `refactor/demo-showcase-runner`.*

## What and why

Refs #239. The fourth slice of step 3 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes), [the pipeline](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline)). The showcase moves out of `Scene` into `demo::ShowcaseRunner`, which becomes the first system of the tick pipeline; its advance, together with clearing the passing events, leaves `Scene::update` and joins the pipeline. **No recorded result changes and no capture changes.** `Scene`'s public API does not change.

- **`refactor(demo): run the showcase as a ShowcaseRunner system at the tick pipeline's front`.** Extract Class: `showcase_`, `advance_showcase`, the start of the script in `set_showcase` (the agent-count check, hold on arrival, the first legs at once) and the release in `command_agent` move into `demo::ShowcaseRunner` (`world/showcase_runner.h`). Its API: `showcase()`, `start(showcase, agents, passing)`, `stop()` (which `place_agents` calls), `release(index)` (a no-op without a script), and `run(TickContext &)`, the system: it clears the passing events of the last tick, then advances the script by `tick.dt` and cancels the passing plans of the agents it commanded. `TickContext` gains `PassingAdapter &passing` (forward-declared in `tick.h`), which `Scene` fills from `tick_.system<passing_system>()`. `Scene`'s type list is now `Pipeline<TickContext, ShowcaseRunner, PrepareTick, NavigateAgents, PassingAdapter, SteerAgents, SteerPlayer, StepWorld>`, with `showcase_system = 0` and `passing_system = 3`, and a private `showcase_runner()`. `Scene::update` now validates, calls `record.begin_tick` and runs the pipeline. `set_showcase` keeps Terrain's check, then calls `start`. One data member leaves `Scene`. One new unit case; the two cases that build a `TickContext` by hand now pass `.passing`.
- **Docs.** Demo's README: the structure diagram (`TickPipeline *-- ShowcaseRunner`, `ShowcaseRunner ..> Agent : commands`, `ShowcaseRunner ..> PassingAdapter : cancels, clears events`), the takeaway (two systems with state; only the population is left in the scene), the file table (1 new row), *A tick* (the type list starts with `ShowcaseRunner`, a new step 0 *Showcase*), *Showcases* (where the script runs), the invariant **Tick order** and the recipe **A new step in a tick** (both systems with state), the tests table (12 world-class cases). `Scene`'s class contract and `update`'s, the comment over the stateless systems in `tick.h`, and a `///` contract on every member of the new class.
- `main` (with #295) is merged in; the tree is byte-identical to the pre-merge head.

```mermaid
flowchart LR
    U["Scene::update: validate · record.begin_tick"] --> P
    subgraph P["TickPipeline = kinetra::Pipeline&lt;TickContext, …&gt;"]
        direction LR
        S["ShowcaseRunner (script kept between ticks)"] --> A[PrepareTick] --> B[NavigateAgents] --> C["PassingAdapter (plans kept between ticks; PASSING its switch)"] --> D[SteerAgents] --> E[SteerPlayer] --> F[StepWorld]
    end
    S -. "clear_events · cancel via TickContext::passing" .-> C
    X["Scene: set_showcase · place_agents · command_agent"] -. "start / stop / release via tick_.system&lt;0&gt;()" .-> S
```

## Decisions

The design names the class and says its advance joins the pipeline at its front. Each choice below is the option closest to the design.

| Decision | Choice | Why |
| --- | --- | --- |
| Who owns the script | The pipeline: `ShowcaseRunner` is the system itself, held by value in `TickPipeline`; `Scene` reaches it through `tick_.system<showcase_system>()` (private `showcase_runner()`) | Same as `PassingAdapter` in #295. `kinetra::Pipeline` keeps a system's state between ticks, and a copy runs on independently, so a copied scene stays independent |
| How the runner reaches passing | A reference `TickContext::passing` to the pipeline's `PassingAdapter`, filled by `Scene::update` | The showcase's cancels must replan the agents **before** `NavigateAgents`, as before; moving them into `PassingAdapter::run` (after navigation) would change the tick. The reference reaches one system's public API, not `Scene` (unlike #294's `TickContext::scene`). Static polymorphism, no callback |
| Clearing the passing events | In `ShowcaseRunner::run`, before the advance, on every tick with or without a script | It joins the front together with the advance. The order is unchanged (`begin_tick`, clear, showcase), and the showcase's cancels still record no event |
| `begin_tick` | Stays in `Scene::update` before `run` | It reads the selection and sizes the record by the scene's movers, as in #294; the record is not a system's state |
| Terrain's check in `set_showcase` | Stays in `Scene`, which knows the scenario; the runner checks the agent count | The runner knows no scenario. The exceptions are thrown in the same order as before (Terrain first, then the count), before anything changes |
| `release` without a script | A no-op in the runner | `command_agent` no longer asks whether a showcase runs; it releases only an awake agent, as before |
| `Showcase` as three scripts in a `std::variant` | Not in this slice | That is step 4 of #239 |

Nothing in Kinetra changed.

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: **23/23 passed**, `scene_characterization_tests.cpp` untouched. `kinetra_demo_crowd_characterization`: **4/4 passed**, untouched.
- **Per-frame hashes.** The same scratch harness and sweep as #293–#295 (both wander modes; all 10 authored scenarios and Terrain with seeds {42, 7, 2026} under reciprocal avoidance and legacy steering; with seeds {42, 9} the legacy Terrain script, Terrain passing, the Terrain player route, the Maze route, and PASSING on Corridor, Crossing, Chaos, Doorway and Circle). Release, base `f7e533c` against `72567ac` (the one refactor commit, before and after formatting): **276,600 per-frame hashes, byte-identical** (sha256 `63bf0bce95…` for both). The harness is in the worker session's scratchpad and is not committed.
- **Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes: the launcher, every Demo, Dotio and i4sim screenshot and clip, Kinetra's `ui-*` clips) from a clean base worktree at `f7e533c` and from the head: `diff -r` finds **no difference** (4978 PNG frames).

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged.

- After the refactor commit, `release` preset: `ctest --preset release -R '^kinetra_demo(:|_terrain|_characterization|_passing|_crowd_characterization)' -j4` **137/137 passed** (136 → 137); the hash sweep identical; the same set in `dev` (Lab warnings on): 137/137, no warnings.
- On the head: `cmake --preset dev && cmake --build --preset dev` (whole tree): passed, **no warnings**; `ctest --preset dev -LE soak -j4`: **555/555 passed**. `cmake --preset graphics && cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- Repeated by the coordinating session on `0828b57`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **476/476 passed**.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --term advance_showcase --term "clears the passing events" …`: one hit, the README's new step 0, the new correct place. `git diff --check origin/main`: clean.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Mutations, each restored afterwards: in `ShowcaseRunner`, dropping `clear_events`, the cancel, or the release each fails the new unit case (the characterization does not see them, see review notes); `ShowcaseRunner` after `NavigateAgents` in the type list: **19** characterization cases fail; `ShowcaseRunner` after `PrepareTick`: survives (see review notes).
- Not run locally: the soak cases (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- **Read the refactor commit as a move.** `advance_showcase`'s body is `ShowcaseRunner::advance` verbatim (`agents_` → `agents`, `passing_adapter()` → `passing`); `set_showcase`'s tail is `start`; `command_agent`'s `if (showcase_ && agent.active()) showcase_->release(index)` becomes `if (agent.active()) showcase_runner().release(index)`, and `place_agents`' `showcase_.reset()` becomes `showcase_runner().stop()`. The clear and the advance move from `update` into `run`, in the same order.
- **`TickContext::passing` points at a system of the same pipeline.** `PassingAdapter::run` receives a context that refers to itself and does not use that reference; it exists only for the runner, which has to cancel before navigation.
- **`ShowcaseRunner` and `PrepareTick` commute.** The script changes only agents' goals, routes and the passing plans, and `PrepareTick` reads only the bodies and the tuning, so swapping them fails no case; the type list keeps the old order (showcase before the snapshot).
- **The characterization does not see a missing clear, cancel or release on its own.** Events are replaced by every step while PASSING is on, no run turns PASSING off mid-run, a showcase sends only agents that hold (rarely in a plan), and no scripted run commands a showcase agent. The new unit case covers all three, with a follow script.
- `scene.h` includes `showcase_runner.h`; `tick.h` forward-declares `PassingAdapter`.

### Remaining slices of step 3, in order

1. **`Population`.** `agents_`, `populated_`, `spawn`, `populate_initial`, `populate_chunks`, `place_agents`, `command_agent`/`target_agents` and eviction's agent side.
2. **The rename.** `Scene` becomes `demo::Simulation` in `demo/simulation.h`, in its own commit; `stream()` and `update()` order the parts, and callers move to the component views, so the forwards go.

---
_Generated by [Claude Code](https://claude.ai/code)_
