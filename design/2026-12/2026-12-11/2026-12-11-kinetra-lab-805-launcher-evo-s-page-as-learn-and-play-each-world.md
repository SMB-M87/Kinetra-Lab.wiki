# Launcher: Evo's page as LEARN and PLAY, each world with its card, and the film's settlers

*Pull request [SMB-M87/Kinetra-Lab#805](https://github.com/SMB-M87/Kinetra-Lab/pull/805), merged 2026-12-11 from `claude/636-evo-launcher`.*

## Problem

The user's roast of v0.2.1 ([comment on #636](https://github.com/SMB-M87/Kinetra-Lab/issues/636#issuecomment-7600685843)): HABITATS, SCHOOLS and OPEN WORLD on Evo's launcher page are not understood. The issue's decision of 2026-12-09 replaces those tabs with #701's structure, Learn, Play and Build, with a card for each destination and row, and a row that starts the release film's seed-1 settling run.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Page structure | Evo's page uses `kinetra::LaunchSection`s, as Demo's: **LEARN** (the seven schools, a report each, starts nothing) and **PLAY** (every world). BUILD stays hidden until #703. | The decision of 2026-12-09; one structure in every lab. |
| Order of PLAY | OPEN WORLD, SETTLERS, MEADOW WITH CAMPS, then the meadow, maze and rift with their variants (`launcher::evo_play_rows`). | The release's story first; MEADOW WITH CAMPS was beyond the first page. |
| Row cards | Each world's preview card is its explain card from `labs/evo/README.md` (what, why, `Try:`), through the new `evo::configuration_explain_card()`. | One source: the launcher says what the world's own card says. |
| The film's row | A new configuration, **SETTLERS** (`evo::Configuration::settlers`, card `evo.habitat.settlers`): a settling meadow without hunters. The launcher starts it on seed 1 whatever its own seed, as `kinetra_evo --seed 1 --settle`. `configuration_of()` names any settling meadow without hunters SETTLERS. | MEADOW WITH CAMPS has hunters, so it is not the film's run, and a settling meadow without hunters had no name of its own. |
| What the row promises | Measured on 2026-12-11 (`kinetra_evo --seed 1 --settle --seconds 3600`, Release): first fire 224 s, kiln 974 s, engine 1126 s, **no mine within the hour** (with `--movement glide` too: fire 79 s, no mine in 30 min). The card says fire at about minute 4, a kiln by 16, an engine by 19, and no mine. | The issue's "mines by minute 27" came from v0.2.0's world; creatures move as bodies since #713. Reported to the orchestrator. |
| Founders per seed | The registration keeps the schooled founders per seed (a `std::map`), so SETTLERS on seed 1 does not replace the launcher seed's founders. | A later start on either seed stays immediate. |
| Settings button | HABITATS in Evo's settings panel keeps its name and now returns to PLAY. | A rename ripples through Evo's cards, hints and tour; left for a follow-up if the user wants it. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Evo's page is LEARN and PLAY; LEARN informs, PLAY lists every world in order with MEADOW WITH CAMPS on the first page | `menu_tests`: "Evo's page opens LEARN with its schools and PLAY with its worlds" | dev |
| Every row's card is the world's explain card; the settlers' card names seed 1 and what to watch | `menu_tests`: "each of Evo's worlds shows its explain card on its row…" | dev |
| A click starts each world, also on PLAY's second page, at any window size | `menu_tests`: resized picking | dev |
| SETTLERS is `--seed 1 --settle` whatever the launcher's seed; every row's world is its configuration | `runtime_tests`: "Evo starts each launcher configuration…" | graphics |
| Nothing on screen in the settlers lacks a card | `kinetra_evo_explain_tests` | dev |
| The tour still walks Evo's pages | `kinetra_capture` tests; tour script uses `evo_play_row()` | graphics |

## What and why

Evo's launcher page explains its destinations: LEARN shows where the creatures learned, PLAY starts the worlds with each world's card beside the list, and a new row, SETTLERS, starts the release film's seed-1 settling run with what to watch for. This is step 1 of the [plan on #636](https://github.com/SMB-M87/Kinetra-Lab/issues/636#issuecomment-7614366508); step 2, the wait while the founders are at school (folded in from #550), follows in its own pull request.

Part of #636

Pages: [Evo](docs/media/launcher-evo.png) · [PLAY](docs/media/launcher-evo-play.png) · [LEARN](docs/media/launcher-evo-learn.png)

## Release video

- **Title card** Evo explains its worlds
- **Plain narration** EVO now asks: learn or play? Under LEARN, where the creatures went to school. Under PLAY, every world with a card that says what it is, why, and what to try, and SETTLERS, the run from the film.
- **Programmer narration** The launcher's cards are the worlds' own explain cards, compiled from the docs, so the menu and the world say the same thing. Film: launcher seed 42, EVO, PLAY, the pointer down the first page, then SETTLERS.

## Verification

- `cmake --build --preset dev` (evo, explain, menu, kinetra targets) and `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)|(^kinetra_menu:)|(^kinetra_launcher:)'`: 439/439 passed.
- `ctest --preset graphics -L graphics` (Evo starts, alone, smoke, launcher, capture): 26/26 passed.
- clang-format 23 clean; `tidy_changed.py --base origin/main`: 8 runs clean; `check_math.py`, `check_docs.py`, `check_copies.py`: clean.
- `docs/media/launcher-evo*.png` recaptured with `kinetra_capture`; `launcher-evo-habitats` and `-schools` became `-play` and `-learn`.

## Review notes

- Look at the settlers' card text in `launcher/src/applications.cpp` (`settlers_film`) against the measurement above, and at `configuration_of()` naming every settling meadow without hunters SETTLERS.
- **For the next worker (step 2):** the wait is still there: `start_evo` runs `grazer_founders` on the first start per seed (the graduates of #574 found only the stored open world). SETTLERS adds a second school run on seed 1. Measure film times with a Release build of `kinetra_evo`; the dev build is far too slow.

Sessions: [worker](https://claude.ai/code/session_01PNJvEku8azrfcVndYkrZHs) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 83.5k tokens written (≈ 129 pages) · 32.0M read · $10.76 at 2026-12 prices, 08:46 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEku8azrfcVndYkrZHs","role":"worker","written":83542,"read":31985241,"usd":10.76,"at":"2026-12-11T08:46:21Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
