# fix(skatepark): every refused park file gives its reason, on a small screen too

*Pull request [SMB-M87/Kinetra-Lab#1694](https://github.com/SMB-M87/Kinetra-Lab/pull/1694), merged 2026-12-24 from `ext/1573-refused-file-reasons`.*

## Problem

A player who drops several park files while a question waits got only the names of the refused ones, not why. All four points of #1573 were reproduced first, in commit 2b8fb6e2 (tests only, code of the base): 5 of 5 cases failed.

| Point | What the unchanged code showed (small phone, 320 x 568) |
| --- | --- |
| Several refused files | `3 files could not be opened: broken.json, newer.json, good.json.`, no reason |
| Several dropped at once, a dialog that failed | `2 files could not be opened: several at once, broken.json.` and `2 files could not be opened: , broken.json.` |
| A long name, control characters | Three lines of `WWWW...`, no reason; `\n`, `\x1b`, `\x7f` and U+0085 stood in the text |
| The good park cannot be opened after all | Only `broken.json: This file is not a park, or it is damaged.`; "This park is no longer there." was gone at once |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the reasons are shown | The message that exists: same place, same three lines | No new screen, panel or control tonight |
| All refused files share one reason | The reason once, then the names: `This file is not a park, or it is damaged. (broken.json, wrong.json)` | Everything at a glance |
| The reasons differ | One after another, six seconds each and round again, marked `1 of 3: ` | Three different reasons do not fit in three lines of 320 pixels. Nothing to press, and who looks away sees it again |
| Many or long names for one reason | A turn holds the names that stay within 36 characters, or one longer name; the others get a further turn with the same reason | Found by the tester: of four long names only two were ever shown |
| A long reason beside a name | Shortened to 90 characters | Found by the tester: a long damage detail cut off the file's name. The longest fixed reason with advice, 82 characters, stays whole |
| A refused file, or a park opened from the list, with too many shapes | "This park has more shapes than a phone can draw, ..." instead of the park's own name first | Found by the tester: a long park name pushed out the reason and the file. The offer of an unsaved park keeps the name |
| Order in the message | Reason first, name behind it (it was name first) | What does not fit is cut at the end, so a long name loses its own tail and never the advice. Even 80 wide letters, `longest_shown_name`, fill three lines on their own |
| Names | Control characters become spaces, then `shortened` to `longest_shown_name` | The rule park names already follow; `without_controls` is now public in `park_file.h` |
| Too large and unreadable files | "This file is larger than 2 MB. (larger.json)", made with the functions of `labs/shared` | The shared text has the name inside, so two such files would never share a reason |
| Several dropped at once, a failed dialog | No name, only the reason | There is no file name to give |
| A chosen park that cannot be opened after all | Joins the refused files if there are any, else it is told as before | Neither message replaces the other |

Three existing tests pin the wording of these messages; only their expected texts changed (`Of files that wait, ...`, `A dropped file of exactly 2 MB ...` and `A terrain too large to draw is refused, ...`).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| One reason for all, named once, with every name; also gone and too large files | `Several refused files with one reason ...`, `Four files with long names ...` | session, desktop and small phone |
| Different reasons, each seen in turn, and again in the next round | `Files refused for different reasons ...` | session, desktop and small phone |
| Dropped at once, dialog failed | `Files dropped at once and a dialog that failed ...` | session, small phone |
| Long name, control characters | `The name of a refused file is shortened ...`, `A long reason leaves room ...`, `A park with a long name and too many shapes ...`, `A name of exactly the longest shown length ...` | session, small phone |
| The good park is removed by another window | `A park that cannot be opened after all ...` | session, small phone |

The tests read the words the screen draws, not only the message behind them.

## What and why

Closes #1573

Each refused park file now tells the player why it was refused, on a small screen too.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/262-skatepark`)

On dc07fbde, locally:

- The 13 cases for #1573: passed in dev and in Release.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_test_input.py`, `check_math.py`, clang-format 23.1.5: clean.
- `ctest --preset dev-fast -R '^kinetra_skatepark_(play|watch):|^kinetra_skatepark(_holes|_park_file|_riders)?:|^kinetra_skatepark_arguments:parts$|^kinetra_skatepark_control_'`: 701 of 701 passed. The tests labelled `soak` or `slow` did not run.
- `ctest --preset graphics -L graphics -R 'kinetra_skatepark_graphics|kinetra_smoke:skatepark'`: 49 of 49 passed.
- `tidy_changed.py --base origin/integration/262-skatepark`: clean.
- Web (Emscripten 7.0.3): `kinetra_skatepark_presentation` compiles without warnings.
- Windows (MinGW-w64 13): `kinetra_skatepark_presentation` and `kinetra_skatepark_play_tests` compile and link without warnings. The build command itself ends in an error after that, because CMake then runs the `.exe` to list its tests and there is no Wine here; no test ran on Windows.

On 08e5458c, before the tester's round: dev-fast 695 of 695, graphics 49 of 49, tidy clean. The tests labelled `soak` or `slow` did not run.

## Review notes

- Outside `labs/skatepark`: six names under Skatepark's heading in `tools/quick/over_budget.txt`, measured in Release: one reason 0.99 s, different reasons 0.55 s, dropped at once 0.54 s, long name 0.58 s, turns stop 0.40 s, four long names 0.40 s. The other seven take 0.19 to 0.33 s and are not listed.
- Two of the worker's seven cases merged into others that share their setup; what they checked is still checked, except one combination: a single unreadable file with a very long name.
- `names_in_a_turn` counts bytes, not drawn width: two names in wide capitals within 36 could still lose the second one behind the longest reason on a small phone. Not measured, left as it is.
- A file dropped while the reasons take turns starts a new message, as before; reasons that had no turn yet are then not shown again.
- `go_back`, `saved_before`, `drawable` and `build_mode.cpp` are untouched (#1611, #1610).

### For the next worker

Resume: the branch is complete and pushed; the tester's findings are fixed and the reviewer approved dc07fbde; what remains is the merge. A test that lets seconds pass sets `touch.step` to 0.5, which keeps thirty seconds at sixty frames.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGP5VSgE6cLAW1Bj8r) · [tester](https://claude.ai/code/session_01X7aQDEQvZCq7pxT5Qko6hk) · [reviewer](https://claude.ai/code/session_01X7aQDEZy2F4QYSTtuWYXwy) · [manager](https://claude.ai/code/session_01X7aQDGZAxrkgZ8K6hbBM6a) · [orchestrator](https://claude.ai/code/session_01X7aQDGWKJpN5LGYcuUrtDc)

Effort: 83.9k tokens written (≈ 129 pages) · 13.1M read · $12.60 at 2026-12 prices, 01:10 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGZAxrkgZ8K6hbBM6a","role":"manager","written":83858,"read":13096179,"usd":12.6,"model":"opus","at":"2026-12-24T01:10:40Z"} -->

https://claude.ai/code/session_01X7aQDGP5VSgE6cLAW1Bj8r

---
_Generated by [Claude Code](https://claude.ai/code)_
