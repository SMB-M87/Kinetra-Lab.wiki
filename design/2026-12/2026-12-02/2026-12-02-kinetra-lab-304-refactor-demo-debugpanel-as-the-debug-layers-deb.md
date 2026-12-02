# refactor(demo): DebugPanel as the debug layers, DebugChoices and debug_menu

*Pull request [SMB-M87/Kinetra-Lab#304](https://github.com/SMB-M87/Kinetra-Lab/pull/304), merged 2026-12-02 from `refactor/demo-debug-panel`.*

## What and why

Refs #239. The third slice of step 4 of the Demo lane ([design, Demo](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes), [shared concepts](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#shared-concepts)): `DebugPanel`. **No recorded result changes and no capture changes.** #300 merged while this was being finished; `origin/main` is merged in (`f488518`, it brings only the CLANG64 fix in `agent.cpp`) and this pull request targets `main`.

After #292 moved the layers into one `kinetra::LayerSet` and gravity into `Application::gravity()`, `DebugPanel` still mixed three things in one header and one class:

- **The layer vocabulary** (`Layer`, `parent_layer`, `Layers`, `starting_layers`, `layer_color`), which the renderer and the status line read. The renderer included the whole panel, and through it `Application`, to name a layer.
- **The store of what the menu chose** (open section, layers, ghost camera, CLICK SETS GOAL, avoidance model, PASSING, UPS, FPS setting, ZOOM row, a requested pause or single tick), and `apply()`, the frame rule that turns those choices into commands and reads nothing else.
- **The rows**, about 100 lines of table building over that store and the application.

Dotio's menu is already cut this way: `dotio/debug/layers.h` for the layers, `dotio/debug/menu.h` with `dotio::debug_menu(Application &)` for the rows, and the store as members of its `Application`. This slice gives Demo the same three parts and names:

```mermaid
classDiagram
    class DebugChoices {
        folds, layers, ghost, click_sets_goal
        reciprocal_avoidance, passing, ups
        frame_rate, zoom, pause/step requested
        drawn_layers(debug_mode)
        apply(commands, ...)
        reset_parameters()
    }
    class debug_menu {
        <<function>>
        rows over Application and DebugChoices
    }
    DemoSession *-- Application
    DemoSession *-- DebugChoices
    debug_menu ..> DebugChoices : binds rows
    debug_menu ..> Application : tuning, gravity, paused
    DebugChoices ..> Layers : layers
    Renderer ..> Layers : drawn_layers()
```

*Takeaway:* the menu's state lives in one store that decides the frame's commands on its own; the rows hold none and are built over it and the application, as in Dotio.

Commits, each one refactoring:

- **`test(demo): pin what RESET PARAMETERS leaves alone in the debug menu`** (`797686f`). One case on the old code: RESET PARAMETERS keeps the layers, the ghost camera, CLICK SETS GOAL, gravity and the open section (the existing cases pinned what it restores and the FPS setting). It guards the move of RESET PARAMETERS' part into the store.
- **`refactor(demo): move the debug layers into demo/debug/layers.h`** (`98f1fea`). Move Declarations: the layer vocabulary leaves `debug_panel.h`, as Dotio's `dotio/debug/layers.h`; the renderer includes the layers alone.
- **`refactor(demo): extract DebugChoices, the store of what the debug menu chose`** (`f821fac`). Extract Class: the panel's members and `apply()` (same expressions) move into `demo::DebugChoices` (`demo/debug/choices.h`); RESET PARAMETERS' part of it is `DebugChoices::reset_parameters()`. `DebugPanel` borrows the application and the choices and keeps only `entries()`. The session owns the choices; the tests (Demo's, and one case in the capture tool's suite) follow the API.
- **`refactor(demo): the debug menu's rows as demo::debug_menu over DebugChoices and the application`** (`1742a1e`). Replace Class with Function: the panel held nothing but its two borrowed references, so its rows become `demo::debug_menu(Application &, DebugChoices &)` in `demo/debug/menu.h` (with `tuning_step`), the section builders internal functions of `src/debug/menu.cpp` with the same expressions; each lambda captures the object it reads instead of the panel. `debug_panel.h`/`.cpp` and `debug_panel_tests.cpp` move to `debug/menu.h`, `src/debug/menu.cpp` and `debug_menu_tests.cpp` (git sees the renames).
- **`test(demo): DebugChoices decides a frame's commands on its own`** (`86f518e`). One case without a menu or an application: the default commands, choices set directly, a pause or tick used once, the ghost camera switched off outside Debug Mode, the drawn layers, and what `reset_parameters()` restores.
- **`docs(demo): the debug menu as its layers, DebugChoices and debug_menu in Demo's README`** (`2287eec`). The debug-menu section, the structure and frame diagrams, the file table, the takeaway, the invariant *One store each* (the choices are the menu's one store; its rows hold none), *A new tunable value*, *A new debug layer*, the `kinetra_demo` count 46; `tools/verify/impact.md` names `debug/` for Demo's logic. `///` contracts on `DebugChoices` and each member and function, and on `debug_menu`.

## Decisions

The design lists `DebugPanel` for step 4 and leaves its cut to this pull request; each choice below is the option closest to Dotio, so the labs keep one vocabulary.

| Decision | Choice | Why |
| --- | --- | --- |
| The cut | Three parts: `demo/debug/layers.h` (layers), `DebugChoices` (`demo/debug/choices.h`, the store and `apply`), `debug_menu()` (`demo/debug/menu.h`, the rows) | Each changes for its own reason: a layer, a frame rule, a row. Dotio has the same three, `dotio/debug/layers.h`, its `Application`'s members and `dotio/debug/menu.h` |
| The rows: class or function | A function, `debug_menu(Application &, DebugChoices &)`, application first as `dotio::debug_menu(Application &)` | Once the store left, `DebugPanel` held only two references; a class around them would be forwarding. The rows' contract (they refer to both objects, which outlive them) is Dotio's |
| Where the store lives | Its own type, owned by the session beside the application | Not in `Application` as in Dotio: the design splits Demo's `Application` next (slice d), so the store should not grow it. i4sim's planned split (`ControllerMenu` and `ViewControl`, #241) also keeps the view's choices apart from the menu rows |
| The store's form | A `struct` with public members and three functions (`drawn_layers`, `apply`, `reset_parameters`) | The rows bind to its members by reference (`debug_check`, `ups_entry`, `add_layer_rows`, `zoom_entry`), as Dotio's rows bind to its `Application`'s public members. No member constrains another (conventions: a plain aggregate for data without invariants); each row keeps its value within its limits |
| What the store holds | Everything the panel held: the open section (`folds`) and the ZOOM row (`zoom`) too | Both are state the rows set and the session reads, as Dotio keeps `folds` and `zoom` on its `Application`; leaving them in a rows object would bring the class back |
| `apply()` | A member of `DebugChoices` | It reads only the choices; it is now tested without an application |
| `layers(debug_mode)` | Renamed `drawn_layers(debug_mode)` | The member `layers` holds the selection; the function says what a frame draws |
| Names | `DebugChoices`; `debug_menu` | `debug_menu` is Dotio's name for the same function; `DebugChoices` says what it holds (a store of choices, not a widget), and avoids `DebugMenu` (Kinetra's widget) and `Settings` (the settings panel) |
| Gravity and the tuning | Stay in `Application` | #292 made `Application::gravity()` the one store of gravity; the tuning is the simulation's. The rows change them there, as before |

Nothing in Kinetra changed. Nothing in `Application` had to move with this slice.

## Recording

Nothing recorded changes.

- `kinetra_demo_characterization`: **23/23 passed**, `scene_characterization_tests.cpp` untouched. `kinetra_demo_crowd_characterization`: **4/4 passed**, untouched.
- **Per-frame hashes through the menu.** The characterization drives `Application` without the menu, so a sweep of its own drives every frame through the menu as the session does: scripted row clicks on the menu's entries (open and close each section, every layer and part, AVOIDANCE both ways, every tuning row, WANDER both ways, CLICK SETS GOAL, PASSING, UPS up, down and typed, RUNNING, SINGLE TICK while running and paused, GRAVITY, FPS typed, ZOOM, GHOST CAMERA, RESET PARAMETERS), Debug Mode off and on, the wheel over the world and over a panel, walk and clear clicks, the camera lock; then the menu's `apply`, `Application::advance` and the zoom's `observe`. Each frame hashes the frame's commands (every field), the menu's rows (label, kind, depth, rule, value, active, swatch, which callbacks exist), the drawn layers, the UPS and FPS setting, the characterization's whole simulation fingerprint, the camera, the last action, the ticks run, the camera target, pause, gravity and the lock. Three scripts × the eleven scenarios (Terrain with 40 agents) × seeds {42, 7, 2026}, 2400 frames each: **237,600 per-frame hashes, byte-identical** (sha256 `a644586a4ce1dca5…`) from the base `bef99d1` and after **every** refactor commit, on the head before the merge and on the merge `f488518`. Every scripted row was found (3234 of 3234). A mutation (`reset_parameters` keeping PASSING) changes the sweep from the first RESET PARAMETERS on (16,500 lines), so the sweep sees a menu change. The harness is in the worker session's scratchpad and is not committed.
- **Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes) from a clean worktree at the base `bef99d1` and from `1742a1e` (the last refactor commit; later commits change only tests and docs): `diff -r` finds **no difference** (5005 files, 4978 PNG frames).

## Verification

Ubuntu 24.04, GCC 13; Kinetra pointer unchanged (`976980d`). Level: Full (`python3 tools/verify/verify_impact.py --base origin/refactor/demo-agent-state`: demo logic and presentation, build, capture, verify rows).

- After each refactor commit, `graphics` preset (Release): `cmake --build --preset graphics` and `ctest --preset graphics -R '^kinetra_demo(:|_terrain|_crowd_characterization|_characterization|_passing)' -LE soak -j4` **149/149** after `98f1fea`, and with `|kinetra_capture` added **186/186** after `f821fac` and `1742a1e`; `xvfb-run -a ctest --preset graphics -R kinetra_demo_graphics` **9/9**; the hash sweep identical after each.
- After the test commit on the old code: `ctest --preset graphics -R '^kinetra_demo:'` **82/82**.
- On the head (before the merge): `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on): **no warnings**; `ctest --preset dev -LE soak -j4`: **568/568 passed**. `cmake --build --preset graphics`: no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- On the merge `f488518`: `cmake --build --preset graphics`, `ctest --preset graphics -R '^kinetra_demo(:|_terrain|_crowd_characterization|_characterization|_passing)|kinetra_capture' -LE soak -j4`: **187/187 passed**; the sweep identical.
- Clang 18 (libstdc++) `-fsyntax-only -Wall -Wextra -Wunused-lambda-capture` with the dev flags on every changed source (`choices.cpp`, `menu.cpp`, `session.cpp`, `renderer.cpp`, `debug_menu_tests.cpp`, `scenario_tests.cpp`, `capture_tests.cpp`): clean. libc++ is not installed here; no nested type is constructed while its enclosing class is incomplete (`DebugChoices` is a namespace-scope struct).
- `clang-format` 23.1.5 (CI's pinned version) `git ls-files -- '*.h' '*.cpp' | xargs clang-format --dry-run --Werror`: clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --base origin/refactor/demo-agent-state`: 0 places. `git grep --recurse-submodules -n -i 'debug_panel\|DebugPanel'`: no hit left. `git diff --check`: clean.
- Not run locally: the soak cases (`-L soak`) and the Windows builds (MSVC is not used; GCC and CLANG64 run in CI).

## Review notes

- **Read the commits one by one.** `98f1fea` only moves declarations; `f821fac` moves members and `apply()` verbatim (`ghost_` → `ghost` and so on) and rewrites the rows' member accesses as `choices_.…`; `1742a1e` turns `DebugPanel::add_*_entries` into internal functions with the same bodies, each lambda capturing what it reads (`[this]` → `[&application]`, `[&choices]` or both).
- **The capture tool's suite** (`tools/capture/tests/capture_tests.cpp`) built a `DebugPanel` in one case (*the Demo debug click opens the motion section*); it now builds `DebugChoices` and calls `debug_menu`. Nothing in the tool's sources used the panel.
- **Public members.** `DebugChoices` is a struct, like Dotio's `Application` members the rows bind to. A caller can set `ups = 0`; `Application::advance` then throws `std::invalid_argument` before anything changes, as it did for a zero UPS before. The UPS row keeps it within 1..1,000,000.
- **Order inside a frame is unchanged**: the session builds the rows, applies the choices, advances, and observes the zoom, in the same places; `entries_while_visible` still builds the rows only while the menu is visible.
- The session's comment "Declared after the application it borrows" goes with the panel; `DebugChoices` borrows nothing.

### Remaining slices of step 4

1. **`Application`** (slice d), as the [design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo) lists it; its cut is decided in its own pull request. Then #237's Demo replacements.

---
_Generated by [Claude Code](https://claude.ai/code)_
