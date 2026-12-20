# feat(i4sim): side by side on one seed (#495)

*Pull request [SMB-M87/Kinetra-Lab#1165](https://github.com/SMB-M87/Kinetra-Lab/pull/1165), merged 2026-12-20 from `feat/495-side-by-side`.*

## Problem

Comparing two settings of i4sim today means two runs one after the other, or numbers from `tools/bench`. #495 asks for the same blueprint and seed to run twice in one window, each half with its own setting, and the measurements of both between them. The user chose sketch **A, COMPARE from the run**, on 2026-12-20 ([sketches](https://github.com/SMB-M87/Kinetra-Lab/tree/sketch/495-split-view/sketches/495), form answer "A|B=A: COMPARE vanuit de run"). The user also asks that every control be as ergonomic as possible, with no loose buttons, so this plan says where each control sits.

What the probe on the sketch branch showed (`tools/capture/src/sketch_495.cpp`, throwaway):

- **Two runs in one process are exact.** `i4sim::Simulation` has no global mutable state. Two runs on one seed, ticked alternately in one process, give byte-identical `store()` snapshots to two separate runs (junction-crossing, 3840x2400, 8640x4800, 4000 ticks). Dotio has no singleton world left; Demo is not a user in this pull request.
- **Kinetra needs no change.** `Runtime::draw_into(rect, camera, draw)` already draws a world clipped into a rectangle with its own camera (the launcher preview and Dotio's end screen use it).
- **Frame time is not a problem.** Both simulations together cost at most 0.06 ms per tick pair on 8640x4800, about 0.2 ms per 60 Hz frame at 200 ups. Drawing at 1280x800 with software GL costs 1.7 ms for one view and 2.7 ms for the split.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the user starts it | A **COMPARE** cell in the top toolbar, right of REPORT: `SETTINGS \| ? \| DEBUG \| REPORT \| COMPARE`. Key **C**. | The toolbar already holds the run's commands, and REPORT sits there. Another cell in it is no loose button, and it fits an upright phone (the row ends at x ≈ 260 of 390). |
| What B changes | A chooser drops down from the COMPARE cell, anchored to the toolbar like a menu, with one radio row per setting: GUARANTEED AVOIDANCE, STEERING (improved ↔ reciprocal), JUNCTION TRAFFIC, CORRIDOR TRAFFIC, PREDICTIVE PASSING, MAKE WAY, SAFETY STOP. Each row shows the value B gets, which is the opposite of A's current one. A full-width **START** row ends the list. Keys: ↑/↓ choose, Enter starts, Esc or C closes. A tap outside closes it too. On a phone the panel is `min(320, width - 16)` wide, and its rows are at least 32 px high for a finger. At 1280 × 800 and at 1280 × 720 the panel is the same, x 195–515 and y 28–388. It covers the floor there, the right edge of the debug menu (x 195–224) and the left part of the mover inspector when those are open, and the disruption chip when it lies there. While the panel is open, keys and the pointer reach only the chooser: a tap on the chip breaks nothing, the floor takes no click, and Control does not open the settings. Esc, C or a tap outside closes it. | One changed setting is the comparison the issue and the video need ("with and without the guarantee"), and a single list is quicker to use than sketch B's two-column sheet. Changing several settings at once is left out for now. |
| Where B starts | **A and B both restart at tick 0** on the run's seed: A with the current settings, B with the one change. | Only from the same start are the numbers fair, and only then do "the same seed gives the same two runs as two separate runs" and the test hold. Forking B from A's current tick (`Simulation` can be copied) was rejected: their measurements would share a history. |
| How they stay together | **Lockstep on ticks.** A advances as today (`BlueprintSession::advance`), then B is ticked until it reaches A's tick count, inside the same timed ticks, so the frame budget (`frame_tick_limit`) counts both runs. B is drawn with A's interpolation, so on equal ticks both halves show the same picture between ticks too. A system switched in the debug menu reaches B too. Pause, single step, Q/E (ups) and the RUN button act on both, because there is one clock. | They can never drift, frame time and speed settings change nothing, and it is the same rule as the replay's. |
| Layout | Window on its side (web, phone held sideways): **A left, B right, the measurement column between them**, 150–190 px wide. Upright phone: **A on top, B below, a measurement band between them**. A small tag sits in each half's top-left corner (`A  GUARANTEED AVOIDANCE  OFF`) as a label, not a button. When the runs differ in a second setting, both tags name it too: STEERING from reciprocal with the guarantee also turns the guarantee off, because the guarantee needs RECIPROCAL. The chooser's card says so. | This is sketch A. The numbers sit literally between the two halves, as the issue asks. |
| Measurements | A and B come from `run_report` (#1140), refreshed twice a second and paired per row: COMPLETED, COLLISIONS, CONTACT TICKS, SAFETY STOPS, WAITING %. Each row has two bars in A's and B's colours and the better value in bright text. On an upright phone the band shows all five as cells of 110 px in two lines (`measure_cells`), A's and B's value side by side. | One source for screen and `summary.json`, as #494 settled. |
| Camera | **One camera per half, linked.** Each half fits its own floor. A drag or a pinch in either half moves both; F fits both. | Both halves show the same floor, so a linked camera keeps the same spot side by side; two free cameras would only confuse. |
| World clicks during a comparison | Selecting, blocking, freeing goals and inspecting are **off**; pan and zoom stay on. Leaving to the blueprint screen ends the comparison. The remote control (`--control-port`) runs only without a window (`ControlledRun`), so no comparison exists there. | A click that changes one run breaks the comparison, and applying it to both is a later feature (it fits #493's disruptions, which already arrive as recorded inputs). |
| How the user ends it | The COMPARE cell becomes **END** (lit) in the same place, with key C. Afterwards A goes on as the single run, from where it is, and B is dropped. While comparing, REPORT is hidden: the numbers are already on screen. Touch **R** (bottom right) restarts both from tick 0, and both wait for RUN as a single run does. | The control that starts it also ends it, in the same place, so nothing else is added. |
| Shared mechanism (`labs/shared`) | `kinetra_lab/side_by_side.h`, headless: `side_by_side(area)` returns the rectangles of A, B and the measurements (on its side or upright; the measurements never take more than a third). `lockstep(leader_ticks, ticks, step)` steps a follower up to the leader and stops if a step takes no tick. `PairedMeasure`, `better()` and `measure_text()` are there too. `kinetra_lab/side_by_side_view.h` draws the column or the band with `draw_paired_measures`. | The issue asks for one mechanism for i4sim, Demo and the Motion lab (#260). It is a Lab presentation convention with no engine topic in it; the clipping itself is Kinetra's `draw_into`. Lab's layer rule lets logic include only `input.h` and `debug.h` from `kinetra_lab`, so the lockstep is called from the presentation (`CompareView::advance`), and i4sim's logic offers `ComparedRun::follow` and `step`. |
| One way to build a run | `BlueprintSession::build(motion)` builds a run from the loaded blueprint, seed, rate, switched systems and scenario. `rebuild()` (a restart) uses it, and so does B. `generation()` counts the builds and `motion_revision()` counts motion edits from the debug menu. B rebuilds when the generation changes, even when the leader is already past B's tick, and B takes a motion edit with its one change on top. | B is then the leader with one change by construction, so the "same as two separate runs" test holds for scenario blueprints too. |
| i4sim's split | Headless: `i4sim/control/compare.h` and `src/control/compare.cpp` hold `CompareChoice`, `compared(MotionSettings, CompareChoice)` and `ComparedRun`, which owns B and its lockstep. Presentation: `src/presentation/compare_view.cpp` with `presentation/detail/compare_view.h` holds the chooser, the split and the measurements. | New files keep the overlap with #493 small (see below). The logic links only `Kinetra::Simulation`. |
| Linux and Windows | No platform code: nothing but the engine's input and drawing, and no files. Tests run on CI's Linux and Windows jobs. Before the push the web build is smoke-tested in the 390x844 and 844x390 phone sizes. | The user's standing note: Linux counts as much as Windows. |
| Files shared with #493, and order | #493 (live disruptions, other worker) will touch, like this plan, `src/presentation/session.cpp`, `src/presentation/hud.cpp`, `include/i4sim/controller.h` and `src/controller.cpp` (a new `FactoryAction` and its binding), and `src/cards.h`. **#493 goes first.** Before it merges I build only the new files (`labs/shared`, `compare.*`, `compare_view.*`, tests). The hooks in the shared files come after its merge, in one small commit. | The orchestrator's order. The shared edits are a few lines each (one toolbar cell, one action, one key, one card, one settings row), so the merge stays small. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The same seed gives the same two runs as two separate runs | `compare_tests.cpp`: A and B in lockstep for 4000 ticks on junction-crossing and 3840x2400; their `store()` snapshots equal those of two separate runs | unit |
| The lockstep never drifts | Uneven frame times, pause, a single step, Q/E and a restart all keep `A.ticks() == B.ticks()` | unit |
| B differs from A only in the chosen setting | For each `CompareChoice`, `compared()` changes exactly that field; GUARANTEED AVOIDANCE also sets the reciprocal profile it needs | unit |
| The layout tiles the window | `side_by_side_tests.cpp`: at 1280x800, 844x390 and 390x844 the three rectangles do not overlap and cover the area under the toolbar; upright stacks, sideways sits side by side | unit (`labs/shared`) |
| Start, choose, end by mouse, by key and by touch | `compare_view_tests.cpp` drives the session at 1280x800, 844x390 and 390x844: C opens and closes the chooser, Enter starts, a click on COMPARE and START, a tap on COMPARE, a row and START; END by C, by click and by tap; the run keeps running or paused as it was | graphics |
| R and RUN during a comparison | `explain_tests.cpp`: at the three sizes the touch R restarts both (PAUSED, still comparing), a tap on RUN starts both, every card points at something drawn and the HUD's text cards are gone | unit |
| Measurements come from `run_report` | The column's numbers equal `run_report(A)` and `run_report(B)` after N ticks | unit |
| Nothing loose, nothing covered | The toolbar cell and the chooser fall inside the window at each size, rows and START at least 32 px high; the upright band holds all five measures in whole-pixel cells at 360, 390 and 412 wide | graphics, unit |
| The web build on a phone | `tools/web/web_smoke.mjs` at 390x844 and 844x390 with touch: COMPARE, a row, START, END by taps; START and END inside the visible window | web smoke |

## What and why

Closes #495

- **Shared (`labs/shared`)**: `side_by_side.h` (layout, `measure_cells`, lockstep, paired measures) and `side_by_side_view.h` (the column or the band), with `side_by_side_tests.cpp`.
- **i4sim logic**: `BlueprintSession::build`, `generation()` and `motion_revision()`; `control/compare.*` with `ComparedRun`; `compare_tests.cpp`.
- **i4sim presentation**: `compare_view.*` (the COMPARE/END cell, the chooser, the split and its measures); the hooks after #493's merge (merged from `origin/main`, no rebase): `session.cpp` (the cell, C, the chooser before the world, world clicks off, the linked half camera, REPORT, the chip and the recovery panel hidden, the report not opening, explain frames only for what is drawn, `C  COMPARE` in the settings rows), `controller.h/.cpp` (`FactoryAction::compare` on C, `restart()`, `blueprint()`, `fit_later()`), `docs/cards.md` → `cards.h` (three cards). `hud.cpp` needed no change: the settings rows live in `session.cpp`.
- **After the tester and the review**: B copies the debug menu's system switches (the tester's test), `measure_text` gives one text per shown value, leaving ends a comparison, B is drawn with A's blend (a pixel test of both halves at 10 ups, which fails without the fix with 904 to 4520 differing pixels), the chip takes no tap under the chooser, B's ticks are inside the frame budget, and a tag names a second difference. The documentation follow-ups from #1182: `cards.md` says where the touch HUD's text sits, and the blueprint README lists a scenario's `disruptions` (`seconds`, `mover` or `producer`, `repair`).
- **Web smoke**: `tools/web/web_smoke.mjs` opens i4sim in a touch context at 390x844 and 844x390, taps COMPARE, a row and START, then END, and asserts that the START row and the END cell lie inside the visible window (`visualViewport` and the canvas), that the chooser appears and stays, that the split replaces it, that the cell shows END and that END closes the split.

**Where the build differs from sketch A's start picture:** the chooser hangs from the COMPARE cell in the top toolbar, not from a button at the bottom right, and it lists seven settings instead of four. Its title, rows and START row are the ones drawn. [Chooser on the web](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/sketch/495-split-view/sketches/495/built/chooser-web-1280x800.png) · [phone on its side](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/sketch/495-split-view/sketches/495/built/chooser-phone-side-844x390.png) · [phone upright](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/sketch/495-split-view/sketches/495/built/chooser-phone-upright-390x844.png) · [split on the web](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/sketch/495-split-view/sketches/495/built/split-web-1280x800.png) · [split, phone upright](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/sketch/495-split-view/sketches/495/built/split-phone-upright-390x844.png) · [split, phone on its side](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/sketch/495-split-view/sketches/495/built/split-phone-side-844x390.png) (stills of the built code on the sketch branch; the toolbar around them is drawn by the still program).

## Release video

- **Title card** Side by side on one seed
- **Plain narration** The same factory runs twice on the same seed: on the left without the guarantee, on the right with it. The numbers between the halves show what the guarantee changes.
- **Programmer narration** Blueprint 3840x2400, seed 42. COMPARE → GUARANTEED AVOIDANCE → START; both restart at tick 0 and advance in lockstep on ticks, and the column is `run_report` of each half, refreshed twice a second. Film 60 s, then END.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: rows of more than one area).

On head `60e23066` (the hooks, after merging `origin/main` at `6ced9c94`):
- `python3 tools/verify/verify_impact.py --run --graphics`: Full; every row passed. In `dev` 879 of 879 tests passed (`kinetra_lab`, `kinetra_i4sim*`, `kinetra_menu`, the explain tests of every lab, …) and in `graphics` 45 of 45 (`kinetra_i4sim_graphics`, `kinetra_smoke:i4sim`, the guide). `check_docs`, `check_copies` and `check_comments` passed. After the last fixes (the band's cells, explain frames while comparing) `kinetra_lab`, `kinetra_i4sim_explain` and the i4sim graphics tests passed again (49 and 42).
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new. `make_cards.py --check`: 117 cards match.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 10 runs clean. clang-format 23 `--dry-run --Werror` on the changed C++: clean.
- The web build (`cmake --preset web`, Emscripten 7.0.3) and `node tools/web/web_smoke.mjs build-web` in headless Chromium on Linux: every row passed, the new 14 compare rows at 390x844 and 844x390 included. With a wrong tap position the compare rows fail, so the check proves the taps land.

## Review notes

- **A control whose place may change:** the touch button R at the bottom right (restart), which the user named today as an example of a loose button. The comparison only keeps it working (it restarts both runs) and adds nothing to it.
- `measure_cells` drops the measures that do not fit: below 350 px wide the upright band shows four of the five (WAITING % is last). The test pins 360, 390 and 412.
- `tools/web/web_smoke.mjs` repeats the toolbar cell's x and the chooser's offsets from the C++ layout; a layout change fails the smoke's START or END row, and its message names the rectangle it tried.
- The review ran at effort medium, as the orchestrator's brief asked.
- An upright phone shows all five measures in two lines of cells; the column on a wide window shows them with bars.
- While comparing, REPORT is hidden and END stays where COMPARE was, so a REPORT-sized gap opens between DEBUG and END ([still](https://raw.githubusercontent.com/SMB-M87/Kinetra-Lab/sketch/495-split-view/sketches/495/built/split-web-1280x800.png)). Moving END left into that gap would leave the control's place unstable, so it stays where COMPARE was.

### For the next worker

- The sketches and the probe are on `sketch/495-split-view` (throwaway, not to merge).
- `Runtime::draw_into` cannot nest: draw both halves one after another, never one inside the other.
- In a 4-second run, SAFETY STOP changes nothing on the showcase floors, so its two runs are equal; the test compares the setting there, not the fingerprint.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpDP2K3Dh4UKNVMHmM) · [orchestrator](https://claude.ai/code/session_01PNJvEooFTC1HSPDcoht783)

Effort: 246.0k tokens written (≈ 379 pages) · 98.6M read · $33.45 at 2026-12 prices, 17:46 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpDP2K3Dh4UKNVMHmM","role":"worker","written":246046,"read":98644942,"usd":33.4494635,"model":"opus","at":"2026-12-20T17:46:43Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
