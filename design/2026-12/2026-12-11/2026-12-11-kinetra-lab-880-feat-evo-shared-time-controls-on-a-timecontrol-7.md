# feat(evo): shared time controls on a TimeControl (#728 step 6)

*Pull request [SMB-M87/Kinetra-Lab#880](https://github.com/SMB-M87/Kinetra-Lab/pull/880), merged 2026-12-11 from `feat/728-time-controls-evo`.*

## What and why

Part of #728: step 6 of the plan in #869, "Step 6 (Lab): Evo". Evo, the last lab to move, holds its pause, a queued single tick and the slow-motion speed in a `kinetra::TimeControl` (`evo::Application::time()`), like Demo, Dotio and i4sim:

- **Keys and buttons.** The session reads the Lab's time keys (Space pauses and plays, T runs one tick, V cycles 1 → ½ → ¼ → ⅛) with `kinetra_lab::read_time_keys()`, and the toolbar shows the time buttons (`SettingsOverlay`'s fourth argument), whose cards are `evo.settings.{pause,step,speed}_button`. `PlayAction::pause`, its Space binding and the touch button `||` (card `evo.hud.pause`) go; the touch path is the toolbar's buttons.
- **The tick.** `Application::advance()` runs `RunClock` at `ups × speed` with `time_.mode()`; `Commands::toggle_pause`, `Application::paused` and `request_single_tick()` go. `advance()` now rejects a negative or nonfinite frame time first, so a bad frame no longer moves the camera or takes a queued tick. The UPS row stays the base rate.
- **Modal pause.** The settings panel, naming a creature and the tour pause through `ModalPause` and `set_paused()`. As in Dotio, the tour reads no time keys and drops a tick the toolbar queued behind it.
- **Shared.** The `RunControls` overload of `kinetra_lab::add_run_rows` and the struct go (no lab uses it now), along with its test. The `TimeControl` overload pushes the rows itself.
- **Docs.** Evo's README (controls, touch), its cards page and `cards.h`, its tests README, `labs/README.md` and `docs/launcher-overlays.md`.

## Release video

- **Title card** Evo in slow motion
- **Plain narration** Seed 1, the meadow: press V twice for 1/4x and watch a hunter close in on a grazer; Space pauses, T steps one tick at a time, and the hand still drops food while paused.
- **Programmer narration** The same `TimeControl` as in the other labs: slow motion lowers the rate, not the length of a tick, so a slowed run reaches exactly the states of a run at full speed.

## Verification

Verification block `lab`:

- `python3 tools/verify/verify_impact.py`; `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests kinetra_i4sim_explain_tests kinetra_demo_explain_tests kinetra_dotio_explain_tests kinetra_lab_tests`; `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)|(^kinetra_i4sim_explain:)|(^kinetra_demo_explain:)|(^kinetra_dotio_explain:)|(^kinetra_lab:)'`: 486/486 passed, before and after clang-format.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests`; `ctest --preset graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:)'`: 58/58 passed (16/16 `kinetra_graphics:` after the SIM CONTROLS counts changed).
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on the changed `.cpp` files of the dev build; `cmake --preset tidy` and `tidy_changed.py --base origin/main`: 11 runs clean.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`: all links resolve. `check_copies.py --base origin/main`: 0 places. `make_cards.py … --check` for Evo: matches 134 cards.
- New tests: `kinetra_evo:slow motion runs the same ticks in more frames…` (64 UPS, frames of 1/64 s: 160 frames at ¼ give the same 40 ticks, status, positions and energies as 40 frames at 1, one tick exactly every fourth frame; a step pauses and runs one tick; a bad frame time throws and keeps the queued tick). `kinetra_evo_explain:Space, T and V, the Lab's time keys…` (session level, with the RUNNING row). The touch case now taps the toolbar's pause button. Evo's world fingerprints are unchanged: the tick at speed 1 is the same.

## Review notes

- Look at `labs/evo/src/presentation/session.cpp` (time keys, modal pause, the tour's dropped tick) and `Application::advance()` (rate × speed, the early frame-time check).
- `launcher/tests/runtime_tests.cpp`: Evo's SIM CONTROLS counts in the two `PanelLayout` tables were 3 before this change (Evo had 6 lines) and passed either way. They are now the real 8 (5 of Evo's own plus the 3 time lines).
- The fingerprint tests are world-level (`world_tests.cpp`) and unchanged; Evo has no application-level fingerprint, so the equality test compares status, positions and energies.

**For the next worker**

- With Evo moved, every lab holds a `TimeControl`, and `add_run_rows` has only the `TimeControl` overload. Any remaining text that says "Evo keeps its own pause" is stale.
- Evo's `Application` is never rebuilt (`restart()` works in place), so the `TimeControl` lives in it; the toolbar pointer stays valid.
- `labs/evo/tests` used `application.paused = true` in about 40 places; a `perl -pi` substitution to `time().set_paused(true)` did it all.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnMB2n72ndU4NxVAN2) · [orchestrator](https://claude.ai/code/session_01PNJvEpacj1YCrrdbLYhfpc)

Effort: 47.1k tokens written (≈ 72 pages) · 19.5M read · $5.96 at 2026-12 prices, 23:54 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnMB2n72ndU4NxVAN2","role":"worker","written":47056,"read":19533173,"usd":5.96243882,"at":"2026-12-11T23:54:24Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
