# refactor(labs): the guide and every lab without the tour and the hints (#938 step 2)

*Pull request [SMB-M87/Kinetra-Lab#961](https://github.com/SMB-M87/Kinetra-Lab/pull/961), merged 2026-12-16 from `feat/938-step-2-no-tour`.*

## What and why

Part of #938

Step 2 of the plan in #956: the shared guide and every lab without the in-app tour and the hint strip. `?` only switches explain mode, through Kinetra's new `ui::help_button(frame, rect, explain, card)`; while it is on, Kinetra's `explain_mode()` draws a thin accent border around the window and a small `?` beside the pointer (step 1, SMB-M87/Kinetra#399). A first start shows neither a tour nor a strip of hints.

- **Shared** (`labs/shared`): `Guide` keeps the `?` button, explain mode with live cards, `world_input` for `?` only, `explaining()` (Evo's presentation reads it) and `device()` (each session's `Session::device()` override). Gone: `set_steps`, `keep_undo`, `take_back`, `set_hints`, `start_tour_if_due`, `hint_rect`, `default_hint_lift`, `set_hint_lift`, `touring()`, the `hints_card` argument, the `modal` parameter of `frame` and `world_input` (it only hid the strip), and the tour, hint and undo members. `GuideMemory` loses `tour_due` and `hints`. `SavedSetting::tour_seen`, `hints_gone`, `GuideSettings`, `Settings::guides` and `merged` go; `RunSettings::keep()` takes no memory and writes CALM MODE and SOUND only. `settings.json` stays `kinetra-lab.settings` version 1: an earlier build's `guides` is ignored on reading, even one that would not decode, and the next write leaves it out. Dotio's difficulty is untouched (its own file, still in `saved_settings`).
- **Each lab** (one commit each): steps, hints, hint lift and every `touring()` branch deleted; the `<lab>.hud.hints` card deleted and the `?` card's "starts the tour" removed; `src/cards.h` regenerated. Layout that existed only for the strip goes: Dotio's `HudLayout::top`, i4sim's `hud_top`, and Evo's overlays' legend now reaches down to `statistics_top() - 6` instead of stopping above the strip (no statistics line moves: none was lifted for the strip). Dotio and Evo no longer pause the world for a tour; Dotio's large map keeps its own pause.
- **Captures**: `stage.cpp` loses its `tour_due` lines; the explain clips' comments describe the indicator; `evo-explain-camp` brought its camp into view through the in-app tour, so it now centers the oldest camp itself (new `Stage::evo()`).
- **The video tour** (`kinetra_capture --tour - demo`): fixed in this step. The cause was not the in-app tour: `tour_script.cpp` counted SIM CONTROLS without the shared time keys (`kinetra_lab::time_controls_help`, added later) and Dotio's DEBUG CONTROLS one line short. The settings panel stands in the middle of the window, so after SIM CONTROLS opened, the second click on it missed, the panel stayed open, Shift+Ctrl then opened no menu, and the LAYERS click found no FORCES. The counts now add `time_controls_help.size()`; the demo part plays to its end.
- **Kinetra pointer**: when this branch started, Lab main still recorded Kinetra at `cc9dacc` (the lab-pointer workflow had not run), so the branch first moved `external/Kinetra` to `bbb58ad`, the merge of step 1. Since then #958 (#937) moved Lab main to Kinetra main `18f6f47`, which contains step 1; the merge of `origin/main` takes that pointer, so this pull request no longer changes `external/Kinetra`.

## Release video

- **Title card** Explain mode, plainly
- **Plain narration** Press `?`: a thin border shows explain mode is on and a small question mark follows the pointer. Rest it on anything to read what it is. Nothing starts by itself any more.
- **Programmer narration** The kit draws the indicator in `explain_mode()`, so every application gets it; Lab only switches it with `help_button`. Film Evo's open world, seed 4 (`evo-explain-camp`): `?`, then the pointer on a camp's hearth.

## Verification

- Lab block: `verify_impact.py` targets built in `dev` and `ctest --preset dev-fast` on its regex: 1369 of 1369 passed after the merge of `origin/main` with #958 and #959. `graphics` build and its regex: 142 of 142 passed before #958; after it, the launcher, i4sim and guide graphics cases: 37 of 37.
- clang-format 23 `--dry-run --Werror` on every changed `*.h`/`*.cpp`: clean. `tidy_changed.py --base origin/main`: 34 runs clean (one `performance-move-const-arg` in `guide.h` fixed).
- `check_math.py`, Kinetra's `check_docs.py` and `check_copies.py --base origin/main`: clean. `make_cards.py --check` for all four labs: current.
- `kinetra_capture --tour - demo`: plays to the end (it failed on main with "no row 'FORCES'"). Rendered `evo-explain-camp`, `evo-explain-brain`, `demo-explain-clip`, `i4sim-explain-clip` and `dotio-explain-clip` and looked at them: `?` lit, the border, the pointer's `?` mark, the card.
- New tests: a first start shows neither a tour nor a strip, and `?` starts nothing else, in each lab's `explain_tests.cpp`; the guide shows no strip and the world gets the press where it stood (`guide_tests.cpp`); an earlier build's `settings.json` with `guides` reads and the next write drops them, at version 1 (`guide_tests.cpp`, `saved_settings_tests.cpp`). The launcher's alone test now proves the shared memory by its holders instead of `tour_due`.
- Next step must know: no Lab file includes `kinetra/runtime/ui/tour.h` or `hints.h` or names `TourStep`, `Hint`, `hint_device` or the old `help_button`:

```
$ git grep -n -E 'kinetra/runtime/ui/tour\.h|kinetra/runtime/ui/hints\.h|TourStep|\bHint\b|hint_device' -- ':!external' ':!docs/releases'
(nothing)
$ git grep -n -E 'help_button\(' -- ':!external'
labs/shared/include/kinetra_lab/guide.h:234:            kinetra::ui::help_button(frame, help_rect(), explain_, help_card_);
```

- Screenshot of a lab with `?` on, pointer over the world (Evo's open world, `evo-explain-camp`): sent to the session (`evo-explain-camp.png`); not committed, as media are refreshed only when the user asks.

## Review notes

- Evo's `decisions.md`: the three #643 rows about the tour and the FIRE hint are replaced by one #938 row that supersedes them.
- `docs/media/README.md` still describes `evo-preview.png` "with a first start's hint strip": a record of that picture, which changes only when media are refreshed.
- Left alone: `docs/releases/`, and the capture tool's own video tour (`tools/capture/src/tour/`), which is a different thing from the in-app tour.

### For the next worker

- Step 3 can delete Kinetra's tour, hints and the old `help_button`: Lab names none of them (grep above). Lab's pointer is Kinetra main `18f6f47` (from #958).
- `tour_script.cpp`'s panel line counts must follow each lab's SIM CONTROLS and DEBUG CONTROLS lines; a wrong count shows only as a later click that misses.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpNirLxuQ8ncDKdxW8) · [orchestrator](https://claude.ai/code/session_01PNJvEkpZVqShLFf9xT6pzE)

Effort: 122.6k tokens written (≈ 189 pages) · 86.0M read · $22.68 at 2026-12 prices, 17:58 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpNirLxuQ8ncDKdxW8","role":"worker","written":122584,"read":85967736,"usd":22.68030632,"at":"2026-12-16T17:58:10Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
