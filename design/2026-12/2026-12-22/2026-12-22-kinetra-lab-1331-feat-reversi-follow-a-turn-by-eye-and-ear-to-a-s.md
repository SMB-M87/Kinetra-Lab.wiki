# feat(reversi): follow a turn by eye and ear, to a shared end screen

*Pull request [SMB-M87/Kinetra-Lab#1331](https://github.com/SMB-M87/Kinetra-Lab/pull/1331), merged 2026-12-22 from `feat/1305-reversi-feel`.*

## What and why

Closes #1305

You can now follow a turn of Reversi by eye and ear. The disc you place lands with a sound and a glow, the discs it encloses turn over one step further out at a time, and the opponent waits until they lie still and then half a second more. The game ends on the end screen the other labs use, with won, lost or drew and the final count. Step 5 of #1300.

The opponent's search no longer holds the page. It runs a part per frame, so on the web build the longest frame against SOLVER went from 187 ms to 9 ms on this machine, and from 792 ms to 35 ms with the processor slowed down four times. The move is the same.

Builds on #1329, the six opponents, which is in `main` and merged in here.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A press during an animation | A legal square is taken at once: the running flips jump to their end and the new turn starts. In the opponent's turn a press on the board does nothing, and it is not kept for later | You never wait for an effect, and no press lands on a board you had not seen |
| A finger that is down while the board changes | It counts only in the turn in which it went down, and NEW GAME and PLAY AGAIN only in that game. A finger that was down before the first frame, behind the settings panel or in explain mode counts for nothing. A mouse button counts when it goes down, so it needs no such rule | A finger counts when it lifts, so without the rule it can land on a board, a turn or a game that came after it |
| A new game | Its effects start as those of a board that has just opened: no sparks, sounds, glow or grown ring of the game before | Effects belong to the game on the board |
| The opponent's thinking | `Table` gets a `Thinking`, which makes one `Thought` per turn. The table asks it once per frame, and it may answer "not yet". `think_in_slices` searches 8,000 nodes per question; RANDOM and GREEDY do not search and answer at once | The question starts on the first frame of the turn, so the search uses the time in which discs turn. In explain mode and behind the settings panel it stands still with the game |
| The size of a part | 8,000 nodes, counted and never timed | A run stays the same on every machine. SOLVER's 400,000 nodes take 50 frames, about as long as the shortest beat (0.82 s), so it seldom makes you wait longer. A part takes 3 ms here and 16 ms on a machine four times slower, which leaves room under 50 ms |
| The beat | The flips of the last move (0.32 to 0.67 s), then 0.5 s | The opponent never moves while your discs still turn |
| Explain mode and the settings panel | The effects, the wait for the end screen and the end screen's own time stand still with the game | The game waits while you read; discs that turned on would show a turn the game has not reached |
| A pass | Still 1.8 s in all, now with its own sound once the discs lie still | At least a second is left to read the line |
| Calm mode | Discs change at once and a steady ring marks them for as long as the flips would take; rings and glow stand still, nothing flies, no sparks | Same information, and the same timing, so the game cannot differ |
| Where time lives | `pace.h` holds every duration; `Effects` follows the table and never changes it | The effects cannot change a move |
| The end screen | Appears 1.2 s after the last disc turned. For its first half second it takes no press | You see the final board first, and a hurried last press does not start a new game |
| A tap on the touch target of `?` over the end screen | Opens explain mode and starts no new game | That target reaches below the toolbar, where the whole window is PLAY AGAIN; the board has the same rule since #1325 |
| Placing a disc | Has its own sound instead of the shared click | One press, one sound |

The parts are the engine's: `Pulse`, `Transition`, `ParticleField`, `SoundCues` and `ui::end_screen`. Reversi defines its own six sounds as data for the engine's mixer.

**A flip is drawn as a disc with rounded ends, not as an ellipse.** The renderer has circles and rounded frames but no ellipse. In a flip of 0.24 s the difference is small; an ellipse would be a job for Kinetra.

## Release video

- **Title card:** A turn you can follow
- **Plain narration:** Place a disc, and the line it encloses turns over one disc after another. Then the opponent takes a moment to think.
- **Programmer narration:** Film `kinetra_reversi --seed 4`. The flips start by distance from the placed disc, so the order shows which line each disc belongs to. Do the same moves with calm mode on: the discs change at once with a ring around them, and the game is the same.

## Verification

Risk level: Full (verify_impact.py)

| Check | Result |
| --- | --- |
| `ctest --preset dev`: Reversi (rules, perft, play, arguments), launcher menu, capture, impact table | Passed |
| `ctest --preset graphics`: Reversi's drawing and smoke; the capture tool's flash check of calm mode | Passed |
| `tidy_changed.py --base origin/main` | 11 runs, clean |
| clang-format, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py` | Passed |
| After the merge of #1329's branch and `main` (engine e5a28db): `verify_impact.py --run` (`ctest --preset dev`, 323 tests, SOLVER's whole games and the ladder among them), `ctest --preset graphics` (50 tests: Reversi and the launcher), `tidy_changed.py` (22 runs, clean), clang-format and the check scripts, `make_cards.py --check` | Passed |
| After the tester's findings: `verify_impact.py --run --graphics` (`ctest --preset dev` on Reversi and the impact table, with `slow` and `soak`; `ctest --preset graphics` on Reversi), `tidy_changed.py`, clang-format, `check_math.py`, `make_cards.py --check` | Passed |
| Web build, Windows with GCC and with Clang | Not run here; CI |
| No frame held longer than about 50 ms by the search, on the web build | Measured, see below: longest 9.3 ms, and 35.3 ms at a quarter of the speed |

### The search on the web build

SOLVER, the slowest opponent, over whole games with random legal moves against it, its endgame solver included. The packaged web build of this branch (Emscripten 7.0.3, Release) ran in headless Chromium on a cloud machine with four cores. The numbers are the milliseconds that one animation frame keeps the page's main thread busy, in the opponent's turns. "Before" is the same commit with the search at once.

| Processor | Search | Games, turns | Median | 99th percentile | Longest | Frames over 50 ms |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| As it is | Before | 6, 164 | 0.8 | 139.9 | 186.8 | 149 of 13,111 |
| As it is | After | 6, 164 | 3.0 | 5.2 | **9.3** | 0 of 14,635 |
| Slowed 4 times | Before | 4, 109 | 4.4 | 716.7 | 792.3 | 101 of 4,173 |
| Slowed 4 times | After | 4, 109 | 14.5 | 24.0 | **35.3** | 0 of 8,484 |
| Slowed 6 times | After | 2, 55 | 24.6 | 38.4 | 73.3 | 3 of 3,624 |

In your own turns, without a search, the longest frame was 4.7 ms, and 23.9 ms when slowed 4 times.

Random moves lead to easy endgames, so the endgame solver was also measured alone, in the same browser, on 60 positions with twelve empty squares. The widest is the one of `ladder_tests.cpp`, with 4.7 million nodes. At once it takes 2.0 s, and 9.6 s when slowed 4 times. In parts of 8,000 nodes the longest part takes 5.5 ms, and 30.9 ms when slowed.

**The wait does not get shorter.** That widest position takes 590 frames, about 10 s at 60 frames per second. The median of the 60 positions takes 27 frames and nine in ten stay under 95, within about 1.6 s. SOLVER's budget for the endgame, 8 million nodes, caps the wait at 1,000 frames, about 17 s.

**What this cannot tell:** the slowdown is Chromium's estimate of a phone, not a phone: memory, heat and other browsers differ. The time the graphics processor needs is not in these numbers. The games were measured on engine commit 65010ff8; `main` has since moved to e5a28db, which does not change the search.

### What the tests cover

- **The same move:** `table_tests.cpp` compares the answer in parts with the answer at once (move, values, line, depth, nodes) for five opponents over whole games as Black and as White, and for SOLVER on sampled turns. `thinking_tests.cpp`, labelled `slow`, does it for SOLVER over two whole games. Both check that no question searches more than its nodes.
- **A press on `?` over the end screen:** `session_tests.cpp` presses its middle and the lowest point that still counts, by mouse and by touch, at 1280 x 800 and 390 x 844, at once and after a second, short and held past the first half second. Explain mode opens and closes, and no new game starts. Without the rule in `session.cpp` the test fails.
- **Each effect once, at its place:** `effects_tests.cpp` plays 12 seeds to the end, with full motion and in calm mode, and counts one placement per disc placed, one flip per disc turned, one moment per pass and one result.
- **The same game:** `session_tests.cpp` plays one seed with presses as early as possible, with a wait before each press, in calm mode, and on a table without effects. The moves are equal.
- **A finger belongs to its turn and its game:** `session_tests.cpp` lifts a finger that went down in the opponent's turn, in your turn before, in the game before, behind the settings panel, in explain mode and before the lab opened, over the board, NEW GAME and PLAY AGAIN. Nothing happens. A finger held for a second of your own turn still places its disc.
- **A new game keeps nothing:** `session_tests.cpp` starts one with R, by mouse and by tap in the frame of a placement, and with R in the frame of a win; `effects_tests.cpp` compares its glow, rings and discs for a second with those of a board opened alone. The log tells the end of a game also when R starts the next one in that frame.
- **Explain mode and the effects together:** `session_tests.cpp` opens explain mode half way through a flip: the disc, the rings and the sounds stand still for 300 frames, and the flip then finishes. It does the same between the last disc and the end screen, and taps `?` over the end screen.
- **Not yet:** `table_tests.cpp` lets an opponent say "not yet" 0, 5 and 200 times and checks one question per frame, the beat, and the same move.
- **Looked at,** at 1280 x 800 and 390 x 844: the start in flight, the rings with the pointer on one, a flip half way, a turn with several lines, calm mode, a win's sparks, and the end screen won, lost and drawn; after the merge of `main` again a flip half way, the same flip held in explain mode, and the end screen won and lost. The end screen was also pressed at 320 x 568 and 844 x 390 in the tests.
- **Open for the user:** the feel of the timing, and the sounds, which nobody has heard yet: this machine has no audio.

## Review notes

- `presentation_tests.cpp` had to change: it read the first frame and the frame after a press, and both now show discs in motion.
- The launcher's still `reversi-random.png` was made before the glow; #1329 makes new stills with its opponents.

### For the next worker

- A stronger opponent or a dearer evaluation makes a node cost more: measure `nodes_per_frame` in `table.h` again then.
- To build the web page where GitHub's archives are blocked: clone SDL `release-2.32.10` with git and set `EMCC_LOCAL_PORTS="sdl2=<folder>"`.
- Steps 4 to 7: `Session::effects()` and `Table::newest_turn()` tell what the last move turned over.
- `kinetra_capture_flash_tests` fails on i4sim in a fresh build tree until `kinetra_i4sim_blueprints` is built.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmX45QPnkRPo7898Fj) (its step subagent) · [manager](https://claude.ai/code/session_01PNJvEmCQQPCeuHfwnnwo9M) · [orchestrator](https://claude.ai/code/session_01PNJvEnoreKrCVfgNo11T2L)

Effort: 105.5k tokens written (≈ 162 pages) · 25.5M read · $14.15 at 2026-12 prices, 09:54 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmCQQPCeuHfwnnwo9M","role":"manager","written":105451,"read":25533104,"usd":14.1541518,"model":"opus","step_model":"opus","at":"2026-12-22T09:54:01Z"} -->

https://claude.ai/code/session_01PNJvEmX45QPnkRPo7898Fj

---
_Generated by [Claude Code](https://claude.ai/code)_
