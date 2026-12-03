# refactor(i4sim): FactoryController over BlueprintSession, ViewControl and ControllerMenu

*Pull request [SMB-M87/Kinetra-Lab#336](https://github.com/SMB-M87/Kinetra-Lab/pull/336), merged 2026-12-03 from `refactor/i4sim-controller-split`.*

## What and why

Refs #241. Step 4 of the i4sim lane, first part ([design, i4sim](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes), [cosmetic](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#cosmetic-proposed-and-accepted-by-silence)): `FactoryController` into `BlueprintSession`, `ControllerMenu` and `ViewControl`. **No recorded result changes and no capture changes.** The names of step 4 (`Mover::held` among them) follow in a second pull request on `main` after this one merges, so each reviews on its own.

The survey measured `FactoryController` at 21 data members, about 220 of 604 lines building menu rows. It changed for three unrelated reasons:

- **The loaded blueprint and its run:** load, close, R, a scene's scheduled replay, the wait for RUN, the modal pause, the tick rate and limit, the step, the motion setter and the operator's message.
- **The view:** the layers, the selected mover and producer, the camera's fit, pan, ZOOM row and LOCKED, and the trails of the AIDS layer.
- **The debug menu:** the four sections' rows, the open section and list, the FPS row.

```mermaid
classDiagram
    class FactoryController {
        orders a frame
        keys, pointer, pick
        forgets the selection on a new simulation
    }
    class BlueprintSession {
        load, close_later, restart, advance
        awaiting_start, suspend, toggle_pause
        rates, change_step, motion_setter
        message
    }
    class ViewControl {
        layers, selection
        fit, move_camera, lock, follow_selected
        zoom row, aided_movers, trails
    }
    class ControllerMenu {
        entries(colors)
        folds, FPS setting
    }
    FactorySession *-- FactoryController
    FactoryController *-- BlueprintSession
    FactoryController *-- ViewControl
    FactoryController *-- ControllerMenu
    ControllerMenu ..> BlueprintSession : rows read and command
    ControllerMenu ..> ViewControl : layer rows, ZOOM, FRAME SCENE
    BlueprintSession *-- Simulation
    ViewControl ..> Simulation : reads, never commands
```

*Takeaway:* each part changes for one reason; `FactoryController` maps input and orders the frame over them, and its public API is unchanged, so the session, the capture tool and the 58 controller cases stay as they were.

Commits, each one refactoring:

- **`refactor(i4sim): extract ViewControl, the layers, selection, camera and trails of the controller`** (`c15e10a`). Extract Class into `i4sim/control/view_control.h`: same expressions for the fit, the pan and zoom, the lock's follow, the aided movers and the trails. The camera functions take the floor's size or the simulation they read; the zoom and pan take the wheel steps and the pan direction instead of the input and the panel state.
- **`refactor(i4sim): extract BlueprintSession, the loaded blueprint and the run of its simulation`** (`acd371c`). Extract Class into `i4sim/control/blueprint_session.h`: `load`, `close`, the rebuild (old `restart(bool)`), R as `restart()`, the scheduled replay inside `advance()`, the pause, the rates, `change_step`, `motion_setter` and the message, with the same expressions. Replace Flag Argument: `change_update_rate(bool faster)` becomes `halve_update_rate()` and `double_update_rate()`.
- **`refactor(i4sim): extract ControllerMenu, the debug menu's rows over the session and the view`** (`c7a2b05`). Extract Class into `i4sim/control/controller_menu.h`: the four row builders move verbatim (each lambda still captures the menu), with `layer_rows`, the PLANNER list, `number_text`, `step_horizon`, the open sections and the FPS setting. `LayerColors` moves with them; `controller.h` includes it.
- **`test(i4sim): BlueprintSession, ViewControl and ControllerMenu on their own`** (`0e796de`). Three cases without a controller.
- **`refactor(i4sim): the mathematics allowlist follows the lines that moved out of controller.cpp`** (`3fc1eb0`). The three `raster` lines of `controller.cpp` are now one in `blueprint_session.cpp` and two in `controller_menu.cpp`; the total per rule is unchanged.
- **`docs(i4sim): FactoryController over BlueprintSession, ViewControl and ControllerMenu`** (`0f53955`). i4sim's README (structure diagram and takeaway, file tree and tables, a frame of the session, *The controller's parts*, invariants, *Changing this module*, the suite table), the test guide, `docs/architecture.md` (the trails in `ViewControl`), `docs/factory-simulation-architecture.md`, and `tools/verify/impact.md` (logic includes `control/`). `///` contracts on the three classes and every public member.

## Decisions

The design names the three classes and leaves the cut to this pull request. Each choice is the option closest to Demo's split of its `Application` (#305) and to i4sim's own vocabulary.

| Decision | Choice | Why |
| --- | --- | --- |
| Does `FactoryController` stay? | Yes, as the class that maps keys and clicks and orders a frame over the three parts; its public API is unchanged and its pass-through functions are one line each | Demo's `Application` kept its API in #305 for the same reason: the session, the capture tool (`busy_stretch`, `showcase`) and the 58 controller cases do not change, so they are the safety net. Mapping input to commands is the controller's own job, which none of the three names |
| Where the selection lives, and who forgets it | In `ViewControl`; the controller forgets it after a load, R, a replay and a close | The selection is a view choice, but it indexes the simulation `BlueprintSession` replaces. `load()`, `advance()` (whether it replayed) and `begin_frame()` (whether a blueprint remains) say so, and `restart()` always replaces; the session needs no reference to the view |
| Where the message lives | In `BlueprintSession` | Load and replay errors are its own, and it ages the message in `begin_frame`; the menu's refusals and a rejected goal go through `show_for_a_while` |
| The pointer's hit test (`pick`) | Stays in the controller, `ViewControl` gets `select_mover`, `select_producer` and `clear_selected_producer` | A right click also holds a mover or blocks a producer, a command; `ViewControl` reads a simulation and never commands one |
| `ControllerMenu`: class or function | A class holding references to the session and the view, the open sections and the FPS setting | Demo's rows became a function because its store left; here the menu has state of its own (`DebugFolds`, `FrameRateSetting`), which outlives every blueprint |
| The FPS setting and the tick limit | FPS in `ControllerMenu`, the tick limit in `BlueprintSession` | FPS is the menu row's setting, applied by the session; the limit bounds `advance()` |
| Directory | `include/i4sim/control/` and `src/control/`, `controller.h` where it was | One topic per directory ([layout](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#directory-layout)); the capture tool includes `i4sim/controller.h` unchanged |
| Names | In the next pull request | Keeps this diff a pure move; the inventory is under *Review notes* |

Nothing in Kinetra changes (pointer `726de06`).

## Recording

Nothing recorded changes.

- **The 12 golden lines** (`kinetra_i4sim_golden`) and the pressure lines pass, files untouched.
- **Standard sweep** (Release): `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` ends with **`Every run equals the recording`** on the head; `events/` and `recording.csv` are byte-identical to the same run on `main` (`4122698`), and `runs.csv` differs only in `elapsed_ms` and `ticks_per_second`.
- **Captures.** `xvfb-run -a kinetra_capture DIR` for all twelve i4sim scenes (`i4sim`, `i4sim-aids`, `i4sim-clip`, `i4sim-debug`, `i4sim-debug-clip`, `i4sim-preview` and the six showcase clips) from `main` and from the head: `diff -r` finds **no difference** (1778 files).
- **Per-frame hashes through the controller.** The controller suite drives scripted frames; a harness of its own drives `FactoryController` as the session does with random scripts: loads (among them a missing file), `close_later`, errors and clears, panels open and closed, Debug Mode, tick limits, menu rows (actions, `[-]`, `[+]`, typed values, with and without colors), the lock, Shift and plain left and right clicks on movers, producers, empty floor and the RUN button, the wheel, held WASD and every key. Each frame hashes every public result: loaded, message, description, awaiting start, camera, selections, lock, layers, FPS interval, the run state, rate, ticks, interpolation and every motion setting, each mover's position, velocity, previous position, hold, goal kind, lifecycle, forces, aids and trail (points and times), each producer's block, and every menu row (label, kind, depth, rule, which callbacks, value, active, swatch). Twelve scripts × 4000 frames (47,401 loaded frames, 24,712 running, 10,798 with a trail, 577 locked, 34,312 with a selection, 3,430 awaiting RUN): **byte-identical** (sha256 `50fd5cee22884673…`) on `main` and after **each** refactor commit. The harness is in the worker session's scratchpad and is not committed.

## Verification

Ubuntu 24.04, GCC 13, Kinetra pointer unchanged. Level: Full (`python3 tools/verify/verify_impact.py`: i4sim logic, build, verify rows).

- After each refactor commit, `graphics` preset (Release): `cmake --build --preset graphics` (no warnings or errors), `ctest --preset graphics -R '^kinetra_i4sim_(controller|golden)'` **70/70**, the hash harness identical; after the menu step also `^kinetra_capture:` with the controller, **94/94**.
- On the head: `ctest --preset graphics -LE 'soak|graphics' -j4` **567/567 passed**; `xvfb-run -a ctest --preset graphics -L graphics -j2` **60/60 passed**; the sweep and the captures as above.
- `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on, Debug): **no warnings**; `ctest --preset dev -R '^kinetra_i4sim|kinetra_verify_impact|kinetra_math_check|^kinetra_capture' -LE soak -j4`: **311/311 passed**.
- `clang-format` 23.1.5 `--dry-run --Werror` on every changed C++ file: clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 66 allowlisted lines.
- `python3 external/Kinetra/tools/check_test_input.py launcher/tests labs/demo/tests labs/dotio/tests labs/i4sim/tests labs/shared/tests tools/capture`: no test makes an `Input` itself.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve; `check_copies.py --base origin/main`: 0 places name the removed names; `git diff --check`: clean.
- Not run locally: the soak cases and the Windows builds (CI).

## Review notes

- **Read the commits one by one.** Each extraction moves bodies verbatim; the differences are `simulation_->` becoming `blueprint_.simulation().` or a passed `Simulation`, and the selection reset moving from `load`, `close` and `restart` to the controller.
- **Selection resets.** Before, `load`, `close` and `restart(bool)` each reset both selections. Now the controller forgets them after a successful `load()`, after `restart()` (which rebuilds or, on a failed replay, closes), when `advance()` reports a replay, and when `begin_frame()` finds no blueprint. The last is wider than "a close happened" only when nothing is loaded, where no selection can exist (one is made only by a click while loaded, and every close resets it).
- **`update_camera` without a blueprint** now leaves the camera alone instead of reading an empty optional when a fit is pending. The contract excludes the call, and every caller (the session's `render`, `handle_input`, the tests and the tools) has a blueprint.
- **Found, not fixed (pre-existing):** a scheduled replay of a restarting scene that fails closes the blueprint inside `handle_input`, and the frame then updates the trails and the lock from the closed simulation (`update_trails` and the follow read `*simulation_`, empty then). It was `restart_when_due()` followed by `update_trails()` before this change and is the same now. No test reaches it; the test guide already lists a replay that fails as not covered. Proposed as a follow-up issue, not changed in a refactor.
- **Names for the next pull request** (design's *Cosmetic* list and #241): `Mover::held` (so `hold()` in `simulation_tests.cpp` from #330 becomes a plain assignment), `Mover::goal` → `goal_source`, `MotionSettings::force` → `acceleration_limit` (the JSON field and the FORCE row stay), `StepMotion` → `PerTickSettings`, and a name of its own for each meaning of "recovery" (route recovery, `MotionSettings::recovery` and its backoff; corridor recovery, `Traffic`'s `CorridorRecovery`; the steering tuning named `recovery` in `mover_steering.cpp`). The steering profiles as a `std::variant` are in the same list but are a structural change, not a name; left for the coordinator to schedule.

---
_Generated by [Claude Code](https://claude.ai/code)_
