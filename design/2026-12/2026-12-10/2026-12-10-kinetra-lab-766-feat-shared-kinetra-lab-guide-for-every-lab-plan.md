# feat(shared): kinetra_lab::Guide for every lab, plan of insight cards (#500)

*Pull request [SMB-M87/Kinetra-Lab#766](https://github.com/SMB-M87/Kinetra-Lab/pull/766), merged 2026-12-10 from `feat/500-insight-cards`.*

## Problem

The user's review of v0.2.1 (discussion #749): "after an i4sim run I don't understand what I see", "Dotio is fun but unclear", "I want `?` here like everywhere". Demo has Kinetra's UI kit since #748 (72 cards, `?`, tour, hints, `kinetra_demo_explain_tests`); i4sim and Dotio have none of it: no `?` button, no cards, no tour, no hints (`git grep ui::explain labs/i4sim labs/dotio` finds nothing).

What a newcomer cannot read today:

- **i4sim**: two HUD lines of bare counters (`TIME … UPS … CONTACTS … DURATION … PASS … RETREAT`, `RUNNING SPEED … FORCE … HORIZON … STEP … AVOID LIMIT … PARK WAIT … CROSS WAIT … LANE WAIT … EXIT`, labs/i4sim/src/presentation/hud.cpp:29-63), nine layers with parts, five debug sections of policy names (PREDICTIVE PASS, MAKE WAY, DEPARTURE CHECK, RIGHT OF WAY), the mover and producer inspectors, and the blueprint screen.
- **Dotio**: enemies colored by AI state in Debug Mode with no legend, eight layers, ENEMIES and SPAWNING rows (PREDICTION, PURSUIT CYCLES, STRENGTH, CROWD LOAD, SPACING), the enemy inspector, the HUD bars and status.

**Goals**: in i4sim and Dotio, `?` explains everything on screen (bodies, HUD, layers, every debug and settings row, the inspector, the blueprint screen), a tour walks through each lab's mechanisms with the layer switched on, and hints say what to try; a headless test per lab fails on anything drawn without a card.

**Non-goals**: Evo's cards and "the brain shown" (#643); Demo, which has its cards; time under control (pause, step, replay, #477), whose owner #699 settles; live values inside a card (see Decisions).

## Decisions

Settled with the orchestrator on 2026-12-10, after the plan: the guide in labs/shared (the kit stays in Kinetra, the glue per lab in Lab); Dotio's tour pauses the world and starts only from `?` or the tour button, while its first-start hints may show; cards static, live values through the inspector rows, each card naming the row that holds the deciding value.

| Decision | Choice | Why |
| --- | --- | --- |
| Where the guide wiring lives | A shared `kinetra_lab::Guide` (labs/shared, header-only like the rest of labs/shared, `kinetra_lab/guide.h`); Demo moves onto it in step 1 | Demo's ~90 lines of wiring (session.cpp: `guide()`, `ui_frame()`, the press filtering in `advance`, `GuideMemory`) would otherwise be copied twice, which `check_copies.py` and every later fix would pay for. Not Kinetra: the kit already gives the parts; what is shared here is Lab's launcher contract (one memory per application per run) and Lab's frame order with its debug menu and settings panel. Settled: the kit stays in Kinetra, the glue per lab in Lab |
| `explained()` and `cards()` | Move from `demo::Session` to `kinetra_lab::Session` (default: empty registry and catalog) | One test helper (`unexplained`) for every lab; the launcher's tests can then require that every application's first frame registers something |
| Guide memory | The launcher keeps one `kinetra_lab::GuideMemory` per application (Demo, i4sim, Dotio), as it does for Demo; `demo::GuideMemory` stays as an alias, so Demo's tests and the launcher read as before | A skipped tour stays skipped across i4sim's blueprints and Dotio's difficulties in one run; saving it across runs waits for #475 |
| "The values that decided a step" (the issue's wording) | Cards stay static text from the README; each card about a decision names the inspector row that holds its deciding value (route, passing plan, stall diagnosis, AI state, fear); the tour's inspector step selects a body so those rows show | The kit draws catalog text only; live values in a card would be a Kinetra change to the kit. The inspector already reads the same values the simulation decided with, so the explanation stays true when code changes (the issue's own concern). A follow-up issue for live card values only if the user asks after seeing this |
| Granularity of HUD cards | One card per counter (each counter's text span registered as its own rect, `text_width`), not one per line | "I don't understand what I see" is mostly the counters: a card per line would have to explain fifteen names at once |
| Enemy cards in Dotio | One card per AI state (`dotio.enemy.<state>`), chosen by the enemy's state where it is drawn | The state is the decision a newcomer sees as color; the card names the state, why an enemy enters it and what ends it (README "AI states") |
| When the tour starts by itself | i4sim: on the first run of the launcher session, after RUN on the blueprint screen. Dotio: never by itself; `?` or the tour button starts it, the world pauses while a tour step shows (the ModalPause the settings panel uses), and the first-start hints may show | i4sim is watched, so a tour costs nothing. Dotio is played: a tour that starts during a wave gets the player killed, and a paused world keeps the outlined layer still enough to read |
| Card text source | Each lab's README gets an "On screen" section with the card blocks beside the text they explain, compiled by Kinetra's `make_cards.py` into `labs/<lab>/src/cards.h`; CI's "Explain cards are current" step gets a `--check` line per lab | Same as Demo (#748): one source for the words |

### The steps, one pull request each

```mermaid
flowchart LR
    S1["1 shared guide<br/>Demo moves onto it<br/>(this PR)"] --> S2["2 i4sim<br/>cards, tour, hints"]
    S1 --> S3["3 Dotio<br/>cards, tour, hints"]
```

*Takeaway:* step 1 changes nothing on screen; steps 2 and 3 each depend only on step 1 and touch different labs, but run one after the other so step 3 can take step 2's notes.

**Step 1 — shared guide (this pull request, `Part of #500`).**
- Files: `labs/shared/include/kinetra_lab/guide.h` (header-only), `labs/shared/include/kinetra_lab/session.h` (`explained()`, `cards()`), `labs/demo/src/presentation/session.cpp` and `labs/demo/include/demo/presentation/session.h` (Demo onto `Guide`; `demo::GuideMemory` becomes an alias of `kinetra_lab::GuideMemory`), `labs/CMakeLists.txt` and `labs/shared/tests/guide_tests.cpp` (`kinetra_lab_guide_tests`), `tools/verify/impact.md`, and labs/README.md's "Shared Lab code". The launcher is left alone: it keeps Demo's memory through the alias until step 2 switches it to `kinetra_lab::GuideMemory`, together with i4sim's.
- Tests: `kinetra_demo_explain_tests` and `kinetra_demo_tests` unchanged and green (they pin Demo's behaviour: tour order, auto-start in Gravity only, hints, press filtering); new cases in `kinetra_lab_tests` for `Guide` with a fake screen: presses on `?` and on the hint strip do not reach `world_input`, the tour starts once per memory, Skip ends the hints, a modal frame hides the hints. The launcher's 160×120 graphics tests stay green.
- Next step must know: the `Guide` API as merged; how `screen` registers per frame.

**Step 2 — i4sim (`Part of #500`).**
- Cards (`labs/i4sim/README.md` "On screen", `labs/i4sim/src/cards.h`): bodies (mover, by goal source; producer; parking place; processing place; forbidden zone; floor and grid), each HUD counter, the nine layers and their parts, every row of SIMULATION, LAYERS, MOTION, TRAFFIC and SYSTEMS, every settings row and BLUEPRINTS, the mover and producer inspectors' rows, the blueprint screen (list, RUN), `?` and the hint strip.
- Registration: an `i4sim::explain_screen` over `world_view.cpp` (bodies via `ui::explain(frame, convex_shape(…), card)`), `hud.cpp` (one rect per counter) and the overlays' `explain()` hooks; per-section card names for the debug rows in `controller_menu.cpp`, as Demo's `name_cards`.
- Tour (one step per mechanism, each `on_enter` opening the section and switching on what it shows): the factory (movers carry products between producers), PATHS with PLANNER (route planning, HEAT A*), HEATMAP (why routes avoid busy cells), VELOCITY and FORCES (the steering profile), AIDS (avoidance: what steering took into account), BORDERS with the TRAFFIC policies (junctions and corridors admitted one at a time, the waits on the HUD), passing (PREDICTIVE PASS and PASS), a mover inspected (state, route, passing plan, stall diagnosis), the HUD counters.
- Hints: `?`; click a mover to inspect it; open DEBUG; switch one TRAFFIC policy and watch the waits.
- Tests: `kinetra_i4sim_explain_tests` (new, headless like Demo's): the blueprint screen, then a run with every layer on, each debug section open, every traffic policy on (so every counter shows), a mover and a producer inspected, the settings panel open: `ui::unexplained` empty in each; the tour's steps each show their card and switch their layer on; a debug-menu case that every row's card is in the catalog. Impact table row; `make_cards.py --check` line in ci.yml.
- Capture: `i4sim-explain-clip` for the release video.
- Closes nothing.

**Step 3 — Dotio (`Closes #500`).**
- Cards (`labs/dotio/README.md` "On screen", `labs/dotio/src/cards.h`): player, one card per enemy AI state, crate, bolt, arrow, wall, the HUD bars and status, the eight layers and their parts (AI STATES as the legend of the colors), every row of SIMULATION, LAYERS, ENEMIES, SPAWNING and SYSTEMS, ZOOM, GHOST CAMERA, RESET PARAMETERS, every settings row and DIFFICULTY, the enemy inspector's rows, `?` and the hint strip.
- Registration: `dotio::explain_screen` over `presentation.cpp`'s `draw_bodies` and HUD, the overlays' hooks, per-section card names in `debug/menu.cpp`.
- Tour (world paused while it shows): AI STATES (what each color means), PATHS (routes on the grid), the pursuit search (STRENGTH), AIDS and FORCES (passing and separation), ACTIVE AGENTS (activity and retention: why far enemies vanish), the spawn controller (SPAWNING rows), HIDING HITS (cover and shelters), an enemy inspected.
- Hints: `?`; Shift+right-click an enemy; open DEBUG and switch AI STATES on; try another difficulty.
- Tests: `kinetra_dotio_explain_tests`: each difficulty, every layer on, each section open, an enemy inspected, Ghost camera, settings open: `ui::unexplained` empty; over a seeded run long enough that every AI state occurs, every state's card shows at least once; the tour pauses the world and resumes it at its end and at Skip. Debug-menu card case, impact row, ci.yml line.
- Capture: `dotio-explain-clip`.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Demo unchanged by the move onto `Guide` | `kinetra_demo_explain_tests`, `kinetra_demo_tests`, launcher graphics tests, unchanged | dev + graphics |
| `Guide` keeps the kit's order and the press filtering | new `kinetra_lab_tests` cases | dev |
| Nothing in i4sim or Dotio is drawn without a card | `kinetra_i4sim_explain_tests`, `kinetra_dotio_explain_tests` (`ui::unexplained` empty in every state named above) | dev |
| Every debug row has a card in the catalog | debug-menu case per lab | dev |
| Cards match the READMEs | `make_cards.py --check` per lab in CI | CI |
| Tours show their layers; Dotio's pauses the world | explain tests drive Next and Skip | dev |
| Overlays stay off the panels at 160×120 | launcher graphics tests | graphics |
| What a viewer sees | `i4sim-explain-clip`, `dotio-explain-clip` checked by eye | capture |

## What and why

Part of #500. This pull request holds the plan above and builds step 1: the shared guide that steps 2 (i4sim) and 3 (Dotio) build on. Nothing changes on screen.

- `kinetra_lab::Guide` (`labs/shared/include/kinetra_lab/guide.h`, header-only): the `?` button's and the hint strip's places, `world_input` (a press on `?`, the current hint or the tour card is the guide's; the wheel passes), `frame` (covers the tour card, lets the session register its screen, then `?`, hints unless modal, tour and explain mode, in the kit's order; Skip ends the hints, Skip or DONE ends the tour for the run), `remember_shown`/`shown_input` for render's second frame, and `start_tour_if_due`. `kinetra_lab::GuideMemory` is the former `demo::GuideMemory`, which stays as an alias.
- `kinetra_lab::Session` gains `explained()` and `cards()` (empty by default), moved from `demo::Session`.
- Demo's session uses the guide: about 90 lines of wiring go; its tour steps, hints and auto-start in Gravity are the same.
- `kinetra_lab_guide_tests` (new, needs the runtime library, not a window): six cases. Removing the `?` check from `world_input` and the hint clearing on Skip fails two of them. Its row is in the impact table; labs/README.md describes the guide under "Shared Lab code".

## Verification

Lab block on aae8a60, and `check_test_input.py` plus `kinetra_lab_guide_tests` (6/6) again on the head after the SyntheticInput fix:
- `cmake --build --preset dev` (`kinetra_lab_tests kinetra_lab_guide_tests kinetra_demo_explain_tests kinetra_demo_tests kinetra_menu_tests kinetra_demo`), `ctest --preset dev-fast -R '(^kinetra_lab:)|(^kinetra_lab_guide:)|(^kinetra_demo_explain:)|(^kinetra_verify_impact$)|(^kinetra_demo:)|(^kinetra_menu:)'`: 147/147 passed. Demo's explain and session tests are unchanged.
- `cmake --build --preset graphics` (`kinetra_demo_presentation_tests kinetra_demo kinetra_runtime_tests`), `ctest --preset graphics -L graphics -R 'kinetra_demo_graphics|kinetra_smoke:demo|kinetra_graphics'`: 23/23 passed, including the launcher's 160×120 cases.
- clang-format 23.1.5 `--dry-run --Werror` and Clang `-fsyntax-only` with the warning set on the changed files; `tidy_changed.py --base origin/main`: 4 runs clean.
- `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main`, `python3 -m unittest discover -s tools/verify/tests`: clean.

## Review notes

- Step 1 of 3. Steps 2 (i4sim) and 3 (Dotio) follow in their own pull requests once this merges.
- To look at: `Guide::world_input` against Demo's former press filtering, and `Guide::frame`'s order against the kit's (`help_button`, `hints`, `tour`, `explain_mode`, with `cover(tour.card)` first).
- `kinetra_lab::Session::explained()`/`cards()` return function-local statics by default, so a lab without the guide (Evo, i4sim and Dotio until their steps) still answers.

**For the next worker** (steps 2 and 3):
- A lab needs: a `kinetra_lab::Guide` member built with its `cards.h` catalog and the launcher's `GuideMemory`; `world_input` at the start of `advance`; `frame` at its end with an `explain_screen` lambda, and again from render's on-top hook over `shown_input()`; `remember_shown` after advance; `explained()`/`cards()` overrides returning the guide's.
- The launcher keeps a memory per application in `launcher/src/applications.cpp`, as Demo's lambda does; step 2 switches Demo's to `kinetra_lab::GuideMemory` there.
- labs/demo/README.md "On screen" could link `GuideMemory` to labs/README.md's "Shared Lab code" (a review nit on #766, left for step 2 so no push followed the approval).
- The launcher's graphics tests run at 160×120: new overlays must stay off the settings panel's buttons.
- Tests build their input with `kinetra::SyntheticInput` (`move_to`, `press_button` for a held press, `scroll`), never by filling an `Input`: CI's `check_test_input.py` fails otherwise. Run it locally with the directories from ci.yml before pushing.
- Each step: a branch from fresh `origin/main` (e.g. `feat/500-i4sim-cards`, then `feat/500-dotio-cards`), its plan section above as the brief, `Part of #500` for step 2 and `Closes #500` for step 3.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnZTiccW5dbgm9e4dE) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
