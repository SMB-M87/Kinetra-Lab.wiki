# feat(i4sim): switch motion systems off in a SYSTEMS debug section

*Pull request [SMB-M87/Kinetra-Lab#362](https://github.com/SMB-M87/Kinetra-Lab/pull/362), merged 2026-12-03 from `feat/i4sim-systems-menu`.*

Closes #302. i4sim's debug menu gets a section **SYSTEMS** that switches systems of its motion tick off and on, and a run says so while one is off. It follows the shape Dotio set in #361 and reuses its shared helpers in `labs/shared` (`kinetra_lab::SystemSwitch`, `add_system_rows`, `systems_off`, `systems_off_line`, `systems_section`, the trace field of `write_inspector_tick`); `main` with #359 and #361 is merged in, so the branch adds nothing to `labs/shared`.

## Problem

i4sim's motion tick runs on `kinetra::Pipeline` since #301, but nothing reaches `disable()`. The [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline) allows switching a system off as a debug function, in the debug menu only, with the run saying so in its summary and its `--inspect` trace. The open questions were which systems may be off: `MoverStep::around` and `MotionTick::index` are pointers that a switched-off system leaves null.

Goals: one row per system that may be off, in tick order; the summary and the trace name the systems that are off, and only then; with every system on, every recording, golden line and capture outside the menu stays the same.

## Decisions

Settled with the user on 2026-12-03 (issue), for Dotio, i4sim and Demo alike: the rows go in a section of their own, **SYSTEMS**, one on/off row per system that may be switched off, in tick order; a run prints one line (`systems off: …`) in its summary and its `--inspect` trace only while a system is off; the captures that change with the menu are refreshed; simulation results must not change.

Within that, this follows #361's *reusable shape* point by point:

| Decision | Choice | Why |
| --- | --- | --- |
| Where SYSTEMS goes | The last section, after TRAFFIC, before the rule (ZOOM, FRAME SCENE) | As in Dotio. The rows people use keep their places, so the capture tool's click list (`i4sim_motion_clicks`), the graphics suite's row numbers and the launcher's layer test stay |
| The list | `detail::motion_systems`, a `kinetra_lab::SystemSwitch` per system of `MotionPipeline` in tick order, next to the pipeline in `motion_step.h` | The shape's list; labels after the types: RIGHT OF WAY, PREPARE ROUTES, SNAPSHOT BODIES, COORDINATE TRAFFIC, MOVE MOVERS, RESOLVE CONTACTS |
| Which get a row | PREPARE ROUTES and RESOLVE CONTACTS | Per system below. #361 names i4sim's SAFETY STOP as a system whose setting is its switch; RIGHT OF WAY is the same case |
| The rows | `kinetra_lab::add_system_rows` over a small adapter (`ControllerMenu::MotionSwitches`) that asks the session for its simulation at every read and click | A restart or a scene's replay replaces the simulation; the rows must follow it |
| Summary | `Session::status()` ends in ` \| systems off: RESOLVE CONTACTS` | The shape's summary. The headless line `i4sim: N ticks, …` cannot have a system off, because the command line cannot switch one |
| Trace | `main.cpp` passes `Simulation::systems_off()` to `write_inspector_tick` | The shape's trace field; always empty from the command line |
| R and a scene's replay | Keep the switches, as they keep the motion settings (`BlueprintSession::rebuild`) | Otherwise a showcase scene, which replays every few seconds, would switch the system back on unasked. A new blueprint starts with every system on |
| RESET PARAMETERS | Also switches every motion system on again (decided with the user on 2026-12-03, for all three labs) | A local loop over `detail::motion_systems`: no shared helper is on `main` yet; Demo's session (#357) may add one for Demo and Dotio |
| Side effects of a switch | `Simulation::switch_system`: RIGHT OF WAY off ends the grants with an event each, as its setting does; RESOLVE CONTACTS off clears every mover's `contacting` | Without the second, a mover that touched at the switch would be drawn in the alert color for good, as nothing updates the flag while the system is off |

**Why each system may be off, or not** (a system whose output a later one reads without a guard gets no row):

| System | Off means | Row |
| --- | --- | --- |
| RIGHT OF WAY (`RightOfWayAdapter`) | No mover holds a right of way: the run of `MotionSettings::right_of_way` off (existing bench case; new case below for a switch in mid-run) | **No**: the setting is its switch |
| PREPARE ROUTES (`PrepareRoutes`) | `routes_prepared` stays false, so every mover follows its route in its own step, after coordination read the routes as the last tick left them. Without coordination it changes nothing | Yes |
| SNAPSHOT BODIES (`SnapshotBodies`) | `MotionTick::snapshot`, `boxes` and `index` stay empty: coordination and `NeighborQuery` dereference the index | **No** |
| COORDINATE TRAFFIC (`CoordinateTraffic`) | The last tick's stop lines, controls and coordination flags are never cleared, so they hold movers for good | **No**: the traffic and passing settings are its switches |
| MOVE MOVERS (`MoveMovers`) | The fleet stands while production and time run on; the frame's steering refill would replay an older tick | **No** |
| RESOLVE CONTACTS (`ContactResolver`) | Touching movers are neither counted nor pushed apart; nothing after it in the tick reads what it writes | Yes |
| SAFETY STOP, a step of MOVE MOVERS | The run of `MotionSettings::safety_stop` off (existing bench case) | **No**: the setting is its switch. The other seven steps hand the next what it needs (`MoverStep::around`, the target, the velocity) |

```mermaid
flowchart LR
    Row["SYSTEMS row (kinetra_lab::add_system_rows)"] -->|MotionSwitches| S["Simulation::switch_system"]
    S --> P["MotionStep: MotionPipeline (kinetra::Pipeline)"]
    L["detail::motion_systems: label, index, row"] --> Row
    P -->|systems_off| St["status(): … | systems off: RESOLVE CONTACTS"]
    P -->|systems_off| T["--inspect record: &quot;systems off&quot;"]
    R["R, scene replay (BlueprintSession::rebuild)"] -->|copies the switches| S
```

*Takeaway:* one list names the motion systems; the rows, the summary and the trace read it, and print nothing extra while every system runs.

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| The list and its rows | `the motion systems are listed at their index, with rows only for those that may be off` | Targeted |
| RESET PARAMETERS switches them on again | `reset parameters switches every motion system on again` (controller) | Targeted |
| Rows in tick order, all on, switching works, R keeps them | `the systems section switches each motion system that may be off, in tick order` (controller) | Targeted |
| All on = unchanged | `every systems row clicked twice leaves the run as it was`; the 13 golden lines, pressure lines and the Release sweep against its recording | Targeted, Full |
| Each may be off | `RESOLVE CONTACTS switched off neither counts nor resolves a contact`; `PREPARE ROUTES switched off follows each route in the mover's own step`; `every catalog floor runs with both switchable systems off` (5 floors × 4 profiles, coordination on) | Targeted |
| The setting is RIGHT OF WAY's switch | `RIGHT OF WAY switched off in a run gives the run of its setting turned off then` (trajectory and event log equal) | Targeted |
| Summary and trace say it, only meanwhile | `a SYSTEMS row switches a motion system off, and the summary names it only meanwhile` (graphics, through the real menu); `the inspector trace names the switched-off systems only while one is off` | Targeted, Full |
| Only menu pictures change | `kinetra_capture` of every scene, `diff -r` against `main` | Full |

## What and why

- **`feat(shared): …`** — #361's shared commit, cherry-picked before #361 merged; since `main` is merged in, it adds nothing to the diff.
- **`feat(i4sim): switch motion systems off in a SYSTEMS debug section`.** `detail::motion_systems` and `MotionStep::system_on`/`switch_system`/`systems_off` in `motion_step.h`; `Simulation::system_on`/`switch_system`/`systems_off`; the section in `controller_menu.cpp`; the switches across `BlueprintSession::rebuild`; the summary in `session.cpp`; the trace argument in `main.cpp`. Tests in `simulation_tests.cpp`, `controller_tests.cpp` (two existing label lists and a row count gain SYSTEMS) and `presentation_tests.cpp`. Docs: i4sim's README (the SYSTEMS row, a paragraph on why each system may be off, the menu's height in *Open points*), its tests README, `///` contracts.
- **`docs(media): show i4sim's SYSTEMS section in the debug screenshots`.** `i4sim-debug.png`, `i4sim-aids.png`.
- **`feat(i4sim): RESET PARAMETERS switches every motion system on again`.** The row's action, its `///` contract, the README and a controller case.
- **`docs: SYSTEMS is a section in Dotio and i4sim`.** `docs/launcher-overlays.md`'s SYSTEMS row; i4sim's README links the shared [switching systems off](https://github.com/SMB-M87/Kinetra-Lab/blob/main/docs/launcher-overlays.md#switching-systems-off).

## Verification

On `d95fc92` (base `main` `c8ed847`, Kinetra `dc119a0`), Ubuntu 24.04, GCC 13.3:

- `cmake --build --preset graphics`, `xvfb-run -a ctest --preset graphics -j3`: **657/657 passed** (soak and graphics included): the 13 golden lines (with #360's) and the pressure lines unchanged.
- `cmake --build --preset dev` (Lab and engine warnings on): no warnings; `ctest --preset dev -LE 'soak|graphics'`: 596/596.
- **Sweep.** `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` (Release, 400 runs): *Every run equals the recording*.
- **Robustness**, a scratch run not committed: the 5 catalog floors and 6 showcase scenes under all four profiles, with RIGHT OF WAY and junction and corridor traffic on, each of the four switchable candidates off alone, two pairs and all four off, up to 60,000 ticks: 264 runs, no exception, every position finite. The committed case keeps 2,000 ticks on the catalog floors.
- **Captures.** `kinetra_capture <dir>` for every scene on `main` and on this branch, `diff -r`: **two files differ, `i4sim-debug.png` and `i4sim-aids.png`**, each only inside the menu panel (pixel bounding boxes (8, 614)–(332, 692) and (8, 494)–(332, 572)): the SYSTEMS heading under TRAFFIC and ZOOM and FRAME SCENE one row lower. Every clip (`i4sim-debug-clip` has its menu closed) and every other screenshot are identical. Both refreshed with `tools/capture/capture_media.sh build-graphics i4sim-debug i4sim-aids` and looked at; the committed PNGs decode to the rendered pixels. The capture scripts and the launcher's menu tests need no change (rows above SYSTEMS keep their numbers); the launcher's layer test only has its row count in a comment updated (26 → 27).
- Mutations, restored after: `switch_system` without clearing `contacting` fails the RESOLVE CONTACTS case; `rebuild` without copying the switches fails the controller's section case.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`, `check_test_input.py` (CI paths), `clang-format --dry-run --Werror` on the changed files: clean. `check_copies.py --term 'no debug row switches' --term '26 menu rows' --term '680 pixels' --term 'offers no way to do'`: no copy left.

## Review notes

Self-review of the final diff against `main`:

- The rows borrow the menu's adapter, which outlives them, and reach the simulation only through `BlueprintSession`, so a replaced simulation is never read through a stale reference.
- `motion_systems` names each system at its own index (case above); its size is `MotionPipeline::size` at compile time.
- With every system on, `systems_off()` is empty, `status()` and the trace records are byte for byte as before, and no tick takes another branch: the pipeline's switches are only read.
- `Simulation::switch_system(right_of_way, false)` has no row today; its grant ending is kept and tested so that a later row, or a test, sees the same run as the setting.

After merging `main` (`82bcaf2`, with #359 and #361) into the branch: `cmake --build --preset dev` without warnings; `ctest --preset dev -LE 'soak|graphics' -R 'kinetra_lab|kinetra_i4sim_controller|kinetra_dotio|kinetra_capture|kinetra_i4sim:'` 356/356; `xvfb-run -a ctest --preset graphics -L graphics` 62/62; `i4sim-debug`, `i4sim-aids`, `dotio-debug` and `dotio-aids` rendered again equal the committed PNGs pixel for pixel; `check_docs.py` clean. After the RESET PARAMETERS commit: `cmake --build --preset dev` without warnings, `kinetra_i4sim_controller_tests` all passed. The full runs in *Verification* were on `d95fc92`, before the merge, which brought only Dotio's change and the shared commit already here.

## Open points

- The HUD does not say which systems are off; the SYSTEMS rows and the session's summary do.

https://claude.ai/code/session_01PNJvEm5DZHDDztfrqwgwuj

---
_Generated by [Claude Code](https://claude.ai/code)_
