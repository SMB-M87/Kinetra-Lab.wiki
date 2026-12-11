# feat(i4sim): shared time controls (Space, T, V, toolbar buttons) on a TimeControl

*Pull request [SMB-M87/Kinetra-Lab#878](https://github.com/SMB-M87/Kinetra-Lab/pull/878), merged 2026-12-11 from `feat/728-time-controls-i4sim`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where i4sim's `TimeControl` lives | In `BlueprintSession` (`FactoryController::time()`), not in `Simulation` | The settings toolbar borrows it by pointer for the session's life, while `Simulation` is replaced on every load, restart and replay and is absent on the blueprint screen. It outlives every blueprint: a load or restart sets its pause (a floor waits for RUN, a scene plays) and keeps the speed |
| One pause state | `TimeControl` is the only state the user writes (keys, toolbar, RUNNING and SINGLE TICK rows, RUN button, `ModalPause`); `Simulation`'s `RunState` follows it in `BlueprintSession` (`follow_time()`, each `advance()` and at once in `toggle_pause()`/`suspend()`) | `RunState` stays for the headless users (batch mode, golden, pressure and benchmark runs) and keeps `finished`, which a `TimeControl` cannot hold |
| Single tick and slow motion in `Simulation` | New `Simulation::advance(elapsed, RunMode, speed, tick_limit)`; the old `advance(elapsed, tick_limit)` calls it with the run state's mode at speed 1 | A queued tick goes through the `RunClock` (`RunMode::single_tick`) instead of the immediate `single_step()`, so the rows and T act at the frame's ticks like Demo's. A mode the run state does not allow runs nothing; a speed change re-rates the clock and settles the blend, as a UPS change does |
| P and the touch `||` button | Both go; Q/E stay i4sim's UPS fast-forward | Decided with the user on 2026-12-11 (Space shared, P stops pausing); the toolbar's time buttons are the touch path (as for Evo's `||`), so i4sim's `||` and its card `i4sim.hud.pause_button` go too |

## What and why

Step 5 of the time-controls plan (#869): i4sim gets the time controls every lab shares. Space pauses and runs (and ends the wait for RUN), T runs exactly one tick, V cycles slow motion 1 → ½ → ¼ → ⅛ of the UPS, and the toolbar shows pause/play, one tick and the speed after SETTINGS and DEBUG, with the cards `i4sim.settings.{pause,step,speed}_button`. The RUNNING and SINGLE TICK rows use `kinetra_lab::add_run_rows(entries, time)`. SIM CONTROLS lists i4sim's keys and then `kinetra_lab::time_controls_help`. `labs/shared` is untouched.

Part of #728

## Verification

- `cmake --build --preset dev` on the impact targets and `ctest --preset dev-fast -R '(^kinetra_(i4sim|bench))|(^kinetra_i4sim_explain:)'`: 367 tests pass.
- `cmake --build --preset graphics --target kinetra_i4sim_presentation_tests kinetra_i4sim kinetra_runtime_tests` and `ctest --preset graphics -R 'kinetra_i4sim_graphics|kinetra_smoke:i4sim|^kinetra_graphics:'`: 36 tests pass. This includes the launcher's "settings pause toggle…" case, which counts each lab's SIM CONTROLS lines.
- New tests: T runs one tick and stays paused, also from running; a pause and resume give the same state bit for bit as a run never paused; slow motion at ¼ over 4× the frames equals real time at every check; the time outlives a reload (pause set, speed kept); `Simulation::advance` modes and speed bounds; the rows act through the time; the toolbar's pause button pauses on a tap.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; a Clang `-fsyntax-only -Werror` check of each changed `.cpp`; `tools/tidy/tidy_changed.py --base origin/main`: 11 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py` and `make_cards.py --check` are clean.

## Review notes

- Look at `BlueprintSession::hold()`/`follow_time()` and `Simulation::advance(…, RunMode, speed, …)`: together they are the one place where the run's time meets `RunState`. A finished simulation stays finished while the time says running; the toolbar then shows "pause" over a run that does not move, as the RUNNING row does.
- The HUD's `UPS measured/asked` shows the base rate as asked, so at ¼ the measured count is a quarter of it. I left that as it is.
- The web check of the keys was step 3's (`web_smoke.mjs`, Demo). i4sim's keys are the same shared bindings, so this step does not run it.

For the next worker (step 6, Evo):
- A lab whose simulation object is rebuilt cannot hold the `TimeControl` inside it: the toolbar keeps the pointer for the session's life. Keep it in the object that outlives the reloads, and let the model's own pause follow it.
- `doctest` test names with `]` break `ctest` discovery (`set_tests_properties unknown error`).
- The launcher's graphics tests are in the target `kinetra_runtime_tests` (prefix `kinetra_graphics:`), not `kinetra_graphics`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmsRfso13W1Gvf1enx) · [manager](https://claude.ai/code/session_01PNJvEpacj1YCrrdbLYhfpc)

Effort: 55.8k tokens written (≈ 86 pages) · 19.0M read · $6.25 at 2026-12 prices, 22:52 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmsRfso13W1Gvf1enx","role":"worker","written":55755,"read":19017234,"usd":6.2549163,"at":"2026-12-11T22:52:53Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
