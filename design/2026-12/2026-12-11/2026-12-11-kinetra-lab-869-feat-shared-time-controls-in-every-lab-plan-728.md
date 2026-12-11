# feat(shared): time controls in every lab, plan (#728)

*Pull request [SMB-M87/Kinetra-Lab#869](https://github.com/SMB-M87/Kinetra-Lab/pull/869), merged 2026-12-11 from `feat/728-time-controls`.*

## Problem

To learn how a lab works, a visitor has to stop it and look. Today every lab has some of this, each its own way:

| Lab | Pause | One tick | Slow motion |
| --- | --- | --- | --- |
| Demo | debug menu RUNNING; settings panel pauses (`kinetra::ModalPause`) | debug menu SINGLE TICK | debug menu UPS below 120 |
| Dotio | debug menu RUNNING | debug menu SINGLE TICK | debug menu UPS below 60 |
| Evo | Space, touch button `\|\|` (`labs/evo/src/presentation/presentation.cpp:2199`) | debug menu SINGLE TICK | debug menu UPS |
| i4sim | Space or P (`labs/i4sim/src/controller.cpp:27`) | none (`RunMode::single_tick` unused, `labs/i4sim/src/simulation/simulation.cpp:191`) | Q/E halve and double UPS |

The mechanism underneath is already shared: every lab runs a `kinetra::RunClock` (`include/kinetra/simulation/clock.h`) that takes a `RunMode` (running, paused, single tick) and a rate. What is missing is one control on top of it: the same keys, the same buttons from the UI kit (#701), touch (SMB-M87/Kinetra#219), and slow motion as a user feature rather than a debug number. `kinetra_lab::LabAction` already reserves the place: "SMB-M87/Kinetra-Lab#728 adds pause, step and slow motion" (`labs/shared/include/kinetra_lab/input.h:14`).

**Goals.** Every lab (Demo, Dotio, i4sim, Evo) pauses, steps one tick and runs in slow motion with the same keys, the same on-screen buttons and by touch, in the desktop and the web build. Slow motion changes only how many ticks run per second, never what a tick computes, so results and fingerprints stay identical.

**Non-goals.** Stepping back: #477's replay (M3) plugs into the same control later. Fast forward beyond real time stays each lab's UPS (the debug row, and i4sim's own keys). A gamepad.

## Decisions

Settled by the manager (engineering), with the reason:

| Decision | Choice | Why |
| --- | --- | --- |
| Where pausing lives | One headless Kinetra mechanism, `kinetra::TimeControl` (`include/kinetra/view/time_control.h`), that each lab owns next to its `RunClock`: it holds paused, a pending single tick and the speed, and gives each frame its `RunMode` and its rate (`base_rate × speed`). Not in the host (runtime or launcher) | The host only sees `elapsed`: freezing it would also freeze the camera, panning, zoom, hints and the inspector, which must keep working while paused ("a pause stops the ticks, not the drawing", Demo's card); and one tick is the lab's tick, which only the lab knows. Every lab already feeds a `RunClock` with a `RunMode`, so the shared part is the state above it. It is a mechanism without a game rule, so it goes to Kinetra ([boundary rule](https://github.com/SMB-M87/Kinetra/blob/main/.agents/README.md#architecture-boundaries)) |
| Speed | Halvings 1, ½, ¼, ⅛; a factor on the lab's base rate (the UPS row, real time by default). `TimeControl` never goes above 1 | Slow motion is what the issue asks; above real time the tick budget already drops ticks, and i4sim's and Evo's faster rates stay their UPS. A factor on the rate keeps the tick length, so a run at ¼ for 4N frames equals a run at 1 for N frames |
| Modal pause | `kinetra::ModalPause` stays and acts on `TimeControl`'s paused state | It already restores the state from before a panel opened; one pause state, two writers that are not confused |
| Debug rows | RUNNING and SINGLE TICK (`kinetra_lab::add_run_rows`) read and write the lab's `TimeControl`; UPS stays the base rate | The rows and the keys must never disagree |
| Keys and buttons | Keys are bindings of new `kinetra_lab::LabAction`s (`pause`, `step`, `slow_motion`) in `kinetra_lab::bindings()`, so all four labs share them; the drawing of the buttons is a Kinetra UI-kit widget (`kinetra::ui::time_controls`), its labels and card ids parameters; a lab's own pause key goes | Bindings are application policy (Lab), drawing is a mechanism (Kinetra); one binding table means one key set to learn and document |
| Touch | The buttons are the touch path: a kit button takes a tap as a click (SMB-M87/Kinetra#219). Evo's touch button `\|\|` goes | No second set of on-screen controls to keep in step |
| Web keys | The same keys as on the desktop; no key the browser keeps (Escape leaves full screen, Tab moves focus, F-keys) is used, and the Lab step checks in the web build that the keys reach the canvas and Space does not scroll the page | One set of keys in every build and in every help page |
| Order | Kinetra steps 1 and 2 merge first; step 3 (shared Lab layer and Demo) records Kinetra `main`; steps 4 to 6 (Dotio, i4sim, Evo) are independent of each other and touch different labs; this pull request merges last and closes #728 | Kinetra before Lab; each lab step reads only its own section |

### Decided with the user on 2026-12-11

The user picked option A on all three questions in the orchestrator's form.

| Decision | Choice | Why |
| --- | --- | --- |
| Keys | **Space** pauses and plays, **T** runs one tick, **V** cycles the speed 1 → ½ → ¼ → ⅛ → 1 (`TimeControl::cycle_speed()`). i4sim's P stops pausing; its Q/E stay its own fast-forward over UPS; Evo's Space moves to the shared action | Only keys Kinetra already has; Space already paused Evo and i4sim |
| Where the buttons are | On Kinetra's toolbar at the top left, after SETTINGS (and DEBUG): pause/play, one tick, and slow motion showing its factor (`×¼`). Step 2 changes `SettingsOverlay`'s toolbar | One row that already holds the controls, the same in every lab, away from the touch sticks and the hint strip |
| Slow motion in Dotio | Everything slows, the player too: input is read every frame and applied on each tick, so at ¼ the player moves at ¼. Pause and one tick work the same; a held key acts on the stepped tick | One rule for every object; deterministic, so #477's replay can step it later |

Rejected: video-player keys (`.`, `[`, `]`, three new `Key` values) and P as pause; a bar at the bottom centre and buttons only in the settings panel; slow motion only while the player is out, and bullet time.

## How it works

```mermaid
flowchart LR
    K["Keys, buttons, taps<br/>kinetra_lab::LabAction"] --> T["kinetra::TimeControl<br/>paused · step · speed"]
    P["Settings panel<br/>kinetra::ModalPause"] --> T
    D["Debug rows<br/>RUNNING · SINGLE TICK"] --> T
    T -->|"RunMode, base rate × speed"| R["The lab's kinetra::RunClock"]
    R -->|ticks this frame| S["The lab's simulation"]
    T --> W["kinetra::ui::time_controls<br/>draws the state"]
```

*Takeaway:* everything that pauses or slows a lab writes one `TimeControl`, and only the lab's own clock turns it into ticks; drawing, camera and inspector keep running on wall-clock time.

## Steps

Each step is one pull request by a fresh session that reads only its own section and the Decisions above. Code steps verify with the block named; each step's pull request says `Part of #728`.

### Step 1 (Kinetra): `kinetra::TimeControl` (merged: SMB-M87/Kinetra#379)

- **Repository** SMB-M87/Kinetra, branch `feat/728-time-control`, verify `code`.
- **Files.** New `include/kinetra/view/time_control.h` (header-only unless it grows), its tests in Kinetra's view tests and their row in `tools/verify/impact.md`; the view module's README; `docs/engine/` contract page if the view docs list headers there.
- **API.** `TimeControl` holds `paused`, a pending single tick and a speed from a fixed ladder of halvings (1, ½, ¼, ⅛). `toggle_pause()`, `set_paused(bool)`, `request_step()` (pauses and queues exactly one tick, as the labs' `step_requested_` does today), `slower()`, `faster()`, `cycle_speed()`, `speed()`, `speed_label()`; per frame `RunMode mode()` that consumes the pending tick, and `double rate(double base_rate)`. Headless, deterministic, no clock of its own; `///` contracts. No step back (#477 adds it).
- **Keys.** None in this step: it runs before the user's choices (orchestrator, 2026-12-11), so `TimeControl` has both `cycle_speed()` and `slower()`/`faster()` and fits every key option. The user chose V's cycle (option A): no new `Key` values.
- **Tests.** Mode sequence (pause, step consumes once, resume); speed ladder ends; `rate()`; and with `RunClock`: N frames at speed 1 give the same tick count as 4N frames at ¼.
- **Next step must know.** The exact names; that `mode()` consumes the step.

### Step 2 (Kinetra): `kinetra::ui::time_controls`, the buttons (merged: SMB-M87/Kinetra#383)

- **Repository** SMB-M87/Kinetra, branch `feat/728-time-controls-widget`, after step 1, verify `code`.
- **Files.** `include/kinetra/runtime/ui/widgets.h` or a new `runtime/ui/time_controls.h`; icons pause, play, step in `include/kinetra/view/ui/theme.h` (`Icon`, `icon_count`, bitmaps); `include/kinetra/runtime/settings_view.h` and its source, because the toolbar after SETTINGS (and DEBUG) hosts the row (decided with the user); the step-1 doc fixes below; graphics tests with `SyntheticInput` clicks and a finger tap.
- **Contract.** Draws pause/play, one tick and slow motion with its factor in a given rect from the kit's `button`; returns what was pressed or applies it to a `TimeControl&`; labels and card ids are parameters (Lab supplies the cards).
- **Next step must know.** The widget's call, and where the toolbar row ends (for Lab's layout checks).
- **From step 1 (SMB-M87/Kinetra#379, merged).** `mode()` consumes the queued tick; `set_paused(false)` drops a queued tick; `speed_index()` exists. A rule given in seconds keeps `ticks_in(seconds, base_rate)` on the lab's base rate, never `time.rate(base)`, or slow motion would change what a tick computes. Fix in this step: `docs/engine/launcher-overlays.md:176` "Four small pieces" is now five; `tests/README.md:82`, the row of `presentation_tests.cpp`, misses time control and modal pause; `docs/engine/runtime.md:186` can point to `TimeControl`.

### Step 3 (Lab): the shared layer and Demo (merged: #873)

- **Repository** SMB-M87/Kinetra-Lab, branch `feat/728-time-controls-shared`, after steps 1 and 2 merged (record Kinetra `main`), verify `lab`.
- **Files.** `labs/shared/include/kinetra_lab/input.h` (the `LabAction`s and their keys), `debug.h` (`add_run_rows` over a `TimeControl`), `session.h` (a helper that reads the time actions and draws the buttons for every Lab session), `labs/shared/tests/shared_tests.cpp`; Demo: `labs/demo/include/demo/application.h`, `src/application.cpp`, `input/commands.h`, `debug/choices.cpp`, `debug/menu.cpp`, `presentation/session.cpp`, its help text, cards and README; `docs/launcher-overlays.md` (a *Time controls* section; the rule of the Decisions); the web check of the keys.
- **Behaviour.** Demo's `paused_`, `toggle_pause` and single tick move onto `TimeControl`; its run rate is `ups × speed`; PAUSED and the factor show in its status.
- **From step 2 (SMB-M87/Kinetra#383, merged at Kinetra `a5d56989`).** The widget is `kinetra::ui::time_controls(frame, rect, time, cards)` in `kinetra/runtime/ui/time_controls.h`. On the toolbar a lab passes its `TimeControl*` as the fourth argument of `SettingsOverlay` (`SettingsOverlay(rows, &debug, leave, &time)`) and the three card ids in `SettingsCards::pause_button`, `step_button`, `speed_button`; the buttons show icons and `speed_label()` (`1/4x`). The toolbar row now ends at `SettingsOverlay::time_controls_right` (200): Lab's guide button (`labs/shared/include/kinetra_lab/guide.h`, placed at `debug_button_right`) and Evo's hand row (`labs/evo/include/evo/hand.h`, which `static_assert`s against these constants) sit on cells 112–160 that the buttons now take, so move both to start at `time_controls_right` in this step and update their layout checks and explain tests (Evo's hand row only as far as the build needs; step 6 does the rest of Evo). A rule given in seconds keeps `ticks_in(seconds, base_rate)` on the base rate, never `time.rate(base)`.
- **Tests.** Headless: keys → actions → `TimeControl`; Demo pauses, steps one tick, runs at ¼ with the same state as at 1 after four times the frames; existing pause tests still pass. Graphics: the buttons by click and tap.

### From step 3, for steps 4 to 6 (#873, merged)

- Pass the lab's `TimeControl` as `SettingsOverlay`'s fourth argument and wrap its `SettingsCards` in `kinetra_lab::with_time_cards(…, "<lab>")`; add the three `<lab>.settings.*_button` cards and regenerate `cards.h` (`make_cards.py` writes lines clang-format checks: keep a card's line within 120 columns).
- Call `kinetra_lab::read_time_keys(played, time)` with the input the lab's own keys see, then `ModalPause` through `set_paused()`; switch to `add_run_rows(entries, time)`.
- `verify_impact.py` does not name the launcher's `kinetra_graphics` for a lab's keys: also run `ctest --preset graphics -R '^kinetra_graphics:'`, whose "settings pause toggle…" case presses Space in Demo and Dotio and counts each lab's SIM CONTROLS lines (`PanelLayout`).
- Evo's hand row already starts at 224 with 60-pixel cells.
- Order: steps 4 and 5 run side by side (different labs, no file in `labs/shared`); step 6 runs after both merged and, as the last lab to move, deletes the `RunControls` overload of `add_run_rows` in `labs/shared/include/kinetra_lab/debug.h`. Steps 4 and 5 leave `labs/shared` alone.

### Step 4 (Lab): Dotio (merged: #877)

- Branch `feat/728-time-controls-dotio`, after step 3, side by side with step 5, verify `lab`.
- **Files.** `labs/dotio/include/dotio/application.h` (`paused`, `step_requested_`, `ups`), `src/application.cpp:104`, its session, help, cards, README.
- **Behaviour.** Everything slows, the player too (decided with the user). **Release video** belongs here: a fight in Dotio slowed down and stepped tick by tick, with a seed the step chooses.
- **Tests.** Fingerprint unchanged at speed 1; slow motion equals real time over four times the frames; the chosen input rule.

### Step 5 (Lab): i4sim (merged: #878)

- Branch `feat/728-time-controls-i4sim`, after step 3, verify `lab`.
- **Files.** `labs/i4sim/src/controller.cpp` (its `pause` keys Space and P go to the shared Space; Q/E stay its UPS fast-forward), `src/simulation/simulation.cpp:191` (single tick, new for i4sim), `include/i4sim/simulation/simulation.h` (`RunState`), help, cards, README.
- **Tests.** i4sim steps one tick; pause and resume keep the blueprint's state; slow motion equals real time over four times the frames.

### Step 6 (Lab): Evo (merged: #880)

- **From step 4 (#877).** `launcher/tests/runtime_tests.cpp` "settings pause toggle…" counts each lab's SIM CONTROLS lines in `PanelLayout(n, …)`: adding the time lines changes `n`. For an exact slow-motion equality test use `ups = 64` with frames of 1/64 s: their sums are exact in binary, so each frame runs exactly 0 or 1 ticks.
- **From step 5 (#878).** A lab whose simulation object is rebuilt cannot hold the `TimeControl` inside it: the toolbar keeps the pointer for the session's life, so keep it in the object that outlives reloads and let the model's own pause follow it. `doctest` test names with `]` break `ctest` discovery. The launcher's graphics tests are in the target `kinetra_runtime_tests` (prefix `kinetra_graphics:`).

- Branch `feat/728-time-controls-evo`, after steps 4 and 5 merged, verify `lab` (Evo's own rules hold); deletes the `RunControls` overload of `add_run_rows`.
- **Files.** `labs/evo/src/presentation/presentation.cpp:2199` and `:2212` (`PlayAction::pause` and its touch button go), `src/application.cpp:372`, help, cards, README.
- **Tests.** Evo's fingerprint unchanged at speed 1; the shared keys pause and step it.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Pause stops ticks, not drawing | Per lab: paused frames run no tick while the camera still pans | Targeted (headless) |
| One tick | Per lab: one request, exactly one tick, still paused | Targeted |
| Slow motion computes the same | Per lab: state after N frames at 1 equals state after 4N frames at ¼ | Targeted |
| Same keys everywhere | Shared test over `kinetra_lab::bindings()`; no lab binds the time keys to anything else | Targeted |
| Buttons and touch | Kinetra widget tests and Lab graphics tests by click and finger tap | Graphics |
| Web keys | Web build: the keys reach the canvas, Space does not scroll | Step 3, by hand in a browser, reported in its pull request |
| Fingerprints | Every lab's fingerprint tests at speed 1 | CI |

## What and why

Time controls in every lab: Space pauses and plays, T runs one tick and V cycles slow motion (1, ½, ¼, ⅛), with the same buttons on Kinetra's toolbar after SETTINGS and the same taps, in Demo, Dotio, i4sim and Evo, on the desktop and in the web build. One Kinetra mechanism, `kinetra::TimeControl`, holds the state; each lab's own `RunClock` turns it into ticks, so drawing, the camera and the inspector keep running while the simulation stands still, and slow motion never changes what a tick computes.

This pull request carried the plan; the work landed in six pull requests, merged in this order:

| Step | Pull request | What |
| --- | --- | --- |
| 1 | SMB-M87/Kinetra#379 | `kinetra::TimeControl`, headless |
| 2 | SMB-M87/Kinetra#383 | `kinetra::ui::time_controls` and the toolbar row |
| 3 | #873 | Lab's shared keys and helpers, Demo, Kinetra pointer |
| 5 | #878 | i4sim (single tick is new there; P and its touch button gone) |
| 4 | #877 | Dotio: everything slows, the player too |
| 6 | #880 | Evo; the old `RunControls` overload of `add_run_rows` deleted |

Its own diff is one line: Evo's tick length among the real-time rates in `docs/launcher-overlays.md`.

Closes #728

## Verification

- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve in 61 Markdown files.
- Each step ran the verification block of its repository and passed CI and an agent review before its merge; see each pull request.
- After the last merge: no text left that names a lab's own pause key or the `RunControls` overload (`git grep` over the READMEs, `docs/` and `labs/`).

## Review notes

Step 1 started on the orchestrator's go (2026-12-11); the user answered the three questions the same evening (all option A), and steps 2 to 6 followed them.

- `merge_pr.py` refused #383 on a superseded, cancelled `record` run; one re-run of that job cleared it. Fixed on Kinetra main by SMB-M87/Kinetra#382.
- Steps 4 and 5 ran side by side; #877 needed `origin/main` merged after #878 (one documentation line).

For the next worker:

- Every lab now holds one `TimeControl` in the object that outlives reloads (i4sim's `BlueprintSession`, Evo's `Application`); the toolbar keeps a pointer to it for the session's life.
- A rule given in seconds stays on the base rate: `ticks_in(seconds, base_rate)`, never `time.rate(base)`.
- Step back (#477) plugs into `TimeControl` and the toolbar row.

Sessions: [manager](https://claude.ai/code/session_01PNJvEpacj1YCrrdbLYhfpc) · [orchestrator](https://claude.ai/code/session_01PNJvEntYg1ioAvdVD73sMD)

Effort: 59.3k tokens written (≈ 91 pages) · 27.9M read · $8.39 at 2026-12 prices, 23:58 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpacj1YCrrdbLYhfpc","role":"worker","written":59261,"read":27873666,"usd":8.39472026,"at":"2026-12-11T23:58:46Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
