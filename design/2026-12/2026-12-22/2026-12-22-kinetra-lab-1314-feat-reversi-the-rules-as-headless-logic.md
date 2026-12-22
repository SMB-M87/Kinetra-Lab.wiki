# feat(reversi): the rules as headless logic

*Pull request [SMB-M87/Kinetra-Lab#1314](https://github.com/SMB-M87/Kinetra-Lab/pull/1314), merged 2026-12-22 from `feat/1301-reversi-rules`.*

## Problem

Lab has no Reversi. The opponents, the board and the views of the epic (SMB-M87/Kinetra-Lab#1300) all need one tested set of rules that Kinetra's `AlphaBetaSearch` can play without a window.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Board | Two 64-bit bitboards and the side to move in `Position`; `a1` is bit 0, `h1` bit 7, `a8` bit 56 | A search copies and scans positions by the million; a position is a small value that compares with `==` |
| Pass | A `Move` without a square, legal only when no disc can be placed and the game is not over | The engine's search throws on an unfinished position without moves, so a pass has to be a move |
| Illegal move | `play` throws `std::invalid_argument` | A silent no-op would let a faulty opponent or click go unseen |
| End of the game | Worked out from the discs by `finished`, not counted in passes | The same discs and turn are then always the same position, which the transposition table needs |
| Final value | Disc difference times `final_disc_value` (1,000,000); black is the maximizing side | Any finished win outranks any evaluation, and the exact result can still be read back from it |
| `evaluate` | Plain disc difference | The opponents bring their own evaluations in SMB-M87/Kinetra-Lab#1302 |
| Hash | Kinetra's `ZobristKeys`, computed from the position at each call | A position then holds no cached value that can go stale; only expanded nodes ask for the hash |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Start, edges, corners, flips, pass, finish, winner | `kinetra_reversi:` board cases, and the cases of Othello's `GameTest.cs` | Fast |
| Rules equal to an independent square-by-square walk | 200 seeded random games, every square of every position | Fast |
| Perft, depths 1 to 8 | `kinetra_reversi:` | Fast |
| Perft, depth 9 | `kinetra_reversi_perft:` | `slow`, so only on `main` in CI |
| The engine's search plays the rules, passes included | Exact endgames against a brute force | Fast |

## What and why

Adds `labs/reversi` with the headless target `kinetra_reversi_logic`: `reversi/board.h` holds the rules, `reversi/game.h` the `SearchGame` model. The module gets its row in the impact table and the coverage report, and its test folder joins CI's test input check. No window, launcher entry or opponents yet.

Closes #1301

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: `ci.yml`, CMake and more than one area)

**Perft:** every measured count equals the issue's: 4, 12, 56, 244, 1396, 8200, 55092, 390216 at depths 1 to 8, and 3005288 at depth 9. No expected count was changed.

**The cases of `GameTest.cs`:** ported in `labs/reversi/tests/othello_tests.cpp` from the Othello repository at `1658737`, and all pass. Two behaviours differ by this pull request's own rules and are not ported as they stand: Othello's `Pass` with both sides stuck ends the game, where here that position is already `finished` and a pass throws; and its `WinningColor` names the leader of an unfinished board, where here `outcome` stays empty until the end and `disc_difference` gives the lead.

| Check | Result | Note |
| --- | --- | --- |
| `python3 tools/verify/verify_impact.py --run` | failed | 417 of 418 `dev` tests passed; the other was `kinetra_i4sim_controller_tests_NOT_BUILT`, see the next row |
| `cmake --build --preset dev --target kinetra_i4sim_controller_tests`, then `ctest --preset dev -R '^kinetra_i4sim_controller\|^kinetra_reversi\|^kinetra_verify_impact$\|^kinetra_coverage'` | passed | 117 tests, the slow perft included. The impact table's `_control` pattern also matches the i4sim controller suite, which its row does not build |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py` | passed | The allowlists did not change |
| `clang-format --dry-run --Werror`, `clang++ -fsyntax-only` with the shared warnings as errors | passed | |
| `python3 tools/tidy/tidy_changed.py --base origin/main` | passed | |
| `ctest --preset graphics` | not run | Nothing is drawn |

These ran before the merge of `origin/main` (the capture tool's switch fade); CI tests the merged head.

## Review notes

### For the next worker

- `labs/reversi/tests/include/reversi/testing/positions.h` has `sq("d3")`, `squares({...})`, `diagram({...rows}, side)` and `perft`, for the target `kinetra_reversi_testing`.
- Moves come in square order, `a1` first. Kinetra's search orders only the table's move first, so a static order goes in the game's `moves()`.
- `Game::terminal_value` divided by `final_disc_value` is the exact disc difference; an evaluation must stay below `final_disc_value`.
- doctest's `CAPTURE` is lazy: `CAPTURE(++depth)` changes nothing until a check fails.

Sessions: [manager, built in a step subagent](https://claude.ai/code/session_01PNJvEmX45QPnkRPo7898Fj) · [tester](https://claude.ai/code/session_01PNJvEnoCx1KBhbcUfdcLUc) · [orchestrator](https://claude.ai/code/session_01PNJvEnoreKrCVfgNo11T2L)

Effort: 133.7k tokens written (≈ 206 pages) · 20.2M read · $15.02 at 2026-12 prices, 03:12 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmX45QPnkRPo7898Fj","role":"manager","written":133705,"read":20195735,"usd":15.0222854,"model":"opus","step_model":"opus","at":"2026-12-22T03:12:08Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
