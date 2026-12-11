# feat(i4sim): input actions and touch controls (#802 step 4)

*Pull request [SMB-M87/Kinetra-Lab#832](https://github.com/SMB-M87/Kinetra-Lab/pull/832), merged 2026-12-11 from `feat/802-4-i4sim`.*

## What and why

Part of #802, step 4: i4sim reads its input as actions and plays by touch, as Dotio (#815), Demo (#817) and Evo (#825) do.

- `i4sim::FactoryAction` and `i4sim::bindings()` (in `controller.h`): pause (Space, P), restart (R), workload (G), fit (F), slower/faster (Q, E), Shift, hold (right mouse button) and the six layer keys (1–6), written out; the Lab's move pans. `FactoryController::handle_input` reads `FactoryActions`; its `Input` overload reads them through the bindings, so tools and tests keep driving it with key presses.
- The pointer is `Actions::point`: a left click or a tap selects, and a tap presses RUN. The right click (hold or block) and Shift+click (goal) stay mouse; the wheel or a pinch zooms in Debug Mode.
- Touch controls from Kinetra (`i4sim::touch_controls()`): the move stick bottom left (pans), `||` (pause) and `R` (restart) bottom right. Each has an explain card.
- While touch shows the controls, all the HUD's text (the statistics, message, producer inspection and description) moves to the bottom middle between them, scaled down where it would not fit (`hud_place()`), and the hint strip stays above them: the Decisions' HUD rule. The keyboard/mouse HUD stays as it is. The layers have no touch button: they draw only in Debug Mode, which stays mouse and keyboard, as the debug menu and the inspector do. A tap on the debug menu or the inspector reaches nothing.
- The blueprint screen reads Kinetra's overlay actions: back or menu leaves (Escape, M), confirm retries discovery on its error page; going back from the SHOWCASE page presses the keys of `UiAction::menu` from Kinetra's default bindings, instead of a hard-coded `Key::m`.

## Release video

- **Title card** i4sim by touch
- **Plain narration** Tap the screen and a stick and two buttons appear: push the stick to look around the factory, tap a mover to inspect it, pause and restart with the buttons. The factory's numbers move to the middle, between your thumbs.
- **Programmer narration** i4sim now reads named actions instead of keys; the same Kinetra on-screen controls as the other labs add a stick and buttons to those actions, and the HUD places its text between them while touch is the device.
- What to film: `showcase/corridor-passing`, seed 42, a phone-landscape window (844×390); first touch, pan with the stick, tap a mover, `||`, `R`, then a key press that hides the controls again.

## Verification

Block `lab`, on 9c30bea:

- `cmake --build --preset dev` on the impact targets; `ctest --preset dev-fast -R '(^kinetra_(i4sim|bench))|(^kinetra_i4sim_explain:)'`: 365/365 passed.
- `cmake --build --preset graphics --target kinetra_i4sim_presentation_tests kinetra_i4sim`; `ctest --preset graphics -R 'kinetra_i4sim_graphics|kinetra_smoke:i4sim'`: 19/19 passed.
- clang-format `--dry-run --Werror` on the changed files; `tidy_changed.py --base origin/main`: clean; `check_math.py`: nothing new; `check_docs.py`, `check_copies.py`: clean. `cards.h` regenerated with `make_cards.py` (109 cards).
- Existing controller outcomes unchanged: the controller tests now press each action's first key through `bindings()` (`tap(input, FactoryAction::...)`), "space and p pause and resume" keeps its literal keys, and a new case pins every binding to today's keys. New: a tap selects and presses RUN; the touch controls' cards, their clearance from the HUD and the hint strip at 1280×800, 844×390 and 390×844; stick pans, `||` pauses, `R` restarts; the controls draw only while touch is the device.
- Looked at headless screenshots (844×390, 1280×800): the HUD's lines sit between the stick and the buttons, the hint strip above the stick.

## Review notes

- Small change of keyboard behaviour on the blueprint screen's error page only (shown when no blueprint is found): Space now retries as Enter does, since it reads `UiAction::confirm`. Everything else on the keyboard and mouse is unchanged.
- For step 5: no Lab code uses `HelpOverlay::update(input, Key)` or `LauncherBindings::menu_key` any more (`git grep` on 2026-12-11 finds none in `labs`, `launcher`, `tools`); the launcher's own tests still tap `Key::m` to reach the menu, which is the default binding of `UiAction::menu`.
- For the next worker:
  - `kinetra::default_ui_bindings()` returns an array by value: iterating `default_ui_bindings()[i].chords.front()` in a range-for dangles (it crashed the graphics suite). Keep the array in a local first.
  - The guide's hint strip is wider than a 390-pixel portrait window (398); the touch test therefore checks only the HUD's own text for staying on screen.
  - The tour card at the bottom left covers part of the HUD in both input modes, as before this change.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnqqhndN9KtdkFKx5A) · [manager](https://claude.ai/code/session_01PNJvEo83H4LTJXAod5dRGB)

Effort: 71.7k tokens written (≈ 110 pages) · 32.8M read · $9.72 at 2026-12 prices, 14:29 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnqqhndN9KtdkFKx5A","role":"worker","written":71670,"read":32816926,"usd":9.72350188,"at":"2026-12-11T14:29:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
