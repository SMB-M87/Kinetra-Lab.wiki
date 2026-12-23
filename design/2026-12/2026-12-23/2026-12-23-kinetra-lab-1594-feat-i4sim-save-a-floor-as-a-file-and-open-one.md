# feat(i4sim): save a floor as a file and open one

*Pull request [SMB-M87/Kinetra-Lab#1594](https://github.com/SMB-M87/Kinetra-Lab/pull/1594), merged 2026-12-23 from `feat/492-share-floor`.*

## Problem

A floor of your own stays on one computer. This is step 5 of the plan in #1472: a floor becomes a file that somebody else can open.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| **OPEN A FILE: look and place** | **Option A, provisionally:** a card right after NEW FLOOR, on i4sim's start screen and in the launcher. **The user has not chosen yet** from the [three options](https://claude.ai/artifact/Kwk8VppGBv8PCPvFuL6B3u), which [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1472) links under *Resume here, step 5*. **This does not go to `main` before that choice** | A choice of look is the user's |
| The file | A plain blueprint JSON, `i4sim-<name>.json`, in the Downloads folder or as a download | It also works in `labs/i4sim/blueprints/`; the user chose a file, not a link |
| SAVE AS FILE | A row between RENAME and DELETE on the panel of your own floor, also when the floor could not be saved | A full storage is when a file helps most |
| Opening | OPEN A FILE, or drop the file on the start screen. It becomes a new floor of your own and its panel opens | Nothing of yours is replaced: a taken name gets the next free number |
| A scenario in the file | Left out, and the panel says `without its scenario` | As with EDIT A COPY |
| Which floor the panel opens on | The floor's own identity (`same_floor`), not its place in the store | A floor that is not saved yet has no safe place to look it up by |
| A write that landed while its check failed | The floor opens and is saved once more when the list is made | It was refused with "Not saved" before, and then stood in the list |
| Limits on what a file may ask | At most 10,000 walls (`forbiddenZones`), as for movers and stations, and all walls together at most 10 times the floor's area. A group with room for at most 10,000 units in a row or column. An `id` of at most 100 characters. `cellSize` and `moverMaxExtent` at most 10,000 mm, and one side of a cell at most 10,000 times the other. A cell of a floor that is opened for editing or from a file is at least 1 mm on each side. A `name` over 100 characters is cut off, not refused | Each closes a hang, a crash or a cost that grew with the file. The shipped floors, the fixtures and every floor the editor can make stay within them: its walls stand one per cell, and it keeps the cell size. [blueprints/README.md](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/492-share-floor/labs/i4sim/blueprints/README.md#contents-and-use) lists them |
| A kept floor over a limit | Its card says `This floor is damaged:` and which limit. Cells under 1 mm keep the card and are refused at EDIT | No floor may become unreadable without its reason |
| Several refused files | One text of sentences: `a.json: ... damaged. b.json is larger than 8 MB.` | The error panel breaks lines at spaces only and draws `?` for a newline |
| Cancelling the launcher's dialog | Goes back to the launcher only when nothing was dropped or chosen on the start screen meanwhile | The refusal of a dropped file disappeared with the screen |
| A damaged file | Not JSON, cut off or another kind of file: `This file is not a floor, or it is damaged`. A floor with a wrong value: `This floor is damaged:` and which value | The parser's own text reaches no player. The card of a damaged floor in the data folder says the same |
| A refused file while a floor's panel is open | The panel closes and the message shows on the list. Choosing a floor closes the message; Esc closes the message first, and only the next one leaves | The panel used to stay open under the message, not drawn |
| Good and broken files dropped together | The good floors are kept and the last one is lit on the list; its panel does not open | The message must be seen |
| A floor whose file would be larger than 8 MB | Not written, not by SAVE AS FILE either: `Not saved: a floor's file is at most 8 MB` | OPEN A FILE could not read it back |
| A file dropped on the editor or a run | Opens nothing. A file chosen in a dialog that was still open waits for the start screen | The list may not be made while an editor is open |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Saved and opened again is the same floor, for the starting floor, an edited one and every shipped one | `floor_share_tests.cpp` | Targeted |
| 52 damaged or foreign files, each limit among them: empty, text, a picture, HTML, CSV, another application's JSON, nested a million deep, impossible sizes and values, unknown and doubled units, too large, from a newer version; and a floor's file cut off at every byte | `floor_share_tests.cpp`: exact words, nothing kept | Targeted |
| Free names, a full list, full, read-only, unlisted and unchecked storage; a dropped floor beside an unsaved one of the same name | `floor_share_tests.cpp` with a failing store | Targeted |
| SAVE AS FILE, OPEN A FILE and a drop, with mouse and touch at 1280 × 720 and 390 × 844; cancel, also from the launcher | `floor_share_tests.cpp`, `launcher/tests/menu_tests.cpp` | Full |
| The largest floor and file, a long list of another program, deep nesting in a file and in the data folder | `floor_share_tests.cpp` | Targeted |
| A refusal with a panel open, before the next floor, with Esc, and beside a good file | `floor_share_tests.cpp` | Full |
| The rows and messages of the panel are drawn | `floor_editor_view_tests.cpp` (graphics) | Full |
| Groups that never end, narrow and tall or far away; a floor at every limit opens; names are cut | `floor_share_tests.cpp` | Targeted |
| A refused drop, a closed floor or a closed card while the launcher's dialog is open | `floor_share_tests.cpp` | Full |
| RENAME says it needs a keyboard at once on a floor opened with a finger | `floor_editor_view_tests.cpp` (graphics) | Full |
| The loader with broken text | Blueprint fuzz target, with a seed of narrow groups | Targeted |
| The first scene in the web check | It is the third card now; `floor_editor_tests.cpp` taps the same places as `web_smoke.mjs` | Full |

## What and why

`FloorFiles::take_in` reads a file's text into a new floor of your own, `hand_out_floor` writes one, and `FilePicker` and `hand_out` of `labs/shared` do the dialog and the download. The loader says in its own words when a floor's size and cells cannot be right, instead of passing on the engine's text.

Part of #492

## Release video

- **Title card:** Share your floor
- **Plain narration:** "Built a floor you like? Save it as a file and send it to a friend. They drop it on the start screen, and it runs." Film: MY FLOOR 1, SAVE AS FILE, then in an empty i4sim drop the file on the start screen and press RUN, seed 42. Film it after the user's choice for OPEN A FILE.
- **Programmer narration:** "The file is the same JSON that the shipped floors use, and a test saves and opens every one of them again without a difference."

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/i4sim-blueprint-editor`)

On 11c4ef34, on Linux, with Kinetra c6b0399e and the train at d5df6027:

| Check | Result |
| --- | --- |
| `ctest --preset dev` with the selection of `verify_impact.py`: i4sim, bench, the launcher and its menu, the soak and slow tests too | 1059 of 1080 passed. The other 21 are the whole pressure suite, which fails under `ctest` on this machine on a relative `__FILE__`; see the next row |
| `./kinetra_i4sim_pressure_tests` from inside `build-dev` | Passed, 21 cases |
| `ctest --preset graphics`: i4sim, the launcher and every application's smoke, software OpenGL | Passed, 207 tests |
| `ctest --preset fuzz`, `kinetra_i4sim_blueprint_fuzz:smoke`, with the new seed | Passed |
| The same fuzz target for 5 minutes, with seeds of narrow and far groups, stretched cells and overlapping walls | 292,793 runs, no crash, no hang. It covers the loader and `open_floor`, not `FloorFiles::take_in` |
| `tidy_changed.py` | Passed, 23 runs clean |
| clang-format, `check_math.py` (against the train and `main`), `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `check_test_input.py`, `make_cards.py --check` | Passed |
| The tests of the review's points against the sources of dfa178a0 | Each failed there first; the groups ran until the time limit |
| Capture, Dotio's agent, control and record | Not run on this head; passed on 88eed46f |
| The start screen and a refused file at 1280 × 720 and 390 × 844 | Looked at in screenshots on 88eed46f, not again |
| Windows, the web build and `web_smoke.mjs`, the sanitizers beyond the fuzz target | Not run here |
| A real browser with a real file dialog, a real desktop dialog, a phone | Not run |

## Review notes

- **Base:** the train `integration/i4sim-blueprint-editor`, with #1612 in it. Two of #1612's tests were adapted to this step: `open_floor` takes the floor's file, and there is one card more.
- **After the tester:** its [five points](https://github.com/SMB-M87/Kinetra-Lab/pull/1594#issuecomment-7988165262) are fixed in 55f11525, 55322370 and f4bcfd36. A crash on a deeply nested floor in the data folder is fixed too.
- **After the reviewer:** the [seven points](https://github.com/SMB-M87/Kinetra-Lab/pull/1594#pullrequestreview-6479135954) and the five nits are fixed; the answers stand in the threads. The walk through every field of the loader found three more, fixed too: cells thousands of times longer than wide froze EDIT and RUN, a `moverMaxExtent` without a limit made a moving mover throw, and very small cells were refused with a wrong reason (`the file cannot be written`).
- **Left as it is:** a floor full of stations that no mover can reach takes seconds at EDIT and longer than a minute and a half at RUN (4,000 movers and 2,700 stations, release build). The editor can make such a floor, so no limit of the file can refuse it.
- **Provisional:** the look and place of OPEN A FILE, see *Decisions*.
- `cards()` and `list()` save the floors that wait, so nothing may call them while an editor is open. The new calls are in `open_files`, which only the start screen reaches.
- The reason behind `This floor is damaged:` is the loader's own, such as `Unknown unit model: Kukla`, at most 100 characters: `BlueprintError::reason` holds it, and everything the loader did not say itself becomes one plain sentence. `load_blueprint`, for the command line, still gives the parser's text with its line.

### For the next worker

- The start screen shows four cards on a page, and there are two before your floors now: with one floor of your own, only one shipped scene is on the first page. In a test, `MenuLayout(viewport, cards).previous_page` turns back.
- If the user chooses option B or C, the places to change are `own_cards`, `BlueprintScreen::choose`, `FactoryFloors` in `launcher/src/applications.cpp`, and the tap in `web_smoke.mjs` with its test.
- A message and a floor's panel never show together: use `refuse_file` in session.cpp for a refusal on the start screen, not `report_error` alone.
- Never give `nlohmann::json::parse` a callback for a file from outside: its time grows with the square of a list. Parse first, then `empty_below` (floor_files.cpp) before any `dump()`, which is recursive.
- The fuzz preset needs the package `libclang-rt-18-dev`; without it CMake fails to configure.

Sessions: [manager 2, the first version by its subagent](https://claude.ai/code/session_01PNJvEp3NGTCstn8VVv3f2q) · [manager 4, this step by its subagent](https://claude.ai/code/session_01PNJvEmTdh2VaYTovN2cK6x) · [manager 5, the fixes after the tester](https://claude.ai/code/session_01PNJvEkcQX2bL5bVd9xrzAB) · [tester](https://claude.ai/code/session_01PNJvEmEjYqdshN43PbsW9C) · [reviewer](https://claude.ai/code/session_01PNJvEponUorSHwAfJxDEET) · [orchestrator](https://claude.ai/code/session_01PNJvEpHhUriLDKda2Hv4ke)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
