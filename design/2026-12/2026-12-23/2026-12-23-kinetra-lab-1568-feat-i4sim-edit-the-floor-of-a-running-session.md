# feat(i4sim): edit the floor of a running session

*Pull request [SMB-M87/Kinetra-Lab#1568](https://github.com/SMB-M87/Kinetra-Lab/pull/1568), merged 2026-12-23 from `feat/492-edit-running`.*

## Problem

A player who saw something wrong in a running floor had to leave the run, find the floor in the list and open it there. This is step 4 of the plan in #1472: EDIT stands in the run itself.

## Decisions

The user chose sketch 2-A: EDIT stops the run and opens the same editor over the same floor.

| Decision | Choice | Why |
| --- | --- | --- |
| What EDIT does | Stops the run; RUN starts the floor again at 0:00 | A changed floor is another floor. The run's result is not kept, and nothing on the screen suggests that it is |
| A run started from the editor | EDIT goes back to that editor, with its history and selection | Change, run, look, change again |
| A run of a floor of your own | EDIT opens that floor and saves in it, also when it could not be saved yet | The run remembers its floor; it does not look for a floor with that name |
| A run of a shipped floor | EDIT opens a copy, which gets its file at the first change and says when a scenario is left out | The same as EDIT A COPY; looking around leaves no file |
| The floor changed or was deleted in another window during the run | EDIT opens the floor that ran. After a change elsewhere, your next edit goes on as a new floor; after a delete, it is saved again | Neither window overwrites the other |
| The line `The run stopped at 0:42.` | Stands beside the floor's name until the next RUN, also after SETTINGS, EDITOR; not for a run that was still at tick 0 | It says why the movers are back at their start |
| RUN | Reads RUN FROM 0:00 after a stopped run, and RUN ANYWAY while there are problems | The warning goes first |
| Where EDIT stands | Last in the top bar, after COMPARE; hidden while two runs are compared, under the end report and under the settings | It fits a phone: 351 of 390 pixels with GIF. In a window where the row does not fit, REPORT and COMPARE become as narrow as their words, so EDIT is whole from 320 wide, with and without GIF |
| How large EDIT is | At least 44 pixels wide, and a finger may land up to 44 pixels high around it, as with SETTINGS. A panel or a chip that lies there goes first. The room is taken only while EDIT is shown | One slip on the panel of a mover would stop the run |
| A mover's panel in a narrow window | Starts below the toolbar where it would lie under one of its buttons; in a wider window it stays at the top. Its title bar goes before a chip under it | EDIT, LOCKED and X are whole and apart, so none of them does another's work |
| No key for EDIT | Only the button | Every letter that fits is taken, and one slip would throw a run away |
| A finger from the screen before | Does nothing in the editor, its run or the list, until it lifts | It pressed whatever button came to lie under it: DELETE took a station away and that was saved |
| A floor of more than 10,000 cells, shipped or your own | EDIT in a run: the run goes on, and a message says why for a while. EDIT on the start screen: the same message, and nothing opens. The file stays as it is | `FloorDesk::open_own` checks it, as `open_copy` did |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| EDIT from the editor's run, a floor of your own and a shipped floor, with mouse and touch at 1280 × 720 and 390 × 844 | `floor_running_tests.cpp` | Full |
| RUN after EDIT is the same run as a fresh start, tick by tick | `floor_running_tests.cpp` | Targeted |
| An unsaved floor, two unsaved floors, your version beside another window's, a floor deleted elsewhere, two windows, closing i4sim | `floor_running_tests.cpp` with a failing store | Targeted |
| A second finger that lands while another presses EDIT, RUN or BLUEPRINTS | `floor_running_tests.cpp` | Full |
| The line about the stopped run and the room it takes | `floor_editor_tests.cpp`, `floor_editor_view_tests.cpp` (graphics) | Full |
| EDIT at 320 × 568 with and without GIF, below EDIT with a finger and a mouse, on a panel that lies there | `floor_running_tests.cpp`, `floor_editor_view_tests.cpp` (graphics) | Full |
| Every control of the mover's panel, COMPARE's chooser and the toolbar, the headings of the debug menu, and a station's chip, pressed on its centre at 320, 360, 375 and 390 wide, with and without GIF, by mouse and by finger | `floor_running_tests.cpp` | Full |
| The mover's panel fits every window from 320 × 240 | `floor_running_tests.cpp` | Full |
| A finger just below EDIT's place while two runs are compared and with the settings open | `floor_running_tests.cpp` | Full |
| A floor of your own that is too large, in a run, on the start screen and at the desk | `floor_running_tests.cpp` | Full |
| Every new control has a card | `kinetra_i4sim_explain_tests` | Targeted |
| Existing floors behave the same | Golden and fingerprint tests, unchanged | Full |

## What and why

The top bar of a run has EDIT after COMPARE. It closes the run and opens the editor of step 2, with the files of step 3. The editor shows when the run stopped, and RUN reads RUN FROM 0:00.

`stop_for_editor` in `session.cpp` is the one place that closes a run for the editor. `FloorEditor::run_stopped` holds the time of the stopped run, and the line and RUN's text follow from it. `FloorDesk::open_copy` also takes a blueprint from memory. `layout_below_toolbar` in `hud.cpp` places the mover's panel, for the press, the drawing and the cards alike.

Part of #492

## Release video

- **Title card:** Edit the running floor
- **Plain narration:** "See a queue? Press EDIT, move the station, and run it again." Film: run MY FLOOR 1, press EDIT at a queue, move a station, press RUN FROM 0:00.
- **Programmer narration:** "RUN after EDIT is the same as a fresh start: a test compares the two runs tick by tick."

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base feat/492-floor-files`)

On e29935564 with Kinetra 4c277a62, step 3 (b2965cda) merged in.

| Check | Result |
| --- | --- |
| dev, i4sim, bench, `kinetra_menu` and `kinetra_verify_impact`, with the soak and slow tests, without the pressure suite | Passed, 919 tests |
| Pressure, dev, run from its build folder | Passed, 21 cases (not run under `ctest`: there they fail on this machine, on a relative `__FILE__`) |
| graphics, `kinetra_i4sim_graphics`, `kinetra_smoke:i4sim` and the GIF tests of `kinetra_graphics` | Passed, 125 tests |
| `check_math.py` (against step 3 and `main`), `check_comments.py`, `check_docs.py`, `check_copies.py`, `check_test_input.py`, `check_logic_io.py`, `make_cards.py --check`, clang-format, `tidy_changed.py` | Passed |
| The mover's panel back at the top, the finger's room without `edit_shown()`, and the rules for a chip and for the debug menu, broken by hand once each | One or two tests fail each time |
| The size check, the narrow toolbar and the finger's room around EDIT, broken by hand once each | One to four tests failed each time, on c0578ac7 |
| A run with a mover selected at 390 × 844 and 320 × 568, with and without GIF, and at 320 × 240 | Looked at in screenshots: every button of the toolbar and of the panel is whole and apart |
| `kinetra_capture_release_*`, the graphics tests of the other labs and the launcher's menu, the web build, Windows | Not run here |
| A real phone | Not run |

## Review notes

- **Base:** step 3's branch (#1548) until that merges, then `integration/i4sim-blueprint-editor`.
- `cards()` and `list()` save the floors that wait, so nothing may call them while an editor is open. The session calls them only on the start screen and after the editor is closed.
- The rule for earlier fingers counts touches (`touches_before_place_`) and holds for every way between the editor, its run and the list. A run started from the list does not use it.
- EDIT works while the chooser of COMPARE is open and closes it. Explain mode only reads its card.
- A chip can still lie under the body of a mover's panel, where it is hidden but takes a press, as before this change. Only the title bar goes first: on a phone the chip is the one way to break a mover, and a test in `presentation_tests.cpp` presses it there. Placing the chip beside the panel is work for a follow-up.
- `layout_below_toolbar` moves the area that Kinetra's `inspector_layout` gives. A top margin in `inspector_layout` itself would be the better place, but that needs a Kinetra pull request first.
- The accent is the theme's amber, not the sketch's blue, and `saved` has no check mark because the font has none, as in step 2.

### Follow-ups

- Done in 419e2e56: in a run started from the list, EXIT's card said that the same blueprint and seed give the run again, which is not true for a floor of your own that could not be saved. It now shows the editor's EXIT card. On that commit: dev `^kinetra_i4sim_(explain|feedback):` 142 tests, graphics i4sim 117 tests, tidy and the static checks pass.

### For the next worker

- `FloorEditorLayout(viewport, gif)` is the layout without the line about the stopped run; use `editor.layout(viewport, gif)` where that line can show.
- A station's tool in the editor has the same card id as the station on the floor: `count_shown` is 2 while the station stands there.
- In a test, a wall in the middle of the starting floor is refused, because movers stand there: draw one row higher.

Sessions: [tester](https://claude.ai/code/session_01PNJvEpHR7eUEDPgh7MeeZ2) · [manager, this step by its subagent](https://claude.ai/code/session_01PNJvEp3NGTCstn8VVv3f2q) · [manager 3, from here on](https://claude.ai/code/session_01PNJvEnJ5jzMGd6ryT461uY) · [manager 4, this fix round by its subagent](https://claude.ai/code/session_01PNJvEmTdh2VaYTovN2cK6x) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEmTdh2VaYTovN2cK6x


---
_Generated by [Claude Code](https://claude.ai/code)_
