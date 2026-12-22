# feat(reversi): the opponent ladder, headless

*Pull request [SMB-M87/Kinetra-Lab#1329](https://github.com/SMB-M87/Kinetra-Lab/pull/1329), merged 2026-12-22 from `feat/1302-reversi-ladder`.*

## Problem

Reversi needs six computer opponents, each one idea stronger than the one below, that also tell what they saw. All headless, the same for a seed, and bounded in nodes instead of time.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the seed counts | Random's move, and Greedy's choice among equal moves. The four searching opponents ignore the seed and play the first move of their principal variation | The move, its value and the line shown always belong together; a tie broken by chance would need a second search for its line |
| Whose view a value is | Black's, for every opponent, Greedy included (the disc difference after the move) | One convention for the bars of #1306; it is the engine's maximizing side |
| What an evaluation returns | `Evaluation` with mobility, corners, stability, parity, discs and squares, and `total()` | #1306 shows the parts. `squares` is Othello's positional table, which only Alpha-beta 4 uses |
| Alpha-beta 4 | Othello's weights (100 discs, 80 mobility, 1000 corners, 100 stability, 10 table), with its faults repaired | Mobility compares both sides, the end of the game is the disc result, stability is real (`stable_discs`), and moves are ordered |
| Strategist's weights | Three phases by empty squares (from 40, from 16, below 16); discs and parity count only in the last | A table is easier to show and to tune than a blend. Squares next to a corner count only while that corner is empty |
| Solver | The Strategist's evaluation, deepened under 400,000 nodes; from 12 empty squares 8,000,000, which nearly always proves the result | Only the search differs from the rung below, so the rung shows what a deeper search buys |
| Values per move | Every searching opponent asks the engine for exact root values | "Value per legal move" needs them; it costs nodes, which the budgets include |
| Reaching a search from outside | `reversi/search.h`: `search_plan(opponent, position)` gives the evaluation and settings, `EvaluatedGame` the game, `answer_from(result)` the answer | The engine can now advance a search in pieces (SMB-M87/Kinetra#706); a frame-by-frame caller uses the same three parts as `answer` |
| Faster rules | `placements` runs without branches; the results are the same | It took half of the search's time; the Solver's game went from 13.1 s to 7.5 s on the same positions |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Legal moves only, the same game for a seed, a pass when stuck, a finished game refused | Whole seeded games and positions, `opponents_tests.cpp` | fast |
| Every report fits: a value per legal move, the best one chosen, a legal principal variation | Each searching opponent at three stages of a game | fast |
| Fixed-depth opponents see what a plain minimax sees | Root values against a search without pruning | fast |
| The Solver's exact endgame | Every move against a brute force, at 7 empty squares, passes included | fast |
| Node budgets | Budgets of 1, 100 and 3,000 nodes on each search; at least depth 1 | fast |
| Evaluations are fair | Colours swapped negates every part, a mirror changes nothing, always below a final value | fast |
| Stable discs never flip | 60 seeded games | fast |
| Each rung beats the one below | Seeded tournaments: the first three rungs fast, the top two in the soak tests | fast, soak |

## What and why

Closes #1302

- `reversi/opponents.h`: the ladder (`Opponent`, its cards, `Answer`, `answer`), with the seam of #1303 extended. `Answer` holds the move, its value, the value of every legal move, the principal variation, depth, nodes, cut branches, table hits, and whether the result is proven. A proven value divided by `final_disc_value` is the exact disc difference. Random looks at nothing, so it reports only its move.
- `reversi/evaluation.h`: the three evaluations, each in parts.
- `reversi/board.h`: `stable_discs`, discs that can never flip again (anchored to a border, a full line or another stable disc on all four axes). It may miss some, never claims too many.
- The launcher shows a card and a still for each opponent, so all six can be played on the board of #1303; Random draws the same moves as before. The stills come from `kinetra_capture --stills`.
- A tournament (`reversi/testing/tournament.h`): seeded openings of eight random moves, each played with both colours.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

**Measured ladder**, release flags (`-O3 -DNDEBUG`), won-drawn-lost from the upper rung's view. No weight was tuned on these games. Both tables were measured with Kinetra 27bcd998; with e1c77574, which rewrote the search (SMB-M87/Kinetra#706), the 62 games of the top two rungs played again gave the same totals and node counts.

| Rung | Against | Games | Won-drawn-lost | Points | Mean disc lead |
| --- | --- | ---: | --- | ---: | ---: |
| Greedy | Random | 2000 | 1213-66-721 | 62% | +6.5 |
| Minimax 2 | Greedy | 2000 | 1399-56-545 | 71% | +10.6 |
| Alpha-beta 4 | Minimax 2 | 200 | 200-0-0 | 100% | +42.6 |
| Strategist | Alpha-beta 4 | 200 | 193-2-5 | 97% | +39.4 |
| Solver | Strategist | 114 | 98-0-16 | 86% | +23.7 |

The steps are uneven: from Minimax 2 to Alpha-beta 4 is far larger than the two below it.

**Nodes per move**, over 120 mixed games:

| Opponent | Median | 99% | Most | Budget |
| --- | ---: | ---: | ---: | ---: |
| Alpha-beta 4 | 1,400 | 4,900 | 7,500 | 50,000 |
| Strategist | 12,000 | 70,000 | 93,000 | 500,000 |
| Solver at 12 empty squares | 280,000 | 2,000,000 | 8,000,000 | 8,000,000 |

The fixed-depth opponents always finished their depth, and the Solver proved 119 of 119 positions with 12 empty squares here, 778 of 778 in the tester's run and 128 of 128 in the reviewer's. The reviewer also found one that runs out of nodes (it needs 10,100,000): the Solver then answers with its deepest finished search and `Answer::proven` is false. A soak test holds that position. The limit stays, because the issue asks for a bounded move, and the card says "nearly always". A Solver move of 400,000 nodes takes about 0.15 s here in a release build, one of 8,000,000 nodes about 2.4 s.

- `ctest --preset graphics -R '^kinetra_menu:|^kinetra_reversi(_play|_graphics)?:'`, on the merge with the board: all pass
- `ctest --preset dev -R '^kinetra_reversi_(perft|ladder):'`, before that merge: all pass (the 12-game Solver tournament takes 4 minutes in the dev build)
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, all with `--base origin/main` where they take it: clean
- `tidy_changed.py --base origin/main`: clean; clang-format clean

The tournament of the top two rungs carries the label `soak`, not `slow`: both stay out of `dev-fast` and run in CI's soak step on `main`, but the sanitizer job runs `slow` tests, where a Solver game takes about 20 s.

## Review notes

- `colours_swapped`, `brute_force` and `moves_of` moved from `game_tests.cpp` to the shared test header, unchanged; `random_position` and `plain_minimax` now live there once too.
- The *New game* card and the README describe all six opponents: after *New game* only Random and Greedy may choose differently.
- `tools/coverage/coverage_report.py`: the docstring names Reversi, a nit from the review of #1314.

### For the next worker

- The opponent still answers in one call on the frame it is due; a Solver move of 0.15 s, and at worst 2.4 to 3.6 s at 12 empty squares, freezes that frame until #1305 spreads the search over frames.
- `labs/reversi/src/cards.h` is generated: change `docs/cards.md` and run `make_cards.py` as CI's step does; neither `verify_impact.py` nor the `lab` block runs that check. A sentence of a card fits when its generated line is at most 110 characters, else the format check fails.
- A new opponent or name needs a still in `launcher/previews`; `kinetra_menu_tests` asks for it.
- For #1306: read the parts of a position with `search_plan(opponent, position)->evaluation(position)`.
- A Solver game in the dev build takes about 20 s; measure in release.

Sessions: [worker](https://claude.ai/code/session_01PNJvEo4mau3ztdgyutfad7) · [tester](https://claude.ai/code/session_01PNJvEnaykGNBGPwEGQV7rQ) · [reviewer](https://claude.ai/code/session_01PNJvEpntARr4CmzjTMX6H7) · managers [1](https://claude.ai/code/session_01PNJvEmX45QPnkRPo7898Fj) and [2](https://claude.ai/code/session_01PNJvEmCQQPCeuHfwnnwo9M)

Effort: 81.9k tokens written (≈ 126 pages) · 34.8M read · $12.15 at 2026-12 prices, 08:27 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo4mau3ztdgyutfad7","role":"worker","written":81869,"read":34828071,"usd":12.1518055,"model":"opus","at":"2026-12-22T08:27:27Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
