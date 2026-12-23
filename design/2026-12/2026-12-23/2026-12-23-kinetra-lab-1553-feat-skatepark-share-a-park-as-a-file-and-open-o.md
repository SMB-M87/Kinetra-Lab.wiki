# feat(skatepark): share a park as a file, and open one from somebody else (L11a)

*Pull request [SMB-M87/Kinetra-Lab#1553](https://github.com/SMB-M87/Kinetra-Lab/pull/1553), merged 2026-12-23 from `ext/262-share`.*

## Problem

A park you built stays on your own machine. The game keeps it since #1516, but you cannot give it to somebody else, and you cannot open one that somebody gave you. This is the first half (L11a) of step L11 "Sharing parks, and riders in your park" of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1295). The second half, the other riders and WATCH in a park you built, follows in its own pull request once #1436 and #1534 are in.

## Decisions

The user judges the look afterwards, so every choice of look and operation is listed here.

| Decision | Choice | Why |
| --- | --- | --- |
| Where | Two buttons in the parks list: SHARE at the chosen park, OPEN FILE in the row with BACK | The list is where your parks are |
| What SHARE does | Saves the park as a file, `skatepark-<name>.json`, in the downloads; its card says so | The same way in a browser and on a desktop. The share menu of a phone is #1549 |
| When SHARE is off | For the standard park (COPY it first) and while the park you are in has changes that are not saved. The screen says why | You would send something else than what you see |
| What OPEN FILE does | The park is kept in your list first, and then opened. With unsaved changes the question from #1516 comes first; BACK there leaves the new park in the list | Nothing you were given gets lost |
| A name you already have | The new park gets a number behind it; nothing of yours is replaced. The very same file again is not kept twice, also when it got a number the first time | |
| A file that cannot be opened | Broken, from a newer version, over 2 MB, more than 200 parts or 124,000 triangles, or a terrain too large for one mesh: refused with the reason, and nothing is kept | A park from outside obeys the limits of the builder |
| The same file again, while you changed that park | The question says under which name SAVE FIRST keeps your changes ("Given 2"); then the file opens as it came | Both the changes and the park you were given stay |
| Dropping a file on the window | The same as OPEN FILE, also while you ride or build. More than one at a time is refused. Files dropped one after another while a question waits each get their turn: the good ones first, then the refused ones: the reason of one, or the names of more (#1573). In a browser a drop does nothing yet: #1564 | |
| Strange characters in a name from outside | Control characters become spaces, in the reason of a refusal too; spaces around the name go, an empty name gets the first free "Park 1" | The name is drawn on the screen and becomes a file name |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A park handed out and opened by a second player has the same parts and start, and the same bytes on disk | `parks_sharing_tests.cpp` | Targeted |
| SHARE and OPEN FILE by keyboard, controller, mouse and finger; dropping a file | `parks_sharing_tests.cpp` (`long`) | Targeted |
| Broken, newer, too large, too many parts or triangles, a terrain too large to draw: refused with a reason, nothing kept | `parks_sharing_tests.cpp`, `park_file_tests.cpp` | Targeted |
| A name you have, the same park twice, an empty or strange name | `park_shelf_tests.cpp`, `park_file_tests.cpp` | Targeted |
| A park file kept in the repository opens | `records/given-line.park.json` | Targeted |
| The same file twice, also over changes that are not saved; files dropped while a question waits | `parks_sharing_tests.cpp`, `park_shelf_tests.cpp` | Targeted |
| The buttons are on the screen, apart from each other, with a card | `parks_screen_tests.cpp` (`long`), on four screen sizes | Targeted |

## What and why

Part of #262

A player hands a park they built to somebody else as a file, and opens a park file they were given.

**Try it:** `cmake --build --preset dev --target kinetra && ./build-dev/kinetra --variant skatepark`, then press B and P, choose your park and press SHARE. The file is in your downloads. Press OPEN FILE and choose it, or drop it on the window.

Three things to look at:

1. SHARE saves a file. On a phone people expect the phone's share menu behind that name: is the name right until #1549?
2. A file you open is kept in your list first and then opened. Is that what you expect when you only want to look?
3. SHARE is off, with the reason, for the standard park and while your changes are not saved. Is that clear enough?

Pictures on a desktop and on a phone: [Skatepark share a park](https://claude.ai/artifact/GV9EXqvGnwrbTBHPXMtaJA).

## Release video

- **Title card** Skatepark: give your park to a friend
- **Plain narration** Build a line, save it, press SHARE, and drop the file on a second window: the same park, ready to ride. There is no random seed.
- **Programmer narration** The file holds only parts and a start, about 12 kB for the standard park. The solids and the meshes are built again on the other side, after the same checks as in the builder.

## Verification

Risk level: Full (`verify_impact.py`, rows of more than one area)

- Run here on the head, `ead0f94d`, with the train `f88f20ee` merged in, on engine `06ac6e58`: all 622 selected `dev` tests pass, the long and slow ones and the tester's included, and all 40 selected `graphics` tests: 35 of Skatepark and 5 of the GIF button. The commands are the ones `verify_impact.py --base f88f20ee` names.
- **The tester's findings** on `113a3a6d`, all repaired in this push: the same file was kept twice when it could not keep its own name; SAVE FIRST wrote the changes over the park from the file; of files dropped while a question waits only the last was kept. The two smaller points about control characters are repaired too.
- **The reviewer's findings** on `f90d4eeb`, both repaired in `28af5241`, which the reviewer approved: a valid file with a very large terrain ended the program, and now it is refused, from a file and from the list; the reason of a refused file was gone after one frame when another file waited. Both have a test that fails without the fix.
- On the same head: clang-format, `tidy_changed.py`, a Windows syntax check with MinGW and all warnings as errors of all 63 files of Skatepark and `labs/shared` (no graphics test file changed), `make_cards.py --check`, `check_math.py`, `check_logic_io.py`, `check_copies.py`, `check_comments.py` and `check_docs.py` (without the wiki's pages): clean.
- **On the web,** on the same head: the `web` preset compiles with Emscripten 7.0.3. In Chromium, with the mouse at 1000 × 640 and by finger at 390 × 844: SHARE downloads a file with the same bytes as the kept park; a second, fresh browser refuses a broken file and one of 3 MB and keeps nothing; it opens the shared file and has the same bytes. The page gave no errors.
- Not tried: a real phone, a real controller, and the system's own file dialog on a desktop. The tests feed their answers to the session.

## Review notes

- **The train** at `f88f20ee` is in this branch. The join with its GIF button is in `session.cpp` and in the player of the parks tests.

- **No change** to `labs/shared`, `riders.*`, `lines.*`, `pilot.*` or `watch_*`. The file dialog, the downloads and dropped files come from `labs/shared` as Dotio uses them.
- `session.cpp` got three small changes: the page's files go to the parks screen, a file that arrives opens the list, and the file dialog is asked for before the frame begins, as in Dotio.
- `Spot` in `park.h` got a defaulted `==`, to see that a park from outside is one you already have.
- `tests/parks_player.h` holds the player of `parks_screen_tests.cpp`, moved without a change of behaviour, so that both test files use it.
- **#1507** changes `parks_screen.cpp` and `session.cpp` too. Agreed with its worker: whoever lands second joins the two, and a dropped file waits until the question about the unsaved park is answered.
- **Left for later**, found by the reviewer: a file dropped on the page in a browser (#1564), OPEN FILE with a controller in a browser (#1565), and a lab that takes the answer to another lab's file dialog (#1566). The share menu of a phone is #1549.
- A file made to be slow (many parts on top of each other) costs at most about half a second before it is refused, measured here in a native build.

### For the next worker

- A line of a card longer than 85 characters passes `clang-format` or `make_cards.py --check`, never both: keep it shorter.
- `parks_player.h` and WATCH's `watch_helpers.h` both name `desktop` and `phone`, so use them in separate test files.
- The ten built parks for the second half ride without falls already; the pull request of that half brings them.
- In Playwright, keep a `filechooser` listener on the page for the whole run; `waitForEvent` alone can come too late, and Chromium then answers "cancelled".

Sessions: [worker](https://claude.ai/code/session_01X7aQDFXeuYB9geRgS8jjEf) · [tester](https://claude.ai/code/session_01X7aQDE7a2kmZtvHEP9tdWC) · [reviewer](https://claude.ai/code/session_01X7aQDFTeYrJadxw2EteeAo) · [orchestrator](https://claude.ai/code/session_01X7aQDE5chVXWKTEMU9zgMZ)

Effort: 343.0k tokens written (≈ 528 pages) · 185.7M read · $55.30 at 2026-12 prices, 09:56 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDC7uZcQpar3WXNZ6kP","role":"manager","written":342995,"read":185698446,"usd":55.3,"model":"opus","at":"2026-12-23T09:56:30Z"} -->

https://claude.ai/code/session_01X7aQDFXeuYB9geRgS8jjEf

---
_Generated by [Claude Code](https://claude.ai/code)_
