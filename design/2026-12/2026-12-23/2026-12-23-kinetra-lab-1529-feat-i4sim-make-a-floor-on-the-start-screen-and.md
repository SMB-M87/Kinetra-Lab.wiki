# feat(i4sim): make a floor on the start screen and run it

*Pull request [SMB-M87/Kinetra-Lab#1529](https://github.com/SMB-M87/Kinetra-Lab/pull/1529), merged 2026-12-23 from `feat/492-floor-editor`.*

## Problem

i4sim runs factory floors, but a player could only choose a shipped one. Step 1 made a floor that can be changed in code; nothing on the screen used it. This is step 2 of the plan in #1472, the first one a player can try.

## Decisions

The user chose the sketches 1-A (the pieces in a list beside the floor) and 3-A (mark a problem at once, RUN stays allowed).

| Decision | Choice | Why |
| --- | --- | --- |
| Leaving a run | Comes back to the editor with the same floor, history and selection | Trying a floor is part of making it |
| Leaving the editor | Loses the floor, and the screen says `not kept: gone when you leave` | Saving is step 3 |
| A refused edit | One short line with the reason, for every `EditRefusal` | The player sees why nothing happened |
| Undo | A drag or a wall stroke is one step, recorded on release; redo is checked before undo | Ctrl+Shift+Z also starts an action bound to Ctrl+Z |
| Problems | Looked for only when an edit is recorded, undone or redone | The search takes up to 118 ms on the largest floors |
| No promise | No text says that a floor without problems works | A floor without a reported problem can still lock up (#1479, *Known limits*) |
| Moving the view | One finger or the mouse edits, two fingers zoom and pan; also the wheel, a right drag and F | The sketch shows no zoom, and a phone needs it |
| The state of the editor | `FloorDraft`, a class without drawing | Tests drive it without a window |
| On a phone | The card of a selected piece hides the problem list; the line under the tools still counts the problems | There is room for one of the two |
| Toolbar | GIF and no DEBUG; EDIT is a lit label until step 4 | Nothing runs in the editor |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each edit, its refusal, undo and redo, drags included | `floor_draft_tests.cpp` | Targeted |
| The editor at 1280 × 720 and 390 × 844, with mouse and touch; nothing overlaps or is cut off | `floor_editor_tests.cpp`, `floor_editor_view_tests.cpp` | Full |
| The new floor finishes orders | Headless run with a fixed seed | Full |
| Every new control has a card | `kinetra_i4sim_explain_tests` | Targeted |
| Existing floors behave the same | Golden and fingerprint tests, unchanged | Full |

## What and why

A NEW FLOOR card on i4sim's start screen opens an editor on a small floor that already runs. The player places stations, movers and walls, moves, turns, copies and deletes them, changes the size of the floor, undoes and redoes, sees problems marked on the floor, and presses RUN.

`FactoryController::run` starts a floor from memory; before, only a file could be loaded.

Part of #492

## Release video

- **Title card:** Draw your own factory
- **Plain narration:** "Press NEW FLOOR, drag in a few machines and walls, and press RUN: the factory you just drew starts to work." Film: place a second Kuka, draw a wall that closes its stop so the red mark appears, undo it, press RUN.
- **Programmer narration:** "Every edit gives a new floor or the reason why not, so undo is a list of values and the editor can be tested without a window."

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base integration/i4sim-blueprint-editor`)

The tests ran on bb7b0c98 with Kinetra 4c277a62, unless a row says otherwise. The head after it only shortens one card; there the editor's 56 tests ran again.

| Check | Result |
| --- | --- |
| dev, i4sim, launcher and menu, without pressure | Passed, 784 tests, the tester's 20 included |
| dev, bench, capture and menu, without the mutation gates and `kinetra_capture_release_*` | Passed on 7d2401fc, 229 tests |
| dev, both `kinetra_bench_guarantee_mutation` gates | Passed on 230d9cb4 |
| graphics, i4sim, launcher, capture smoke, flash, motion and Reversi, without pressure | Passed, 865 tests |
| dev, pressure, run from its build folder | Passed, 21 cases. Under `ctest` they fail on this machine only, on a relative `__FILE__` from `CCACHE_BASEDIR` |
| The blueprint fuzz target's smoke run | Passed on 7d2401fc |
| The web smoke (`tools/web/web_smoke.mjs`), with its new tap on the second card | Green in the CI of #1548 at 9b17e93d, which holds this step at 03d76b4d. A train step has no web job of its own |
| `tidy_changed.py`, clang-format (`cards.h` included), `check_math.py`, `check_comments.py`, `check_docs.py`, logic_io, `make_cards --check`, `check_test_input.py` | Passed |
| `kinetra_capture_release_*` | Passed on 87ad6b06; not run again |
| Windows, the web build, the Dotio, Evo and shared suites | Not run here; the train's full CI covers them |
| A real phone | Not run |

## Review notes

- Three existing tests now choose a blueprint card, because NEW FLOOR is the first card: two in `presentation_tests.cpp` and `first_blueprint` in the launcher's `runtime_tests.cpp`.
- Until step 3, the launcher's own i4sim page has no NEW FLOOR.
- **Demo's mutation gate has new seeds** (`labs/demo/experiments/guarantee-mutation-smoke.json`). The train's full CI was red on it, with Kinetra 3228e312. The fault `drop-hard-constraint` makes agents touch in about 1 of 20 Bottleneck seeds, on the previous engine (only seed 14 of 1 to 20) and on the new one (5 and 36 of 1 to 40). The gate had two chosen seeds that show it, 24 and 27; the new engine moves those runs, so it now uses 5 and 36. The limit and both faults are unchanged.
- **After the tester:** SETTINGS, its panel and `?` click in the editor too, and a problem that stops a station is listed before the missing stations, as in sketch 3-A. On a phone the list still ends at three with `and N more`; every problem keeps its mark on the floor.
- **After the review:** all points are fixed. A stroke of wall takes its cells from Kinetra (SMB-M87/Kinetra#866), so it skips none; the train records that Kinetra `main`.
- The settings of the editor still list DEBUG CONTROLS, which do nothing there.
- `resize_floor` takes a floor's length from Kinetra's `grid_length`, in place of its own rounding.
- The accent is the theme's amber, where the sketches show blue.

### For the next worker

- Clang refuses `optional<Nested>` for a nested struct with default member values, which GCC accepts.
- Never build targets by a pattern on `kinetra_evo_*`: some of them train for a long time and overwrite committed files.

Sessions: [manager, this step by its subagent](https://claude.ai/code/session_01PNJvEp3NGTCstn8VVv3f2q) · [tester](https://claude.ai/code/session_01PNJvEkLSpXC8YzN2i8JA7v) · [reviewer](https://claude.ai/code/session_01PNJvEngKxNugEfHNjb9cEH) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
