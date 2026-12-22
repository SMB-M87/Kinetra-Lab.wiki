# feat(reversi): take back a move, and see where a game was lost

*Pull request [SMB-M87/Kinetra-Lab#1389](https://github.com/SMB-M87/Kinetra-Lab/pull/1389), merged 2026-12-22 from `feat/1308-reversi-analysis`.*

## What and why

Closes #1308

You can take a move back while you play, and see afterwards where a game was lost. Part of #1300.

- **Take back:** TAKE BACK, or `U`, returns to your last own disc and removes everything played after it, also over passes and while the opponent thinks. The count is saved with the game: YOUR GAMES shows `WON 40 to 24, 2 undone`, and the end screen says it too.
- **Look back:** in YOUR GAMES, SOLVER judges every move of the game you picked. Each step names the better square and how many discs it was worth, and frames that square on the board. The chart shows what each move cost and marks your costliest one; press the line under the board, or `M`, to go to it.
- **SOLVER's wait:** the longest wait known on the web build goes from 16.7 s to 1.8 s, and the budget caps any endgame at 150 frames, 2.5 s. Its move and value stayed the same on 1,845 endgames from played games and 400 random ones ([how](https://github.com/SMB-M87/Kinetra-Lab/issues/1308#issuecomment-7951460076)). The endgame card now says so.
- **The turning disc** is a real ellipse, with the engine's new `Renderer::ellipse`, where it was a rectangle with round corners.
- **Your passes:** a pass is told for one second after the discs have turned, where it took a fixed 1.8 s.

## Problem

A wrong move could not be tried again, and a lost game showed only how the count ran, which says little until the last moves.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where TAKE BACK goes | A sixth button beside HINT and LOOK INSIDE (sketch A) | It fits every window without a smaller board, and stands with the other ways to learn. On the smallest phones it leaves with NEW GAME while the view is open; `U` still works |
| A second press | Pointer presses are ignored for half a second after a take-back; keys are not | A double tap would take back two moves |
| After the end | Nothing is taken back | The game is saved and counted in the frame in which it ends |
| The ladder | A win with take-backs counts, and is marked in YOUR GAMES | The issue asks for a mark, not for another count |
| When SOLVER looks back | By itself, from the last move backwards, for the game you picked | No extra control, and the exact part comes first |
| A move's cost | The value of the best move minus that of the move played, from one search of the same board | Both values come from one search. The gap is rounded once. Between two estimates it is the plain gap; where one value is a sure end, the estimate counts for at most a full board and the better move costs at least 1 disc, because the size is then only a guess |
| Discs, not points | An estimate is divided by 100 points per disc and says "about" | Fitted on about 100 games: 60 to 127 points per disc, by how many squares are empty. Only a value with `proven` is shown as exact |
| The budget | 20,000 nodes per move before the last twelve squares, to the end after that | Against 200,000 nodes, it names the same costliest move in 13 of 16 games; 60,000 does so in 11 of 16 and takes twice as long (measured on 8da7128f) |
| "Lost at move" | Your move with the biggest cost, as the issue says; in a won or drawn game it reads "costliest" | |
| A pass | `pass_seconds` in `pace.h`: the turn's animation plus one second | 1.3 to 1.7 s instead of 1.8 s, and the second on a still board stays. The rest of the wait is the opponent's next turn |
| The totals line | Moves under the list of games | Makes room for the judgement; it follows the filter of that list. That 200 games are kept is in the card |

**The sketches,** in [`docs/sketches/1308`](https://github.com/SMB-M87/Kinetra-Lab/tree/feat/1308-reversi-analysis/docs/sketches/1308). B and C are drawn over screenshots, with invented figures.

- **A, built:** `built-take-back-*.png` and `built-*.png`.
- **B:** a small TAKE BACK beside the turn line (too low for a finger), and a list of costly moves in place of the list of games (hides the other games).
- **C:** press your last disc to take it back (hard to find, and easy to hit by mistake), and a chart of SOLVER's value in place of the discs (hides the count of the game).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Position, score and turn after a take-back, over passes of both sides | 60 random games in both colors, at every turn | Headless |
| The same move gets the same answer | RANDOM, GREEDY and ALPHA-BETA 4 | Headless |
| Mouse, tap and `U`; in your turn, the opponent's, and during a pass | Whole sessions at four window sizes | Headless |
| A second press, a finger already down, GIVE UP, the end, a new game, settings, explain mode, YOUR GAMES | Sessions | Headless |
| The view and a hint after a take-back | They show nothing of the move that is gone | Headless |
| The count is saved; older files | Version 1 loads with 0; four broken counts are refused | Headless |
| The judgement | The same in any slices; equal to a full search of the last seven squares; exact in the last twelve | Headless |
| `M` after a click elsewhere, and the press on the line | At four window sizes | Headless |
| The mark and the framed square are drawn | Pixels on a desktop and a phone | Graphics |

## Release video

- **Title card:** Where was it lost?
- **Plain narration:** Take a move back and try another. And when the game is over, the strongest opponent looks back with you and points at the move that cost you most.
- **Programmer narration:** Lose to STRATEGIST with seed 4, press YOUR GAMES and wait four seconds. The last twelve squares are searched to the end, everything before that is an estimate, and no frame waits for it.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

**Longest frame while SOLVER looks back,** web build in headless Chromium, 390 x 844, two whole games. Not measured on a real phone.

| Processor | Median | p99 | Longest |
| --- | --- | --- | --- |
| Full speed | 2.3 ms | 9.4 ms | 12.3 ms |
| 4 times slower | 8.1 ms | 35.9 ms | 47.4 ms |

A whole game takes 190 to 230 slices natively, about 4 s at 60 frames per second.

| Check | Result |
| --- | --- |
| `ctest --preset dev`: Reversi with its slow and soak tests, the launcher's menu, capture | 459 passed, on e41f879a, before the ellipse and the tester's round |
| `ctest --preset dev-fast -R kinetra_reversi`, after the review's fix | 289 passed |
| `ctest --preset graphics -L graphics -R 'reversi\|launcher'`, software Mesa, after the review's fix | 32 passed |
| `tidy_changed.py`, clang-format 23.1.5 | passed |
| `check_math.py`, `check_comments.py`, `check_logic_io.py`, `make_cards.py --check` | passed |
| `check_docs.py`, `check_copies.py` | passed; the wiki's links were not checked |

Looked at: a disc halfway through its turn in both colors (STRATEGIST, seed 4, your eighth move and the answer, enlarged); the game, YOUR GAMES and the end screen at 1280 x 800, 390 x 844, 320 x 568 and 844 x 390.

## Review notes

- **Look at first:** `review.cpp` (what is searched, and when a value counts as exact), `Match::take_back`, and the order of presses in `session.cpp`.
- **Found by the tester:** a move that lost more could be called the best when an estimate was compared with a proven end; fixed in `discs_between`. The review found the same for two estimates beyond a full board.
- **Found on the way:** after a take-back, LOOK INSIDE would have kept the answer to the move that was gone; the table now keeps each answer with its turn.
- **File format:** `reversi.game` is version 2, with `taken_back`. An older program leaves such files alone.
- **Smaller board in YOUR GAMES on low windows:** the judgement takes 18 pixels more, so at 320 x 568 the board there goes from about 224 to 200 pixels.
- **Not kept:** the judgement is made again each time you open YOUR GAMES.

### For the next worker

For #1309 (the lab explained and shown):

- **Best scene for the look back:** STRATEGIST, seed 4, you Black. `docs/sketches/1308/built-desktop.png` shows such a loss, 1 to 62: move 27, c7, cost about 12 discs, and b5 was better. Wait about four seconds after `G`, then press `M`.
- **Best scene for a take-back:** place a disc beside an empty corner, lose the corner, press `U` twice.
- **Passes:** RANDOM with seed 7 holds one of yours, seed 1 five of the opponent's (first legal square each turn).
- **Pictures that no longer match:** every wiki picture with the row of buttons (TAKE BACK is new), every picture of YOUR GAMES (the block under the board, the chart's bars, the totals under the list), and those from `docs/sketches/1303`, `1304`, `1306` and `1307`.
- **Texts that changed:** the endgame card, and the length of a pass.

Not in this pull request, a candidate for Kinetra (from the review): `words_within` in `games_screen.cpp` and Evo's `fitting` in `lab_view.cpp` both shrink a line of text to a width.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnC7Kjzms2Zq9bSCxX) · [tester](https://claude.ai/code/session_01PNJvEkmK38VoA67sU5Wrum) · [reviewer](https://claude.ai/code/session_01PNJvEppe5pCpWfyu7CXkpQ) · [manager](https://claude.ai/code/session_01PNJvEn5G5LiS4FE3h5FQGW)

Effort: 112.8k tokens written (≈ 173 pages) · 24.6M read · $10.66 at 2026-12 prices, 17:20 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnC7Kjzms2Zq9bSCxX","role":"worker","written":112756,"read":24554407,"usd":10.66,"model":"opus","at":"2026-12-22T17:20:12Z"} -->

https://claude.ai/code/session_01PNJvEnC7Kjzms2Zq9bSCxX

---
_Generated by [Claude Code](https://claude.ai/code)_
