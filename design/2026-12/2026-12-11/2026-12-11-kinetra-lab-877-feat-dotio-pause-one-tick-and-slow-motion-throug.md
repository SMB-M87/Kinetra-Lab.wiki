# feat(dotio): pause, one tick and slow motion through kinetra::TimeControl (#728 step 4)

*Pull request [SMB-M87/Kinetra-Lab#877](https://github.com/SMB-M87/Kinetra-Lab/pull/877), merged 2026-12-11 from `feat/728-time-controls-dotio`.*

## What and why

Part of #728, step 4 of the plan in #869: Dotio holds its time in `kinetra::TimeControl`, like Demo since #873. Space pauses and plays, T runs one tick, V cycles slow motion (1, 1/2, 1/4, 1/8), and the toolbar's three time buttons do the same. They share one state with the RUNNING and SINGLE TICK rows, the settings panel's pause and the tour's pause.

- `dotio::Application`: `paused` and `step_requested_` are gone. `time()` holds the pause, the queued tick and the speed, and `paused()` reads it. `request_single_tick()` is gone too, since the SINGLE TICK row is `kinetra_lab::add_run_rows(entries, time)`. `ups` stays the base rate.
- `advance()` runs the clock at `time.rate(ups)` with `time.mode()`. The commands of a frame apply to each tick it runs, so **everything slows, the player too**, and a held key acts on a stepped tick (decided with the user on 2026-12-11).
- Session: the `TimeControl` is `SettingsOverlay`'s fourth argument. `kinetra_lab::read_time_keys(played, time)` reads the keys, then `ModalPause` goes through `set_paused()`. SIM CONTROLS lists the time keys. Explain uses `with_time_cards(…, "dotio")` and has three new cards, `dotio.settings.{pause,step,speed}_button`. `cards.h` is regenerated.
- The statistics line shows `SLOW 1/4x` after the rates. The status text shows the speed after PAUSED or playing.
- Docs: Dotio's README (controls and the frame section), its tests README and the time controls section of `docs/launcher-overlays.md`.

## Release video

- **What to film:** Dotio, seed 42, Medium. Walk into the first fight, press V twice (1/4x), dodge an arrow, press Space and step the fight with T while holding D. The player moves exactly one step per T.
- **Title card:** Slow motion and single ticks in Dotio
- **Plain narration:** Slow the game down, or stop it and step it one moment at a time. You slow down too, so a fight in slow motion is the same fight.
- **Programmer narration:** Slow motion is a factor on the clock's rate, not on the tick. Input is read every frame and applied on each tick, so a run at 1/4 reaches exactly the states of a real-time run in four times the frames. A test checks that hash for hash.

## Verification

Block `lab`, with targets from `tools/verify/verify_impact.py`:

- `cmake --build --preset dev --target kinetra_dotio_tests kinetra_dotio_metamorphic_tests kinetra_dotio_bench_adapter_tests kinetra_dotio_cornered_benchmark kinetra_dotio_strength_speed kinetra_bench kinetra_dotio kinetra_dotio_explain_tests`, then `ctest --preset dev` with the impact regex: 134/134 passed.
- `cmake --build --preset graphics --target kinetra_dotio_presentation_tests kinetra_dotio kinetra_runtime_tests`, then `ctest --preset graphics -R '(kinetra_dotio_graphics|kinetra_smoke:dotio)|(^kinetra_graphics:)'`: 37/37 passed. This includes "settings pause toggle and navigate in demo and dotio", where Space now pauses Dotio too and Dotio has 6 SIM CONTROLS lines.
- New tests:
  - "slow motion plays the fight of real time in more frames": at 1/2, 1/4 and 1/8 the hash after every tick equals real time's, in 2, 4 and 8 times the frames.
  - "a held key moves the player on a stepped tick as on a running one".
  - The recorded fingerprint `0x554d8d0ba828357a` holds unchanged, and still holds after the speed cycles back to 1.
- clang-format 23 `--dry-run --Werror` on the changed files passes. Clang `-fsyntax-only -Werror` with the warning set passes on each changed `.cpp`. `tidy_changed.py --base origin/main` is clean on every changed file.
- `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main` and `make_cards.py … --check` pass.

## Review notes

- Look at `Application::advance` (`labs/dotio/src/application.cpp`) and the session's frame order (`labs/dotio/src/presentation/session.cpp`): time keys, then `ModalPause`.
- `RESET PARAMETERS` still resets only the UPS, not the slow-motion speed. The speed is a time control, not a parameter.
- `labs/shared` is untouched, as the plan asks (step 5 runs at the same time). `docs/launcher-overlays.md`'s last time-controls sentence also changes in step 5, so the second to merge resolves one line.

### For the next worker

- `launcher/tests/runtime_tests.cpp` "settings pause toggle…" counts each lab's SIM CONTROLS lines in `PanelLayout(n, …)`. Adding the three time lines changes `n`.
- For an exact slow-motion equality test, use `ups = 64` with frames of 1/64 second. Their sums are exact in binary, so each frame runs exactly 0 or 1 ticks.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpowum2eMiTJJcs8EN) · [manager](https://claude.ai/code/session_01PNJvEpacj1YCrrdbLYhfpc)

Effort: 46.9k tokens written (≈ 72 pages) · 20.5M read · $6.28 at 2026-12 prices, 23:07 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpowum2eMiTJJcs8EN","role":"worker","written":46888,"read":20542701,"usd":6.28213758,"at":"2026-12-11T23:07:19Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
