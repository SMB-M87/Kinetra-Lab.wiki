# feat(evo): statistics leave the play screen; STATS opens them as a sheet

*Pull request [SMB-M87/Kinetra-Lab#1213](https://github.com/SMB-M87/Kinetra-Lab/pull/1213), merged 2026-12-20 from `feat/1200-evo-play-stats-sheet`.*

## Problem

Evo's play view carries the census, flows, chronicle, population graph and the rows of numbers beside the world. On a phone the Statistics panel sits across the middle of the screen (#1074's decision 3b), between the world and the controls. Direction C (the report in #1195) wants one play screen with the ladder, the world and the hand, and the statistics only on demand (R4, R5).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What leaves the play view | The census, flows, chronicle, population graph and the statistics' lines, on the desktop and on a phone; Evo starts with them closed | The issue's goal and the user's answer "statistiek=Alleen op verzoek" |
| How they come back | A STATS button in the top row opens a sheet from the bottom across the width; the sheet's close button (×) or STATS closes it; STATISTICS in SETTINGS toggles the same sheet | The phone sketch the user chose ([sketch-phone-statistics-c](https://github.com/SMB-M87/Kinetra-Lab/blob/ee0fb8c51d144c3d51bb1d17ea18212f3dace1b8/sketches/1174/sketch-phone-statistics-c.png)) |
| Where STATS sits | Right after `?`, in the cell DEBUG takes in debug mode; in debug mode STATS moves one cell right, after DEBUG. The hand's top-row toolbar on the desktop starts after that cell (x 184 instead of 136) | The sketch puts STATS next to `?`. DEBUG's cell belongs to Kinetra's settings overlay, so STATS cannot take it in debug mode. A fixed hand toolbar keeps its hit tests constant; on a phone the title and the ladder start right after STATS, as before |
| The sheet on the desktop | The same sheet, full width, as high as its panels: the census, flows, graph, chronicle and lines keep their places on it | The desktop sketch shows the play screen only. Using the same control and sheet as the phone adds no new screen, and keeps the panels' layout and tests |
| The sheet on a phone | Full width, from the bottom, at least a third of the height; its rows start with TIME and GENERATION, as the sketch shows. On a short screen it drops whole lines from the bottom, never time or generations. It covers the touch controls and takes their touches | The sketch draws it over the controls with only HUNTERS above it; a tap on a control it hides would act unseen |
| The map | Stays on the play screen whenever the world has open terrain, no longer tied to the statistics; the old "statistics fold the map" rule goes | The phone sketch shows the map with the sheet open; in the open world it is how you find your way |
| The line at the bottom left of sketch A ("YARA'S LINE · 17 ALIVE · …") | Not built in this step | The issue's *Done when* says the play screen shows only the ladder, the world and the hand, and the phone sketch shows nothing there. **Question for the version:** do you want that one line on the desktop's play screen? |
| The hand | Unchanged (FOOD, FIRE, STONE, DROUGHT, HUNTERS) | FOOD, WOOD and STONE with charges are step 3 (#1201) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No statistics on the play screen, in every world | `kinetra_evo_explain`: every world shows no sheet, census, generation, graph or chronicle until STATS; then all of them, with nothing unexplained | Unit (session, no window) |
| STATS, ×, STATISTICS open and close the one sheet | `kinetra_evo_explain`: phone 390x844 and 844x390, desktop 1280x800 and 640x480 | Unit |
| On a phone the sheet is at the bottom, across the width, clear of the map in portrait, its rows inside | `kinetra_evo_explain`: 11 phone sizes; short screens drop whole lines, never time or generations | Unit |
| The sheet takes its touches: no tool placed, picked or creature chosen through it, also over a tool button; the brain panel keeps its own taps; the legend ends above it | `kinetra_evo_explain` | Unit |
| Toolbar order: SETTINGS, ?, (DEBUG), STATS, then the hand | `kinetra_evo_explain`, `kinetra_evo` (`HandToolbar` at 184) | Unit |
| Drawn: the sheet across the bottom with touch, the flows panel on the open sheet | `kinetra_evo_graphics` | Graphics |

## What and why

Closes #1200

Step 2 of epic #1198 (direction C, the plan in #1195). Evo's play view now holds the ladder, the world, the hand and the map; STATS opens the statistics as a sheet from the bottom, on the desktop and on a phone, so the world stays in view.

## Release video

- **Title card** One play screen: the statistics wait behind STATS
- **Plain narration** Evo's screen now shows the world, the line's ladder and your hand. The numbers wait behind STATS: press it and a sheet slides up from the bottom; close it and the world is whole again. On a phone the sheet no longer sits in the middle of the screen. Film ONE LINE at seed 1 on the desktop for twenty seconds, press STATS, then ×; then the open world on a phone at 390x844, STATS and ×.
- **Programmer narration** The sheet is one layout function for both devices, `statistics_sheet`; on a phone it also takes the fingers that start on it away from the touch controls before they are read, so a control it covers never acts.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: evo presentation, launcher rows)

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo_record_tests kinetra_evo kinetra_evo_explain_tests` and `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)'`: passed.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests` and, under Xvfb, `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:(settings pause toggle|SCENARIOS in demo))'`: passed.
- clang-format 23.1.5 `--dry-run --Werror` on the changed C++; `tools/tidy/tidy_changed.py --base origin/main`: clean (9 files).
- `check_math.py --base origin/main`, Kinetra's `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `make_cards.py --check` for Evo: passed.

Desktop 1280x800 (ONE LINE, seed 1, 20 s) and phone 390x844 (OPEN WORLD, touch), rendered by the session under Xvfb:

| | Play screen | STATS open |
| --- | --- | --- |
| Desktop | ![play desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/61a7750034893f85931ff199613ca1056eb58510/docs/sketches/1200/play-desktop.png?raw=true) | ![stats desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/61a7750034893f85931ff199613ca1056eb58510/docs/sketches/1200/stats-desktop.png?raw=true) |
| 390x844 | ![play phone](https://github.com/SMB-M87/Kinetra-Lab/blob/61a7750034893f85931ff199613ca1056eb58510/docs/sketches/1200/play-390x844.png?raw=true) | ![stats phone](https://github.com/SMB-M87/Kinetra-Lab/blob/61a7750034893f85931ff199613ca1056eb58510/docs/sketches/1200/stats-390x844.png?raw=true) |

## Review notes

- `Application::statistics` now means "the sheet is open" and starts false; `statistics_folded`, the fold button, `StatisticsBand` and the map's `yielded` path are gone. Cards: `evo.hud.stats` and `evo.hud.statistics_close` are new, `evo.hud.statistics_fold` is gone.
- `map_layout`, `map_clear_top`, `press_map` and `draw_map` lost their `controls` parameter: it only served the band's "yield the map" rule.
- The tour's Evo part on `main` still says "the census at the lower left"; #1212 (step 1) rewrites that part and no longer names the census, so this branch leaves the tour alone to avoid a conflict.

### For the next worker

- Step 3 (#1201, the hand of D) moves the hand to the bottom (sketch A); `HandToolbar::left` is 184 now, after STATS's cell, and the `static_assert` beside `draw_hand_toolbar` ties it to `debug_button_right + stats_button_width`.
- A test that needs a statistics panel must set `application.statistics = true` first; on a phone the sheet covers the touch controls, so a test that taps a control must close it.
- Evidence frames: a throwaway doctest that renders the session and writes the frame as PPM (`runtime.reader().frame()`), then `convert`, was quicker than a capture scene, because `Stage` has no touch input.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmMeY92g6S8W1Mt98r) (step subagent of the manager) · [orchestrator](https://claude.ai/code/session_01PNJvEkJZiZxN7g6V1k5yRi)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
