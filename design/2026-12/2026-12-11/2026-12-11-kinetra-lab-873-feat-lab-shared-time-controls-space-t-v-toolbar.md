# feat(lab): shared time controls (Space, T, V, toolbar buttons) and Demo on a TimeControl

*Pull request [SMB-M87/Kinetra-Lab#873](https://github.com/SMB-M87/Kinetra-Lab/pull/873), merged 2026-12-11 from `feat/728-time-controls-shared`.*

## Problem

Step 3 of the plan in #869: the shared Lab layer of the time controls, and Demo as the first lab on it. Kinetra main now has `kinetra::TimeControl` (SMB-M87/Kinetra#379) and the toolbar's time controls (SMB-M87/Kinetra#383); Lab records that main and moves the cells the toolbar's buttons now take.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the keys are read | `kinetra_lab::read_time_keys(input, time)` in `input.h`, over `apply_time_actions(actions, time)`; a session passes the input its own keys see (none behind the panel, none while the menu takes typed keys) | Headless and testable without a window; the plan named `session.h`, but nothing in the helper needs the runtime |
| Cards of the buttons | `kinetra_lab::with_time_cards(cards, lab)` in `settings.h`, ids `<lab>.settings.pause_button`, `step_button`, `speed_button` | Named alike in every lab, next to `with_cards()`; Kinetra's `SettingsOverlay` draws the buttons, so Lab draws nothing itself |
| The run rows | A second `add_run_rows(entries, TimeControl &)`; the `RunControls` overload stays until Dotio, i4sim and Evo move (steps 4–6) | The other labs build unchanged in this step |
| Demo's commands | `FrameCommands::toggle_pause` and `single_step` and `DebugChoices::pause_requested`/`step_requested` go; everything writes `Application::time()` | One state, so rows, keys, buttons and the panel's pause never disagree |
| Status and statistics | Status: `PAUSED` or `running`, then the factor when slowed (`running 1/4x`); statistics line: `PAUSED` and `SLOW 1/4x` | The plan asks for PAUSED and the factor; at 1 nothing changes, so existing readers of the status keep working |
| Evo's hand row | `left` 224 (right of `time_controls_right` and the `?` cell), `cell_width` 64 → 60 | At 64 the row ends at 396, past the brain panel's 390 in Evo's smallest window; 60 ends at 388 and "1 FOOD" still fits |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Space, T and V are the time actions; browser keys are none | `kinetra_lab`: "space, T and V are the time actions…" | Unit |
| Keys → actions → `TimeControl` (held key acts once, Space+T in one frame) | `kinetra_lab`: "the time keys pause, step one tick and cycle the speed…" | Unit |
| Run rows over a `TimeControl` write the keys' state | `kinetra_lab`: "the run rows over a TimeControl…" | Unit |
| Demo pauses, steps one tick, existing pause tests | `kinetra_demo` (application, debug menu) | Unit |
| Demo at ¼ for 4N frames equals 1 for N frames | `kinetra_demo`: "slow motion shows the same ticks in more frames…" (Crossing) | Unit |
| Keys, toolbar click and tap in a Demo session; cards registered | `kinetra_demo_explain`: "Space, T and V and the toolbar's buttons by click and tap…" | Session, headless |
| `?` button and Evo's hand row right of the time controls | explain tests of all four labs, `kinetra_evo`, Evo's static_asserts | Unit |
| Keys reach the canvas in the browser, Space does not scroll | `tools/web/web_smoke.mjs` key check (Demo's Crossing) | CI web job |

## What and why

Part of #728

- **Shared layer** (`labs/shared`): `LabAction` gains `pause`, `step`, `slow_motion` bound to Space, T, V in `kinetra_lab::bindings()`; `read_time_keys()` applies them to a `kinetra::TimeControl`; `add_run_rows()` over a `TimeControl`; `with_time_cards()`; `time_controls_help` for SIM CONTROLS.
- **Demo**: `Application` owns a `TimeControl` (`time()`); its rate is `ups × speed`; the session passes it to `SettingsOverlay` (toolbar buttons), reads the keys, and keeps `ModalPause` on the same state. Help lines, three cards, README and statistics line.
- **Layout**: Kinetra main's toolbar ends at `SettingsOverlay::time_controls_right` (200): the guide's `?` button and Evo's hand row start right of it; the explain tests of all labs and the capture tool click the `?` there.
- **Docs**: `docs/launcher-overlays.md` gains *Time controls*: the one state, its four writers and the rule for seconds.
- **Web**: `web_smoke.mjs` presses Space, T, V, Space in Demo's Crossing and checks that the scene stops and plays and the page does not scroll.
- `external/Kinetra` records Kinetra main (`a5d5698`).

## Release video

- **Title card** Pause, one tick, slow motion
- **Plain narration** Demo, Crossing, seed 42: press Space as two groups meet, T a few times, then V twice and Space: the crossing plays at a quarter speed, and the toolbar shows `1/4x`.
- **Programmer narration** One `TimeControl` per lab: keys, toolbar buttons, debug rows and the settings panel all write it; slow motion is a factor on the tick rate, so a slowed run reaches exactly the states of a run at full speed.

## Verification

Level `lab`, rerun on the head after the review (`8b907b4`'s code; `d98d49b` changes only comments, docs and the title of one Evo graphics case, which passes under it):

- `python3 tools/verify/verify_impact.py` targets, `cmake --build --preset dev` and `ctest --preset dev-fast` with its regex (now with `kinetra_verify_impact`): **1131/1131 passed**.
- `cmake --build --preset graphics` and `ctest --preset graphics -L graphics` with its regex, now including the launcher's `^kinetra_graphics:(settings pause toggle|SCENARIOS in demo)` and `kinetra_graphics`: **81/81 passed**.
- clang-format 23.1.5 `--dry-run --Werror` on the changed `*.h`/`*.cpp` (the generated `cards.h` included): clean. `cmake --preset tidy` + `tools/tidy/tidy_changed.py --base origin/main`: 19 runs clean (on `a601d47`; later commits change only tests, the generated cards and docs).
- `check_math.py --base origin/main`: nothing new. `check_docs.py`: all links resolve. `check_copies.py --base origin/main`: 0 places. `make_cards.py --check` for Demo: matches 80 cards.
- CI on `aa523c3`: all green, the web job's five key checks included (`PASS keys: the scene moves / Space pauses / Space plays again / no scroll / no error`).
- Found only by CI, fixed: `cards.h`'s statistics line over clang-format's width (`62f306a`), and the launcher's "settings pause toggle…" case, which expected Space not to pause Demo and 4 SIM CONTROLS lines (`aa523c3`); `tools/verify/impact.md` now selects that case for such a change (`8b907b4`).

## Review notes

- Terrain's state depends on how ticks fall into frames at any speed, slow motion or not: it streams its chunks once per frame (measured: 10 frames of 1/8 s and 20 of 1/16 s at full speed differ by up to 0.27 m). The slow-motion equality test uses Crossing, a fixed scene.
- The web key check could not run here (no Emscripten in this container); the CI web job ran it green.
- **For the next worker** (steps 4–6): pass the lab's `TimeControl` as `SettingsOverlay`'s fourth argument and wrap its `SettingsCards` in `kinetra_lab::with_time_cards(…, "<lab>")`; add the three `<lab>.settings.*_button` cards and regenerate `cards.h`; call `kinetra_lab::read_time_keys(played, time)` with the input the lab's own keys see, then `ModalPause` through `set_paused()`; switch to `add_run_rows(entries, time)` and delete the `RunControls` overload once the last lab moved. Evo's hand row already starts at 224 with 60-pixel cells. `verify_impact.py` does not name the launcher's `kinetra_graphics` for a change to `labs/shared` or a lab's keys: run `ctest --preset graphics -R '^kinetra_graphics:'` too, whose "settings pause toggle…" case presses Space in Demo and Dotio and counts each lab's SIM CONTROLS lines (`PanelLayout`). `make_cards.py` writes lines clang-format checks: keep a card's line within 120 columns.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmJDewhkRQQyM9q7g5) · [manager](https://claude.ai/code/session_01PNJvEpacj1YCrrdbLYhfpc)

Effort: 63k tokens written (≈ 97 pages) · 23.0M read · $7.26 at 2026-12 prices, 21:27 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmJDewhkRQQyM9q7g5","role":"worker","written":63210,"read":22956788,"usd":7.26338476,"at":"2026-12-11T21:27:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
