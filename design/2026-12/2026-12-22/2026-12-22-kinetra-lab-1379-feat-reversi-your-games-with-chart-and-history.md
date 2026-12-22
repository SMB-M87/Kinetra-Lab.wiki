# feat(reversi): your games, with chart and history

*Pull request [SMB-M87/Kinetra-Lab#1379](https://github.com/SMB-M87/Kinetra-Lab/pull/1379), merged 2026-12-22 from `feat/1307-reversi-games`.*

## What and why

Closes #1307

Finished games no longer disappear. YOUR GAMES, at the top right of the board (or `G`), lists every game you finished or gave up, with its result, opponent, your color, final count and final board. Pick one and step through it move by move, with a chart of both sides' discs under or beside the board. The end screen shows the same chart, and its YOUR GAMES button opens the game that just ended. Part of #1300.

- **Saved:** one file per game under `reversi/games/`: the seed, the opponent, your color, the moves and the date. The newest 200 are kept. The totals stay in `reversi/ladder.json`, so they also count games that are no longer kept.
- **Stepping:** START, `<`, `>`, END, the left and right keys, or a drag along the chart.
- **Per opponent:** a button above the list goes from all opponents to each one you have played; the totals follow it. On a wide window the whole ladder stands beside the board.

## Problem

A game was gone as soon as the next one started: only its result was counted. You could not see where it turned, or compare it with an earlier one.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The screen | Sketch A of three: list, board, chart and steps on one screen | You see which game, which move and how the count ran at the same time, on a phone too, without a second page |
| The way in | A button in the empty top right corner, `G`, and a button on the end screen | It takes no room from the board, the panel or the rows of buttons of #1358 |
| The game you are in | Stands still while the screen is open and goes on when you leave | As behind the settings panel |
| What is saved | The moves, not the boards; each board is played again from the start | Small, and a file that is no legal, finished game is refused by the rules themselves |
| How many | 200 games, at most 1 MB together; the oldest goes first. Only game files count; any other file is neither counted nor removed | The list stays usable and a browser's storage is not filled |
| A broken file | Set aside as `.unreadable`; the other games stay | As the ladder's file |
| A newer version, or a file that is no `.json` | Left as it is and not listed | A newer program can still read it |
| A game that cannot be saved | Listed until you leave for the menu, saved with the next game that can be, and the end screen says so | A full disk costs the saving, not the game |
| Opening and closing by mouse or finger | Presses are ignored for half a second, as on the end screen; keys are not | A second tap on the same spot started a new game |
| Where the chart lives | In Reversi for now, although it holds no rule of the game; the widget for the engine is SMB-M87/Kinetra#770 | Kinetra first needs a chart with several lines, a legend and dragging; moving it is a change of its own |
| The colors of the chart | You violet, the opponent orange, both named with their count above the chart | Checked for color blindness; the names mean that color is never the only sign |

**The sketches,** in [`docs/sketches/1307`](https://github.com/SMB-M87/Kinetra-Lab/tree/feat/1307-reversi-games/docs/sketches/1307):

- **A, built:** `built-desktop.png`, `built-phone.png`, and the end screen in `built-end-phone.png`.
- **B:** a wall of final boards. Good to browse, but the replay needs a second screen.
- **C:** tabs in the panel of the game (LADDER, CHART, GAMES). No new screen, but the panel is full with #1358 and too low on a phone.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A saved game replays to the same final board | 40 random games in both colors through their text; whole and given-up games through a memory store and a reloaded page | Headless |
| Broken files | 17 kinds of broken file, a newer version, a stranger's file, one that is too long | Headless |
| A store that is full or throws | The game stays listed, is saved with the next one, and the end screen says so | Headless |
| The limit | 205 games leave the newest 200, newest first | Headless |
| Open, step, drag, choose, filter, leave | Whole sessions by mouse and tap at 1280 x 800, 390 x 844, 320 x 568 and 844 x 390, with a card for everything shown | Headless |
| It fits | No overlap and 44-pixel buttons at nine sizes, from 320 x 568 and 568 x 320 to 1920 x 1080 | Headless |
| The board and the chart are drawn | Pixels of every square after the last move and ten moves back, and both lines | Graphics |

## Release video

- **Title card:** Where did it turn?
- **Plain narration:** Every game you finish is kept. Run a finger along the chart and the board follows, back to the move where the lead changed hands.
- **Programmer narration:** Play a game against STRATEGIST with seed 4, press YOUR GAMES on the end screen and drag along the chart. The file holds only the moves; every board is played again by the rules.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

| Check | Result |
| --- | --- |
| `ctest --preset dev`, every suite the impact table names, `long`, `slow` and `soak` included, on `2f9a71fc` (before the last merge) | 1402 passed |
| `ctest --preset dev` without `slow` and `soak`, after merging `main` with its newer engine: Reversi, the launcher, shared, Dotio, skatepark and the explain cards | 1200 passed |
| `ctest --preset dev` on `a7198d7a`, the last commit: Reversi and the launcher, `long`, `slow` and `soak` included | 418 passed |
| `ctest --preset graphics` on `a7198d7a`: Reversi's drawing and its smokes | 10 passed |
| `tidy_changed.py` on this change's files, on `a7198d7a` | 16 runs, clean |
| clang-format, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `make_cards.py --check` | Passed |
| Web build, Windows | Not run here; CI |

Looked at: the screen at 1280 x 800, 390 x 844, 320 x 568, 844 x 390 and 700 x 700, and the end screen at the first four.

## Review notes

- **Look at first:** `game_files.cpp` (what is read, refused and trimmed) and `session.cpp` (which screen takes a press).
- **Found on the way:** the frame is built twice, once to read input and once to draw. The drawing pass still sees key presses, so one press of a key stepped two moves. The new screen now ignores input while it draws, and a drawing test covers it.
- **Tested first:** the tester found five faults, all fixed: a finger could not drag along the chart, other files in `reversi/games/` counted in the limit (two findings), the end screen could open another game, and two games of the same second were listed in the wrong order.
- **Shared code:** `Budget` in `storage.h` can now say which files it counts (`counted`), and `trim` and the list order names by the same `older_entry`. The other labs' budgets do not use it and behave as before.
- **For the engine:** `kinetra::ui::slider` starts on the same event as the chart did, so by its code a finger cannot drag it either. Not tested, and not changed here: SMB-M87/Kinetra#769.
- **After the review:** the up and down keys walk the list after a press anywhere, and also in the half second after opening. The end screen no longer draws a label under the chart. The saved date is the UTC date, as `iso_date` gives it everywhere in Lab.
- **Limit:** opening the screen reads and replays up to 200 files in one frame: about 4 ms here in a release build, from a folder. Not measured in the web build or on a phone.
- **Square windows:** at 700 x 700 the list shows one game at a time; it scrolls.

### For the next worker

For #1308 (undo and analysis):

- **The format:** `reversi.game`, version 1, in `game_files.cpp`. For the take-back count, give `game_format()` one migration that adds the field with 0: that makes it version 2, and old games stay readable. `game_from` and `game_data` are the only two places that know the fields. The moves saved are those of the game as it ended, so an undone move simply is not in it.
- **Stepping without drawing:** `Replay` in `reversi/replay.h` is headless. `positions()` holds the board after every step, `move()` and `mover()` the move that led to the current one. The analysis can run over `positions()` and use `go_to` to show a move.
- **Room on the screen:** `GamesLayout::ladder` (wide windows only) and `about`; `draw_disc_chart` takes a `DiscChart`, the place for marks at bad moves.
- **Input:** `GamesScreen::frame` runs in both passes; change state only when `live`; `pointed` is false while presses are locked, and keys still work then.
- **Undo:** a finished game is saved at once in `keep_end`, in the frame in which it ends. An undo after the end would have to replace that file (`saved_game` makes the name from the time and the seed).

Sessions: [worker](https://claude.ai/code/session_01PNJvEpNZSQMaQe3QNLd1e9) · [tester](https://claude.ai/code/session_01PNJvEna3gKJVwi7KPTP49f) · [manager](https://claude.ai/code/session_01PNJvEn5G5LiS4FE3h5FQGW)

Effort: 123.9k tokens written (≈ 191 pages) · 31.4M read · $12.57 at 2026-12 prices, 14:48 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpNZSQMaQe3QNLd1e9","role":"worker","written":123858,"read":31432573,"usd":12.57,"model":"opus","at":"2026-12-22T14:48:26Z"} -->

https://claude.ai/code/session_01PNJvEpNZSQMaQe3QNLd1e9

---
_Generated by [Claude Code](https://claude.ai/code)_
