# refactor(demo): Scene becomes demo::Simulation, read through its parts' views

*Pull request [SMB-M87/Kinetra-Lab#298](https://github.com/SMB-M87/Kinetra-Lab/pull/298), merged 2026-12-02 from `refactor/demo-simulation-rename`.*

## What and why

Refs #239. The last slice of step 3 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [shared concepts](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#shared-concepts), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes)). The headless world takes the name every lab uses, `demo::Simulation` in `demo/simulation.h`, and its callers read the parts through views, as i4sim did in #286, so `Scene`'s forwards go. **No recorded result changes and no capture changes.** Step 3 is complete with this pull request.

- **`refactor(demo): rename Scene to demo::Simulation in demo/simulation.h`** (`8e46c0e`). Mechanical: `demo/world/scene.h` → `demo/simulation.h`, `src/world/scene.cpp` → `src/simulation.cpp` (git sees both as renames), `class Scene` → `class Simulation`, `Application::scene()`/`scene_` → `simulation()`/`simulation_`, every caller in Demo, its tests, the capture scenes and the tour. The prose of Demo's headers and sources that named the scene names the simulation. No function, member or behavior changes.
- **`refactor(demo): read the simulation through its parts' views`** (`1b8f5c2`). The 19 forwarding queries go; eight const views take their place, each a part with its own queries:

  | View | Part | Replaces |
  | --- | --- | --- |
  | `bodies()` | `BodyStore` | `world()`, `moving_body_count()` → `moving_count()`, `player()` |
  | `streamer()` | `TerrainStreamer` | `terrain()`, `preview()`, `navigation()` |
  | `population()` | `Population` | `agents()`; `Simulation::maximum_agents` → `Population::maximum_agents` |
  | `walker()` | `PlayerWalker` | `player_path()` → `route()`, `player_goal()` → `goal()` |
  | `selection()` | `Selection` | `selected_agent()` → `home()` |
  | `record()` | `SteeringRecord` | `records_forces()`, `forces(id)`, `aided_bodies()`, `aids(id)`, `avoidance_limited()` |
  | `passing()` | `PassingAdapter` | `passing()` (bool) → `on()`, `passing_plans()` → `plans()`, `passing_events()` → `events()` |
  | `showcase()` | `ShowcaseRunner` | `showcase()` → `showcase().showcase()` |

  `Simulation` keeps its own state (`scenario`, `following`, `view`, `reciprocal_avoidance`, `tuning`), `selected_body()` (it combines the selection with the agents, so it is no forward) and every command (`stream`, `update`, `arrange`, `place_agents`, `command_agent`, `target_agents`, `set_showcase`, `set_passing`, `teleport`, `walk_to`, `select_or_target`, `follow`, `moving_body`, `set_gravity`, `clear_selection`, `record_forces`, `record_aids`, `set_following`, `set_reciprocal_avoidance`). Callers follow mechanically (a script, then the compiler's list): `scene.world()` → `scene.bodies().world()`, `scene.agents()` → `scene.population().agents()`, and so on, in `Application`, the renderer, the session, the inspector, every Demo suite, the capture scenes and the tour. The detail of the removed `forces()` contract moves to `SteeringRecord::forces`; "off by default" to `PassingAdapter::on`.
- **`docs(demo): demo::Simulation and its views in Demo's README`** (`8f7f191`). Structure diagram (`Application *-- Simulation`, `Simulation *-- …`), the frame's sequence, the file table (`simulation.h` row), the takeaway (the eight views; step 4 is next), a new invariant **Views read, commands change**, a row *A new query* under *Changing this module*, and the prose that named the scene. `Simulation`'s class contract names the views. `docs/architecture.md`: the graph node and the aids row (`SteeringRecord::aids()` via `Simulation::record()`).
- `main` (with #297) is merged in; its tree equals the base, so the merge changed nothing.

```mermaid
flowchart LR
    C["Callers: Application, renderer, session, inspector, tests, capture"] -->|"const views"| V["bodies() · streamer() · population() · walker() · selection() · record() · passing() · showcase()"]
    C -->|"commands"| S["demo::Simulation"]
    S -->|"orders: stream(), update(), arrange, place_agents, command_agent …"| P[parts]
    V --- P
```

## Decisions

The design names the class, the header and the views' role (as i4sim, #286); each smaller choice below is the option closest to it.

| Decision | Choice | Why |
| --- | --- | --- |
| Header path | `demo/simulation.h` and `src/simulation.cpp`, not under `world/` | As the design writes it, and as Dotio's `dotio/simulation.h`; the parts stay in `world/` |
| Names of the views | After the members: `bodies()`, `streamer()`, `population()`, `walker()`, `selection()`, `record()`, `passing()`, `showcase()` | Short, and `terrain()` would read as the `Terrain` the streamer holds. The private mutable accessors keep their names `passing_adapter()`/`showcase_runner()`, so a public const view and a private mutable overload never share a name |
| Which members go | Every query that only forwards to one part (19); commands stay, including the one-line forwards `moving_body`, `set_gravity`, `clear_selection`, `record_forces`, `record_aids` | As #286: views read, commands change. A view is const, so a caller can change a part only through `Simulation`, which keeps the order. `selected_body()` combines two parts and stays, like i4sim's `stalled(mover)` |
| `Application::scene()` | Renamed `simulation()` (member `simulation_`) in the rename commit | Dotio's `Application::simulation()`; `Scene` becomes free for drawing |
| Local names in tests | Unchanged (`scene`, `arena()`, `scenes.h`, `scene_characterization_tests.cpp`) | About 600 lines of test-only churn with no reader gain; production code and comments name the simulation. A later step may rename them |
| One pull request or two | One, three commits | The rename commit is pure; the views commit is a mechanical caller rewrite; together still readable commit by commit |

Nothing in Kinetra changed.

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: **23/23 passed**; its 23 recorded lines are untouched (the file changes only in how it reads the simulation, and two comments). `kinetra_demo_crowd_characterization`: **4/4 passed**, lines untouched.
- **Per-frame hashes.** A harness built from the characterization's fingerprint, written after every frame: both wander modes × seeds {42, 7, 2026} × all 11 scenarios (Terrain with 48 agents) × reciprocal and legacy steering, 2400 frames each; and with seeds {42, 9} the legacy Terrain script, Terrain passing, the Terrain player route, the Maze route, and PASSING on Corridor, Crossing, Chaos, Doorway and Circle. Release, base `8a7b4a2` against `8e46c0e` (before and after formatting) and `1b8f5c2`: **360,000 per-frame hashes, byte-identical** (sha256 `f0cae57358e019b8…` for all four runs). The harness compiles against both APIs through a small shim; it is in the worker session's scratchpad and is not committed.
- **Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes) from a clean base worktree at `8a7b4a2` and from the head: `diff -r` finds **no difference** (5005 files, 4978 PNG frames).

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged. Level: Full (`python3 tools/verify/verify_impact.py`: presentation and `main.cpp` paths).

- After each refactor commit, `release` preset: `cmake --build --preset release` and `ctest --preset release -R '^kinetra_demo|^kinetra_capture|^kinetra_menu|^kinetra_launcher' -LE soak -j4`: **203/203 passed** both times; the hash sweep identical after each.
- On the head: `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab warnings on): passed, **no warnings**; `ctest --preset dev -LE soak -j4`: **558/558 passed**. `cmake --preset graphics && cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- Repeated by the coordinating session on `9e0f675`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **479/479 passed**.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --term "world/scene.h" --term moving_body_count --term passing_events --term player_path --term selected_agent --term passing_plans --term "Scene::"`: the remaining hits are not Demo's (the capture tool's own `Scene` struct, Dotio's `passing_events`, i4sim's `passing_plans` metric, and `docs/performance.md`'s historical profile name `Scene::steer_agents`, left as recorded). `git diff --check`: clean.
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- Not run locally: the soak cases (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang. No mutation run: no logic moved.

## Review notes

- **Read the commits one by one.** `8e46c0e` is a rename (file moves plus `\bScene\b` → `Simulation`, `.scene()` → `.simulation()`, prose); `1b8f5c2` changes only `simulation.h`'s query section, two `///` contracts in `steering_record.h`/`passing_adapter.h`, and rewrites callers mechanically; `8f7f191` is docs.
- **`passing()` and `showcase()` change type.** `passing()` was a `bool` and is now `const PassingAdapter &` (no conversion to bool, so a missed caller does not compile); `showcase()` was `const std::optional<Showcase> &` and is now `const ShowcaseRunner &`, read as `showcase().showcase()`.
- **Exception messages.** `BodyStore::moving_body` now says "Simulation body id is not a moving body", `ShowcaseRunner::start` "… one entry per agent of the simulation" (both were "scene"); no test reads them.
- Callers in the renderer are longer (`simulation.bodies().world()`); no local aliases were added, to keep the rewrite mechanical.
- No new test: the safety net from #274 covers it, and no recorded result moved.

---
_Generated by [Claude Code](https://claude.ai/code)_
