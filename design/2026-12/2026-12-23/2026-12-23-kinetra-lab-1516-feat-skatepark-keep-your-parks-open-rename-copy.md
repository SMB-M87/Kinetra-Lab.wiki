# feat(skatepark): keep your parks, open, rename, copy and remove them (L10b)

*Pull request [SMB-M87/Kinetra-Lab#1516](https://github.com/SMB-M87/Kinetra-Lab/pull/1516), merged 2026-12-23 from `ext/262-parks`.*

## Problem

A park you build is gone when you close the game. Its file exists since #1410, but nothing on the screen writes or reads one. This is the screen half of step L10 "Keeping parks" of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1295).

## Decisions

The user judges the look afterwards, so every choice of look and operation is listed here.

| Decision | Choice | Why |
| --- | --- | --- |
| Getting there | PARKS on the bar of BUILD, or key P | You keep a park where you make it |
| The list | The standard park first, then yours with their number of parts, in the order of their files: "Park 2" before "Park 10". A renamed park keeps its place | One file is read per frame, so a long list does not stop the picture |
| A file that is broken or from a newer version | Stays in the list with "cannot be opened" and the reason. Only REMOVE works on it, after a question | Nothing disappears without the player asking |
| SAVE and SAVE AS | SAVE writes to the park's own file without a question. SAVE AS, and SAVE for a new park, make a new one | Saving often must be quick |
| The name of a new park | The first free one of "Park 1", "Park 2" and so on; never empty and never one you have | The engine has no way yet to type on a phone or with a controller |
| Another name | With a keyboard or mouse you can type one when you save, and RENAME is there. After a finger or a controller the park is saved at once and RENAME is not shown | Decided by the managers: no letters on the screen in the lab, SMB-M87/Kinetra#841 instead |
| A name you already have | Typed when you save, it asks before it replaces that park; RENAME refuses it. The name of a park that cannot be opened is refused in both, and such a park is never replaced | |
| Two names that give one file name ("My park" and "My park!") | Both are kept; the second file gets `-2` | They are two parks to the player, so a question about replacing would be wrong |
| Rename | The file keeps its name, the park in it gets the new one | One write; no moment with two files or none |
| The standard park | Can be opened and copied, never renamed, removed or saved over | It comes with the game |
| Changes that are not saved | A question before another park opens and before you leave Skatepark. Going back to the ride asks nothing, because the park stays | |
| Opening a park | At most 200 parts and 124,000 triangles, as in the builder. The rider goes to its start and UNDO begins empty | UNDO would otherwise bring back parts of the other park |
| Removing the park you are in | It stays in the builder, not saved | You can still save it again |
| A full disk or refused write | Says so. The park stays in the builder and the old file as it was | |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Save, close and open again gives the same park, solids and start | `parks_screen_tests.cpp`, `park_shelf_tests.cpp` | Targeted |
| Two names with one file name; rename, copy and remove | both files | Targeted |
| Broken, newer and deeply nested files in the list | both files | Targeted |
| A full disk, a refused write, a file that cannot be removed, a folder that cannot be listed | both files, with a store that refuses | Targeted |
| Every action by keyboard, controller, mouse and touch, on a phone's size too; a new name only by keyboard | `parks_screen_tests.cpp` (`long`) | Targeted |
| Everything stays on the screen, apart from each other, with an explain card | `parks_screen_tests.cpp` (`long`), on four screen sizes | Targeted |
| Names given by the lab are free and raise no question; names without Latin letters stay two parks, also after RENAME and REMOVE | `parks_screen_tests.cpp` | Targeted |
| The screen is really drawn over the park | `presentation_tests.cpp` | Full, graphics |

## What and why

Part of #262

The player keeps the park they built under a name, sees a list of their parks, opens one, and can rename (with a keyboard), copy or remove it.

**Try it:** `cmake --build --preset dev --target kinetra && ./build-dev/kinetra --variant skatepark`, then press B, change something, press P and choose SAVE. For the phone, use the web page after the merge.

Three things to look at:

1. On a phone: is it good enough for now that a park is called "Park 3" and cannot be renamed there?
2. Is it clear which park you are in, and whether it is saved?
3. Is PARKS on the bar of BUILD the place where you look for your parks?

Pictures on a desktop and on a phone: [Skatepark parks screen](https://claude.ai/artifact/Lkygg59kcXHkB4XdgQH6i9).

## Release video

- **Title card** Skatepark: keep the parks you build
- **Plain narration** Build a line, press PARKS, save it under a name, open another park and come back to yours. There is no random seed.
- **Programmer narration** A park is one small file of parts and a start. Opening it builds the solids and the meshes again from those parts.

## Verification

Risk level: Full (`verify_impact.py`, presentation)

- Run here on the head, `27bbdd15`, with the train `09e11f87` merged in, on engine `1f6b3619`: all 1122 selected `dev` tests pass, the long and slow ones and the impact table included, and all 30 `graphics` tests of Skatepark. The commands are the ones `verify_impact.py --base 09e11f87` names, plus `kinetra_verify_impact`.
- **The tester's findings** on `717032b`, all three repaired in `cdeb0fa8`: a save that went through still showed the refusal before it; one failed listing made the builder forget its park; RENAME took the name of a park that cannot be opened. The point without a test, "Park 10" before "Park 2", is repaired too, with a test.
- **The reviewer's findings** on `506d52fc`, repaired in `27bbdd15`: a question could show an old refusal instead of its own text, also the question before a park is replaced (two tests, which fail without the fix); shortening a text now uses the engine's `ui::elided`.
- On the same head: clang-format, `tidy_changed.py`, a Windows syntax check with MinGW of all 72 files of Skatepark and `labs/shared`, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py` and `check_comments.py`: clean. `make_cards.py --check` is clean on the merge with the train; the cards did not change after it.
- **On the web,** on the same head: the `web` preset compiles with Emscripten 7.0.3. In Chromium I placed a kicker, saved the park, loaded the page again and opened it: all 31 parts were back, by keyboard at 1000 × 640 and by finger at 390 × 844. The page gave no errors.
- **#1412:** without the fix its test ends in a crash; with it, in a message.
- Not tried: a real phone and a real controller. The tests feed their input to the session.

## Review notes

- **Part of #1412**, in a commit of its own, `63426b8c` (`labs/shared/src/scene_file.cpp` and its test): a `format` or `version` of a million nested lists crashed the reading of a scene file while it wrote its message. The message now names the kind of value. It is the only change to the code of `labs/shared`. Both points of the issue's *Done when* are met, so it can close when the train merges.
- **Not in here:** the player still cannot choose where the start stands; the builder moves the start only when it must. Closing the window or the browser tab does not ask about changes that are not saved: #1507. Typing without a keyboard: SMB-M87/Kinetra#841, also named in the README.
- A park without a level place for its start cannot be saved, for example after every part is removed. The screen says so and the park stays in the builder.
- **Speed**, in a release build on 4 cores without a graphics card, on `89250159`: reading the biggest park (200 parts) for the list takes 26 ms, once, and opening it one frame of 108 ms; for the reference park 4 and 53 ms.
- The labels of the long cases are `long`, as elsewhere in Skatepark, so they still run in the pull request's checks; `soak` would leave them out.
- The last letter of OPEN can miss its last column of pixels. The engine does that when a text starts between two pixels: SMB-M87/Kinetra#842.
- Work on `build_mode.*`, `build_bar.*`, `build_controls.h` and `session.cpp` is kept to the button, the key and the calls to the new screen.

- The shelf of named scenes knows little of a park and could move to `labs/shared` or Kinetra: #1528.

### For the next worker

- L11: the button to hand a park out goes in the array `chosen` (OPEN, RENAME, COPY, REMOVE), and the one to open a file from outside in the row `last` (BACK, UP, DOWN); both are in `ParksScreen::list_page()`. `ParkShelf::keep` gives a park from outside a free file name, and `ParksScreen` checks its size when it opens.
- `ParkShelf` has no window and no engine drawing: test files and names there, and only operation in `parks_screen_tests.cpp`.

Sessions: [worker](https://claude.ai/code/session_01X7aQDCRn6Sx7D7WuysgRos) · [tester](https://claude.ai/code/session_01X7aQDDt3h7PxEiAeuT1kef) · [reviewer](https://claude.ai/code/session_01X7aQDDTz5oMSuQG5AXj6Qt) · [orchestrator](https://claude.ai/code/session_01X7aQDE5chVXWKTEMU9zgMZ)

Effort: 59.8k tokens written (≈ 92 pages) · 24.4M read · $8.10 at 2026-12 prices, 03:35 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCRn6Sx7D7WuysgRos","role":"worker","written":59816,"read":24438862,"usd":8.1,"model":"opus","at":"2026-12-23T03:35:00Z"} -->

https://claude.ai/code/session_01X7aQDCRn6Sx7D7WuysgRos

---
_Generated by [Claude Code](https://claude.ai/code)_
