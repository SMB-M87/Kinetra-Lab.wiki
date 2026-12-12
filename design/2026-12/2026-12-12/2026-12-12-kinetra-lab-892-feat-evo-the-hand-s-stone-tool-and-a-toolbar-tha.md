# feat(evo): the hand's STONE tool and a toolbar that grows (#694 step 1)

*Pull request [SMB-M87/Kinetra-Lab#892](https://github.com/SMB-M87/Kinetra-Lab/pull/892), merged 2026-12-12 from `feat/694-hand-stone`.*

## What and why

Part of #694, step 1 of the plan in #884 ("Step 1: STONE, and the toolbar that grows"). Targets the train `integration/694-hand-tools`.

- **Generalise (T1, T2, T3).** `picked_tool` takes `HandToolFlags available` (one flag per tool) instead of `bool fire_available`; `Application::tool_available(HandTool)` and `available_tools()` fill it (FIRE and STONE in a settling world). The digit keys come from `tool_keys` (`one`…`six`: Kinetra's `Key` has no seven to nine, enough for five tools). `Tally::touched()` replaces the checks in the session's hint and `Application::touched()`. The session's touch path, bindings and touch buttons loop over `hand_tools` through `tool_action(HandTool)`.
- **Store version 9.** A world with any count of the keyed line `hand` above zero is written as version 9: as 8, with `kinds` for either ecology (`kinds body pieces` too), and after the tally a line `hand stones 4`. A later tool adds a key to `each_hand_count()` in `world_state.cpp`, not a version; a missing key reads zero, an unknown or repeated key is refused. A world without those counts is written as before.
- **STONE (T4).** `HandTool::stone`, label `STONE`, key 3, touch button `3`; `WorldSettings::hand_stones{4}` (validated `>= 0`); `World::camp_for_stone(point)` and `World::give_stone(point)` beside `light_camp_fire` (and `hearth_to_light` now builds on `camp_for_stone`); `Tally::hand_stones`; the preview rings the camp with RIGHT CLICK: GIVE STONE, or a dim small ring with NO CAMP HERE; the counter says `STONE n`; the status line `stones by hand n`. Cards `evo.hand.stone` and `evo.hand.stone_button`.
- **U1, provisional (b).** The toolbar's cells are 32 pixels with the digit and a swatch of the tool's color; FIRE's and STONE's names are in their hints beside the pointer; FOOD keeps only its green ring (a hint text there covered pixels a Windows graphics test reads at the real pointer). The one switch point is `HandToolbar::named_cells` in `evo/hand.h`: `true` gives (a), the 60-pixel named cells as before, with no other change.

Mockups (real frames from `kinetra_evo`, five tools): https://claude.ai/artifact/X26bVsq45spoQM6hmzU3Ug

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| U1, advised and built provisionally | (b) narrow cells, digit and color swatch, the name in the hint | With (a), five tools end at x 568 and the habitat's title runs off the launcher's 640 window from four tools on (the mockup shows it); (c) hides three tools behind a click and its column covers the world |
| U2, advised and built | (1) the camp's ring and RIGHT CLICK: GIVE STONE, as FIRE does | Mirrors FIRE's known preview and hit rule (T4); (2) the stock before and after and (3) ghost pieces are in the mockups |
| STONE's color | `cobble_color`, the grey loose stone is drawn in | The swatch, the selected cell and the ring then say "stone" in the world's own color |
| Digit keys | `one`…`six` | The plan said one…nine; Kinetra's `Key` stops at six, which covers the five planned tools |
| STONE's feedback after a click | none beyond the preview and the counter | FIRE's `fire_feedback` stays FIRE's; the preview already says before the click whether it acts |

## Release video

- **Title card**: The hand gives a camp stone
- **Plain narration**: Meadow with camps, seed 42, at about 90 seconds: press 3, rest the pointer on a camp with a cold hearth or no hut yet, right-click. The camp gets four stones and soon builds what it was waiting for; the counter says TOUCHED BY HAND: STONE 4.
- **Programmer narration**: One table picks every tool by its digit, button and touch button; a stored world keeps the hand's new counts on one keyed line, so later tools add a key instead of a format version.

## Verification

Lab block, on the branch:

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests` and `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)'`: 440 of 440 passed.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests` and `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:(settings pause toggle|SCENARIOS in demo))'`: 44 of 44 passed (42 of 42 evo graphics and smoke again after the fix commit).
- clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean. `tidy_changed.py --base origin/integration/694-hand-tools`: 16 runs clean.
- `check_math.py`: nothing new. `check_docs.py`: all links resolve. `make_cards.py --check` for Evo: matches. `check_copies.py`: `1 FOOD` and `2 FIRE` are still named in `labs/evo/docs/ui-study.md`, a dated study of the frames of its day, left as written.

New tests: STONE's world rule and version 9 round trips with `restore_and_compare` for pieces and for flow (`open_world_tests.cpp`, `world_state_tests.cpp`, `plants_tests.cpp`), the hand line's refusals, STONE picked by key, button and flags, and its preview, click and counter (`application_tests.cpp`), the top row with STONE's cell in the 640 and 1280 windows and the touch button among the controls (`explain_tests.cpp`), and the drawn toolbar with FIRE's swatch and STONE selected (`presentation_tests.cpp`).

## Review notes

- The look is provisional until the user's picks (U1, U2); the train merges to `main` only after them.
- First CI run: `windows (CLANG64)` failed `kinetra_evo_graphics:a village shows its huts…` at a cart wheel pixel; that test polls the real pointer, and FOOD's new hint text drew there. Fixed in 2efffd8 by dropping FOOD's hint.
- `each_count` names `hand_stones` in its binding but does not visit it: the hand's later counts live on the line `hand`.
- For the next worker: add a tool's key to `each_hand_count()` in `labs/evo/src/world_state.cpp` (no new version) and its count to `Tally::touched()`; add the tool to `HandTool`, `hand_tools`, `hand_tool_label`, `hand_tool_color`, `hand_tool_card`, `tool_action` and `PlayAction` (every `switch` over `HandTool` fails to compile until it does), a touch button and its card in `touch_controls()` and `control_cards`, and its `tool_available` rule. The toolbar's numbers: `left` 224, `label_width` 44, `cell_width` 32 (five tools end at x 428); the 640-window top-row test in `explain_tests.cpp` names the last tool's card. Graphics tests on Windows poll the real cursor into `runtime.input()`, so keep text near the pointer off the default tool. The capture tool does not feed `runtime.input()`, so the preview ring never shows in a capture; the mockups used a throwaway patch for it.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpnGDBjL7aTxnqptko) · [manager](https://claude.ai/code/session_01PNJvEpsu2zystqMFWvoVVr)

Effort: 129.0k tokens written (≈ 198 pages) · 48.1M read · $16.93 at 2026-12 prices, 02:29 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpnGDBjL7aTxnqptko","role":"worker","written":128958,"read":48070382,"usd":16.92753452,"at":"2026-12-12T02:29:30Z"} -->

https://claude.ai/code/session_01PNJvEpnGDBjL7aTxnqptko

---
_Generated by [Claude Code](https://claude.ai/code)_
