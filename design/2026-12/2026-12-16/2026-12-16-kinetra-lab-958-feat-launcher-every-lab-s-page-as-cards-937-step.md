# feat(launcher): every lab's page as cards (#937 step 3)

*Pull request [SMB-M87/Kinetra-Lab#958](https://github.com/SMB-M87/Kinetra-Lab/pull/958), merged 2026-12-16 from `feat/937-lab-pages-as-cards`.*

## Problem

Every lab's page in the launcher was a list in sections (LEARN, PLAY, BUILD) with a PREVIOUS, BACK, NEXT footer. Kinetra's step 2 (SMB-M87/Kinetra#398) turns `kinetra::LaunchMenu` into a shelf of picture cards, which breaks Lab. This is step 3 of the plan in #950.

## Decisions

As in #950's Decisions. Within this step:

| Decision | Choice | Why |
| --- | --- | --- |
| Demo's order | The scenes from Gravity on, Terrain last (`launcher::demo_card()`) | Keeps the old LEARN order, the sandbox at the end |
| MY SCENES, SAVE AS FILE | Behind `Options::scene_files`, now off by default; the code and its tests stay | Plan: out of the pages until the `+` card (#919); `--scene` keeps its configuration |
| i4sim in the launcher | A card per showcase scene and blueprint (`i4sim::catalog_cards()`); configuration 0, on no card, opens the blueprint screen as `kinetra --i4sim` does | The blueprint screen inside the session shows the same cards |
| Evo | `evo_cards` in place of `EvoPage`, the LEARN page gone; `evo::school_summaries()` stays in Evo, unused by the launcher | #945 owns Evo |
| The capture tour | Clicks cards, page arrows and the top bar's buttons by `MenuLayout`'s geometry (`Tour::click_menu_card`, `click_listed_card`, `click_menu_button`); Evo's LEARN segment is gone; the shots `launcher-evo-play` and `launcher-evo-learn` are gone | Their pages are gone; their PNGs and doc lines go with step 6 |

## Test plan

- `menu_tests.cpp`: a newcomer picks every card of every lab with the mouse at three viewports, turning pages with `>`; LAUNCHER returns to the list; Demo's, Evo's, Dotio's and i4sim's pages are cards that each start a configuration.
- i4sim's explain and presentation tests on the flat blueprint screen; `runtime_tests.cpp`: a card of i4sim starts its scene running.
- The capture tests, and each tour part run headless.

## What and why

Part of #937

- `launcher/`: Demo, Dotio, i4sim and Evo each register one page of cards (`LaunchChoice::entries`); `LaunchSection` and `DemoRow` are gone.
- `labs/i4sim`: `catalog_cards()` (showcase scenes first, then blueprints) feeds both the launcher and the blueprint screen, which is now one page of cards with LAUNCHER and EXIT in the top bar; its explain regions follow the cards.
- `tools/capture`: the tour and the UI clips click by geometry, never by copied coordinates.
- `external/Kinetra` is at Kinetra main's merge of SMB-M87/Kinetra#398 (18f6f47).

## Verification

- `cmake --build --preset dev` (all) and `ctest --preset dev-fast` on the impact table's regex: green.
- `cmake --build --preset graphics` (all) and `ctest --preset graphics` on the impact regex plus the menu, runtime and capture tests: green.
- clang-format 23 `--dry-run --Werror`, `check_math.py`, `check_docs.py`, `check_copies.py`, `tidy_changed.py` (16 files clean): green.
- Each tour part headless (`kinetra_capture --tour /dev/null <part>`): opening, scenarios, dotio, i4sim and closing play to their end. demo and evo stop with the same errors on `main` (a7b43df) as here, after the launcher: demo at `The debug menu has no row 'FORCES'` after LAYERS, evo at `Demo's tribe takes over Evo's meadow, and it did not … tick 0 … paused`; not this change's.

## Review notes

The user guides that show the launcher (`README.md`, `labs/demo/README.md`, `labs/evo/README.md`, `docs/scenes.md`) and `docs/media/README.md`'s rows for the dropped shots `launcher-evo-play` and `launcher-evo-learn` stay for step 6, as the plan says; this pull request updates the module and contract pages (`launcher/README.md`, `docs/launcher-overlays.md`, `docs/architecture.md`, `labs/i4sim/README.md`).

MY DATA stays the list's last card in this pull request, as before. Moving it into the Settings panel needs an action row that Kinetra's `SettingsRow` does not have (only ZoomRow, ToggleRow, HelpSection), so it becomes its own step of #950's plan: a Kinetra action row in `SettingsOverlay`, then Lab.

In Kinetra's menu a card's overlay takes a click before the page arrows: in a small window (the 960x540 clips) the overlay of the card beside `<` covers the arrow, and a click there starts the card. Reported to the manager; the tour goes around it.

### For the next worker

- `LaunchMenu::page()` follows the focus; i4sim's blueprint screen keeps the page of the card it last loaded, which the tour passes to `click_catalog_card()`.
- On the blueprint screen Escape and M now always leave i4sim (no SHOWCASE page to go back from).
- A card's overlay is wider than its card, stays under the pointer and covers neighbours and even the page arrows: `Tour::click_menu_point()` comes from the window's edge when an overlay covers its target.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoaAQrso9gbSH5XGUH) · [orchestrator](https://claude.ai/code/session_01PNJvEoLcpoB7GBTfSTuxKg)

Effort: 101.2k tokens written (≈ 156 pages) · 44.3M read · $13.12 at 2026-12 prices, 17:07 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoaAQrso9gbSH5XGUH","role":"worker","written":101207,"read":44309834,"usd":13.11594036,"at":"2026-12-16T17:07:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
