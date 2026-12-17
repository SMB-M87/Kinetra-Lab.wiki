# Explain mode without the tour: plan (#938)

*Pull request [SMB-M87/Kinetra-Lab#956](https://github.com/SMB-M87/Kinetra-Lab/pull/956), merged 2026-12-17 from `feat/938-explain-without-tour`.*

## Problem

The user, reviewing v0.2.2 and v0.2.3 (discussion #930): the tour with SKIP and NEXT and the hint strips ("Press ? and rest the pointer on anything") disturb; pressing `?` must show at once that the helper is on, and the hover cards stay. Decided on 2026-12-16: while `?` is on, the `?` button is lit, the screen has a thin coloured border and the pointer carries a question mark; no text, no pop-up.

What is there today (main at a7b43df):

- **Kinetra's kit** (`external/Kinetra`, at cc9dacc): `runtime/ui/tour.h` and `src/runtime/ui/tour.cpp` (the tour: `TourState`, `tour()`, `tour_layout()`, `beside_tour()`, `restart_tour()`, `explained_rect()`, and `help_button()`, which restarts the tour when it turns explain mode on); `runtime/ui/hints.h` and `src/runtime/ui/hints.cpp` (the hint strip); `view/ui/explain.h` holds `TourStep`, `Hint`, `InputDevice` and `hint_device()`; `Frame::cover()` (`runtime/ui/frame.h`) exists for the tour's card (also called by `src/runtime/ui/cards.cpp:201`). `explain_mode()` (`runtime/ui/explain_mode.h`) draws the hover card. Tests: `tests/ui_tour_tests.cpp`, `tests/ui_explain_tests.cpp`. The runtime has no cursor shapes.
- **Lab's guide** (`labs/shared/include/kinetra_lab/guide.h`): `Guide` runs `help_button`, `hints`, `tour` and `explain_mode` each frame; `set_steps`, `keep_undo` (#951), `set_hints`, `start_tour_if_due`, `hint_rect`/`set_hint_lift`/`default_hint_lift`, `touring()`, `explaining()`, and `world_input` that keeps presses on the strip and the tour card. `GuideMemory::tour_due` and `hints`; `RunSettings` saves them as `guides` (`tour_seen`, `hints_gone`) in `settings.json` (`labs/shared/src/saved_settings.cpp`, `saved_settings.h`).
- **Every lab** sets steps and hints in `labs/<lab>/src/presentation/session.cpp` (Demo :133–190, Dotio :131–194 and :278, Evo :71–176, :303 and :366, i4sim :113–124, :170, :359–364, :414–429); Evo's layout reads the strip at `labs/evo/src/presentation/presentation.cpp:1862`. Cards `<lab>.hud.hints` (and `<lab>.hud.help`, whose text may name the tour) in `labs/<lab>/docs/cards.md`. Tests: `labs/shared/tests/guide_tests.cpp`, `saved_settings_tests.cpp`, each lab's `tests/explain_tests.cpp`, `labs/i4sim/tests/presentation_tests.cpp:819`, `launcher/tests/runtime_tests.cpp:951`.
- **Captures:** `tools/capture/src/stage.cpp:66` and `:120` switch the tour off; `i4sim-explain-clip` and Dotio's explain capture (`tools/capture/src/scenes/style.cpp`) start or relied on the tour.
- **The launcher** has neither a tour nor a hint strip: its notices are asked for. Nothing to remove there; step 2 checks the launcher's guide memory and comments.

**Goals.** No dialog or strip the user did not ask for, in every lab; `?` shows at once that the helper is on (lit button, border, pointer mark); hover cards work as before; the tour and hint mechanisms leave Kinetra, not only Lab.

**Non-goals.** The toolbar's order and time buttons (#939); new card texts (a card that names the tour or the strip loses that sentence, no more); the launcher cards (#937); the debug panel sections (#940).

```mermaid
flowchart LR
    S1["Step 1, Kinetra:<br/>indicator in explain_mode,<br/>help_button without tour"] --> S2["Step 2, Lab:<br/>Guide and every lab<br/>without tour and hints"]
    S2 --> S3["Step 3, Kinetra:<br/>delete tour.h, hints.h,<br/>TourStep, Hint"]
    S3 --> P["lab-pointer workflow<br/>moves Lab's pointer"]
    P --> M["This pull request<br/>merges: Closes #938"]
```

*Takeaway:* Kinetra first adds what Lab switches to, Lab drops every use, and only then Kinetra deletes the old API, so Kinetra's `lab` check stays green at every step.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the indicator lives | In Kinetra's `explain_mode()`: while on, it draws a thin border around `camera.viewport` and a small `?` mark beside the pointer, on top of everything | One place for every application of the kit; Lab only switches |
| The pointer's question mark | Drawn by the kit as a small `?` badge just below and right of the pointer's tip, not an OS cursor | The runtime has no cursor shapes; a drawn mark works the same on desktop, the web and in captures |
| The mark on touch | Not drawn while the last device was a finger (`ui_actions(input).device`) | A finger has no resting pointer; the lit button and the border say it |
| The border's colour and width | `theme.colors.accent`, 2 panel pixels times the frame's scale | The lit `?` frame uses the accent, so button and border read as one thing |
| The indicator and input | Draws only, registers no card, takes no input | Explain mode only reads the frame's input (its contract) |
| Keep the old API one step | Step 1 adds `help_button(frame, rect, explain, card)` beside the old one; step 3 deletes the old one with the tour | Kinetra's `lab` check builds Lab main against each Kinetra pull request |
| Saved settings | `settings.json` stays format `kinetra-lab.settings` version 1; Lab stops writing `guides` and ignores it when reading | Unknown fields are already ignored; an old file still reads, and nothing else in it changes |
| Card texts | Delete `<lab>.hud.hints`; in `<lab>.hud.help` and any card naming the tour or the strip, only remove that sentence | New card texts are out of scope |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| `?` turns explain mode on and off without a tour | `kinetra_ui_explain_tests` (step 1): the new `help_button` turns `ExplainModeState::on` over and returns true on the press | Unit |
| The indicator's place | `kinetra_ui_explain_tests` (step 1): a pure layout function gives the border's four rectangles inside the viewport and the mark beside the pointer, none for a finger | Unit |
| The indicator is seen | Step 1 and step 2: a screenshot of one lab with `?` on (graphics preset, or the capture tool), attached to the pull request | Scenario |
| No tour or strip at a lab's first start | Each lab's `explain_tests` (step 2): a fresh session over many frames registers no `<lab>.hud.hints` card and no tour card; `Guide` has no steps or hints | Unit |
| Hover cards unchanged | The existing explain tests of every lab, and `ui::unexplained` empty in every scene (step 2) | Unit |
| An old settings file still reads | `saved_settings_tests` (step 2): a version 1 file with `guides` reads, keeps CALM MODE and SOUND, and a write leaves `guides` out | Unit |
| Kinetra without the tour | `kinetra_ui_tour_tests` goes with the code; the impact table and CMake lose it; Kinetra's `lab` job green (step 3) | CI |

## What and why

Closes #938

The plan of #938 as a manager's task, in three steps of one pull request each, two in Kinetra and one in Lab. This pull request holds the plan and a rule in `labs/README.md` ("Nothing unasked"); it merges last, after the lab-pointer workflow moved Lab to Kinetra's step 3.

Done: step 1 SMB-M87/Kinetra#399 (merged at `bbb58ad`), step 2 #961 (`b96ba10`), step 3 SMB-M87/Kinetra#400 (`cdaa37d`). Step 2 also fixed the video tour (`kinetra_capture --tour - demo`): stale panel line counts in `tools/capture/src/tour/tour_script.cpp`, not the in-app tour. Optional nit left from Kinetra#400's review: a comma at `src/runtime/README.md:194`.

### Step 1 (Kinetra): the explain-mode indicator, `help_button` without the tour

Repository SMB-M87/Kinetra, branch `feat/kinetra-lab-938-explain-indicator`, from `origin/main`. Verify `code`.

- `include/kinetra/runtime/ui/explain_mode.h`, `src/runtime/ui/explain_mode.cpp`: while `state.on`, `explain_mode()` draws, after the card logic and on top of everything, a border of 2 panel pixels in `theme.colors.accent` around `camera.viewport`, and a small `?` badge just below and right of the pointer's tip (`Icon::help` on a small `control_frame`-like square), not while the frame's last device is a finger. Put the geometry in a pure function (such as `explain_indicator(viewport, pointer, scale, device)` returning the border's rectangles and the mark's rectangle, empty for touch) so a test checks it without a window. The hover card must not cover the mark: if it does, move the card by the mark's size, and say so in the header.
- `include/kinetra/runtime/ui/tour.h` or better `explain_mode.h`: a new `bool help_button(Frame &, Rect, ExplainModeState &, std::string_view card)` that only turns explain mode over (lit while hovered or on, as now). Keep the old overload with the `TourState` for now; mark it in its comment as going with the tour (step 3). Move the new one to `explain_mode.h` / `explain_mode.cpp` so step 3 can delete `tour.*` whole.
- Tests in `tests/ui_explain_tests.cpp`: the press turns explain mode over without a tour; the indicator's rectangles for mouse and none for a finger; a card near the pointer stays clear of the mark.
- Docs: the contract comment at the top of `explain_mode.h` (the indicator; "no text, no pop-up"), and `src/runtime/README.md` where it lists the kit's parts.
- Lab: no change in this step. Kinetra's `lab` job must be green: the old API stays.
- Done in SMB-M87/Kinetra#399.

### Step 2 (Lab): the guide and every lab without the tour and the hints

Repository SMB-M87/Kinetra-Lab, branch `feat/938-step-2-no-tour`, from `origin/main` after step 1 merged in Kinetra and the lab-pointer workflow moved `external/Kinetra` (or move the pointer to Kinetra main in this branch if the workflow has not run yet). Verify `lab`. Depends on step 1.

- `labs/shared/include/kinetra_lab/guide.h`: `Guide` keeps the `?` button (the new `help_button` of step 1), explain mode with live cards, and `world_input` for the `?` button only. Delete `set_steps`, `keep_undo`, `take_back`, `set_hints`, `start_tour_if_due`, `hint_rect`, `default_hint_lift`, `set_hint_lift`, `touring()`, the `hints_card` constructor argument, and the `TourState`, steps, hints and undo members. Keep `explaining()` only if a caller still needs it after the hints go (Evo passes it to its presentation at `session.cpp:396`). `GuideMemory` loses `tour_due` and `hints`.
- `labs/shared/include/kinetra_lab/saved_settings.h`, `labs/shared/src/saved_settings.cpp`: drop `SavedSetting::tour_seen`, `hints_gone`, `GuideSettings` and `guides`; reading ignores an old file's `guides`; `RunSettings::keep` and `merged` keep CALM MODE, SOUND and whatever else the set holds (check Dotio's difficulty). The format stays version 1.
- Each lab's `src/presentation/session.cpp` (Demo, Dotio, Evo, i4sim): delete the steps, the hints, `start_tour_if_due`, the hint lift and every `touring()` branch; Evo's `presentation.cpp:1862` and i4sim's and Evo's layout that reads `hint_rect` lay out as if no strip were there (statistics lines move down only if they were lifted for the strip; check with a screenshot).
- Cards: delete `<lab>.hud.hints` in each `labs/<lab>/docs/cards.md`; in `<lab>.hud.help` and any other card that names the tour, the strip, SKIP or NEXT, remove only that sentence; regenerate each `src/cards.h` with `make_cards.py` (`labs/README.md#explain-cards`).
- Captures: `tools/capture/src/stage.cpp` loses its `tour_due = false` lines; `i4sim-explain-clip` and Dotio's explain capture in `tools/capture/src/scenes/style.cpp` show explain mode with the indicator instead of the tour (Dotio's capture switches Debug Mode on itself, #951's note).
- Tests: `labs/shared/tests/guide_tests.cpp` and `saved_settings_tests.cpp`, each lab's `tests/explain_tests.cpp`, `labs/i4sim/tests/presentation_tests.cpp:819`, `launcher/tests/runtime_tests.cpp:951`: delete the tour and hint cases, add the "no tour or strip at a first start" case per lab and the old-settings-file case.
- Docs: `labs/README.md` (Explain cards: who gets the press, the settings panel, the hint strip, memory; Sound's moments; Saved settings), each `labs/<lab>/README.md` and `tests/README.md` that names its tour, `launcher/README.md`, `launcher/include/launcher/applications.h:105` and `:115`, `launcher/src/applications.cpp` comments at :467, :531, :570. Leave `docs/releases/` alone: those are records.
- A screenshot of one lab with `?` on, pointer over the world, attached to the pull request.
- The video tour: `kinetra_capture --tour - demo` fails on main ("no row 'FORCES'": its LAYERS click after the walk clicks does nothing), probably since #951 (`keep_undo`). Fix it with this step, or make it pass without the in-app tour, and say which in the pull request (`tools/capture/src/tour/tour_script.cpp`).
- From step 1 (Kinetra#399, merged at bbb58ad): the new button is `ui::help_button(frame, rect, explain, card)` in `kinetra/runtime/ui/explain_mode.h`; `explain_mode()` draws the border and the pointer mark itself (`theme.colors.accent`; constants `explain_border_width`, `explain_mark_size`, `explain_mark_offset`), and `ExplainModeState::actions` keeps the last device. Lab only switches to the new button.
- Closes nothing: `Part of #938`. Mind #940 (debug panel sections), open in the same `session.cpp` files: merge `origin/main` in when it lands.
- Next step must know: that no Lab file includes `kinetra/runtime/ui/tour.h` or `hints.h` or names `TourStep`, `Hint`, `hint_device` or the old `help_button` (a `grep` in the pull request proves it).

### Step 3 (Kinetra): delete the tour and the hint strip

Repository SMB-M87/Kinetra, branch `feat/kinetra-lab-938-no-tour`, from `origin/main` after step 2 merged in Lab (Kinetra's `lab` job builds Lab main, so it is red before). Verify `code`.

- Delete `include/kinetra/runtime/ui/tour.h`, `src/runtime/ui/tour.cpp`, `include/kinetra/runtime/ui/hints.h`, `src/runtime/ui/hints.cpp`, `tests/ui_tour_tests.cpp`; their CMake lines and `kinetra_ui_tour_tests` in `tools/verify/impact.md` (every row that names it).
- `include/kinetra/view/ui/explain.h`: delete `TourStep`, `Hint`, `hint_text`, and `InputDevice`/`hint_device` unless something else uses them (`grep` Kinetra and Lab).
- `Frame::cover()` (`runtime/ui/frame.h`): keep it if `src/runtime/ui/cards.cpp` still needs it, and rewrite its comment without the tour; delete it otherwise.
- Docs: `src/runtime/README.md` and every page that names the tour or the hint strip (`grep -rn -i 'tour\|hint strip'` in `docs/` and `src/`), leaving records (releases, design pages) alone.
- Kinetra's `lab` job green. After the merge, the lab-pointer workflow moves Lab's pointer; this plan pull request then merges with `Closes #938`.

## Verification

This pull request changes `labs/README.md` only (the rule, merged with step 2's bullet that said the same): `python3 -B external/Kinetra/tools/check_docs.py` passes. Each step verified its own pull request.

## Review notes

The plan is for the orchestrator to read before "go": the order of the steps, and the decisions on the pointer mark (drawn, not an OS cursor; none on touch) and the border's colour.

### For the next worker

- The tour and the hint strip are mechanisms of Kinetra's UI kit, used only through `kinetra_lab::Guide`; the launcher has neither.
- Kinetra's `lab` job builds Lab main against a Kinetra pull request, which is why the old API is deleted last.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkpZVqShLFf9xT6pzE) · [orchestrator](https://claude.ai/code/session_01PNJvEnuhd12JKSn8qRFytb)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
