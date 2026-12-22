# feat(dotio): open a replay file with a button on the desktop, and take a file in alike everywhere

*Pull request [SMB-M87/Kinetra-Lab#1330](https://github.com/SMB-M87/Kinetra-Lab/pull/1330), merged 2026-12-22 from `feat/475-step-4-take-in`.*

## Problem

A file came in by two roads that shared nothing. In the web build OPEN A FILE and IMPORT polled the browser's picker themselves, got text only, had no size limit, and asked for `.json` although a replay is a `.txt`. On the desktop Dotio read a dropped file with its own code, and there was no button at all.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| One answer on every platform | `TakenIn`: waiting, cancelled, chosen, too large or failed, with the file's name, its bytes and a sentence for the person | An application handles five states once, wherever the file came from |
| Where the parts live | `take_in(path, limit)` and `PageFiles` in `storage.h`; `FilePicker` in the new `kinetra_lab/file_picker.h` | The storage library stays without the runtime; only a session, which draws, opens a dialog |
| The size limit | The caller's, checked before a byte is read: 8 MB for a replay, 64 MB for IMPORT | IMPORT had no limit; 64 MB is far above what a browser stores for a page |
| Which files the browser offers | The caller's extensions and media type | With `.json` fixed in the page, a phone could grey out every replay |
| The dialog's answer, which has no sender | Judged by its content, as a dropped file is. It opens in the frame it arrives when REPLAYS, a replay or the end screen is open; otherwise it waits until REPLAYS opens. A file dropped in the same frame goes first | A choice is not lost, a round is never interrupted, and a waiting choice replaces neither the replay of WATCH nor the refusal of a dropped file. A choice made while a notice of MY DATA is open reaches the lab after it |
| A dialog that breaks | Told in the REPLAYS panel only, with the advice to drop the file | It may be another screen's dialog |
| The panel's line | Wraps, and the rows give way. A note is cut to 240 bytes before it is wrapped, at a character's boundary, and takes at most about half the room above the buttons; a refusal quotes at most 80 bytes of a file's name | The new hint is longer than a narrow window, and a refusal quotes a file's first line, which can be megabytes |
| A replay that starts with a byte-order mark | Opens, from a drop, the dialog and the browser | The browser took one before this change; the desktop now does too |

The button and its hint are the option the user chose (*Seen by the user* on 2026-12-21, on #1225: Q1, option a). The phone and the web keep their button and hint.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A dropped file, the dialog's answer and the browser's pick give the same state, name, bytes and sentence | `kinetra_lab_file_picker` (new suite) | unit |
| The limit counts before reading; every byte survives; a missing file and a folder are refused | `kinetra_lab_storage`, `kinetra_lab_file_picker` | unit |
| IMPORT names its files and its limit, and says why it took none | `kinetra_menu` | unit |
| The page: every byte, an empty file, one byte over the limit (never read), a file that cannot be read, a cancel | `tools/web/web_store.mjs`, step `take` | web, in CI |
| OPEN A FILE opens the system's dialog and then the replay; without a dialog there is no button and a drop works | `kinetra_dotio_graphics`, with a stand-in dialog program on Linux | graphics |
| A choice made during a round waits for the list | `kinetra_dotio_graphics` | graphics |
| The hint and the notes stay inside the panel, from 390 x 844 to 1280 x 800 | `kinetra_dotio_graphics`, by pixels | graphics |

## What and why

Closes #475

The last step of the plan in #1225. The steps before it have merged: #1226, #1260 and #1317, with SMB-M87/Kinetra#678 and SMB-M87/Kinetra#708 in the engine.

- **Dotio's REPLAYS on the desktop has a fourth button, OPEN A FILE.** It opens the system's file dialog; dropping a file on the window keeps working beside it. Where the system has no dialog, the panel shows no button and keeps the hint to drop a file.
- In the browser, OPEN A FILE now offers `.txt` files, which replays are, and a file over the limit is refused by name instead of being read.
- IMPORT moved onto the same call and got a limit; it has no new row or button.
- `FilePicker` is what #492 needs to open a blueprint: `ask()` at the press, `render(runtime)` in each drawn frame, `take(input)` for the answer, `take_dropped(path)` for a drop.

## Release video

- **Title card** "Open a friend's replay"
- **Plain narration** Someone sent you a replay? Press OPEN A FILE, choose it, and watch their run on your own computer.
- **Programmer narration** The dropped file, the system's dialog and the browser's picker all give one answer, and the replay runs the game again from its seed. Film Dotio, legendary, seed 42: die, REPLAYS, OPEN A FILE, choose a kept replay.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area).

On the head, with `main` 847c2dd8 (#1291, #1313, #1317, Reversi's board and the attract mode among it) merged in:

- `cmake --build --preset dev` and `cmake --build --preset graphics`: no warning.
- `ctest --preset dev-fast -E i4sim_pressure`: 2499 of 2499 passed, the tester's cases among them. `kinetra_i4sim_pressure_tests`, run from `build-dev` because `CCACHE_BASEDIR` hides its fixtures from ctest in this container: 21 of 21.
- `ctest --preset graphics -L graphics`: 337 of 337 passed.
- Each new case after the tester's findings and the review was seen to fail without its fix, except the two storage cases, which test new functions: Dotio's three with the old `session.cpp` and the line cap off, the case of the refusal that stays with the old condition, and `kinetra_menu`'s case of the notice with the answer dropped.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, clang-format on the changed C++ and `tidy_changed.py` (19 runs, before the last merge of `main`): clean.

By hand and by eye:

- The launcher under Xvfb with the real `zenity`: a round of Dotio, REPLAYS, OPEN A FILE, a cancel, a file that does not exist, and a replay named `a run.TXT`, which opened and played.
- The panel at 1280 x 800 matches the chosen picture; at 430 x 932 the hint and the path of a saved file wrap inside the panel.
- The page's script without Emscripten, its functions run in Chromium with a real picker: every byte, an empty file, a file over the limit (not read), an unreadable one, a cancel.
- Not run here: the web build and Windows, which CI covers. Not proved: a real phone, Safari and Firefox.

## Review notes

- Look first at `labs/shared/include/kinetra_lab/file_picker.h`, then at `take_files` in `labs/dotio/src/presentation/session.cpp`.
- #1313 and #1291, which changed `replay_studio.h` and `.cpp` too, have merged and are merged in here; only a list of includes and the verification table conflicted. #1291's rows that fit a phone and this change's note stand together in the panel.
- Ride-along from the review of #1317: a row in `tools/verify/impact.md` for the page storage of tests.
- Follow-up for the engine, from this review: SMB-M87/Kinetra#726.
- On a phone the label OPEN A FILE is a little wider than its button, as before and as in the picture the user saw.

### For the next worker

- #492: give `FilePicker` a `FileWanted` with the blueprint's kinds and limit, and call `render(runtime)` in every drawn frame, or the button never appears on the desktop.
- A test scripts the answer with `SyntheticInput::choose_file`, `cancel_file` and `fail_file`; the button itself needs a `Runtime` that finds a dialog program (`DialogDesktop` in Dotio's presentation tests).

Sessions: [manager](https://claude.ai/code/session_01PNJvEnbqaqYG4bghuu53sw), the step by its subagent · [second manager](https://claude.ai/code/session_01PNJvEo9gkbfyC8RKgxeXqh), the fixes by its subagent · [tester](https://claude.ai/code/session_01PNJvEnU51r3K6PCg2tqJWj) · [reviewer](https://claude.ai/code/session_01PNJvEkMT6Y6mBi4dcVGB7y) · [orchestrator](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2) and [the next](https://claude.ai/code/session_01PNJvEpdB1LV4hanqhgNeCW)

Effort: 323.1k tokens written (≈ 497 pages) · 69.4M read · $50.13 at 2026-12 prices, 03:42 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnbqaqYG4bghuu53sw","role":"manager","written":323149,"read":69421342,"usd":50.12849546,"model":"opus","step_model":"opus","at":"2026-12-22T03:42:05Z"} -->

Effort: 97.3k tokens written (≈ 150 pages) · 42.2M read · $17.49 at 2026-12 prices, 08:54 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo9gkbfyC8RKgxeXqh","role":"manager","written":97310,"read":42197606,"usd":17.49,"model":"opus","at":"2026-12-22T08:54:04Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
