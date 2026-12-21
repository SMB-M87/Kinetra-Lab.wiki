# feat(evo): the play hand holds FOOD, WOOD and STONE with charges that refill

*Pull request [SMB-M87/Kinetra-Lab#1217](https://github.com/SMB-M87/Kinetra-Lab/pull/1217), merged 2026-12-21 from `feat/1201-evo-play-hand`.*

## Problem

Evo's play hand held FOOD, FIRE, STONE, DROUGHT and HUNTERS, as five digit cells without names, and each tool could be used without limit. Direction C (the report in #1195, step 3) wants the hand of D in PLAY: FOOD, WOOD and STONE, each with charges that refill (R3), as D's mockups in #945 show (`1 FOOD` with three dots, `2 WOOD after CAMP`). WOOD did not exist as a rule.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What WOOD does | A right click gives the camp under the pointer five pieces of wood (`WorldSettings::hand_wood`), as STONE gives four stones; counted as `Tally::hand_wood`, saved as `wood` in the world file's `hand` row | D: "drop wood so the fire lasts the night". A fire burns one piece every 12 s, so five keep it lit for the 60 s night |
| Charges | Three per play tool; a use that acts spends one; a miss (no camp under the pointer) spends none; one charge refills every 10 s of the world's time, so not while paused. `HandCharges` lives in `Application`, not in the world file | D's mockups show three dots per tool. World time keeps a sped-up or paused world fair. A charge is the player's, not the world's, so a stored world is unchanged |
| A restart | `Application::restart()` starts the hand full again: three charges per tool, no charge half filled (`charges_ = {}`) | A restart starts a fresh run, like a new world, so the hand starts as it does in a new world; the tester asked whether keeping spent charges was intended (it was not decided). **Question for the version:** should a restart rather keep the hand as it was, so emptying a tool and restarting gives no free refill? |
| An empty tool | Does nothing; its preview turns grey with "NO CHARGE LEFT: IT REFILLS" | R3: the effect, or why there is none, shows at once |
| WOOD and STONE before a camp | Dimmed and not pickable until the world has a camp; the card `evo.hand.after_camp` says why | The mockup's "after CAMP". In ONE LINE they light up once the line reaches CAMP; OPEN WORLD starts with camps |
| FIRE, DROUGHT and HUNTERS | Out of the play hand; on the desktop they stay in debug mode, as compact cells 4, 5 and 6 after the play tools; on a phone they are gone until LAB | "They wait for LAB", and LAB is what debug shows today (#1195). The phone's touch controls are a fixed list, so a debug-only button would need a second set of controls; LAB (step 4) builds the phone's tools |
| Where the hand sits on the desktop | Where step 2 left it, on the top row right of STATS; now named cells, `1 FOOD` with its three dots under the name and a thin refill bar, as D's cells show | The mockups draw the hand at the bottom right, but on the desktop the STATS sheet now opens from the bottom and would cover it. **Question for the version:** move the hand to the bottom right as in D's mockup, above the closed sheet? |
| Digits | 1 FOOD, 2 WOOD, 3 STONE; in debug 4 FIRE, 5 DROUGHT, 6 HUNTERS | The mockup's digits; the play tools keep the first keys |
| On a phone | The thumb column holds FOOD, WOOD and STONE with their charges as dots under each name (hollow when spent) | The existing column with the mockup's dots; no new control |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| WOOD gives a camp five pieces where the preview says ready, nothing elsewhere; the tally, status line, touched line and save carry it | `kinetra_evo`: "the hand gives a camp five pieces of wood ..." | Unit |
| WOOD and STONE wait for a camp | same case, a settling world before its first camp | Unit |
| A use spends a charge, an empty tool does nothing and says so, a charge refills in 10 s of world time and not while paused | `kinetra_evo`: `HandCharges` alone and through `Application` | Unit |
| The play hand offers FOOD, WOOD and STONE; FIRE, DROUGHT and HUNTERS only in debug; leaving debug puts FOOD back | `kinetra_evo` | Unit |
| Toolbar geometry and picking by key, click and button in play and debug | `kinetra_evo` | Unit |
| Every world explains everything; the top row keeps ?, the hand and the title apart in play and debug at 640 and 1280; the phone's thumb buttons and the WOOD hold on a phone | `kinetra_evo_explain` | Unit |
| Drawn: the toolbar's cells, FIRE in debug, the drought and hunters cells in debug | `kinetra_evo_graphics` | Graphics |

## What and why

Closes #1201

Step 3 of epic #1198 (direction C, the plan in #1195): the play hand is D's hand, FOOD, WOOD and STONE, each with three charges that refill, and WOOD is a new rule that feeds a camp's fire.

## Release video

- **Title card** The hand of three: FOOD, WOOD and STONE, with charges
- **Plain narration** Your hand now holds three things: food for the creatures, wood for a camp's fire and stone for its buildings. Each has three charges, the dots under its name; a charge comes back every ten seconds. Wood and stone wait until there is a camp. Film OPEN WORLD at its stored start, desktop 1280x800: drop food three times until the dots are empty, show the grey "NO CHARGE LEFT" ring, wait for a dot to return; then WOOD on a camp's ring at night. Then ONE LINE at seed 1 with WOOD and STONE dimmed until CAMP.
- **Programmer narration** The charges are a small value type, `HandCharges`, in the application, refilled by the ticks the world actually ran; the world only learns the new rule `give_wood`, so a stored world is the same as before.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/main`: evo presentation, launcher rows)

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo_record_tests kinetra_evo kinetra_evo_explain_tests` and `ctest --preset dev -R '(^kinetra_evo)|(^kinetra_evo_explain:)'`: 575 passed.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests` and, under Xvfb, `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:(settings pause toggle|SCENARIOS in demo|Evo starts|Evo.s one line|an Evo card))'`: 63 passed.
- clang-format 23.1.5 `--dry-run --Werror` on the changed C++; `tools/tidy/tidy_changed.py --base origin/main`: clean (17 files).
- `check_math.py --base origin/main`, Kinetra's `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `make_cards.py --check` for Evo: passed.

Desktop 1280x800 and phone 390x844, rendered by the session under Xvfb (OPEN WORLD at its stored start after one FOOD and two WOOD uses and 4 s; ONE LINE at seed 1 after 5 s):

| | OPEN WORLD: charges spent, refilling | ONE LINE: WOOD and STONE wait for CAMP |
| --- | --- | --- |
| Desktop | ![hand desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/97924535db46f021bafca99c1b2fa4cdc21814c9/docs/sketches/1201/hand-desktop.png?raw=true) | ![line desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/97924535db46f021bafca99c1b2fa4cdc21814c9/docs/sketches/1201/line-desktop.png?raw=true) |
| 390x844 | ![hand phone](https://github.com/SMB-M87/Kinetra-Lab/blob/97924535db46f021bafca99c1b2fa4cdc21814c9/docs/sketches/1201/hand-390x844.png?raw=true) | ![line phone](https://github.com/SMB-M87/Kinetra-Lab/blob/97924535db46f021bafca99c1b2fa4cdc21814c9/docs/sketches/1201/line-390x844.png?raw=true) |

## Review notes

- `HandTool` is now `food, wood, stone, fire, drought, hunters`; `play_tool_count = 3`, `play_tool`, `shown_tool_count(debug)`. `HandToolbar::bounds(debug)` and `over_toolbar(point, debug)` take the debug flag; cells are 56 wide for play tools and 28 for the debug ones.
- `Application::tool_available` is false for FIRE, DROUGHT and HUNTERS outside debug mode; tests of those tools set `debug = true`. The launcher's tests now ask `hunter_founder()` instead.
- Cards: `evo.hand.wood`, `evo.hand.wood_button`, `evo.hand.after_camp` are new; `evo.hand.fire_button`, `evo.hand.drought_button`, `evo.hand.hunters_button` are gone with the phone's lab buttons.
- The ONE LINE phone picture shows the camera still settling on Yara after 5 s; that is not this change.

### For the next worker

- A doctest name with `;` is split by CMake's test discovery into two failing ctest entries; commas are fine.
- Step 4 (LAB) gets FIRE, DROUGHT and HUNTERS back on a phone: the touch controls are a fixed list, so LAB needs its own `TouchControls` or a way to hide buttons.
- Setting `application.debug` in a test after a frame moves STATS but `rect_of` still holds the last frame's rects: run a frame before clicking a top-row rect.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmMeY92g6S8W1Mt98r) · check: by the manager at Full · [orchestrator](https://claude.ai/code/session_01PNJvEkJZiZxN7g6V1k5yRi)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
