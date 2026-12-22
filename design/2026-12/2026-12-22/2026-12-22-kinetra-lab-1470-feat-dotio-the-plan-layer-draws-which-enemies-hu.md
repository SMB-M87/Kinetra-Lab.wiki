# feat(dotio): the PLAN layer draws which enemies hunt together and what they expect

*Pull request [SMB-M87/Kinetra-Lab#1470](https://github.com/SMB-M87/Kinetra-Lab/pull/1470), merged 2026-12-22 from `feat/248-plan-layer`.*

## Problem

The search behind STRENGTH plans for a group of pursuers, but nothing on screen showed the plan: who hunts together, where each one goes and what they expect the player to do. The search kept its expected line only as bare cells, without who moves or in which round, so nothing could draw it.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Look | The sketch *Lines* | Chosen by the orchestrator on the user's delegation of 2026-12-22, not yet seen by the user: [the sketches](https://github.com/SMB-M87/Kinetra-Lab/blob/sketch/248-plan-layer/sketches/248-plan-layer/README.md), [the picture](https://github.com/SMB-M87/Kinetra-Lab/blob/sketch/248-plan-layer/sketches/248-plan-layer/1-lines.png) |
| What the plan stores | Each move of the expected line with its mover, round and cell (`PursuitMove`) | They are known only while the search runs |
| When the ways are worked out | On request (`Simulation::expected_pursuit()`), not at each decision | With the layer off nothing asks for them, so it costs nothing |
| Snapshot | Snapshot and state version 2, with the moves and the present group; version 1 is refused by name | As earlier snapshot changes did, i4sim's last one among them. Kept replays hold no snapshot, so they still play |
| Card text | One phrase shorter than the sketch's | CI wants the generated `cards.h` equal to the generator's output and to clang-format's, so a field fits on one line |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each way starts where its pursuer stands, moves one cell at a time in rising rounds and ends at the pursuer's goal | `kinetra_dotio_tests`, strengths 1 to 4 | dev |
| The snapshot keeps the plan; an old version and a damaged line are refused | `kinetra_dotio_snapshot_tests` | dev |
| The layer draws both colors, and nothing while it or Debug Mode is off | `kinetra_dotio_presentation_tests` | graphics |
| The world is equal bit for bit with the layer on and off | 1200 rendered frames at STRENGTH 3 on Hard, the whole stored state compared every 60 frames | graphics |
| Each pursuer moves as many cells a round as its speed gives it, a kept plan leaves each its own way, and no step is in a wall (the tester's tests) | `kinetra_dotio_tests` | dev |
| A hunter that holds its goal has a disc, and no goal's label runs past the goal round | `kinetra_dotio_presentation_tests` | graphics |
| Rose and tan stand apart from each other and from every state, body and layer color, in every color vision | `kinetra_lab_palette_tests` | dev |

## What and why

Part of #248: step 6 of the plan in #1430. LAYERS in Dotio's debug menu has a new row, PLAN, between PATHS and COLLISION SHAPES, off at the start. It rings the pursuers that hunt together in rose, draws each one's way to its goal with the round numbers on it, and draws the player's expected way dashed, in tan. A hunter that already stands in its goal has its disc beside the ring. Equal numbers happen in the same round; what the search expects after the goals is thin and dotted. It works in 2D, 2.5D and 3D.

**Also fixed:** a snapshot taken after the maze shifted under a plan, before the next decision, could not be restored (`a pursuit plan outside its window or pool`). The old plan stayed behind when its window was dropped; now both go together. The new test for it fails on the base.

## Release video

- **Title card:** What the hunters are thinking
- **Plain narration:** The pink rings are enemies working together. The numbers show where each of them will be, turn by turn, and the dashed line is where they think you will run.
- **Programmer narration:** Dotio on MEDIUM, seed 85, STRENGTH 3, PLAN on, around frame 2798: three pursuers close both ends of a corridor. The lines are the Monte Carlo search's own principal variation, three rounds deep.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/optimisation-paths-tuning`: rows of more than one area). All run locally on the head of this pull request, because a pull request into the train gets light checks only.

| Check | Result |
| --- | --- |
| The `dev` targets and `ctest --preset dev -R '…'` that `verify_impact.py` names, long tests included | 924 of 924 passed on `f207730`; the commit after it changes only a launcher test, the impact table and a line of `cards.md`. `kinetra_capture_release_stream` and `_energy` need `kinetra_evo`, which that target list does not build, so it was built first |
| The `graphics` targets and `ctest --preset graphics -R '…'` it names, capture smoke included | 226 of 226 passed, the whole `kinetra_runtime_tests` suite (34) among them |
| `ctest --preset dev -R '^kinetra_verify_impact$'` | Passed |
| `ctest -R '^kinetra_dotio_bench_standard$'` in `build-headless` (Release) | Every run equals the recording; run on `ced3d2d`, before the last fix, which changes only the presentation and its test |
| `tidy_changed.py`, clang-format 23.1.5, `clang++ -fsyntax-only` with the project's warnings | Clean |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `make_cards.py --check` | Clean |

**The search plays as before.** Base and branch, Release, STRENGTH 0 to 4, five scenarios (`medium`, `hard`, `legendary`, `hard:mixed`, `capture-3`), four seeds, 120 s, run on `ced3d2d`: all 100 runs have equal fingerprints, equal numbers and equal events.

**Keeping the line costs nothing measurable.** Also on `ced3d2d`: instructions counted by callgrind for one 20 s run on Hard, seed 1, without the layer:

| STRENGTH | Base | Branch | Difference |
| --- | --- | --- | --- |
| 0 | 1,164,699,999 | 1,164,698,462 | 0.0 % |
| 4 | 1,493,992,350 | 1,490,411,294 | −0.2 % |

Wall-clock time could not settle it: `kinetra_dotio_strength_speed` in 15 alternating rounds gave 0.74 to 1.37 s for the base and 0.78 to 2.07 s for the branch at STRENGTH 0. Its floor of 50 % holds (level 4 keeps 61 %).

The layer in 2D at seed 85, frame 2798 was compared by eye with the sketch's picture: the same rings, lines, numbers and discs. 3D was looked at too, and a group whose three hunters hold their goals in 2D, zoomed out and in 3D.

## Review notes

- Two additions to the sketch, after the tester's points: the disc beside a hunter that holds its goal, and a goal's label that stops at the goal round.
- The launcher's debug menu case counts Dotio's rows under LAYERS, so it had to learn the new row; a new row in `tools/verify/impact.md` selects it from now on.
- `dashed_line` in `plan_layer.cpp` holds no game rule: a candidate for Kinetra, not part of this change.
- `bench_adapter.cpp` changes only because the plan's line now holds moves instead of cells.
- Zoomed out until a cell is under 60 pixels, the numbers and discs are drawn at half size; the sketch had no such rule.
- In 2.5D and 3D a wall hides the part of a line behind it, as with PATHS; the numbers are always visible.
- The layer draws nothing between a shift of the maze and the next decision, because there is no plan then.

### For the next worker

- `PursuitPlan::line` is now a list of `PursuitMove`; use `.vertex` for the cell.
- Wall-clock timings on this container varied by more than 30 % between equal runs; counting instructions with `valgrind --tool=callgrind` on `kinetra_bench run … --jobs 1` gave a repeatable answer in a minute.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpU3qXxDvxzKSpmDRh) · [tester](https://claude.ai/code/session_01PNJvEntBMBkMqMYHRysPKN) · [reviewer](https://claude.ai/code/session_01PNJvEm3PB2zMbZBHrBcfeH) · [orchestrator](https://claude.ai/code/session_01PNJvEpkxKs6nXXiH4Fgnuo)

Effort: 84.2k tokens written (≈ 130 pages) · 27.5M read · $10.40 at 2026-12 prices, 23:15 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpU3qXxDvxzKSpmDRh","role":"worker","written":84229,"read":27470199,"usd":10.3954109,"model":"opus","at":"2026-12-22T23:15:30Z"} -->

https://claude.ai/code/session_01PNJvEpU3qXxDvxzKSpmDRh

---
_Generated by [Claude Code](https://claude.ai/code)_
