# feat(i4sim): explain cards, tour and hints (#500 step 2)

*Pull request [SMB-M87/Kinetra-Lab#771](https://github.com/SMB-M87/Kinetra-Lab/pull/771), merged 2026-12-11 from `feat/500-i4sim-cards`.*

## Decisions

The plan is step 2 of #766's ("Step 2 — i4sim"); these are the choices made while building it.

| Decision | Choice | Why |
| --- | --- | --- |
| Shared naming of row and settings cards | `kinetra_lab::name_cards`/`RowCard` (`debug.h`) and `kinetra_lab::with_cards(rows, lab)` (`settings.h`); Demo moves onto both | Demo had them as file-local helpers; i4sim and Dotio would each copy them. Demo's card ids are unchanged (`<lab>.settings.<label>` is what Demo already used) |
| Hint strip over i4sim's HUD | `Guide::set_hint_lift`; each frame i4sim lifts the strip above the highest HUD line it draws (`hud_top()`: description, else producer inspection, else message, else the two statistics lines) | At the shared default the strip covered i4sim's second statistics line; above the statistics only, it covered the message, inspection and description (review) |
| Inspector rows | Panel, close and LOCKED have cards; the rows themselves do not | `InspectorView::explain` registers only those three (Kinetra). The cards about a decision name the row with the deciding value (STALL REASON, COORDINATION, PASSING's PARTNER and PHASE, TOTAL WAIT), as #766 decided |
| Blueprint screen | Its rows and footer buttons register with `i4sim.screen.*` cards and are tested, but `?` and the cards do not draw there | `LaunchMenu::draw` begins and ends its own frame, so nothing can be drawn over it without a Kinetra change: #770 (later, v0.4.0, with-kinetra) |
| First tour step | Outlines the floor, with its own text ("Movers carry products between the producers, then park…") | A mover's outline could lie under the open debug menu; hiding the menu instead broke a scene test and would close the user's menu |
| Tour start | Once the first blueprint runs (RUN, Space, `--run` or a playing scene), once per launcher run; never while it waits behind RUN | #766's decision. Captures (`Stage::start_i4sim`) pass a memory whose tour already went, so existing i4sim media show the scene, not the tour; the hint strip now shows in them, as in Demo's |
| Parking place | No card of its own | It is not drawn as its own shape; the staging and making-way mover cards explain it |

## What and why

Part of #500. Step 2 of the plan in #766: i4sim gets the UI kit through the shared guide, so a newcomer can read what an i4sim run shows ("after an i4sim run I don't understand what I see", #749).

- **105 cards** in labs/i4sim/README.md's new "On screen" section, compiled into `labs/i4sim/src/cards.h`: the bodies (floor, forbidden cell, producer, processing place, and the mover by goal source: automatic, manual, staging, making way), every HUD counter as its own element (the two statistics lines are now built from `HudCounter`s, with the same text), the message, producer inspection, description and RUN, every row of SIMULATION, LAYERS (all 24 layer and part rows), MOTION, TRAFFIC and SYSTEMS with ZOOM and FRAME SCENE, the inspector, the settings panel, the blueprint screen, `?`, the hints and the frame-time graph.
- **Tour** of ten steps: the factory, PATHS, HEATMAP, VELOCITY and FORCES, AIDS, BORDERS with TRAFFIC ZONES, the TRAFFIC section, PREDICTIVE PASS, a mover inspected, the CONTACTS counter. Each step opens its section and switches its layers on.
- **Hints**: `?`; click a mover; open DEBUG; switch a TRAFFIC policy on.
- The launcher keeps one `kinetra_lab::GuideMemory` per application for Demo and i4sim (Demo's switched from the alias). `i4sim::create_session` takes the memory as a last, defaulted argument; `FactoryController::select_mover` serves the tour's inspector step.
- CI's "Explain cards are current" step checks i4sim's header too; `kinetra_i4sim_explain_tests` has its row in the impact table and in the test guide.

## Release video

- **What to film:** `i4sim-explain-clip` (`kinetra_capture <dir> i4sim-explain-clip`, capture_seed, 960×540, 3840x2400 floor): the floor runs, `?` turns explain mode on and the tour's first step outlines the floor; the pointer rests on a mover, then on a producer, then on `?`.
- **Title card** Explain mode in i4sim
- **Plain narration** Every mover, station and number on i4sim's screen now explains itself: rest the pointer on it.
- **Programmer narration** The cards are blocks in i4sim's README compiled into the program; a test loads a floor with every layer, section and policy on and fails on anything drawn without one.

## Verification

Lab block, Full level, on 3b794af:

| Check | Result | Note |
| --- | --- | --- |
| `cmake --build --preset dev` and `ctest --preset dev-fast` for demo, demo_explain, i4sim, i4sim_controller, i4sim_explain, i4sim_arguments, lab, lab_guide, menu, capture, verify_impact and the inspector traces | passed | 443 tests at the first commit; the guide, explain, capture and menu suites (97) again after the hint lift; i4sim_explain 5/5 on the head |
| `ctest --preset graphics -L graphics` for demo_graphics, smoke:demo, i4sim_graphics, smoke:i4sim, graphics, capture_smoke | passed | software Mesa, offscreen. `the session renders its overlays…` needed the Showcase session's tour marked as gone: it compares the picture after R with the first one |
| `kinetra_capture <dir> i4sim-explain-clip` | passed | 91 frames, checked by eye |
| clang-format 23.1.5 `--dry-run --Werror` on the changed files | passed | |
| `tidy_changed.py --base origin/main` | passed | 20 runs clean |
| `make_cards.py --check` for Demo (72) and i4sim (105) | passed | |
| `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py`, `unittest discover -s tools/verify/tests` | passed | |

## Review notes

- To look at: `FactorySession::advance` (the guide filters presses before the panels; the tour starts once, only while not touring, because `start_tour_if_due(false)` would end a tour `?` started) and `explain_screen`'s order against `render`'s.
- `explain_hud` computes the counter rectangles from the same `HudCounter` lists that `draw_hud` joins, so a new counter needs its card in one place.
- Before this, i4sim captures showed no hint strip; now they show it at the bottom left, as Demo's do since #748.

**For the next worker** (step 3, Dotio):
- Use `kinetra_lab::name_cards` and `kinetra_lab::with_cards(rows, "dotio")`; no local copies.
- `kinetra::ui::TourState` starts running: call `start_tour_if_due(false)` in the constructor, or the tour shows at once.
- The kit outlines the first element registered with a step's card; pick a card whose element no panel covers (a step's `.text` can carry its own words).
- Check the hint strip against every HUD line Dotio can draw, at the smallest window: i4sim sets `Guide::set_hint_lift` each frame from `hud_top()`, the top of the highest HUD line that frame.
- Left open after the approval: `labs/i4sim/tests/README.md`'s `explain_tests.cpp` row does not name the case "the hint strip stays clear of every HUD line" (review nit); a docs commit can add it.
- A scene test that compares pixels before and after a restart needs a memory whose tour went (`tour_due = false`); `Stage` in the capture tool needs one per lab too, or existing clips change.
- `ExplainRegistry::core(entry)` gives a world entry's points; tests can click a debug row by its card from `session.explained()`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpuuLKVWgxxvx245tn) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 114.5k tokens written (≈ 176 pages) · 40.3M read · $12.57 at 2026-12 prices, 00:52 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpuuLKVWgxxvx245tn","role":"worker","written":114549,"read":40270729,"usd":12.57,"at":"2026-12-11T00:52:10Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
