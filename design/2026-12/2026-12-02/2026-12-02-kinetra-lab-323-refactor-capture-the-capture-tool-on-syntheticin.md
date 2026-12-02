# refactor(capture): the capture tool on SyntheticInput and the panels' row points

*Pull request [SMB-M87/Kinetra-Lab#323](https://github.com/SMB-M87/Kinetra-Lab/pull/323), merged 2026-12-02 from `refactor/capture-synthetic-input`.*

*First step of a stack of two for #240; the second, Lab's tests on `SyntheticInput` and the row points with a CI check, merges after this one.*

## Problem

The capture tool wrote the input of every frame by hand and copied the panels' layout to click their rows. `Stage` filled `kinetra::Input` fields in `press`, `click`, `toggle_debug_menu` and `open_settings`, and a clip frame's script returned a hand-made `Input`, of which `advance_frame` stripped the edges by hand (`tools/capture/src/stage.cpp`, 14 lines found by Kinetra's `check_test_input.py`; `scenes.cpp` 16, `busy_stretch.cpp` 2, `tour/tour.cpp` 14). The rows were found by copies of the panels' mapping: `settings_point` (`viewport / 2 + (panel - half_extent()) * scale`), `click_debug_row` and `Tour::row_point` (`debug_menu_origin + Vec2{x, row_top(row) + row_height / 2} * scale`, with Lab's own `debug_menu_origin{8, 32}`), and the tour's `PanelMirror::screen`. SMB-M87/Kinetra#138 and SMB-M87/Kinetra#145 give `kinetra::SyntheticInput`, the row points, `screen_point` and `SettingsOverlay::debug_menu_origin` for exactly this ([design, the capture tool](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-capture-tool)).

**Goals**

1. Every `Input` the stage, the scenes, the i4sim measurements and the tour hand a session or a panel comes from a `kinetra::SyntheticInput`.
2. No copy of a panel's layout is left in the tool: rows come from `row_point`, other panel points from `screen_point`, the menu's place from `SettingsOverlay::debug_menu_origin`.
3. No behavior change: every capture is byte for byte the one `main` renders, and the tour's frames too.

**Non-goals.** Lab's tests (the next step of the stack); `labs/i4sim` and its tests, which another lane finishes in #241; the tour's own checks, dropped on 2026-11-30.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A clip frame's script | `Stage::FrameScript = std::function<void(int frame)>`, which steers the stage before the frame (`aim`, `hold(keys)`, `hold_button(down)`), as `Tour::play` does with `set_held` and `press_mouse`; replaces `FrameInput`, which returned an `Input` | The device keeps what is down across steps and frames, so a script says what changes; `hold` and `hold_button` compare with the device and press or release, so a key or the button that goes down gives its edge once |
| What the other stage calls start from | `step()`, `press`, `click`, `scroll`, `toggle_debug_menu` and `open_settings` release what a script held first | The same frames as before: an `Input{}` after a played clip held nothing |
| Reading what is down | `Stage::state()` and `Tour::state()` read a copy of the device's next frame | `SyntheticInput` has no query, and a copy consumes no event of the real device; no state kept twice |
| Click points | Stage: `row_point(viewport, row)` on both panels. Tour: `DebugMenu::row_point(viewport, row, x)` at the hand's x, and `SettingsOverlay::screen_point` at the same panel points as before (`{64, row_y + 3}`, `{x, actions_y() + 3}`) | The stage's pointer is not drawn, so the default row point serves. The tour draws its pointer in the shared-UI GIFs, so its points stay where they were; `row_point(…, 64)` would move it one panel pixel down and change Kinetra's `ui-settings.gif` |
| Panels without the session's | A `DebugMenu` at `SettingsOverlay::debug_menu_origin`, and a `SettingsOverlay` with the same Lab rows (the tour's `PanelMirror`, which takes the same clicks) asked for the point | A session does not expose its panels; the mirror no longer computes a point, it only lays out the same rows |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No hand-made `Input` in the tool | `python3 external/Kinetra/tools/check_test_input.py tools/capture` | Targeted |
| No layout copy left | `git grep -n -E 'half_extent\(\) \*|DebugMenu::scale|debug_menu_origin\{|\{8, 32\}' -- tools/capture` | Review |
| Every capture unchanged | `kinetra_capture <dir>` (all scenes) on `main` and on this branch, `diff -r` | Targeted, graphics |
| The tour unchanged | `kinetra_capture --tour - \| sha256sum` on `main` and on this branch | Targeted, graphics |
| The tool's tests and smoke run | `ctest --preset graphics -R '^kinetra_capture'` | Targeted |
| Every platform | Pull request CI | Full |

## What and why

- `Stage` holds a `kinetra::SyntheticInput`; `step`, `press`, `click`, `scroll` (new, replaces `step(Input)` with a wheel), `toggle_debug_menu` and `open_settings` go through it. Frame scripts use `hold` and `hold_button`; `demo_walk`, the Maze click, `dotio_shoot`, `dotio_play` and `dotio_sidestep` are scripts now, `held()` and `turn_wheel()` are gone.
- `settings_point` asks the collapsed mirror panel for `row_point`, `click_debug_row` a `DebugMenu` at `SettingsOverlay::debug_menu_origin`; Lab's `capture::debug_menu_origin` and the click constants are removed.
- The launcher pages, `driving_movers` and `showcase_cycle_steps` take their frames from a device.
- The tour's key, button and wheel fields become one `SyntheticInput`; `PanelMirror::screen` is `SettingsOverlay::screen_point`, `Tour::row_point` is `DebugMenu::row_point`.
- `tools/capture/README.md` describes the input and the click points.

Part of #240 (capture tool). After this stack, the i4sim mirrors that remain (another lane, #241) are in `labs/i4sim/tests/presentation_tests.cpp`: `settings_point` and `settings_action` (lines 92-104, used at 205, 227, 230, 232), the debug-menu points at 317 (`Vec2{8, 32} + … * DebugMenu::scale`) and 358 (`menu.screen_origin + … * DebugMenu::scale`), and 123 hand-made `Input`s in `labs/i4sim/tests` by `check_test_input.py`.

## Verification

On `3926a0b`, Ubuntu, `graphics` preset (Release, `KINETRA_LAB_WARNINGS=ON`), in a cloud session:

- `cmake --build --preset graphics --target kinetra_capture_tests kinetra_capture`: no warnings. `ctest --preset graphics -R '^kinetra_capture'`: 37 of 37 passed, `kinetra_capture_smoke` included.
- Captures: `kinetra_capture <dir>` with no scene (all 39, Lab's and Kinetra's `kinetra/ui-*`) built from `main` (`c75c4dc`) and from this branch: 5005 files each, `diff -r` prints nothing.
- Tour: `kinetra_capture --tour - | sha256sum` (19118 frames, 318 s) on `main` and on this branch: both `b2e2c1d7fdc18302e7ac21ee5bddbe80e3b62582da09740e2ea01593f81ada58`.
- `python3 external/Kinetra/tools/check_test_input.py tools/capture`: no finding (46 on `main`).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `clang-format --dry-run --Werror` on the changed files: clean. `check_copies.py --base origin/main`: the hits name `SettingsOverlay`, which the README still names.

CI on `3926a0b`: `checks` passed, with `linux`, `windows (UCRT64)`, `windows (CLANG64)` and `changes` green.

## Review notes

- Own review of the diff against `main`. The device gives edges where the old frames had none: a Dotio script now presses its direction keys and its fire button, where it held them without a press. No reader of those edges is reached: only Dotio reads `mouse_down`, a click teleports only in GHOST CAMERA, which the captures leave off, and no Lab code acts on a press of W, A, S or D. The byte-for-byte comparison shows it for every scene.
- `Stage::click`, `press` and `toggle_debug_menu` give the same frames as before: down in the step, up before the next.
- Old frames that the tour sent twice (a key pressed while it was down) would now throw `std::logic_error`; the script has none, as the render of the whole tour shows.

https://claude.ai/code/session_01PNJvEnaD7NJ2EBwU17z5ER

---
_Generated by [Claude Code](https://claude.ai/code)_
