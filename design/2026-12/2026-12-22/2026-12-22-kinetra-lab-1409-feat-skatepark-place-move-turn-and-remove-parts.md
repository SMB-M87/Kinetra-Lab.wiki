# feat(skatepark): place, move, turn and remove parts, with undo

*Pull request [SMB-M87/Kinetra-Lab#1409](https://github.com/SMB-M87/Kinetra-Lab/pull/1409), merged 2026-12-22 from `ext/262-builder`.*

## Problem

The BUILD direction of #262 needs a park a player can change. The rules for a valid park exist (`park_problems`, `size_problem`), but nothing places a part, and two rules were missing: a part that hangs partly over an edge, and a down rail that is shifted along its slope or longer than it, were both accepted.

This is step L9a of the plan in #1295: the logic without its screen. The screen is step L9b.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What stands on a part that is **moved or turned** | Goes along, and turns around the part's middle. When it does not fit at the new place, the whole move is refused | A player who drags a platform expects its rail to stay on it |
| What stands on a part that is **removed** | Goes with it, in one step; one undo brings all of it back | Nothing may be left in the air, and a refusal would force taking a stack apart by hand. `together(part)` tells the screen beforehand what goes |
| A part that can also stand without the moved one | Stays where it is | It loses nothing |
| Height of a placed part | The builder finds it: the highest platform, pad or slope below that takes the part, else the ground | The pointer gives a place on the floor, not a height |
| Reason of a refused place | That of the highest level tried | A ledge half on a platform "hangs over the edge of the platform"; "take the same place" would puzzle the player |
| Asking | `try_place`, `try_move` and `try_turn` are `const` and give the parts as they would stand, the reason and what is in the way | The see-through part can be drawn from the answer |
| One place for the rules | `park_problems` got both rules, the budget of 200 parts, and a form that looks only at changed parts; the builder has none of its own | A loaded park and a built one obey the same rules |
| Undo | Each step keeps only the parts it changed | Exact, and small for a long session |
| Sizes that are allowed but give no solids | `park_problems` asks `build_problem` for the changed parts, last, when nothing else is wrong | A place is refused with a reason instead of an exception when the park is built |
| A part that is off the grid | Moves in steps of the grid and keeps its offset | It can always go back to its own place |
| A place where the grass stands above the part's foot | `park_problems` allows it. The builder does so too in this step; step L9b makes the builder refuse it with a reason ("the grass is higher here"), the one place rule that is the builder's own | The reference park sinks parts into the grass on purpose, but a player would see a new part disappear |

A part may stand on several floors that touch. Whether they carry all of it is Kinetra's new `covered` (SMB-M87/Kinetra#797).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Any sequence with undo returns to the same park | 12 random rows of 80 steps; after each step the whole park is checked, then undone step by step | Full |
| A refused place says why | A table of refused places with their text and what is in the way | Full |
| Hanging over an edge | Every side, at all eight turns; across two platforms with and without a gap | Full |
| Rail off its slope | Shifted, longer, shorter and beside, on a bank and on stairs, at all eight turns | Full |
| No holes in built parks | A line down every 25 cm of 5 random parks, labelled `slow` | Full |
| Stacks, shared floors, round trips, a bank moved under a down ledge | The tester's 7 tests; 2 of them found a fault, now fixed | Full |
| Sizes that cannot be built | One case for each of square rail, bank, funbox, down ledge and speed bump, refused with the reason | Full |
| An off-grid part | Moves to its own place, and by whole steps | Full |
| The reference park stays valid | Its existing test, unedited | Full |

## What and why

Part of #262.

- `builder.h`: place, move, turn, remove and undo on a grid of 0.5 m with turns of 45°.
- `park_problems` refuses a part that hangs over an edge, a rail or ledge that does not follow its slope, a down ledge that ends in the air, and a park of more than 200 parts.
- `park_problems` also reports a part that cannot be built, so its loop in `park_file.cpp` is gone. That is a change in the code of step L10a (#1410); its tests pass unedited, with the same message.
- Two older tests of `park_tests.cpp` expected parts to be fine that now hang over an edge (a funbox on a 1 m platform, a ledge half off a platform). They now expect that refusal.

A reader must learn: what goes along with a moved, turned or removed part, and the reasons a place is refused.

## Verification

Risk level: Full (`verify_impact.py`, and the plan for L9)

All on 8254203b00d906d092e64547ca2202f1f96b14f1, with the engine at SMB-M87/Kinetra 799c9187:

- `cmake --build --preset dev`: no warnings.
- `ctest --preset dev -R '^kinetra_skatepark(_holes|_park_file|_play)?:|^kinetra_skatepark_arguments:|^kinetra_skatepark_control_|^kinetra_verify_impact$'`: 253 of 253 pass, the `long` and `slow` ones included.
- `ctest --preset dev-fast -j3`, every application, because the engine commit changes code they all use: 3,118 of 3,118 pass, without the tests labelled `soak` or `slow`.
- clang-tidy and clang-format on the changed files, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py` and Kinetra's `test_impact_table.py`: clean. `check_docs.py` skipped its wiki checks, because this clone has no `origin/wiki`.
- Cost of asking, optimised build on a cloud machine: in a park of 200 parts place 0.17 ms, move 0.31 ms, turn 0.26 ms; a large part over 196 floors 0.6 ms; moving the largest terrain (256 by 256 lines) 1.4 ms. These were measured just before the last two merges of the train. Not measured in the browser or on a phone.
- `cmake --build --preset graphics --target kinetra_skatepark_presentation_tests kinetra_skatepark kinetra`: no warnings. `ctest --preset graphics -R 'kinetra_skatepark_graphics|kinetra_smoke:skatepark'`: 14 of 14 pass. They run because the engine commit also brings the drawing of SMB-M87/Kinetra#794; nothing here draws differently on its own. The graphics tests of the other applications were not run.

## Review notes

Merge order: the recorded engine commit is on Kinetra's `integration/skatepark-engine`, not yet on its `main`. This train goes to `main` after that one.

### For the next worker

- **L9b:** draw `Attempt::parts` as the see-through parts, also when refused; `at` says which parts of the park they replace, and an index equal to `park().size()` is the new part. After a removal, indices above the removed parts shift.
- The grid is for a part's middle. Give the parts on offer lengths and widths in whole metres, so that they line up at the straight turns. At the diagonal ones some parts, a down rail on a bank for example, fit nowhere on the grid (#1427).
- What goes along with a turn of 45° can leave the grid; that is allowed, and it then moves in steps of the grid with its offset kept.
- The ground and a terrain are parts like any other: the builder lets them move and go, also from under what stands on them. The screen has to guard them.
- **L10:** `most_parts` is in `park.h` and `park_problems` refuses more. `Builder` throws on a park with problems, so check a file first.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFuMNqRmm4t6wXTUjo) · [tester](https://claude.ai/code/session_01X7aQDCKL9tbPu9QocGCPFR) · [reviewer](https://claude.ai/code/session_01X7aQDGWVEbDrCocN148fCb) · [manager](https://claude.ai/code/session_01X7aQDE5chVXWKTEMU9zgMZ)

Effort: 33.3k tokens written (≈ 51 pages) · 10.2M read · $3.61 at 2026-12 prices, 21:34 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFuMNqRmm4t6wXTUjo","role":"worker","written":33310,"read":10204360,"usd":3.61,"model":"opus","at":"2026-12-22T21:34:03Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
