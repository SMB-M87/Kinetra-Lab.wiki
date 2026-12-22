# feat(reversi): play a whole game against Random by mouse and tap

*Pull request [SMB-M87/Kinetra-Lab#1325](https://github.com/SMB-M87/Kinetra-Lab/pull/1325), merged 2026-12-22 from `feat/1303-reversi-board`.*

## What and why

Closes #1303

Reversi is a lab like the others: you play a whole game, passes included, against Random by mouse or tap, on a desktop and on a phone. It starts from the launcher, on its own as `kinetra_reversi`, and in the web build. Step 3 of #1300.

It builds on the rules of #1314, which has merged.

| Desktop, 1280 x 800 | Phone, 390 x 844 |
| --- | --- |
| ![The built screen on a desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/cbf4c708b9d3d1f582e5e794c1593acc835e502f/docs/sketches/1303/built-desktop.png?raw=true) | ![The built screen on a phone](https://github.com/SMB-M87/Kinetra-Lab/blob/cbf4c708b9d3d1f582e5e794c1593acc835e502f/docs/sketches/1303/built-phone.png?raw=true) |

The empty space in the panel, and under the button on a phone, is reserved for steps 4 to 7. Sketch A shows what goes there.

## Decisions

The issue said "plan first"; the epic's brief replaced that, so the choices are recorded here for a review afterwards.

**The play screen.** Three sketches, each for a desktop and a phone, are in [docs/sketches/1303](https://github.com/SMB-M87/Kinetra-Lab/tree/892e24f126770e59aa7cf71bb3712bfd6ccb21a8/docs/sketches/1303). A is built.

| Sketch | Idea | Why, or why not |
| --- | --- | --- |
| **A, built** ([desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/892e24f126770e59aa7cf71bb3712bfd6ccb21a8/docs/sketches/1303/sketch-a-desktop.png), [phone](https://github.com/SMB-M87/Kinetra-Lab/blob/892e24f126770e59aa7cf71bb3712bfd6ccb21a8/docs/sketches/1303/sketch-a-phone.png)) | The board, and one panel: beside it on a desktop, above and below it on a phone | One wide column holds the chart and the search's values, and both layouts read in the same order |
| B ([desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/892e24f126770e59aa7cf71bb3712bfd6ccb21a8/docs/sketches/1303/sketch-b-desktop.png), [phone](https://github.com/SMB-M87/Kinetra-Lab/blob/892e24f126770e59aa7cf71bb3712bfd6ccb21a8/docs/sketches/1303/sketch-b-phone.png)) | The board in the middle, a card per player on either side | Closest to two people at a table, but it splits the later views over two narrow columns |
| C ([desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/892e24f126770e59aa7cf71bb3712bfd6ccb21a8/docs/sketches/1303/sketch-c-desktop.png), [phone](https://github.com/SMB-M87/Kinetra-Lab/blob/892e24f126770e59aa7cf71bb3712bfd6ccb21a8/docs/sketches/1303/sketch-c-phone.png)) | Only the board, everything else in sheets behind buttons | The calmest screen, but it hides the look inside the search, which is what the lab is for |

| Decision | Choice | Why |
| --- | --- | --- |
| What a game is | Its seed, opponent, your color and its moves (`reversi::Match`) | The opponent's seed for a turn follows from the game's seed and the moves played, so no generator state is kept. Replay, saving and undo (steps 7 and 8) need nothing more |
| The opponent | One function, `answer(opponent, position, seed)`, that returns an `Answer` | Step 2 adds its opponents behind it and can put the search's values in `Answer` |
| The opponent's turn | A stage of its own in `Table` (choosing, thinking, passing, over), advanced by frames, at most one move per frame | Step 5 can spread a search over frames without touching the click |
| The score | The two sides beside each other; one above the other where the panel beside the board is narrow, such as at 1024 x 768 | The longest name of #1329, ALPHA-BETA 4, and a two-digit count keep a gap at every window size, and the board keeps its size. On an upright phone such a name is drawn in the small text size |
| Explain mode | Holds the whole game: your press, the opponent's beat and a shown pass | The Help card promises it |
| A pass | Shown for 1.8 s, then taken by itself | A turn that is skipped without a word looks like a fault |
| NEW GAME | Takes the next seed | Another game each time, and still one you can repeat with `--seed` |
| Settings rows | CALM MODE, SOUND, VOLUME, the data rows and CONTROLS; no STATISTICS, DEBUG MODE, FRAME TIMES or DEBUG CONTROLS | The lab has nothing for those rows to show yet, and a switch that does nothing misleads |
| Accent | Violet | Told apart from the four other labs' accents under every color vision (`kinetra_menu_tests`) |
| Launcher still | `launcher/previews/reversi-random.png`, from `kinetra_capture --stills` | A test requires a still per launch card. Step 9 can replace it |

**A fifth lab goes to the launcher's second page**, because a page holds four cards. A test covers the way there.

## Release video

- **Title card:** Reversi
- **Plain narration:** A new lab: the board game Reversi. The rings show where you can play, and a disc turns over everything it encloses.
- **Programmer narration:** Film `kinetra_reversi --seed 1` and always take the first ring in reading order: with 27 discs on the board Random has no move, and the line says that it passes. The pass is a move of its own in the match, so a game replays from its seed and its moves.

## Verification

Risk level: Full (verify_impact.py)

| Check | Result |
| --- | --- |
| `verify_impact.py --run --graphics --base origin/main`, after the merge of `main` at 43de57ec and the fixes for the review | Passed: 855 tests in `dev`, 63 in `graphics` |
| `tidy_changed.py --base origin/main` | Clean |
| clang-format, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_test_input.py` | Passed |
| Web build and `web_smoke.mjs`, which now has a Reversi run | Not run here (no Emscripten); CI's `web` job runs them |
| Windows, GCC and Clang | Not run here; CI runs them |

- **A whole game with passes, by mouse and by tap:** `session_tests.cpp` plays seed 1 (five passes of the opponent, 39 moves) and seed 7 (one pass of yours, 61 moves) to the end, with clicks at 1280 x 800 and with taps at 390 x 844, and counts each side's passes. `match_tests.cpp` plays 60 seeds to the end and requires that some hold a pass; `table_tests.cpp` checks the shown pass for both sides.
- **A tap where `?` or SETTINGS meets the board** opens it and places no disc, at 640 x 360, 667 x 375 and 1600 x 1200 at density 2. The test fails without the fix.
- **The settings panel on the web** shows what the browser answered after the start, as in the other labs; the launcher's tests over all labs now include Reversi.
- **Tested by a tester session:** 14 tests, three of which failed on a finding each; all three are fixed ([its comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1325#issuecomment-7937545354)).
- **Looked at after the fixes:** 1280 x 800, 1024 x 768, 800 x 600, 390 x 844, 320 x 568 and 844 x 390, with RANDOM and with ALPHA-BETA 4 as the opponent's name and two-digit counts.
- **Looked at before them:** the built screen at 1280 x 800, 390 x 844, 320 x 568 and 844 x 390, with the settings, an explain card, a pass and the end. The board is square and whole in each, and the rings and text are readable.
- **Open for the user:** the feel of the pauses (0.5 s to think, 1.8 s for a pass), and play on a real phone.

## Review notes

- `Stage::settings_point` in the capture tool finds Reversi's rows by what the panel shows, because its panel has fewer rows than the other labs'. For the same reason the menu test on settings cards now reads each lab's real panel.
- The result stands in the status line. The end screen all labs share is step 5.

### For the next worker

- When `main` changes something in every lab, Reversi gets no merge conflict: compare Dotio's and Demo's `session.cpp` after each merge.
- Step 2: `labs/reversi/include/reversi/opponents.h` is the seam. Each opponent in `opponent_cards` becomes a launch card, and each card needs a still: `kinetra_capture --stills launcher/previews reversi-<name>`.
- Steps 4 to 7: `Layout::insight` is the reserved area; `layout_tests.cpp` keeps its least size.
- Every new thing on the screen needs an explain card in `labs/reversi/docs/cards.md`; run `make_cards.py` after a change.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmX45QPnkRPo7898Fj) (its step subagent) · [tester](https://claude.ai/code/session_01PNJvEpYiNCYTHfqvf7gikX) · [reviewer](https://claude.ai/code/session_01PNJvEn9Guu1vFn3RY6wT4b) · [orchestrator](https://claude.ai/code/session_01PNJvEnoreKrCVfgNo11T2L)

Effort: 316.7k tokens written (≈ 487 pages) · 60.3M read · $44.65 at 2026-12 prices, 06:50 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmX45QPnkRPo7898Fj","role":"manager","written":316680,"read":60306134,"usd":44.64961862,"model":"opus","step_model":"opus","at":"2026-12-22T06:50:08Z"} -->

https://claude.ai/code/session_01PNJvEmX45QPnkRPo7898Fj

---
_Generated by [Claude Code](https://claude.ai/code)_
