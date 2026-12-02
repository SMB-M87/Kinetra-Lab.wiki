# refactor(demo): Application orders a frame; TickSnapshots and AidTrails apart (Demo's split, last slice)

*Pull request [SMB-M87/Kinetra-Lab#305](https://github.com/SMB-M87/Kinetra-Lab/pull/305), merged 2026-12-02 from `refactor/demo-application`.*

## What and why

Closes #239. The last slice of step 4 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes), [shared concepts](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#shared-concepts)): `Application`. **No recorded result changes and no capture changes.** With this slice the split of Demo's classes is complete. #304 merged while this was being finished; `origin/main` is merged in (`8aa5c48`, it brings only i4sim's #301 and #304 itself; no Demo file, no Kinetra pointer) and this pull request targets `main`.

After #292 moved gravity into `Application::gravity()` and #304 moved the debug menu's store out, `Application` still held two things drawing keeps of a frame beside what orders one, and three copies of one decision:

- **The poses around the last tick** (`before_tick_`, `after_tick_`, the free `poses()` and the blend of `presented_pose()`), which drawing reads and the simulation never does.
- **The trails of the AIDS layer** (`KeptTrail`, `trails_`, the lookup and the 30-line `update_trails`).
- **The camera target** chosen in three identical two-line blocks in `advance`, the routing of a click (which click reaches the world, and as what) inline in `advance`, and `tick(commands, bool snapshot)` with a flag argument.

Dotio's step 4 ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-dotio-classes#step-4-the-application)) cut its `Application` the same way: the snapshots to `dotio/frame/snapshots.h`, the trails to `AidTrails` in `dotio/debug/trails.h`, and `Application` keeps "what orders a frame: the run clock, the commands, the camera and zoom". This slice gives Demo the same parts and names:

```mermaid
classDiagram
    class Application {
        orders a frame: clock, pause, gravity
        camera, lock, pointer
        presented_pose(), trail()
    }
    class TickSnapshots {
        poses before and after the last tick
        presented(world, id, blend)
    }
    class AidTrails {
        trails by home or as the player's
        update(aids, simulation, time, drawn)
        find(id)
    }
    DemoSession *-- Application
    Application *-- Simulation
    Application *-- RunClock
    Application *-- TickSnapshots : poses around the last tick
    Application *-- AidTrails : trails of AIDS
    AidTrails ..> Simulation : agents, selection, player
    Renderer ..> Application : presented_pose(), trail()
```

*Takeaway:* `Application` orders a frame; what drawing keeps of it lives in two value types the simulation never reads, as in Dotio. `Application`'s public API does not change, so no caller changes.

Commits, each one refactoring:

- **`refactor(demo): extract TickSnapshots, the poses drawing blends between, into demo/frame/snapshots.h`** (`86dab3c`). Extract Class: `take_before`, `take_after`, `restart` and `presented(world, id, blend)` with the same expressions; `Pose` moves with it (`Application::Pose` was named by no caller). `Application::presented_pose` keeps the pause: a paused simulation shows the exact state, otherwise it asks the snapshots with `run_.interpolation()`.
- **`refactor(demo): extract AidTrails, the trails of the AIDS layer, into demo/debug/trails.h`** (`d0a2a3b`). Extract Class: the kept trails, `find` and `update` with the same body. `Application` keeps the trails' simulated time and where a body is drawn (`presented_pose`), which it hands over as a callable; whether trails show becomes `AidedBodies::none`, so the update takes no flag.
- **`refactor(demo): Application chooses its camera target and routes a click in one place each`** (`990f1bb`). Extract Function: the three copies become `choose_camera_target(ghost)`; the click's routing becomes `world_pointer(commands)`, an internal function of `application.cpp`.
- **`refactor(demo): a frame's ticks as run_ticks() instead of tick() with a snapshot flag`** (`cee9a01`). Replace Flag Argument: the loop knows which tick is drawn between; the player's held controls are chosen once per frame, as they were the same for every tick.
- **`test(demo): TickSnapshots and AidTrails on their own`** (`afdf0ac`). Two cases without an application: the snapshots blend a body, show a changed body and one they lack exactly, throw for an unknown id and restart from the current state; the trails follow the bodies `AidedBodies` names, keep a trail across updates, replace the last point instead of going back in time, keep only the selected agent's with `selected`, and forget all with `none`.
- **`docs(demo): Application orders a frame, TickSnapshots and AidTrails apart; the split is complete`** (`afa51f7`). Demo's README: the structure diagram, the takeaway (the split is complete), the file table, *A frame*, the invariant *Drawing state*, the `kinetra_demo` count 48. `docs/architecture.md`'s two tables name `TickSnapshots` and `AidTrails`; `tools/verify/impact.md` names `frame/` for Demo's logic. `///` contracts on both new classes and their members, `Application`'s class contract, and its private steps.

## Decisions

The design lists `Application` for step 4 and leaves its cut to this pull request; each choice below is the option closest to Dotio, so the labs keep one vocabulary.

| Decision | Choice | Why |
| --- | --- | --- |
| The cut | Two parts out: `TickSnapshots` (`demo/frame/snapshots.h`) and `AidTrails` (`demo/debug/trails.h`); `Application` keeps the clock, the pause, gravity, the camera and its lock, the click and the last action | Dotio's step 4 took out exactly these two (its `frame/snapshots.h`, its `AidTrails` in `debug/trails.h`) and kept what orders a frame. Demo's tick is already a pipeline in `Simulation` (step 3) and its menu rows and store left in #304, so nothing else of Dotio's cut is left to take |
| Snapshots: functions or a class | A class, `TickSnapshots`, holding both vectors | Dotio's snapshots are free functions with the vectors on `Application`, because its blend runs in the presentation. Demo's blend (`presented_pose`) is logic and needs both vectors with it; a class keeps them and the rule that reads them together |
| Where the pause rule lives | In `Application::presented_pose` | The pause is the application's; `TickSnapshots` blends by what it is given and needs no flag argument |
| How the trails learn where a body is drawn | A callable, `std::function<Vec2(std::size_t)>`, which `Application` fills with `presented_pose` | Dotio passes its snapshots and the interpolation; Demo's drawn pose also depends on the pause, so passing the answer keeps `AidTrails` from knowing the clock or the snapshots |
| Whether trails show | `AidedBodies::none` instead of a `bool` | `commands.trails ? commands.aids : AidedBodies::none` is exactly the old early return; one parameter, no flag |
| The camera | Stays in `Application`, the target choice extracted as a function | As Dotio, whose `Application` keeps the camera; i4sim's planned `ViewControl` (#241) holds a view's choices beside a controller with many more of them (fit, frame scene). Demo's camera state is two members (`camera_locked_`, `camera_target_`); a class around them would forward |
| `trail_seconds`, `presented_pose`, `trail`, `camera_target`, `camera_locked` | Unchanged on `Application` | No caller changes (the renderer, the session, the characterization, the tests, the capture tool); Dotio keeps `trail_seconds` and `trail()` on its `Application` too |

Nothing in Kinetra changed (pointer `976980d`).

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: **23/23 passed**, `scene_characterization_tests.cpp` untouched. `kinetra_demo_crowd_characterization`: **4/4 passed**, untouched.
- **Per-frame hashes through the menu.** The characterization hashes no drawn pose and no trail, so a sweep of its own drives every frame as the session does: scripted random row clicks on `debug_menu`'s entries (action, `[-]`, `[+]` and typed values, every row reachable, among them RUNNING, SINGLE TICK, UPS, GRAVITY, the layers and their parts, AVOIDANCE, PASSING, CLICK SETS GOAL, GHOST CAMERA, ZOOM, RESET PARAMETERS), Debug Mode off and on, the wheel over the world and over a panel, held movement and rotation, clicks of every `PointerAction` on agents and elsewhere, pause and lock toggles, eight elapsed times (0 to 0.25 s) and six tick limits; then `DebugChoices::apply`, `Application::advance` and the zoom's `observe`. Each frame hashes the frame's commands (every field), the menu's rows (label, kind, depth, rule, value, active, swatch, callbacks), the drawn layers, the UPS and FPS setting, the characterization's whole simulation fingerprint, the camera, the last action, the ticks run, pause, gravity, the lock and the camera target, and for **every** world body its `presented_pose` and its `trail` (every time and point). Eleven scenarios (Terrain with 40 agents) × seeds {42, 7, 2026} × three layer starts (default; AIDS with TRAIL; AIDS with TRAIL, ALL BODIES and FORCES), 2400 frames each: **237,600 per-frame hashes, byte-identical** (sha256 `b4b0ba717d7804dc…`) from the base `f488518` and after **every** refactor commit, on the head before the merge and on the merge `8aa5c48`. The runs covered 396,624 trails with 11.7 M points, 121,894 paused frames, 40,050 frames with several ticks, 53,611 locked frames, 30,223 ghost frames and 6,731 teleports. Two mutations show that it sees this slice: a blend of half the share in `TickSnapshots::presented` changes it from frame 2, and a trail adding at a time that goes back changes it from line 4904. The harness is in the worker session's scratchpad and is not committed.
- **Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes) from the base `f488518` and from the head `afa51f7`: `diff -r` finds **no difference** (5005 files, 4978 PNG frames). The same on the merge `8aa5c48`.

## Verification

Ubuntu 24.04, GCC 13; Kinetra pointer unchanged (`976980d`). Level: Full (`python3 tools/verify/verify_impact.py --base origin/refactor/demo-debug-panel`: demo logic, build and verify rows).

- After each refactor commit, `graphics` preset (Release): `cmake --build --preset graphics` (no warnings), `ctest --preset graphics -R '^kinetra_demo(:|_terrain|_crowd_characterization|_characterization|_passing)|kinetra_capture' -LE soak -j8`: **187/187 passed**; `xvfb-run -a ctest --preset graphics -R kinetra_demo_graphics`: **9/9**; the hash sweep identical after each.
- After the test commit: `ctest --preset graphics -R '^kinetra_demo:'` **85/85**.
- On the head (before the merge): `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on): **no warnings**; `ctest --preset dev -LE soak -j8`: **570/570 passed**. `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- On the merge `8aa5c48`: `cmake --build --preset graphics` (no warnings); `ctest --preset graphics -LE soak -j8`: **619/619 passed** (the whole tree, i4sim's new cases from #301 included); `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**; the sweep identical; captures identical to the base; `clang-format`, the mathematics check and the docs check as below, clean.
- Clang 18 (libstdc++) `-fsyntax-only -Wall -Wextra -Wunused-lambda-capture` on `application.cpp`, `frame/snapshots.cpp`, `debug/trails.cpp`, `renderer.cpp` and `application_tests.cpp`: clean. libc++ is not installed here; no nested type is constructed while its enclosing class is incomplete (`AidTrails::Kept` is built only in `trails.cpp`, `Application`'s new members are namespace-scope classes).
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --base origin/refactor/demo-debug-panel`: one place, `presented_pose(id)` in `docs/architecture.md`, which the README now spells `Application::presented_pose(id)`; the function and its name are unchanged, so the architecture's spelling is still right. `git diff --check`: clean.
- Not run locally: the soak cases (`-L soak`) and the Windows builds (GCC and CLANG64 run in CI).

## Review notes

- **Read the commits one by one.** `86dab3c` and `d0a2a3b` move members and bodies verbatim (`before_tick_`/`after_tick_` → `before_`/`after_`, `KeptTrail` → `Kept`, `presented_pose(kept.body).position` → `drawn(kept.body)`); `990f1bb` replaces three identical blocks and one condition; `cee9a01` only moves the flag into the loop.
- **`world_pointer` is the old condition inverted:** the click reached the world when `pointer && (action != teleport || ghost)`; it now returns none when `!pointer || (action == teleport && !ghost)`. The rewrite of the action is unchanged.
- **`presented_pose` while paused** returns the body's exact state before asking the snapshots, as the old `paused_ ||` did; `world.body(id)` still throws `std::out_of_range` for an invalid id in both paths.
- **The trails' time** is now computed before the early return for `AidedBodies::none`; it is arithmetic on members and changes nothing.
- **`std::function` per frame:** the lambda captures only `this`, so it fits the small-object buffer; `update` runs once per frame.
- Demo's README now says the split is complete; #239's text names #237's Demo replacements as the next step.

---

---
_Generated by [Claude Code](https://claude.ai/code)_
