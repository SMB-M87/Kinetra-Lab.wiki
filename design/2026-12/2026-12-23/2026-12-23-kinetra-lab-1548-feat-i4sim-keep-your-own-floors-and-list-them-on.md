# feat(i4sim): keep your own floors, and list them on the start screen

*Pull request [SMB-M87/Kinetra-Lab#1548](https://github.com/SMB-M87/Kinetra-Lab/pull/1548), merged 2026-12-23 from `feat/492-floor-files`.*

## Problem

A floor drawn in i4sim was gone when the player left the editor. This is step 3 of the plan in #1472: your own floors stay, and can be found, run, changed, renamed and deleted.

## Decisions

The user chose sketch 4-A: a floor saves itself, under an automatic name.

| Decision | Choice | Why |
| --- | --- | --- |
| When it saves | After each recorded edit, undo and redo, never per cell of a drag | One edit is one step for the player |
| `saved` | Shown only after the store read the floor back; otherwise `not saved` with the reason | The word must be true |
| Looking around | A new floor or a copy gets its file at the first change | Opening and leaving leaves no file |
| When it cannot save | The floor stays in the list, is tried again, and once more when i4sim closes; at most 100 floors, and none is deleted to make room | Only a floor that still finds no room at the end is lost, and the cards say so |
| Which floor is which | An unsaved floor gets a number of its own at its first failed save; no path finds a floor by its name | Two windows can both have a MY FLOOR 1 |
| Two windows | A floor that changed in another window goes on as a new floor | Neither window overwrites the other. Both versions are listed, and yours says `Not saved` when it is not |
| Names | `MY FLOOR n`; at most 30 characters, unique without regard to case for A to Z and À to Þ, all the capitals that the font has; a rename changes the name in the file, not the file | No path loses a floor |
| A broken or newer file | Listed with its reason, and kept | The player can still rescue it |
| A shipped floor | EDIT A COPY; the copy leaves a scenario out and says so | Its goals name movers that an edit can remove |
| Starting a shipped floor | Its card opens the panel, RUN starts it: one press more than before | The same panel for every floor |
| RENAME with a finger | Grey, with `needs a keyboard` | Measured in the published web build: a phone never opens its keyboard for the engine's text field |
| DELETE | Asks on the panel: KEEP IT in DELETE's place, DELETE IT above it | A second tap on the same spot keeps the floor. **Provisional:** the user has the screenshots, no answer yet |
| Cards | NEW FLOOR and your floors paint their own picture | A drawn floor has no still |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Saved, full, read-only, unreadable and newer files; names; two windows; delete | `floor_files_tests.cpp` with `MemoryStore`, a failing store and the page storage | Targeted |
| The start screen and the panel at 1280 × 720 and 390 × 844, with mouse, touch and keys | `floor_start_tests.cpp` | Full |
| The drawn cards and panel | `floor_editor_view_tests.cpp` (graphics) | Full |
| The launcher's i4sim page lists NEW FLOOR and your floors | `launcher/tests/menu_tests.cpp` | Full |
| Every new control has a card | `kinetra_i4sim_explain_tests` | Targeted |
| Existing floors behave the same | Golden and fingerprint tests, unchanged | Full |

## What and why

i4sim's start screen and its page in the launcher show NEW FLOOR, then your own floors with the last changed first, then the shipped ones. A card opens a panel: RUN, EDIT, RENAME and DELETE for a floor of your own; RUN and EDIT A COPY for a shipped one. The floors are files in `i4sim/floors/` of the data folder, or in the page's storage on the web.

`FloorFiles` saves, lists, renames and removes over a `Store`; `FloorDesk` is the open floor; `FloorPanel` draws the panel.

Part of #492

## Release video

- **Title card:** Your floors stay
- **Plain narration:** "Close the program, come back tomorrow, and your factory is still there." Film: change MY FLOOR 1, leave, open it again from its card.
- **Programmer narration:** "The screen says saved only after the file was read back, so a full disk never looks like a success."

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/i4sim-blueprint-editor`)

On b2965cda, the head after the review's fixes, with Kinetra 4c277a62, unless a row says otherwise.

| Check | Result |
| --- | --- |
| dev (`dev-fast`), i4sim, bench, launcher, menu and capture, without pressure | Passed, 936 tests |
| dev, pressure, run from its build folder | Passed, 21 cases (under `ctest` they fail on this machine only, on a relative `__FILE__`) |
| graphics, i4sim, launcher, the smoke runs, capture smoke, flash, motion and Reversi | Passed, 209 tests |
| `check_math.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `check_test_input.py`, logic_io, `make_cards --check`, clang-format | Passed |
| `tidy_changed.py --base 993ba66a`, the files that the review's fixes change | Passed |
| CI on 993ba66a, the head that was reviewed: linux with clang-tidy, web, both Windows builds | Green |
| CI on b2965cda | Light only, as for every step into this train: no builds and no web smoke run. See the checks below |
| The review's fixes: the new tests on the old code | Fail, except the one that guards another window's change |
| The editor with a 30-character name and 30 wide letters, at 390 and 1280 wide | Looked at: the save note is whole and at its own size |
| Each fix after the tester broken by hand once | At least one test fails each time |
| `kinetra_capture_release_*`, the Dotio and Evo suites | Not run here |
| A real phone | Not run |

## Review notes

- **Base:** `integration/i4sim-blueprint-editor`; step 2 (#1529) is merged into it.
- `Document::read` would move an unreadable file aside, so `FloorFiles` decodes from a copy in a `MemoryStore`.
- `kinetra_capture --stills` skips a card that paints its own picture.
- Two of the tester's tests in `floor_editor_tests.cpp` press RUN after choosing a shipped floor; what they check is unchanged.

- **After the tester:** its six findings are fixed, and its tests pass unchanged. Nine more tests cover the other ways in which an unsaved floor could get lost.
- "Changed in another window" is also said when the floor was deleted there. A renamed floor that changed elsewhere goes on as MY FLOOR n.
- **After the review**, points 1, 2 and 4 and the card text:
  - The save note in the editor keeps its size beside a long name; the name fits in the rest (c037d3dcf).
  - RENAME lists your floors again when another window changed or deleted the floor, so a second try works (3612bf32d).
  - A save or rename that landed while its check failed is known again: no second floor, and no other window blamed (e31565f8b).
  - The card of a scene's description names your own floors too (b2965cda).

### Follow-ups

- **Step 2d** in #1472 (Kinetra), before step 3 goes to `main`: a long name on a card ends with `...`, the panel is drawn inside the menu's own frame so that F9's note and GIF work, and the pixel drawing of `Canvas` moves to Kinetra (points 3, 5 and 6 of the review).
- Renaming on a phone: SMB-M87/Kinetra#841, an on-screen letter pad for `ui::text_field`; the phone's own keyboard on a web page is out of its scope.

### For the next worker

- A menu shown afresh takes one frame to learn where the pointer rests: a test advances one empty frame before it points at a card.
- Drawing the panel after `LaunchMenu::draw` in a second `begin()`/`end()` clears the menu; `Runtime::draw_over` keeps it.

Sessions: [manager, this step by its subagent](https://claude.ai/code/session_01PNJvEp3NGTCstn8VVv3f2q) · [tester](https://claude.ai/code/session_01PNJvEkhUcMobdHgdamCPY7) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEp3NGTCstn8VVv3f2q

---
_Generated by [Claude Code](https://claude.ai/code)_
