# feat(demo): switch the tick's systems off in a SYSTEMS debug section

*Pull request [SMB-M87/Kinetra-Lab#365](https://github.com/SMB-M87/Kinetra-Lab/pull/365), merged 2026-12-03 from `feat/demo-systems-menu`.*

Closes #357. Builds on #366 (merged: `kinetra_lab::enable_systems` for RESET PARAMETERS in the three labs). Demo's debug menu gets a section **SYSTEMS** that switches the systems of its tick off and on, and a run says so while one is off, in the shape Dotio set in #361 ([switching systems off](https://github.com/SMB-M87/Kinetra-Lab/blob/main/docs/launcher-overlays.md#switching-systems-off)). Nothing is added to `labs/shared` beyond #366's helper. **No recorded result changes**; only the two Demo screenshots of the menu move.

## Problem

Demo's tick runs on `kinetra::Pipeline` (`Simulation::TickPipeline`, seven systems), but nothing in Demo reached `disable()`: every system was always on. Dotio (#285) and i4sim (#302) get the debug function; the user asked on 2026-12-03 to give Demo the same, so the three labs match.

Goals: a row per system that may be off; the summary and the trace name the systems that are off, and only then; with every system on, every recording and every capture outside the menu unchanged.

## Decisions

Settled with the user on 2026-12-03 (issue), for the three labs alike: a section of its own, **SYSTEMS**, one on/off row per system that may be switched off, in tick order; one `systems off: …` line in the summary and the `--inspect` trace only while a system is off; the menu captures refreshed; simulation results unchanged. A system whose output a later one needs gets a guard in its readers or no row.

Details, following #361's reusable shape:

| Decision | Choice | Why |
| --- | --- | --- |
| Where SYSTEMS goes | `kinetra_lab::systems_section`, the last section, after AGENTS, before the rule (ZOOM …) | The shape; the capture tool's click (`demo_motion_click`, MOTION on row 7) and every row above ZOOM keep their places; in the launcher's menu test ZOOM and GHOST CAMERA move down one |
| The list | `demo::tick_systems`, `std::array<kinetra_lab::SystemSwitch, Simulation::TickPipeline::size>` after `Simulation` in `simulation.h`; labels in capitals after the type | The pipeline alias moved into `Simulation`'s public part, so the list can name its size; `Simulation::tick_pipeline()` and `Application::tick_pipeline()` hand it to the rows, as Dotio's `game_tick()` |
| The rows | `kinetra_lab::add_system_rows`: SHOWCASE RUNNER, STEER AGENTS, STEER PLAYER, STEP WORLD | Per system below |
| The summary | `status_text` ends in ` \| systems off: STEER AGENTS, STEP WORLD` via `systems_off_line(systems_off(...))` | `DemoSession::status()` is the session's one-line summary |
| The trace | `main.cpp` passes `Application::systems_off()` to `write_inspector_tick` | The command line cannot switch a system off, so `kinetra_demo --inspect` writes no such field; byte-identical to `main` |
| RESET PARAMETERS | Switches every system of `tick_systems` on again (`kinetra_lab::enable_systems`), the rowless ones included | The user's decision of 2026-12-03 for the three labs, which came during this pull request; #366 adds the helper and does it for Dotio |

**Why each system may or may not be switched off:**

| System | Row | Off means | Later readers, and the guard |
| --- | --- | --- | --- |
| `ShowcaseRunner` | SHOWCASE RUNNER | The script pauses; agents keep their goals | It also clears the last tick's passing events. **Guard:** `PassingAdapter::run` now clears them itself while passing is off (with passing on, its step overwrites them). A no-op with every system on: the events were already empty |
| `PrepareTick` | **none** | — | Fills the snapshot that `PassingAdapter` and the steering of both systems index by mover (`snapshot.bodies[id]`, neighbors, steering settings); off, they would read past an empty vector |
| `NavigateAgents` | **none** | — | Fills `targets` per agent, which `PassingAdapter` and `SteerAgents` index, and puts dormant agents' bodies to sleep in the world, which `StepWorld` must keep still; guarding all three would change what those systems mean |
| `PassingAdapter` | **none** (`row = false`) | — | The PASSING setting (AGENTS) is its switch, by the program's rule; a case shows PASSING off and the system off give the same motion |
| `SteerAgents` | STEER AGENTS | Awake agents coast: no acceleration, no turn | `StepWorld` integrates `body.acceleration`, which persists in the body; off, the last tick's would keep acting without bound (no damping). **Guard:** `PrepareTick` takes acceleration and angular velocity off the awake agents and the player after the snapshot; both steering systems set them for every such body and nothing reads them before, so with every system on nothing changes (all 27 lines and the traces confirm it) |
| `SteerPlayer` | STEER PLAYER | The player ignores input and its walk, and coasts | Same guard |
| `StepWorld` | STEP WORLD | Nothing moves; navigation timers still run | None |

```mermaid
flowchart LR
    Row["SYSTEMS row (kinetra_lab::add_system_rows)"] -->|disable / enable| P["Simulation::TickPipeline (kinetra::Pipeline)"]
    P -->|systems_off| S["status(): … | systems off: STEER AGENTS"]
    P -->|systems_off| T["--inspect record: &quot;systems off&quot;: [&quot;STEER AGENTS&quot;]"]
    L["demo::tick_systems: label, index, row"] --> Row
    L --> S
```

*Takeaway:* one list names Demo's systems; the rows, the summary and the trace read it, and print nothing extra while every system runs.

## What and why

`feat(demo): switch the tick's systems off in a SYSTEMS debug section`, then a merge of #366 (which brought `main` with i4sim's #362) and `docs: the menu's SYSTEMS section is in Demo, Dotio and i4sim` (the SYSTEMS row of the menu's shape in [launcher and overlays](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/demo-systems-menu/docs/launcher-overlays.md#debug-menu)):

- `simulation.h`: `TickPipeline` public, `tick_pipeline()`, `demo::tick_systems` with the reason per system; `application.h`: `tick_pipeline()`, `systems_off()`; `debug/menu.cpp|h`: the section; `renderer.cpp|h`: the summary; `main.cpp`: the trace; `tick.cpp|h` and `passing_adapter.cpp|h`: the two guards and their contracts.
- Tests. `debug_menu_tests.cpp`: SYSTEMS in every label list; the section in tick order, all on (and `tick_systems` index by index, its size at compile time); a row switching STEER AGENTS off and on with the trace field; RESET PARAMETERS switches every system back on, PASSING ADAPTER included. `scene_characterization_tests.cpp` (a `prepare` hook in `Run`): each system off alone in a seeded Corridor-with-passing and a streamed Terrain run (600 frames each, crowd invariants every frame); every row clicked twice gives Corridor-with-passing's recorded line; PASSING off, the passing system off and both give the same motion, and both on differs; with SHOWCASE RUNNER off, PASSING off still forgets the events. `presentation_tests.cpp`: the summary. `launcher/tests/runtime_tests.cpp`: ZOOM on row 10, GHOST CAMERA on 11, SYSTEMS on row 9 and STEER AGENTS on row 6 reaching the session's status.
- Docs: `labs/demo/README.md` (the SYSTEMS row, a paragraph on why each may be off and that RESET PARAMETERS switches them on, the tick-order invariant, *A step in a tick*, the characterization suite's row).
- Media: `docs/media/demo-debug.png`, `docs/media/demo-aids.png`.

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| Rows per system, tick order, all on | `the systems section lists every system that may be switched off in tick order, all on` | Targeted |
| Switching off works and back on; trace says so only meanwhile | `a systems row switches its system off and on, and the trace says so while it is off` | Targeted |
| Each may be off | `a seeded run keeps the crowd invariants with each system off alone` | Targeted |
| On = unchanged | `every systems row clicked twice gives the recorded characterization`; the 23 scene and 4 crowd lines; `--inspect` traces against `main` | Targeted |
| PASSING is its system's switch | `PASSING off and the passing system off give the same run` | Targeted |
| The guards hold | Mutations below; `with the showcase system off, PASSING off still forgets the last tick's passing events` | Targeted |
| Summary | `the summary names the systems that are off, and only while one is` | Full (graphics) |
| Through the launcher | `the debug shortcut opens the menu in dotio and demo and its rows reach the application` | Full (graphics) |
| Only menu pictures change | `kinetra_capture` of every scene, `diff -r` against `main` | Full |

## Verification

On `68bb5da` (on #366's `493e8b1`, `main` `7092ba3`, Kinetra `dc119a0`), Ubuntu 24.04, GCC 13.3. The full capture diff and the traces were taken on `9b0f393` against `main` `82bcaf2`; on `68bb5da` the two refreshed screenshots were rendered again and equal the committed files pixel for pixel:

- `cmake --build --preset graphics`, `xvfb-run -a ctest --preset graphics -j4`: **673/673 passed**, soak included (on `68bb5da`). Demo's 23 scene and 4 crowd characterization lines unchanged (none edited).
- `cmake --build --preset dev` (Lab and engine warnings on): no warnings. `kinetra_demo_presentation_tests`, `kinetra_runtime_tests` and `kinetra_capture` built separately with the dev flags, `KINETRA_TEST_GRAPHICS=ON` and warnings as errors: clean.
- **Traces.** `kinetra_demo --inspect` for Terrain (seed 42, the oracle's agent), Doorway (seed 42) and Corridor (seed 3), 4000 ticks each: byte-identical to `main`'s binary (sha256).
- **Captures.** `kinetra_capture <dir>` for every scene from `main` and from this branch, `diff -r`: Lab's **`demo-debug.png`** and **`demo-aids.png`** differ, each only inside the menu panel (bounding boxes (8, 326)–(332, 428) and (8, 446)–(332, 548)): the SYSTEMS heading under AGENTS and the rows below it one row lower. Every Lab clip and every other screenshot is identical. Both refreshed with `tools/capture/capture_media.sh build-graphics demo-debug demo-aids`, looked at, and the committed PNGs decode to the rendered pixels. Kinetra's `ui-debug-menu` and `ui-debug-layers` frames, played in Demo, also differ only inside the menu panel; by Kinetra's [media guide](https://github.com/SMB-M87/Kinetra/blob/main/docs/media/README.md#which-gifs-a-change-makes-stale) a Lab change that alters only Demo in these GIFs needs no Kinetra pull request, so they follow with the next Kinetra change that makes them stale. The click scripts click Demo's rows by label or above SYSTEMS, so none needed a change.
- Mutations, restored after: `PrepareTick` without clearing the acceleration → the STEER AGENTS row case fails; `PassingAdapter::run` without clearing the events while off → the events case fails.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`, `check_test_input.py` (CI paths), `clang-format --dry-run --Werror` on the changed files: clean. `check_copies.py --term 'offers no way' --term 'every system is on'`: only the new wording in Demo's README.

## Review

Self-review of the final diff: the rows borrow the application's pipeline like every other row; `tick_systems` is checked against the pipeline's size at compile time and index by index in a test; the guards change nothing with every system on (characterizations, traces and captures say so); `labs/i4sim` and `labs/shared` are untouched.

## Open points

- STEER PLAYER off leaves the player coasting at its last velocity with no damping, so in Terrain it drifts on until switched back; a debug view of steering, not of the game.
- Kinetra's `ui-debug-menu.gif` and `ui-debug-layers.gif` show Demo's menu without SYSTEMS until the next Kinetra change refreshes them.

https://claude.ai/code/session_01PNJvEkmMGx1h4esFXHX9Hp

---
_Generated by [Claude Code](https://claude.ai/code)_
