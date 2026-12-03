# feat(dotio): switch the game tick's systems off in a SYSTEMS debug section

*Pull request [SMB-M87/Kinetra-Lab#361](https://github.com/SMB-M87/Kinetra-Lab/pull/361), merged 2026-12-03 from `feat/dotio-systems-menu`.*

Closes #285. The second of two steps; stacked on #359 (`refactor/dotio-passing-system`, PASSING as the system `PassEnemies`), which merges first. Dotio's debug menu gets a section **SYSTEMS** that switches the systems of its game tick off and on, and a run says so while one is off. This sets the shape i4sim (#302) and Demo (#357) follow: see *The reusable shape*.

## Problem

Dotio's tick runs on `kinetra::Pipeline` since #280 with every system on and nothing that reaches `disable()`. The [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline) allows every system to be switched off as a debug function in the debug menu, with the run saying so in its summary and its `--inspect` trace; [Kinetra#130](https://github.com/SMB-M87/Kinetra/pull/130) leaves the rows to the labs.

Goals: rows per system that may be off; the summary and the trace name the systems that are off, and only then; with every system on, every recording and every capture outside the menu unchanged.

## Decisions

Settled with the user on 2026-12-03 (issue), for Dotio, i4sim and Demo alike: the rows go in a section of their own, **SYSTEMS**, one on/off row per system that may be switched off, in tick order; a run prints one line (`systems off: …`) in its summary and its `--inspect` trace only while a system is off; the captures and media that change with the menu are refreshed; the simulation results must not change.

Details chosen within that:

| Decision | Choice | Why |
| --- | --- | --- |
| Where SYSTEMS goes | The last section, after SPAWNING, before the rule (ZOOM …) | A rarely used debug function: the rows people use keep their places, so the capture tool's click list (`dotio_debug_clicks`, row numbers in LAYERS) and the row numbers of the launcher's first menu test stay; only ZOOM and GHOST CAMERA move down one in that test |
| The rows | `kinetra::DebugEntryKind::check` at depth 1, on while the system runs, labelled after the system: MOVE PLAYER, STREAM WINDOW, CONSTRAIN PLAYER, SHOOT BOLT, DECIDE, MOVE ENEMIES, MOVE CRATES, MOVE BOLTS, MOVE ARROWS, CLAMP PLAYER | Same as every other switch in the menu; the label says which type in `tick.h` it is |
| Which systems get a row | All but `PassEnemies` | Per system below |
| The summary | `Session::status()` (Dotio's `status_text`) ends in ` \| systems off: DECIDE, MOVE ENEMIES` | `status()` is the session's "one-line summary" (`kinetra_lab::Session`); Dotio prints no other summary |
| The trace | Each `--inspect` JSON record gets `"systems off": ["DECIDE", "MOVE ENEMIES"]` while one is off | A bare text line would break the JSON-lines format; a field per record says it for exactly the ticks it holds. The command line cannot switch a system off (the program's rule), so `kinetra_dotio --inspect` always writes records without it; the field is for a trace of an application whose menu switched one |
| RESET PARAMETERS | Leaves the systems as they are | It resets the tuning, PASSING and the UPS; a system switch is no parameter. Open to change |
| Shared code | `kinetra_lab::SystemSwitch`, `add_system_rows`, `systems_off`, `systems_off_line`, `systems_section` in `kinetra_lab/debug.h`; the trace field in `write_inspector_tick` | i4sim and Demo use the same; Lab policy, not an engine topic (Kinetra#130 leaves the rows to the labs) |

**Why each system may be switched off** (a system whose output a later one needs gets a guard in its reader, or no row):

| System | Off means | Later readers |
| --- | --- | --- |
| MOVE PLAYER | The player stands; no health or mana regeneration, no cooldown | None need it; ShootBolt keeps the cooldown rule |
| STREAM WINDOW | The window streams once per frame instead of per tick | `Application::advance` streams before the ticks every frame, with 48 cells of margin |
| CONSTRAIN PLAYER | The player passes through walls | A route to a player in a wall is empty (`WeightedGrid::path`: blocked endpoint), so the AI keeps its trip; `plan_shelter` searches from the enemy |
| SHOOT BOLT | The player does not fire | None |
| DECIDE | No decisions; `Every`'s count pauses (Pipeline contract) | States keep executing; `decided` stays false |
| PASS ENEMIES | **No row** | The PASSING setting (ENEMIES) is its switch, by the program's rule; a case shows PASSING off and the system off give the same run |
| MOVE ENEMIES | Enemies stand | The bolts' sweep: `update_bolts` uses the enemies' recorded start only while `enemies_moved_`, otherwise where they stand (existing guard); separation runs only here |
| MOVE CRATES | Crates stand | None |
| MOVE BOLTS | Bolts stand | None |
| MOVE ARROWS | Arrows stand; nothing hits the player | None |
| CLAMP PLAYER | Rewards can lift health and mana above their maximum | The HUD clamps its bars; `Player::update` clamps every tick; rewards add only below the maximum |

```mermaid
flowchart LR
    Row["SYSTEMS row (kinetra_lab::add_system_rows)"] -->|disable / enable| P["GameTick (kinetra::Pipeline)"]
    P -->|systems_off| S["status(): … | systems off: MOVE ENEMIES"]
    P -->|systems_off| T["--inspect record: &quot;systems off&quot;: [&quot;MOVE ENEMIES&quot;]"]
    G["dotio::game_systems: label, index, row"] --> Row
    G --> S
```

*Takeaway:* one list per application names its systems; the rows, the summary and the trace all read it, and print nothing extra while every system runs.

### The reusable shape

For i4sim (#302) and Demo (#357):

- **Section:** `kinetra_lab::systems_section` (`SYSTEMS`), the application's last section, before the rule.
- **List:** `inline constexpr std::array<kinetra_lab::SystemSwitch, Pipeline::size>` next to the pipeline, every system in tick order with its index; `row = false` for a system a setting already switches (i4sim's SAFETY STOP, Demo's PASSING).
- **Rows:** `kinetra_lab::add_system_rows(rows, pipeline, list)`: a check per system with a row, label in capitals after the system's type.
- **Summary:** `status()` appends `" | " + kinetra_lab::systems_off_line(kinetra_lab::systems_off(pipeline, list))` only when the list is not empty, giving ` | systems off: A, B`. i4sim's headless summary line (`i4sim: N ticks, …`) cannot have a system off, as the command line cannot switch one.
- **Trace:** pass `kinetra_lab::systems_off(pipeline, list)` as the last argument of `kinetra_lab::write_inspector_tick`.
- **Tests:** the section's labels in tick order, all on; a row switching its system off and on, with the summary or trace naming it only meanwhile; each system off alone in a seeded run; rows clicked twice give the recorded fingerprint; the setting off equals its system off.

## What and why

- **`feat(shared): SYSTEMS rows over a tick pipeline and the systems off line`.** The helpers above in `kinetra_lab/debug.h` (generic over anything with `enabled`/`enable`/`disable`), and the optional `systems_off` argument of `write_inspector_tick`. Two shared cases. `kinetra_lab_tests` links `nlohmann_json`, which `inspector_trace.h` needs (it built through the system include path only).
- **`feat(dotio): switch the game tick's systems off in a SYSTEMS debug section`.** `dotio::game_systems` in `tick.h`; `Application::game_tick()` and `systems_off()`; the section in `debug/menu.cpp`; the summary in `status_text`; `main.cpp` passes the list to the trace. Tests in `dotio_tests.cpp` (section, row with the trace, each system off alone, rows clicked twice, PASSING off equal to its system off), `presentation_tests.cpp` (summary) and the launcher's menu test (SYSTEMS on row 20, MOVE ENEMIES on row 10 reaches the application). Docs: the shared shape in [launcher and overlays](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/dotio-systems-menu/docs/launcher-overlays.md#switching-systems-off) (*Switching systems off*, and the SYSTEMS row of the menu's shape); Dotio's README (the SYSTEMS row, one paragraph why each may be off, the menu's length in *Open points* 28 → 29 rows). Media: `dotio-debug.png`, `dotio-aids.png`.

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| Rows per system, in tick order, all on | `the systems section lists every system that may be switched off in tick order, all on`; `game_systems` names every system at its index | Targeted |
| Switching off works, and back on | `a systems row switches its system off and on, …`: MOVE ENEMIES off, an awake enemy stands 30 updates, on again it moves | Targeted |
| Summary and trace say it, only while off | The same case (trace record); `the summary names the systems that are off, and only while one is`; shared cases for the line and the field | Targeted |
| Each may be off | `a seeded game runs with each system off alone, …` (10 s, Hard) | Targeted |
| On = unchanged | Every row clicked twice gives the recorded fingerprint; fingerprint, characterization, benchmark and traces against `main` | Targeted |
| The setting is PASSING's switch | `passing off and the passing system off give the same run` (setting off, system off, both: one hash; both on: the recorded characterization) | Targeted |
| Through the launcher | The launcher's menu test clicks SYSTEMS and MOVE ENEMIES | Full |
| Only menu pictures change | `kinetra_capture` of every scene, `diff -r` against `main` | Full |

## Verification

On `2a01656` (stacked on `da71b2c`; base `main` `31e26f4`, Kinetra `dc119a0`), Ubuntu 24.04, GCC 13.3:

- `cmake --build --preset graphics`, `xvfb-run -a ctest --preset graphics -j4`: **651/651 passed** (soak included; #359: 644).
- `cmake --build --preset dev` (Lab and engine warnings on): no warnings; `ctest --preset dev -LE 'soak|graphics'`: 590/590. The graphics test targets (`kinetra_dotio_presentation_tests`, `kinetra_runtime_tests`) and `kinetra_capture` built separately with the dev flags, `KINETRA_TEST_GRAPHICS=ON` and warnings as errors: clean.
- **Recordings.** Behavior benchmark (6 seeds × 30,000 ticks, steering and path, per seed, timing stripped) and eight `--inspect` traces: byte-identical to `main`'s binaries.
- **Captures.** `kinetra_capture <dir>` for every scene, `diff -r` against `main`'s: **two files differ, `dotio-debug.png` and `dotio-aids.png`**, each only inside the menu panel (pixel bounding boxes (8, 542)–(332, 644) and (8, 470)–(332, 572)): the SYSTEMS heading under SPAWNING and the rows below it one row lower. Every clip, `dotio-debug-clip` included (its menu is closed), and every other screenshot are identical. Both refreshed with `tools/capture/capture_media.sh build-graphics dotio-debug dotio-aids` and looked at; the committed PNGs decode to the rendered pixels.
- Mutation, restored after: `add_system_rows` without skipping a system that has no row → the shared case and the Dotio section case fail.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`, `check_test_input.py` (CI paths), `clang-format --dry-run --Werror` on the changed files: clean. `check_copies.py --term '28 rows' --term 'Dotio offers no way'`: no copy left (Demo's own "offers no way" comment is Demo's, for #357).

## Review

Self-review of the final diff: the rows borrow the application's pipeline like every other row; `game_systems` is checked against `GameTick::size` at compile time and index by index in a test; the trace and summary read the same list, which also names `PASS ENEMIES` should a test switch it off; with every system on, `systems_off_line` and the trace field add nothing.

## Open points

- RESET PARAMETERS does not switch the systems back on; say so if it should.
- The menu, with FORCES, PATHS and AIDS on, is one row longer (29) and still runs past a 720-pixel window (Dotio's open point).

https://claude.ai/code/session_01PNJvEmkXSLpVPgqPDrB8TK

---
_Generated by [Claude Code](https://claude.ai/code)_
