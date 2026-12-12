# refactor(demo): Demo's scenes as data (#502, step 3)

*Pull request [SMB-M87/Kinetra-Lab#903](https://github.com/SMB-M87/Kinetra-Lab/pull/903), merged 2026-12-12 from `feat/502-step-3-demo-scenes-as-data`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| `builtin_layout` takes no seed | `SceneLayout builtin_layout(Scenario)` instead of the plan's `(Scenario, std::uint32_t seed)`; the seed goes to `arrange_layout(layout, seed)` and from there to `build_showcase` | No built-in layout used the seed except CHAOS's roam, whose seed stays the run's (plan, step 3). Without it a layout is the same value for every seed, which step 4's round trip needs, and the parameter would be unused |
| GRAVITY's props as a flag | `SceneLayout::props` (bool) adds the two slanted platforms and the six falling shapes as before; `Wall` has no angle | The platforms are the only turned walls and come with the props; a flag keeps the wall and mover order, hence the fingerprint, and keeps `Wall` to the plan's `{box \| circle, center, half size or radius}` |
| One agent per stop list and slot | `build_showcase` throws `std::invalid_argument` when a shuttle's stops or a follow script's slots are not one per agent | Today `Showcase::update` would throw on the first tick; a scene file (step 4) gets the message at build time. The built-ins always match |

## What and why

Part of #502, step 3 of the plan in #901: Demo's authored scenes become data, a refactor without behavior change. Until now a `Showcase` was built inside a private `Layout` and its inputs were lost, so a scene could not be written out.

- `labs/demo/include/demo/world/scene_layout.h` (logic, no JSON): `demo::Wall` (`Wall::box(center, half)`, `Wall::circle(center, radius)`), `ShuttlePlan{stops, turn, pause}`, `RoamPlan{area, pause}`, `FollowPlan{lures, slots, rotate}`, `ScriptPlan = std::variant<…>`, `SceneLayout{walls, player, homes, radius, props, script}`, `build_showcase(plan, agents, seed)` and `builtin_layout(scenario)`.
- `scenarios.cpp`: every builder fills a `SceneLayout` with plans instead of a `Showcase`; the maze, the sampled loops and FLEET's and SWARM's slot homes are computed there as before, so the layout holds explicit points. `Simulation::arrange_scenario(seed)` became the private `arrange_layout(const SceneLayout &, seed)`, called with `builtin_layout(scenario_)`.
- `demo::Scenario`, `scenario_labels`, `parse_scenario` and every caller (launcher, `labs/demo/src/main.cpp`, Evo's demo teacher) are unchanged.
- `labs/demo/README.md`: a sentence under Scenarios and a section *Scenes as data* under How it works.

## Verification

Level Full by `verify_impact.py` (demo logic and CMake); run here:

- `cmake --build --preset dev --target kinetra_demo_tests kinetra_demo_terrain_tests kinetra_demo_crowd_tests kinetra_demo_crowd_characterization_tests kinetra_demo_characterization_tests kinetra_demo_passing_tests kinetra_demo_metamorphic_tests kinetra_demo_bench_adapter_tests kinetra_bench kinetra_demo`: clean, no warnings.
- `ctest --preset dev-fast -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_metamorphic:|_bench_adapter:|_bench_smoke$|_inspector_trace)'`: 225/225 passed, including the 27 `reproduces its recorded characterization` fingerprints, unchanged.
- New case in `scenario_tests.cpp`: for each of the eleven built-in scenes, the walls and homes counted before the refactor, and the world built from `builtin_layout` holds each wall (shape, center, size), the player, GRAVITY's props and each agent at its home with the layout's radius; TERRAIN throws; a plan for another number of agents throws.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on the four changed `.cpp`: clean. `tidy_changed.py --base origin/main`: 5 runs clean.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`, `check_copies.py --base origin/main`: clean.
- Not run: the `graphics` preset (no drawing or behavior change); CI builds everything.

## Review notes

The proof of "unchanged" is the fingerprints: the wall order (frame, layout, GRAVITY's platforms) and the mover order (player, props, agents) are as before, and the follow scenes' homes come from a showcase built from the same plan, at time zero, as the old code read them.

### For the next worker

- `SceneLayout` and `ScriptPlan`'s fields are above; the roam seed is the run's, not the layout's, so a file holds no seed.
- `arrange_layout` is private: step 4 needs a public way to build a `Simulation` from a file's layout (a constructor taking a `SceneLayout`), and the field for T7's limits is `Simulation::scenario_area`, private too.
- `Lure`, `Slot` and the plans have no `operator==` yet; `Wall` has one. Step 4's round trip may want them.
- MAZE has 43 walls; the counts per scene are pinned in `scenario_tests.cpp`.
- From the review: `arrange_layout` builds and wakes the scene before `build_showcase` can throw on a stop or slot count that does not match the homes; a public constructor from a file's layout should check the plan first. `Wall`'s `operator==` compares the field its shape leaves unused, so a parser keeps it zero, as `Wall::box` and `Wall::circle` do.
- `tools/capture/shorts/v0_2_0/short18.py:38` quotes the old `Layout bottleneck()`; it matters only if short 18 is copied into a later version.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpPDdKySFApzZ7vK3x) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
