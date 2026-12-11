# feat(demo): play Demo by touch through input actions

*Pull request [SMB-M87/Kinetra-Lab#817](https://github.com/SMB-M87/Kinetra-Lab/pull/817), merged 2026-12-11 from `feat/802-2-demo`.*

## What and why

Part of #802 (step 2: Demo). Demo now reads its input through actions and Kinetra's on-screen controls, as Dotio does since #815.

- `demo::Action` and `demo::bindings()` (`input/mapping.h`): the Lab's move, `turn_left` (Q, Shift+Left), `turn_right` (E, Shift+Right), `strafe_left`/`strafe_right` (A, D, which still move sideways while Shift turns the arrows into turning) and `shift` (Shift, for the click that walks the player). `read_commands(const Actions &)` replaces the key reads; `read_commands(const Input &)` reads through `bindings()`, so every existing test and fingerprint is unchanged.
- `demo::touch_controls()`: the move stick bottom left, `>` (turn right) in the bottom-right corner and `<` (turn left) above it. A tap in the world is `Actions::point.started`, so it walks, selects or commands as a click does.
- Session: keeps `controls_` and the frame before's `actions_` as Dotio does (`idle` input with the real pointer behind the settings panel), draws the controls over the statistics and under the menu, registers their cards, keeps the hint strip above them, and overrides `device()`.
- HUD rule of the Decisions: while the controls show, the statistics line moves from the bottom left to the bottom middle between them, scaled down where it would not fit (`demo::statistics_place`). Keyboard and mouse see it bottom left, unchanged.
- Three new cards (`demo.hud.move_stick`, `demo.hud.turn_left`, `demo.hud.turn_right`) in the README, `cards.h` regenerated; the README's controls table names the touch controls.

## Release video

- **Title card** Demo by touch
- **Plain narration** In Terrain, seed 42: tap once, push the left stick to walk the player, hold `<` to turn it, then tap the ground and watch it walk there; the statistics line sits between the controls.
- **Programmer narration** The same `FrameCommands` come from keys, a mouse click or a finger: Demo reads `kinetra::Actions` through its bindings and Kinetra's `TouchControls`, and only the HUD's placement knows that touch is the device.

## Verification

Block `lab`, at a451fcf:
- `verify_impact.py` targets built in `dev`; `ctest --preset dev-fast` on its regex: 244 tests passed; after formatting, `kinetra_demo` and `kinetra_demo_explain`: 120 passed.
- `graphics`: `kinetra_demo_presentation_tests` and `kinetra_demo`, `ctest --preset graphics -R 'kinetra_demo_graphics|kinetra_smoke:demo'`: 13 passed. Headless screenshot of the touch frame checked by eye (controls in both corners, statistics between them, hint strip above the stick).
- clang-format `--dry-run --Werror` clean; `tidy_changed.py --base origin/main`: 7 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`, `make_cards.py --check`: clean.

New tests: a pinch zooms and ends the zoom hint; a tap gives the click's pointer command and held turn actions the keys' commands (`application_tests`); the controls have cards, clear the statistics and the hint strip in three window sizes, a finger makes the device touch and a key hides them; the move stick moves the player and `<` turns it (`explain_tests`); the statistics line's place with and without the controls, and the controls drawn only while touch is the device (`presentation_tests`).

## Review notes

- Turn as two buttons, as the plan says (step 1's notes did not ask for a turn stick); labels `<` and `>` because a 26 px button has no room for words.
- Pinch zoom (review): the session hands `DebugChoices::apply` the actions' zoom, the wheel's notches plus a pinch's steps, so a pinch zooms in Debug Mode as the wheel does and ends the "Pinch to zoom" hint; for keyboard and mouse it is the wheel as before. Tested in `explain_tests`.
- The debug menu and inspector stay mouse and keyboard, as decided; on a narrow window the inspector can lie over the turn buttons.

For the next worker:
- Copy Dotio's session shape from #815 as the plan says; the one new piece is a lab whose HUD is a single text line: `statistics_place()` in `renderer.cpp` centers and scales it between the inner edges of the corners' controls.
- `SyntheticInput::touch_tap` on a world point gives `Actions::point.started` with the position; the controls take a finger that lands on them, so it never reaches the world.
- To screenshot headless, dump `runtime.reader().frame()` (rows top-down) after `session->render(runtime)`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmK1XtUXR7YeKGkm6E) · [orchestrator](https://claude.ai/code/session_01PNJvEo83H4LTJXAod5dRGB)

Effort: 42.4k tokens written (≈ 65 pages) · 17.1M read · $5.45 at 2026-12 prices, 12:03 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmK1XtUXR7YeKGkm6E","role":"worker","written":42396,"read":17104428,"usd":5.45362634,"at":"2026-12-11T12:03:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
