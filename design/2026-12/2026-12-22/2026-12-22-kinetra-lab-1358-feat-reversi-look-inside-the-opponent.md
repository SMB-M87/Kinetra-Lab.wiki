# feat(reversi): look inside the opponent

*Pull request [SMB-M87/Kinetra-Lab#1358](https://github.com/SMB-M87/Kinetra-Lab/pull/1358), merged 2026-12-22 from `feat/1306-reversi-insight`.*

## What and why

Closes #1306

You can now look inside the opponent of Reversi. LOOK INSIDE shows its last move as its search saw it: the value of every move it could make on that square, the line it expects as numbered ghost discs, and in the panel the depth, the positions, the branches it cut off and the boards it recognised. For the evaluating opponents, bars show what the value is made of. A second press shows your own moves the same way, a third closes the view. HINT asks SOLVER for your best move and frames that square. Step 6 of #1300.

The board now stands in the middle of the window, on phone and desktop, as the user asked after playing the web build.

It builds on #1331 (effects, the search spread over frames) and #1360 (the ladder, the color, giving up), both in `main`.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The design | Sketch A of three: values and ghost discs on the board, counts and bars beside it | It is the only one that shows value and line at the square where you play |
| One button for the view | LOOK INSIDE, then YOUR MOVES, then CLOSE VIEW; `V` does the same. The button names what the next press does | A window of 700 x 700 has no room under the board for tabs, and the row of buttons is always there |
| Whose view a value is | Yours: plus is good for you, whichever color you play | "You pick the highest, the opponent the lowest" is minimax itself. Only the sign is turned for White; the number is the search's |
| A value that ends the game | "win 12" or "lose 12", and "draw" only when the search proved it | The search counts a finished game in millions per disc |
| Where the bars come from | The opponent's own evaluation of the board at the end of the expected line | Those parts add up to the value the search returned. When they would not, the bars are left out |
| Who judges your moves | The opponent you play, with its own search; after HINT, SOLVER. RANDOM and an opponent that has not moved say so in words | The view is about this opponent; with RANDOM, HINT is the way to see values |
| The search for your moves and for HINT | #1331's slices: at most 8,000 nodes per frame, one search at a time, never in the frame in which the opponent moves | The same part per frame that #1331 measured. It stands still in explain mode and behind the settings panel |
| When marks disappear | With the next move on the board; the panel keeps the numbers of the opponent's last move | A value belongs to one position |
| Where the board stands, panel beside it | As near to the middle across as the panel at its least width (200 units) allows, and in the middle down. Exactly in the middle at 1920 x 1080 and 844 x 390; 66 pixels to the left of it at 1280 x 800, where it was 231 | 200 units is the narrowest panel in which the longest line, "ALPHA-BETA 4 for you: h8, you lose 64", still fits. The board does not shrink for it |
| Where the board stands, panel below it | In the middle across, and down as far as the buttons and a panel for the ladder or the numbers leave room: 13 pixels above the middle at 390 x 844. At 320 x 568 there is no room to move | The scores and the line above the board move along with it |
| The place of the board when the view opens | The same wherever the panel stands beside the board, phones held sideways included, and on every phone held upright. It moves and shrinks in nearly square windows (700 x 700), where the board must give the panel room | Without that room the view has no words there. The room #1360 keeps for the ladder is enough for the view on a tablet held upright and at 900 x 900 |
| The panel | The ladder of #1360 while nothing is open; the numbers while a view or a hint is open | Both need the same place, and you look at one of them at a time |
| The buttons | HINT and LOOK INSIDE above NEW GAME, PLAY WHITE and GIVE UP; all five in one row where the window is wide enough | Every button stays at least as high as a finger needs, checked from 320 x 568 up |
| Small windows, the view open | The parts of the panel close up or stand in columns until all of them fit. The board gives room only where that is not enough (nearly square windows) | Cards you cannot reach explain nothing |
| Small phones, the view open | Up to about 375 x 667 the lower row of buttons gives its place to the panel; CLOSE VIEW brings it back | Else the board would shrink from 296 to 248 pixels at 320 x 568 |
| Phones held sideways, the view open | The buttons of the game give way there too (up to about 740 x 360). HINT and LOOK INSIDE stand above the ladder or the numbers, so they keep their place | The board keeps its size: squares of 40 pixels at 640 x 360 |
| A press right after the board has moved with the view | Counts for nothing in the first half second, the time the end screen also waits. A finger that was already down when the view changed the layout presses nothing | The board moves under your finger, and a disc cannot be taken back |
| Giving up during or after a hint | Ends the hint and your moves | The line above the board says who won, and the ladder shows the loss |
| Small phones, the view closed | The ladder folds into two columns, four lines instead of seven, and still shows all six opponents. One line at 375 x 553 and 700 x 700, as #1360 has it | With the second row of buttons, seven lines would cost the board 40 pixels at 320 x 568. Folded, it keeps the size it has in `main` there; at 390 x 664 it is 8 pixels smaller |
| A hint with the view closed | The panel shows the report, the board only the frame around the square; nothing moves on the screen | A board that shifts under your finger is worse than a report that is cut short in a nearly square window; the line above the board always names the move |

**The sketches,** in [`docs/sketches/1306`](https://github.com/SMB-M87/Kinetra-Lab/tree/feat/1306-reversi-insight/docs/sketches/1306), drawn with numbers of a real game:

- **A, built:** values and ghost discs on the board.
- **B:** a ranked list of the moves in the panel, the board shows only the line. Easier to compare moves, but you must look up each square.
- **C:** squares colored by value and the line as small boards. Shows the pattern at a glance, but has no room for the parts of the evaluation and leans on color.

## Release video

- **Title card:** What the opponent saw
- **Plain narration:** Every number is a move the opponent looked at. It took the one that is worst for you, and the numbered discs are what it expects next.
- **Programmer narration:** Film Reversi against STRATEGIST with seed 4. After its third move press LOOK INSIDE, then YOUR MOVES, then HINT. The same view with MINIMAX 2 has 0 branches cut off, which shows what alpha-beta adds.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

| Check | Result |
| --- | --- |
| `ctest --preset dev`, Reversi (rules, play, arguments, and the slow and soak tests: perft, ladder, thinking), the launcher's menu and the impact table: 349 tests | Passed |
| `ctest --preset graphics`, Reversi's drawing and smokes: 7 tests | Passed |
| `tidy_changed.py --base origin/main` | 19 runs, clean |
| clang-format, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_test_input.py`, `make_cards.py --check` | Passed |
| Web build, Windows with GCC and with Clang | Not run here; CI |
| Frame time of HINT in the web build | Not measured here. HINT asks the engine for the same 8,000 nodes per frame as SOLVER's own move, whose longest frame #1331 measured at 9 ms, and 35 ms at a quarter of the speed |

- **The numbers are the search's:** `insight_view_tests.cpp` compares the shown report field by field with the answer of the same search, for the last move of four opponents, for your moves as Black and as White, and for a hint; the four counts also as written text. `insight_tests.cpp` checks on fixed positions that the parts add up to the returned value. In a separate run over 342 positions they always did, or the line ended the game.
- **The view changes no move:** a whole game with `V` pressed every turn and hints near the end gives the same moves as the game without. In windows where the board moves, a finger that rests on any square while the view opens or closes places no disc, and neither does a second tap on the spot of CLOSE VIEW; without the guards both tests fail.
- **Slices:** the frames until a report appears equal its nodes divided by 8,000, rounded up.
- **Cards:** explain mode reaches every new card on 1280 x 800 and 390 x 844.
- **The middle:** `layout_tests.cpp` checks the place of the board, open and closed, at 1280 x 800, 1920 x 1080, 1000 x 700, 390 x 844, 320 x 568, 844 x 390 and 700 x 700, and that opening the view moves no board that keeps its size.
- **Every window:** the open view shows its move, counts, line and bars whole, none over another, in windows from 320 x 568 to 1920 x 1240 and on six phones and small windows held sideways, from 568 x 320. That test fails with the bar that small phones drew in the corner of the window.
- **The [tester's report](https://github.com/SMB-M87/Kinetra-Lab/pull/1358#issuecomment-7945050542)** had three findings, all about the room of the panel; all three are fixed.
- **The [review](https://github.com/SMB-M87/Kinetra-Lab/pull/1358#pullrequestreview-6459461757)** had four findings. Three are fixed, each with a test; the bar with a middle line is #1375. The [second round](https://github.com/SMB-M87/Kinetra-Lab/pull/1358#pullrequestreview-6459954245) found nothing open.
- **Looked at** after the review: 640 x 360, 667 x 331 and 640 x 480 with the view open, and 640 x 360 with it closed.
- **Looked at,** at 1280 x 800, 390 x 844, 360 x 640, 320 x 568, 844 x 390, 768 x 1024 and 700 x 700, after the join: the ladder, both views, and a hint with the view open and closed. Before the join, at four of these sizes: RANDOM, MINIMAX 2, and SOLVER's last moves with a proven result.
- **Open for the user:** whether the view reads well while you play.

## Review notes

- `Layout::actions` is now `Layout::new_game`: the tests of #1331 and #1360 press that name.
- `layout_tests.cpp` of #1331 asked 240 pixels for the panel at 390 x 844 and 350 x 500 at 1280 x 800. The centred board and the second row of buttons leave 117 and 300 x 425, so the test asks 115 and 300 x 400. The ladder and all numbers fit in both.
- The test that taps where the touch target of `?` or SETTINGS meets the board used three windows in which the centred board no longer reaches them; it now uses 1000 x 700, 960 x 640 and 1366 x 1024, where it does.
- The bar with a middle line is drawn in Lab, because Kinetra's `named_bar` starts at zero on the left. It holds no game rule, so it belongs in Kinetra by the scope rule: #1375, because it needs a new submodule pointer first.
- **Limit:** in very small, nearly square windows, such as 480 x 420 (none above 544 x 504, so no whole phone screen), the open panel beside the board is too low for the bars, and in a few it is empty. The values on the board are still there. Found by the review as a nit; it can go along with a later change to the layout.
- A hint in SOLVER's endgame can take as long as SOLVER's own move: up to 1,000 frames, about 17 s, while the status line says that it is looking.
- The launcher's stills of Reversi still show one wide NEW GAME button; captures are renewed when the user asks.

- Two points of #1331's review are in here: who won is asked of `reversi::outcome` in one place, `Match::result`, and calm mode clears sparks that fly at once, also behind the settings panel.

- Eleven play tests that take more than a second are labelled `long` (#1367), so `dev-quick` leaves them out.
- `layout_tests.cpp` and `session_tests.cpp` of #1360 asked for seven lines of the ladder on small phones; they now ask for the four folded lines there, and still seven everywhere else.

### For the next worker

- `Table::newest_answer()` holds the opponent's last answer with the position it belongs to; `seen_by` adds the parts of the evaluation. The analysis of a finished game (#1307 and later) can use both.
- `look_in_slices(opponent, position)` in `table.h` searches any position a part per frame.
- A step that lets you take moves back must also clear `newest_answer`, or the view shows an answer of a turn that is gone.

Sessions: [worker](https://claude.ai/code/session_01PNJvEo5ropFJMRykGoe99B) · [tester](https://claude.ai/code/session_01PNJvEknQmdtESpiTJzs3rT) · [reviewer](https://claude.ai/code/session_01PNJvEmcVF5wakyEqRSD4Ss) · managers [2](https://claude.ai/code/session_01PNJvEmCQQPCeuHfwnnwo9M) and [3](https://claude.ai/code/session_01PNJvEn5G5LiS4FE3h5FQGW)

Effort: 226.9k tokens written (≈ 349 pages) · 48.9M read · $22.26 at 2026-12 prices, 12:36 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo5ropFJMRykGoe99B","role":"worker","written":226949,"read":48929704,"usd":22.26,"model":"opus","at":"2026-12-22T12:36:38Z"} -->

https://claude.ai/code/session_01PNJvEo5ropFJMRykGoe99B

---
_Generated by [Claude Code](https://claude.ai/code)_
