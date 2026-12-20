# fix(touch): the explain card clear of the touch controls, a key in a menu hides them (Kinetra#358 wiring)

*Pull request [SMB-M87/Kinetra-Lab#1157](https://github.com/SMB-M87/Kinetra-Lab/pull/1157), merged 2026-12-20 from `fix/358-touch-wiring`.*

## What and why

Part of SMB-M87/Kinetra#358; the Lab side of SMB-M87/Kinetra#605. Wiring, one line per call site in the four labs' `session.cpp`, and the shared guide.

- **A key typed in a menu hides the touch controls.** Each lab hands its `TouchControls` the input left over once the menu, the settings panel or a name field took the keys (`without_keys(input)`, or an empty `Input` while a panel is modal), so the controls never saw the key and kept showing. Each `controls_.read(...)` now also passes the frame's whole `input` to Kinetra's new overload, which makes the keyboard the device when that frame has a key or text in it. Demo, Dotio, Evo and i4sim (both of i4sim's reads).
- **Ride-along (the orchestrator's small task, no issue): the guide's `?` follows the density** of SMB-M87/Kinetra#608. `Guide::on_help` passes `input.density` to `SettingsOverlay::toolbar_at`, and `Guide::world_input` takes the finger tap slop at that density (`GestureThresholds::tap_slop_at`), so on a dense phone screen a tap the toolbar would call `?` is the guide's, not the world's. New case in `kinetra_lab_guide`: at density 2 a finger just past the 1× target, and a 20-unit drift that is a tap only at 2×, both go to `?`; at 1× both stay the world's.
- **The explain card keeps clear of the touch controls** (SMB-M87/Kinetra#605, the user's choice B, the nearest free spot). `Guide::keep_clear(areas)` holds the areas the next `Guide::frame` passes to `explain_mode()`; each lab calls `guide_.keep_clear(controls_.areas(guide_.theme()))` right before its `guide_.frame(...)`, one line each, so no lambda reflows. `areas()` is empty while the controls are hidden, so keyboard and mouse keep today's place.
- **A touch tap on `?` keeps explain mode on** (SMB-M87/Kinetra-Lab#1167, ridden along at the orchestrator's word; the user saw it open and close at once). Each lab runs the guide's frame a second time while drawing, on `Guide::shown_input()`, which cleared only the mouse's presses: the lifted finger tapped `?` again and turned explain mode back off. `Guide::remember_shown` now also drops the fingers that ended and clears `started` on the rest, so the drawn frame sees resting fingers but no new tap or press. `kinetra_lab::Session::explaining()` (default `false`, each lab answers from its guide) lets a test see the mode. New graphics cases in Demo and i4sim at 412×915: a tap on `?` turns explain mode on and it is still on ten frames after the finger lifted; both fail without the fix.

`external/Kinetra` records Kinetra `main` at eaebe88, SMB-M87/Kinetra#605's merge commit (the same tree as 54aeba7, where the checks below ran).

## Verification

Block `lab`. Risk level: Full (`verify_impact.py`: rows of more than one area).

On 3e4f740 (Kinetra at eaebe88, the same tree as 54aeba7); f4a01d5 merges `main` (#1176's Dotio tests beside this one's; Dotio dev 309/309 and graphics 69/69 after it):

- `cmake --build --preset dev` on the impact targets; `ctest --preset dev -R '(^kinetra_demo_explain:)|(^kinetra_dotio_settings_file:)|(^kinetra_dotio_hud_file:)|(^kinetra_dotio_explain:)|(^kinetra_evo_explain:)|(^kinetra_i4sim_explain:)|(^kinetra_lab:)|(^kinetra_lab_guide:)'`: 175/175 passed. With this round's change to Dotio's `CMakeLists.txt` the level runs every dev suite: 1604/1604 (`kinetra_i4sim_control_tests` built and run on its own, 82/82).
- `cmake --build --preset graphics` on the impact targets; `ctest --preset graphics -L graphics` on the four labs' graphics tests, `kinetra_lab_guide_graphics` and the launcher: 162/162 passed; Kinetra's suites through `verify_impact.py --run`: 863/863.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; `tidy_changed.py --base origin/main`: 15 runs clean; `check_math.py --base origin/main`: nothing new; `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`: clean.
- Each goal is tested in each lab, through its own session (the reviewer's points 1 to 3), with the helpers in `labs/shared/tests/include/kinetra_lab/testing/touch_session.h`; every case below failed with its lab's line taken out (the `input` argument, the `keep_clear` line, or the `remember_shown` fix):
  - **A digit typed into the debug menu hides the controls**: `kinetra_{demo,dotio,evo,i4sim}_explain:… hides its touch … for digits typed into its debug menu …` (the controls shown, a finger resting on the menu's UPS row, a `3` typed there).
  - **The card keeps clear of the controls**: `kinetra_{demo,dotio,evo,i4sim}_explain:on a phone …'s explain card keeps clear of its touch …`: at 844×390 with the controls shown and explain mode on, a finger dragged over a 50-unit grid rests at each point; no card shown overlaps the lab's `touch_controls()` areas.
  - **A tap on `?` keeps explain mode on**: `kinetra_{demo,dotio,evo,i4sim}_graphics:on a phone a tap on ? turns … explain mode on, and it stays on after the finger lifts (#1167)` at 412×915.
  - The modal reads (i4sim's `idle` read while a panel is open, and each lab's empty `Input` while modal) rest on Kinetra's unit case `kinetra_ui_touch_controls:a key the application took for its menu still hides the controls, …`: while a panel is modal the controls are not on screen, so no session state shows the difference.
- In Kinetra: the card's placement over a grid of finger positions at 844×390, 390×844 and 1280×800 (`kinetra_ui_explain`), and a key the application took hiding the controls (`kinetra_ui_touch_controls`). The `?` density case is `kinetra_lab_guide:on a dense screen the `?` button's touch target and tap slop grow with the density`.

## Review notes

- Shares the four `labs/*/src/presentation/session.cpp` with SMB-M87/Kinetra-Lab#1147; this diff is one line per call site. `guide.h` is changed in `on_help`, `world_input`, `remember_shown` and the new `keep_clear` and `theme()` (the theme the controls' label sizes are measured in).
- The tester's and the reviewer's points without a test now have one in each lab (see *Verification*). The tester's finding 1 on SMB-M87/Kinetra#605 is fixed there (aa99f61); finding 2 (a held, still stick keeps steering once a key hid the controls) was there before and is recorded on #605.
- SMB-M87/Kinetra-Lab#1167 has no `Closes` here: the orchestrator closes it at the merge, as it asked.
- On a phone, text from the soft keyboard (Dotio's name field, for one) now counts as typing and hides the touch controls until the next touch, as Kinetra#605 defines it; worth a look in the playtest.
- For the next worker: the controls' read and the guide's frame run at different places in each lab's frame; the areas the guide gets are the controls' last layout, which is stable within a window size. The fix for `?` is in `remember_shown`, not in `without_presses`: Dotio and i4sim also use `without_presses` for their SETTINGS button and modal panels, where taking the fingers away too would change more than the drawn frame.

Sessions: [worker](https://claude.ai/code/session_01PNJvEok3jM1qQUjzwM5BV6) · [tester](https://claude.ai/code/session_01PNJvEnM1rcnFY4FHkYwSUP) · [reviewer](https://claude.ai/code/session_01PNJvEoerRvgpkwXmsjLt61) · [orchestrator](https://claude.ai/code/session_01PNJvEo2LUa2svM3WJkhwn5)

Effort: 218.2k tokens written (≈ 336 pages) · 116.2M read · $34.38 at 2026-12 prices, 15:25 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEok3jM1qQUjzwM5BV6","role":"worker","written":218240,"read":116198344,"usd":34.3837341,"model":"opus","at":"2026-12-20T15:25:26Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
