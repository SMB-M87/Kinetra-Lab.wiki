# Evo: a toolbar for the hand, FOOD and FIRE (#628)

*Pull request [SMB-M87/Kinetra-Lab#696](https://github.com/SMB-M87/Kinetra-Lab/pull/696), merged 2026-12-09 from `evo/628-hand-toolbar`.*

## Problem

The hand's second tool, relighting a hearth, was a check box in Settings (LIGHT FIRE WITH HAND). It read as a debug switch, and nothing showed what a right click would do before the click (user feedback of 2026-12-07, [discussion 620](https://github.com/SMB-M87/Kinetra-Lab/discussions/620)).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the toolbar sits | On the top row of the settings overlay's SETTINGS and DEBUG buttons, starting where DEBUG ends (x 112), also while DEBUG is hidden. One 64 x 24 cell per tool, with the button drawn 3 px inset | That row already holds the window's buttons, and starting after DEBUG keeps the tools still when DEBUG comes and goes. The bottom left is left free for #653's energy panel |
| How it looks | `1 FOOD` and `2 FIRE` in Kinetra's button style. The selected tool is filled in its own colour (food green or flame orange) with dark text. FIRE is dimmed where the world has no hearths | It matches SETTINGS and DEBUG, and the tool in use is visible at a glance |
| Picking a tool | Keys 1 and 2, or a left click anywhere in a cell. A session starts on FOOD. FIRE is offered only in a settling world | Same default as before; outside a settling world there is no hearth to light |
| Hint before a click | FOOD: a green ring of the 2.5 units the food falls in. FIRE: an orange ring of the camp radius around the camp whose cold hearth a click would light, with RIGHT CLICK: LIGHT FIRE, or a dim ring with NO COLD HEARTH HERE. FIRE LIT / FIND A COLD HEARTH stays at the top right as feedback after a click | The viewer sees what the hand will do before it does it |
| Layers | `evo/hand.h` (logic) holds the tool, the cells and `picked_tool()`. `Application` holds the selected tool, `hand_preview()` and `touched()`. `World::hearth_to_light()` is the const check `light_camp_fire()` now uses. The session only forwards input, and presentation only draws | Input mapping without a window goes in logic and is tested headless. The world and its fingerprints are unchanged |
| The row's numbers | 112, 24 and 3 are mirrored from Kinetra's private constants in `settings_view.cpp`. A graphics test reads a drawn frame to hold that the rows don't overlap | Lab-only, as the orchestrator decided. Making them public in Kinetra is a follow-up |
| Touched counter | The HUD line becomes `TOUCHED BY HAND: FOOD n  FIRE n`. `status()` is byte-identical | The counts are named after the toolbar's tools, and `status()` keeps its words for its readers |
| Tour | `Tour::open_settings`'s `leading_rows` is gone, and so is Evo's `settling` flag that counted the removed row. `evo_sim_lines` is set to Evo's 5 help lines (it was 3 for 4). No hand beat is added | A right click would make the settling meadow a touched run and change what the voice says later. The FIRE-then-FOOD scene belongs in the v0.3.0 release video |
| Later tools | Split off to #694 | This PR closes #628's first step, and the next tools each get a step of their own |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Cells sit side by side from x 112 on the settings row, clear of the brain panel | `kinetra_evo:the hand's toolbar sits on the settings row…` | Targeted |
| 1 and 2 and a click in a cell pick a tool, FIRE only where offered. A right click, a click beside the toolbar and the key 3 pick nothing | `kinetra_evo:a digit key or a click on its button picks a tool…` | Targeted |
| The hand uses its tool. FIRE is refused outside settling. The FIRE preview names the camp without changing the stored world. The touched counter names each tool | `kinetra_evo:the hand uses its selected tool…` | Targeted |
| In the window: 2 then a right click lights a cold hearth. A click on FOOD selects no creature under it, then scatters. All while paused | `kinetra_evo_graphics:the hand's toolbar picks FIRE and FOOD in the window…` | Full |
| The hand's row and Kinetra's SETTINGS/DEBUG don't cover each other | `kinetra_evo_graphics:the hand's toolbar is drawn on the settings row…` (reads a drawn frame) | Full |
| Fingerprints and stored worlds don't move | every `kinetra_evo` case, the settling fingerprint included | Targeted |

## What and why

Closes #628

The hand becomes a tool the viewer picks on a toolbar instead of a setting. The Settings row LIGHT FIRE WITH HAND is removed. The help lines are now `1 / 2  PICK HAND TOOL` and `RIGHT CLICK  USE HAND TOOL` in every habitat. Docs updated: the Evo README (keys, the hand, glossary), the reference (what the window draws), the tests README, and a row in decisions.md.

## Release video

- **Title card:** THE HAND GETS A TOOLBAR: FOOD AND FIRE
- **Plain narration:** You can now pick what your hand does from a small toolbar at the top. Choose fire, and a ring shows which cold hearth a click would light; click, and it flares up. Choose food, and a green ring shows where it will fall.
- **Programmer narration:** The selected tool is plain input mapping in the logic layer, tested without a window. The preview asks the world which camp a click would light, without changing it, so stored worlds and fingerprints stay as they were.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j8`: 376/376 passed. The 3 new cases also pass after the move to the settings row.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 31/31 passed.
- `ctest --preset dev -R '^kinetra_capture' -LE slow`: 49/50. `kinetra_capture_release_stream` fails ("a group moving past it": 0 of 5). It **fails the same way on origin/main 3cc370e** in a clean worktree, so it predates this PR. It is labelled slow, so it is not in the PR gate.
- `ctest --preset graphics -R kinetra_capture_smoke`: built and run with the capture build.
- clang-format 23.1.5 (`--dry-run --Werror`): clean. `clang++ -fsyntax-only -Werror` on the new tests and the changed sources: clean.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 11 runs clean.
- `check_math.py`: nothing new. `check_docs.py`: all links resolve. `check_copies.py`: 0 places.

## Review notes

- Look at `labs/evo/include/evo/hand.h` (the cells and the mirrored numbers), `Application::advance`/`hand_preview`/`touched`, and `session.cpp`'s `play_input`: a click on the toolbar never reaches the world or the selection.
- `light_camp_fire` now goes through `hearth_to_light` with the same conditions. The settling fingerprint and the stored open world's cases hold.
- FIRE dimmed outside settling is refused in logic as well: `Application` ignores a FIRE pick there.
- The look wasn't captured. No screenshot was named in the plan.

**For the next worker**
- Kinetra's SETTINGS/DEBUG row constants (`toolbar_height`, `settings_button_right`, `debug_button_right`, `toolbar_inset`) are private in `external/Kinetra/src/runtime/settings_view.cpp`. Evo mirrors them in `HandToolbar`. A follow-up should make them public in Kinetra and use them here; the drawn-frame test is the guard until then.
- `kinetra_capture_release_stream` (slow) was already red on main at 3cc370e.
- A new hand tool (#694) is a value in `HandTool` and `hand_tools`, a key in `picked_tool`, a branch in `Application::advance` and `hand_preview`, and a count in `touched()`.
- `evo_sim_lines` in `tour_script.cpp` must match Evo's SIM CONTROLS help lines; it was stale before this PR.

Sessions: worker https://claude.ai/code/session_01X7aQDCNoWGouYSJKuXE7LE, orchestrator session_01X7aQDBzyMPGbar1GPdHE2f

---
_Generated by [Claude Code](https://claude.ai/code)_
