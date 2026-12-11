# feat(evo): input actions and touch controls (#802 step 3)

*Pull request [SMB-M87/Kinetra-Lab#825](https://github.com/SMB-M87/Kinetra-Lab/pull/825), merged 2026-12-11 from `feat/802-3-evo`.*

## Problem

Evo read its keys, wheel and clicks straight from `Input`, so a touch screen could only tap. Step 3 of #802 puts Evo on input actions and Kinetra's on-screen controls. Both of Evo's bottom corners already hold a HUD (the census panel and the statistics lines at the left, the population graph at the right), so the controls would cover them. The decided HUD rule (Dotio's option C) moves one line, and Evo has more than that.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| HUD beside the controls | Option C of the [Evo mockups](https://claude.ai/artifact/CrSFs983cvfeU9EVd1rQJV): while the controls show, the statistics lines move to the bottom middle between them, scaled down where they would not fit. The census panel, the flows panel, the population graph and the chronicle are hidden until a key or the mouse is used again | Chosen by the user on 2026-12-11. The flows panel and the chronicle are stacked on the census panel and the graph, so they follow them. Keyboard and mouse players see the HUD as before |
| Dropping a hand tool by touch | Hold the `1` or `2` button and put a second finger on the meadow: the tool drops where that finger lands, like a right click | Chosen by the user on 2026-12-11 (option 1). It acts when the finger goes down, not as a tap: Kinetra's gestures read no tap while another finger touches (`Finger::company`) |
| Controls | Move stick bottom left (pans the free camera, like WASD). Bottom right, from the corner up: `\|\|` pause, `1` FOOD, `2` FIRE | As the plan lists them. The brain panel's buttons and the toolbar take a tap through the pointer |
| Action names | `evo::PlayAction` / `PlayActions` | `evo::Action` is already the brain's output |
| Hint strip | Above the statistics lines, and above the controls it overlaps horizontally (the stick, not the buttons at the right) | Otherwise it would float above the right-hand buttons in the middle of the left edge |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Controls have cards and keep clear | 1280×800, 844×390, 390×844 in MEADOW and MEADOW WITH CAMPS: after a first touch the device is touch, nothing is unexplained, the four controls overlap neither the statistics lines nor the hint strip, and the census, graph and flows are hidden. A key brings them back (`explain_tests.cpp`) | Targeted |
| Stick, pause, hand | The stick pushed right pans right. `\|\|` pauses and resumes. A tap alone drops no food; with FOOD held, a second finger drops food and FOOD is picked (`explain_tests.cpp`) | Targeted |
| Tools pick through actions | The new `picked_tool(started, clicked, pointer, fire)` picks as the keys and the toolbar do, and matches the `Input` overload (`application_tests.cpp`) | Targeted |
| Drawn | The `\|\|` button draws only while touch is the device and goes at a mouse move. In touch mode the statistics place starts right of the stick. In keyboard mode it is exactly `hud::line_top` at the left margin (`presentation_tests.cpp`) | Full (graphics) |
| Keyboard and mouse unchanged | Every existing Evo test, including fingerprints and the hand's right click | Full |

## What and why

Part of #802

Evo now reads pan, pause, the hand's tools and zoom through `evo::bindings()` (the Lab's move, Space, 1 and 2, written out) and `kinetra::ui::TouchControls` (`evo::touch_controls()`). Its selection, brain panel and toolbar presses read `Actions::point`, so a tap works where a click does. The name editor stays a keyboard read. The debug menu, the overlays' legend and naming a creature stay mouse and keyboard, as decided.

## Release video

- **Title card**: Evo by touch
- **Plain narration**: On a phone, Evo shows a stick and three buttons. The stick moves the view. Hold the 1 button and touch the meadow to scatter food. The statistics move between your thumbs while you play.
- **Programmer narration**: Evo's input goes through `kinetra::Actions` and Kinetra's on-screen controls. While touch is the device, `statistics_place()` centers and scales the statistics lines between the corners' controls, and the corner panels are hidden.
- Film: `kinetra_evo` at 844×390 with seed 7. Tap once to show the controls, pan with the stick, then hold `1` and drop food far from the creatures. It shows the second-finger hand and the HUD moving between the thumbs.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests` and `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)'`: 425/425 passed (after merging origin/main with #821).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'` under xvfb: 42/42 passed.
- clang-format 23 `--dry-run --Werror` on the changed files. `tools/tidy/tidy_changed.py --base origin/main`: 7 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`, `make_cards.py --check`: clean.
- I compared real headless frames at 1280×800 and 844×390 against mockup C.

## Review notes

- The hand by touch reads the frame's raw fingers in `play_input`: any finger that starts this frame and is not held by a control. This is the only raw-finger read in the lab. A cleaner fix is in Kinetra: a finger beside one held by a `TouchControls` should still count as a tap (it would leave `company` out for control fingers). If the manager wants that, it is a Kinetra issue; this step does not need it.
- A selected creature's brain panel lies under the `1`, `2` and `||` buttons, on a phone (where the panel is taller than the window) and also at 1280×800 with touch shown (`1` and `2` at about y 527 and 626, panel from 150 to 654). The buttons take a finger first, so the panel's lowest rows (FWD) cannot be tapped there. This is the same as Demo's inspector on a narrow window. It is not fixed here.
- The statistics lines are drawn under the brain panel in the middle, as they were at the left before.
- Review fix (c3839f3): `kinetra_lab::Guide::world_input()` now drops fingers that went down on `?`, the current hint or the tour's card, so a tap there reaches no `Actions::point`. This affects every lab: before, Demo and Dotio also passed such a tap to the world. In Evo a tap on the overlays' legend reaches nothing. Kinetra's `beside_tour()` still filters only the mouse; making it finger-aware is a possible Kinetra follow-up.
- In windows narrower than about 300 px with touch shown, `statistics_place()` has no lower bound on the scale, so the lines can shrink until they are unreadable (review nit, not changed). 390 px portrait is fine.
- `statistics_top()` for the debug overlays' legend stays the keyboard one: the legend is debug, and debug stays mouse and keyboard.

For the next worker:
- A lab enum named `Action` can already exist (Evo's brain has one). Check before naming the lab's actions.
- Kinetra's tap needs one finger alone the whole time (`Finger::company == 0`). "Hold a button and tap" does not reach `Actions::point`. Read the finger's start instead, or ask Kinetra for a control-aware tap.
- A lab that starts reading taps through `Actions::point` must check every filter in front of its world input for fingers as well as the mouse (the guide is fixed here; any lab-own overlay is not).
- The generated `cards.h` must pass clang-format: a card line longer than about 100 characters fails CI's format step.
- A lab with panels in both corners: hide them while `controls.shown()` and keep only the text lines between the controls (`statistics_place()` here, and Demo's).

Sessions: [worker](https://claude.ai/code/session_01PNJvEktQgqz4D9Vsi6MXqs) · [orchestrator](https://claude.ai/code/session_01PNJvEo83H4LTJXAod5dRGB)

Effort: 53.2k tokens written (≈ 82 pages) · 16.2M read · $5.63 at 2026-12 prices, 12:48 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEktQgqz4D9Vsi6MXqs","role":"worker","written":53228,"read":16212356,"usd":5.62972876,"at":"2026-12-11T12:48:17Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
