# feat(lab): save the last ten seconds as a GIF

*Pull request [SMB-M87/Kinetra-Lab#1388](https://github.com/SMB-M87/Kinetra-Lab/pull/1388), merged 2026-12-23 from `feat/498-gif-button`.*

## What and why

Closes #498

A **GIF** button in the top bar, or F9, saves the last ten seconds of what was on screen as a GIF: a file in `gifs/` in the data folder on the desktop, a download on the web. A note under the top bar names the file for five seconds. It works in Demo, Dotio, i4sim, Evo and Reversi, from the launcher and started alone. The user chose option A of three sketches on 2026-12-22.

## Problem

Nothing records a moment while you play. `kinetra_capture` films scripted clips, Evo's `--record` films a new run, and the engine's `FrameReader` holds only the last frame, read in a way that makes the graphics card wait.

## The three options shown to the user

The pictures are engine screenshots of a throwaway mock. The file size in them comes from a measurement of Demo; the file name and folder are examples. The key is F9 in all three.

**A. A GIF button in the top bar that saves at once (chosen).** One press and it is saved; a note names the file for a few seconds. *Trade-off:* the top bar gets one more button, and you see the GIF only when you open the file.

![A: a GIF button in the top bar, saved at once](https://github.com/SMB-M87/Kinetra-Lab/blob/5c08c8d228566bd333d3f0731ff80557ae396ddc/docs/sketches/498/a-button-saves-at-once.png?raw=true)

**B. No button: the key F9, and a row SAVE GIF in the settings panel.** *Trade-off:* nothing is added to the screen, but on a phone it takes two taps, and nobody finds the key without looking for it.

![B: the key F9 and a row in the settings panel](https://github.com/SMB-M87/Kinetra-Lab/blob/5c08c8d228566bd333d3f0731ff80557ae396ddc/docs/sketches/498/b-key-and-settings-row.png?raw=true)

**C. The same button, with a preview before saving.** The ten seconds play in a card with SAVE and DISCARD. *Trade-off:* you never keep a bad clip, but it takes two presses, covers part of the running game (nearly half the width on a phone), and is the most work.

![C: a GIF button with a preview before saving](https://github.com/SMB-M87/Kinetra-Lab/blob/5c08c8d228566bd333d3f0731ff80557ae396ddc/docs/sketches/498/c-button-with-preview.png?raw=true)

The button is at the left, after `?`, because the top right corner is taken by YOUR GAMES in Reversi and by PLAY and LAB in Evo on a phone. DEBUG, Evo's STATS and i4sim's REPORT and COMPARE move 34 pixels to the right. The phone pictures show Evo, the fullest top bar.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Button and note | **A**: a GIF button in the top bar that saves at once, with a note that names the file; key F9 | Chosen by the user from the three sketches on 2026-12-22 |
| Keep frames, or replay the inputs (the issue's open question) | Keep small frames | A replay needs a run that repeats exactly and does not bring back the pointer, panels and camera; frames work the same in every lab |
| What is kept | 12.5 frames a second, long side at most 640 pixels, three bytes a pixel: 125 frames, 96 MB for a 1280 × 800 window. Within a byte budget; the web gets a lower one | Memory is the real cost. The numbers are constants, set for good after measuring the web build |
| When the GIF is written | After the press, one frame of the GIF per frame on screen: about two seconds | Writing a frame takes 3 to 4.5 ms (below), so no frame on screen waits for the whole file, and no thread is needed on the web |
| What the GIF shows | The screen as it was, top bar included, without the note | The frame is kept before the note is drawn, so a second GIF does not show the first one's note |
| Slow moments | A late frame is repeated | `GifWriter` has one delay for all frames; otherwise a slow stretch would play too fast |
| Key | F9, new in the engine's `Key` | No lab uses it, and unlike a letter it never lands in a text field, such as a creature's name in Evo |
| Where the code lives | Kinetra: the frame history, F9 and the button's place in the top bar. Lab: a `WithGif` session in the launcher around every lab, like `WithMyData`: the press, the file and the note | The history holds no game rule. One wrapper covers the launcher and each lab started alone, with few edits in the sessions that #481 rewrites |
| Saving | `hand_out` with `gifs/` in the data folder on the desktop, then `trim` within `budgets::gifs()`, sparing the new file; a download on the web. Over `gif_bytes` is refused first | As #475 laid it out |
| With `--data memory` | The note says that nothing is kept, no file is written, and no frames are kept | That run keeps nothing by request |
| How a lab reaches the wrapper | `GifPress`, one shared object in `GuideMemory`: with it the top bar shows GIF, and a press is left there for the wrapper to take | `GuideMemory` already reaches every lab session, and `kinetra::Session` needs no new call |
| Who listens to F9 | Only the wrapper | One place for all labs, and it works where there is no top bar, as in i4sim's blueprint screen |
| The press and the game | The GIF button's click or tap is taken from the game; the run goes on | A press on the bar must not shoot, place or select |
| Leaving a lab while its GIF is written | The rest is written at once, and the kept frames are dropped | The GIF you asked for is not lost, and the next lab's GIF never shows the lab before it |
| Web budget | 80 MB of frames instead of 100, at 10 frames a second instead of 12.5 | Memory in a browser tab is scarcer. The engine always keeps all ten seconds and makes the picture smaller until it fits. At 48 MB and 12.5 frames a second that gave 426 × 266 for a 1280 × 800 window and 234 × 506 for a phone of 1170 × 2532. Now it is 640 × 400, as on the desktop, and 292 × 633; Evo's small labels are readable in both |
| Dotio's end card and i4sim's end report | The GIF button works through them, and the ending stays | Just after dying is when you want the last ten seconds, and a phone has no F9 |
| Evo's narrow bar | PLAY and LAB give way: from 60 pixels each down to 26 | STATS, RULES, PLAY and LAB then all fit from 320 pixels, also in debug mode |
| Skatepark | No button | It has no top bar |
| Off in | Launcher previews, tests and `kinetra_capture` | They must not pay for it, and captures must not change |

**Measured** (release build, 1280 × 800 frames, shrunk to 640 × 400, engine's writer on this cloud machine):

| Lab | Frames | Writing one frame, average and worst | File |
| --- | --- | --- | --- |
| Demo | 125 (10 s) | 3.0 ms, 6.0 ms | 0.48 MB |
| Evo | 25 (2 s) | 4.4 ms, 6.1 ms | 0.21 MB, so about 1 MB for 10 s |

In software drawing, `end()` took 6.9 ms with the history and 2.5 ms without on the desktop, 0.9 and 0.2 ms in Chromium (SMB-M87/Kinetra#773).

*Not measured:* what reading a frame back costs on a real graphics card or on a phone; this machine draws in software.

## How it works

1. `launcher::WithGif` (`launcher/gif.h`) wraps each lab's session, outside `WithMyData`. It asks the runtime to keep the last frames while the lab is on screen.
2. At a press it takes those frames, and `GifSaver` writes one of them per frame on screen, so the game goes on. A second press while it writes only says so.
3. The finished GIF goes out through `hand_out`, and `trim` clears older ones but never the new one.
4. The note is drawn with `Runtime::draw_over`, after the frame is kept, so it is never in a GIF.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| F9 or the button saves one GIF in `gifs/`, in every lab | One file per press, named after the lab; F9 also with the settings panel open | Graphics, `kinetra_graphics` |
| The GIF is whole | Read back: size, number of images, delay and end mark | Unit, `kinetra_gif` |
| A second press while writing | Still one file, and the note says it is busy | Unit |
| The new GIF survives trimming, older ones go | 50 newer-dated files in the way | Unit |
| Nothing kept yet, too large, folder not writable, browser refuses, `--data memory` | The note says so, and no file is left | Unit |
| On the web it is a download | A `PageFiles` stand-in gets the bytes and `image/gif`; on the launcher's page in Chromium a tap on GIF and F9 each download a whole `.gif` | Unit, `web_smoke.mjs` |
| GIF over an end card saves and keeps the ending | A click and a tap in Dotio, i4sim and Evo | Graphics and unit |
| The note is never in a GIF, and the press does not change the picture | The kept frames of a run with and without the press are equal, pixel for pixel | Graphics |
| Another lab's frames never end up in a GIF | The history is off after a lab is left | Graphics |
| The press is not the game's, nor the `?` button's | Clicks and taps on, beside and near the button | Unit, `kinetra_lab_guide` |
| The moved buttons keep apart and fit | REPORT, COMPARE and the chooser from 390 pixels; STATS, RULES, PLAY and LAB from 320 pixels, with and without debug mode | Unit |

The tester added cases for the exact byte limit, the order of the frames, drags on and off the button, trimming and a run without data.

## Release video

- **Title card:** Keep what just happened
- **Plain narration:** Film Dotio at `--variant dotio --difficulty medium --seed 42`: play until a bullet barely misses, press GIF, and show the note. Then open the saved GIF beside the game. You press after the moment, not before it.
- **Programmer narration:** Small frames are shrunk on the graphics card and read back a frame or two later into a ring; the GIF is written one frame per frame on screen, so nothing waits.

## Verification

Risk level: Full (`verify_impact.py`)

| Check | Result |
| --- | --- |
| CI on 8bb43e12a67bec94dc73f961b60247bfc7c619a4 | every job green: Linux, both Windows jobs, web, clang-tidy, CodeQL |
| `ctest --preset dev-fast` | 3,141 of 3,141 passed on the head, `main` at f8096b68 merged in; 21 of them, `kinetra_i4sim_pressure`, after a rebuild (see *For the next worker*) |
| `ctest --preset graphics` (software Mesa) | 3,664 of 3,664 passed on the head, the same 21 after a rebuild |
| Evo's bar at 320, 390 and 1280 pixels, PLAY and LAB, debug off and on | looked at on the head: no buttons overlap, no label is cut off |
| `tidy_changed.py --base origin/main` | 40 runs clean on the head |
| `web_smoke.mjs --site` on the packaged page (Chromium, software drawing) | 40 checks passed on aaf95133, two GIFs downloaded; on the head CI's `web` job ran it |
| GIFs saved from the web page, looked at on aaf95133 | Evo at 1280 × 800: 640 × 400, 0.67 MB, 1.9 s after the press. Evo at 390 × 844 with three pixels per point: 292 × 633, 0.71 MB, 4.6 s |
| clang-format 23.1.5, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `make_cards.py --check` for the five labs | passed |
| Screenshots of all five labs at 1280 × 800 and 390 × 844 next to sketch A | looked at, not committed |

*Open for the user's playtest:* a real graphics card and a phone, for the cost of keeping frames and the feel of the button.

## Review notes

- A tap on the top bar counts only while no other finger is down; that is the engine's rule for the whole bar.
- Under Dotio's end card the GIF button is drawn dimmed, like the rest of the top bar, but it works.
- `GifSaver` and the timed note hold no game rule, so they could move to the engine later; that is not part of this pull request.
- The merge of `main` at f8096b68 also changed lines that did not conflict: the end screens of Dotio, i4sim and Reversi took GIF as hidden (#1469). With GIF shown, a tap on DEBUG then started a new round or closed the report. They now ask for the real button, and the Dotio and i4sim cases have a test that fails without it.
- 0242a64f fixes a test of `main`: Demo's UPS bar (#1237) failed on Windows when the runner stalled. The test no longer depends on the machine's speed.
- `docs/sketches/498/` holds the three sketches the user chose from.

### For the next worker

- With `CCACHE_BASEDIR` set, as the worker skill advises for worktrees, `__FILE__` becomes a relative path and all 21 `kinetra_i4sim_pressure` tests fail on a missing file. Rebuild `pressure_tests.cpp` without it; the other suites are fine.
- `labs/*/src/cards.h` is generated: change `labs/*/docs/cards.md` and run Kinetra's `make_cards.py`.
- A window's first frame counts as zero seconds, so two runs in one window keep different frames until a frame has been shown.
- Demo, Dotio, Evo and i4sim limit their ticks by measured time: compare pictures of two runs only while they are paused.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpK8Z4TkUPjjyyPSQX) · [second worker](https://claude.ai/code/session_01PNJvEo6G8C9ymt4tACtNFy) · [first worker](https://claude.ai/code/session_01PNJvEmHjt3kVevzXGyeBkw) · [tester](https://claude.ai/code/session_01PNJvEm61S2HapBbj7wTVdk) · [reviewer](https://claude.ai/code/session_01PNJvEpnxPDSiV9aGCgBdLB) · [orchestrator](https://claude.ai/code/session_01PNJvEnM2MdufZBFfMhvxbe)

Effort: 58.7k tokens written (≈ 90 pages) · 17.8M read · $8.48 at 2026-12 prices, 00:30 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpK8Z4TkUPjjyyPSQX","role":"worker","written":58722,"read":17799042,"usd":8.48,"model":"opus","at":"2026-12-23T00:30:16Z"} -->

https://claude.ai/code/session_01PNJvEo6G8C9ymt4tACtNFy

---
_Generated by [Claude Code](https://claude.ai/code)_
