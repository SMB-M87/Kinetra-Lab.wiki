# refactor(demo): keep the agents and their spawning in a Population

*Pull request [SMB-M87/Kinetra-Lab#297](https://github.com/SMB-M87/Kinetra-Lab/pull/297), merged 2026-12-02 from `refactor/demo-population`.*

## What and why

Refs #239. The fifth slice of step 3 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes)). The agents and where they spawn move out of `Scene` into `demo::Population`. After this slice every part of the scene has a class of its own; only the rename to `demo::Simulation` is left. **No recorded result changes and no capture changes.** `Scene`'s public API does not change: `agents()`, `place_agents`, `command_agent`, `target_agents` and `maximum_agents` forward to the population.

- **`refactor(demo): keep the agents and their spawning in a Population`.** Extract Class: `agents_`, `populated_`, `spawn`, `populate_initial` (the constructor's twelve "already populated" chunks move with it), `populate_chunks`, the forgetting of populated chunks in `stream`, `place_agents`' validation and replacement, `command_agent`/`target_agents` and eviction's agent side move into `demo::Population` (`world/population.h`). Its API:
  - `agents()` (const and mutable `std::span`), `populated()`, `maximum_agents = 1200` (`Scene::maximum_agents` is now an alias).
  - `populate_initial(count, seed, bodies)`, `populate_chunks(active_view, terrain, bodies, terrain_dropped)`, `forget_chunks(retained)`.
  - `add(body, home, seed)` for the authored layouts, `place(ids, seed, bodies, passing)`, `evict(discard, remap, selection)`.
  - `command(index, destination, passing, showcase)`, `command_all(destination, passing, showcase)`.
  - `wake(area, bodies)` (every agent's `update_visibility`) and `invalidate_routes()`.
  - `TickContext::agents` is now a `std::span<Agent>` instead of a `std::vector<Agent> &`; every system already only indexed and iterated it.
  - Two data members leave `Scene` (`agents_`, `populated_`), one joins (`population_`); `Scene::spawn`, `populate_initial`, `populate_chunks` and `keep_only` go. Three new unit cases.
- **`docs(demo): the population in Demo's README`.** The structure diagram (`Scene *-- Population`, `Population *-- "0..1200" Agent`, `Population ..> BodyStore : spawns, drops terrain`, `Population ..> ShowcaseRunner : releases on a command`), the takeaway (every part has its class; the rename is next), the file table (1 new row), streaming's *Evict*, *Forget chunks* and *Populate* steps, the invariant **Mover-first layout**, the tests table (15 world-class cases). `Scene`'s class contract names the population; a `///` contract on every member of the new class.
- `main` (with #296) is merged in; its tree equaled this branch's base, so the merge changed nothing.

```mermaid
flowchart LR
    St["Scene::stream"] -->|"evict: remap, selection"| P[Population]
    St -->|"forget_chunks · populate_chunks · wake"| P
    X["Scene: place_agents · command_agent · target_agents · arrange_scenario"] --> P
    P -->|"spawns, drops terrain before the first spawn"| B[BodyStore]
    P -->|"end / cancel plans"| PA[PassingAdapter]
    P -->|"release on a command"| SR[ShowcaseRunner]
    U["Scene::update"] -->|"TickContext::agents (span)"| T[TickPipeline]
```

## Decisions

The design names the class; each choice below is the option closest to it.

| Decision | Choice | Why |
| --- | --- | --- |
| Who drops the terrain before the first chunk's spawn | The population calls `BodyStore::keep_only` with a copy of the movers itself; `Scene` forgets the recorded forces and aids once, when streaming rebuilt the bodies (`changed \|\| added`) | The population must not know the `SteeringRecord`. Before, `Scene::keep_only` forgot the record and dropped the terrain together; nothing reads the record between the drop and the new spot (spawning reads only the bodies). `Scene::keep_only` goes |
| How a command reaches passing and the showcase | `Population::command(index, destination, PassingAdapter &, ShowcaseRunner &)`, `command_all` the same | References to two systems' public APIs, as `ShowcaseRunner::start` takes the `PassingAdapter` (#296); no callback. The dependency runs one way: Population → ShowcaseRunner → PassingAdapter |
| `place_agents` | The population validates, ends the old agents' plans in the `PassingAdapter` and replaces the agents; `Scene` then stops the showcase and clears the selection | The plans must end with the old agents, before they are replaced, as before. Stopping the showcase and clearing the selection read no agent, so they may follow the replacement |
| Eviction | `Scene::evict_distant` keeps choosing the movers to discard, ending the plans, the store's removal and forgetting the record; `Population::evict(discard, remap, selection)` drops the agents (and the selection that held one) and remaps the rest | Choosing by the retained area is the scene's streaming; the agent side is the population's |
| `arrange`'s check of the agents | Stays in `Scene`, reading `population_.agents()` | It is `arrange`'s validation before anything changes, next to the player check |
| Where the initial chunks are marked | In `populate_initial`, after the spawns | The constructor marked them after adding the player and loading empty terrain; the set is read by nothing in between |
| `TickContext::agents` | `std::span<Agent>` | The population does not hand out its vector; no system adds or removes agents during a tick |
| The rename to `demo::Simulation` | Not in this slice | Nothing had to move with the population |

Nothing in Kinetra changed.

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: **23/23 passed**, `scene_characterization_tests.cpp` untouched. `kinetra_demo_crowd_characterization`: **4/4 passed**, untouched.
- **Per-frame hashes.** The same sweep as #293–#296 (both wander modes; all 10 authored scenarios and Terrain with seeds {42, 7, 2026} under reciprocal avoidance and legacy steering; with seeds {42, 9} the legacy Terrain script, Terrain passing, the Terrain player route, the Maze route, and PASSING on Corridor, Crossing, Chaos, Doorway and Circle). Release, base `0828b57` against `b10784f` (the one refactor commit, before and after formatting): **276,600 per-frame hashes, byte-identical** (sha256 `b73c0b4f05510ace…` for both). The harness is in the worker session's scratchpad and is not committed.
- **Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes) from a clean base worktree at `0828b57` and from the head: `diff -r` finds **no difference** (4978 PNG frames).

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged.

- After the refactor commit, `release` preset: `ctest --preset release -R '^kinetra_demo(:|_terrain|_characterization|_passing|_crowd_characterization)' -j4` **140/140 passed** (137 → 140); the hash sweep identical; `cmake --build --preset dev --target kinetra_demo_logic kinetra_demo_tests` (Lab warnings on): no warnings.
- On the head: `cmake --preset dev && cmake --build --preset dev` (whole tree): passed, **no warnings**; `ctest --preset dev -LE soak -j4`: **558/558 passed**. `cmake --preset graphics && cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- Repeated by the coordinating session on `8a7b4a2`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **479/479 passed**.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --base origin/main --term "the scene applies the remap" --term "population still lives in the scene"`: 0 places. `git diff --check origin/main`: clean.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Mutation, restored afterwards: `Population::populate_chunks` without dropping the terrain before its first spawn fails **3** characterization cases (Terrain under legacy steering, Terrain with passing, the player's route through Terrain) and the new chunk case.
- Not run locally: the soak cases (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- **Read the refactor commit as a move.** `Population::spawn`, `populate_initial` and `populate_chunks` are `Scene`'s bodies verbatim (`bodies_` → `bodies`, `streamer_.terrain()` → `terrain`); `command` is `command_agent`'s body with `passing_adapter()` → `passing` and `showcase_runner()` → `showcase`; `evict` is `evict_distant`'s `erase_if` and remap loop.
- **The agents' seed in `populate_initial`.** `spawn` took `streamer_.terrain().seed()`; `populate_initial` now passes its spawn terrain's seed. Both are the constructor's `seed`.
- **Order in `stream`.** The movers are copied only when the streamer or eviction changed something; the population copies them itself before its first spawn otherwise, from the same unchanged store. The record is forgotten after populating instead of before, once; nothing reads it in between.
- **Order in `place_agents`.** The showcase stops and the selection clears after the new agents exist instead of before; neither reads an agent.
- **Population's unit cases** run without a scene: a chunk populates once with its new bodies right behind the movers (the terrain dropped) and again once forgotten; the initial population and its twelve chunks; placement rejected before it changes anything, commands reaching only awake agents, eviction dropping an agent with its selection and remapping the rest.
- `scene.h` includes `population.h` and no longer `<set>`; `scene.cpp` no longer includes `<algorithm>`, `<cmath>`, `<random>` and `random.h`.

### Remaining slices of step 3

1. **The rename.** `Scene` becomes `demo::Simulation` in `demo/simulation.h`, in its own commit; `stream()` and `update()` order the parts, and callers move to the component views, so the forwards go.

---
_Generated by [Claude Code](https://claude.ai/code)_
