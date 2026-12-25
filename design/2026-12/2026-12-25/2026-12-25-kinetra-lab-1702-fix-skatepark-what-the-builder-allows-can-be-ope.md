# fix(skatepark): what the builder allows can be opened afterwards

*Pull request [SMB-M87/Kinetra-Lab#1702](https://github.com/SMB-M87/Kinetra-Lab/pull/1702), merged 2026-12-25 from `ext/1610-park-too-large-to-open`.*

## Problem

The builder promises that a park stays under `most_park_triangles` (124,000), but it counted a new part once per tool, as if it always lay on the ground, and did not count a move at all. A part that stands on another keeps its underside, which the model leaves out on the ground, so it needs more triangles. Opening a park counts the real ones and refuses it.

**It happens.** The new tests on the unchanged builder (base 0c97bdcf), with a park filled to just under the limit:

```text
In a nearly full park a part goes on the ground, but not where it needs more shapes than are left
  ERROR: CHECK( triangles(shop.park()) <= most_park_triangles )   values: CHECK( 124404 <= 124000 )
In a full park a part moves along the ground, but not to where it needs more shapes
  ERROR: CHECK( triangles(shop.park()) <= most_park_triangles )   values: CHECK( 124404 <= 124000 )
Whatever is put on the ground or on another part in a nearly full park, the park can be opened
  ERROR: CHECK( now <= most_park_triangles )   values: CHECK( 124120 <= 124000 )   tool := 4 (platform)
```

Triangles of a part on the ground and on a platform: kicker 68 and 100, bank 180 and 276, quarter 918 and 1,002, platform 368 and 496, stairs 1,020 and 1,344, funbox 968 and 1,426, bowl 10,536 and 10,648; the down rail is the only one that needs as many.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to count the park as it would become | The triangles now, minus the parts that change, plus those parts where they would stand | Exact, because a park's model is the sum of its parts and the land, and the builder cannot change the land's count. Measured in Release per attempt, on a park of 114,474 triangles: the whole park 67 ms; one part 0.07 to 0.7 ms, a bowl 3 ms; `try_move` itself 0.3 ms |
| When to count | At every attempt, not only near the limit; a part's count is kept per part, sizes and height | A mesh is cut in the part's own frame, so its place and turn do not change the count (a test holds this). Each part and height is counted once, so moving on costs a look-up, and no border for "near" is needed |
| PLACE in the same frame as another part or TURN | PLACE asks again for what is in hand, tool, turn and place, before it acts | The answer was from the start of the frame. So a held part could be placed a second time, uncounted (124,968 triangles), a turned part that did not fit was reported as put down, and PLACE put the part chosen before. Only forgetting the answer when another part is chosen would mend the first alone. When nothing changed, the answer is kept, so it costs nothing |
| Turning a part that lies there, removing, undo | No check of their own | They cannot raise the count: a turned part keeps its middle and so its height, a removed part takes along what stood on it, and undo goes back to a park that was allowed. A test over random parks holds this. The builder has no redo and no resizing |
| The limit | Unchanged | As the issue asks |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A new part that fits on the ground but not on a platform | Refused with "the park is full: remove a part first"; the same part beside it is placed | `kinetra_skatepark_play`, long |
| A part moved onto a platform in a full park | Refused, stays in the hand, and can be put down on the ground | same |
| Every tool, on a platform and on the ground, and undone | The real count stays within the limit and equals the model on screen | same |
| Turning, removing and undo | The count never rises; undo needs as many as before | `kinetra_skatepark_play` |
| Place and turn do not matter to a part's count | Every part on offer, every turn, on the ground and raised | `kinetra_skatepark_play` |
| Another part chosen and PLACE in one frame, in a full park | Nothing is added | `kinetra_skatepark_play`, long (the tester's) |
| Another part or TURN, and PLACE in one frame | What was chosen is placed, turned as chosen | `kinetra_skatepark_play` |
| TURN and PLACE in one frame with a part in hand, beside a platform | Put down turned where that fits; else it stays in the hand with "Not here" and its reason | `kinetra_skatepark_play` |
| The border, stacks, stairs, UNDO and RIDE, 100 random steps against the real model, SAVE and OPEN | See [the tester's table](https://github.com/SMB-M87/Kinetra-Lab/pull/1702#issuecomment-8015294855) | `kinetra_skatepark_play`, most long |

## What and why

A park the builder allows can now be opened afterwards. Placing and moving both count the park as it would become, and a place where a part needs more shapes than are left is refused with the message the builder already had. PLACE pressed in the same frame as another part or TURN now acts on the new choice.

A park that a player saved over the limit before this change stays as it is: the file is kept, OPEN and GO ON WITH IT still refuse it with the same message, and this change does not open or repair it.

For a reader: a raised part costs more triangles than the same part on the ground, and the builder's meter near 100% can refuse a place on a platform while the ground beside it is still allowed. The wiki's `Skatepark-build.md` names the known limit "A park that is almost full may become too large to open"; that is no longer true after this merge.

Closes #1610

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/262-skatepark-parks`)

The head is c59ab027, which holds `main` d34f6f92, the same commit as the train. It changes only two tests after 1c007fbe, so the play suite, tidy, clang-format, `check_comments.py` and `check_test_input.py` ran again on it, and the other rows are from 1c007fbe:

| Command | Result |
| --- | --- |
| `cmake --build --preset graphics` (Release, every target) | passed |
| `ctest --preset graphics -j4 -R 'kinetra_skatepark\|kinetra_smoke:skatepark' -LE 'soak\|slow'` (software Mesa) | passed, 780 of 780, 133 s |
| `ctest --preset graphics -j2 -R '^kinetra_skatepark_play:'` on c59ab027 | passed, 274 of 274, 121 s |
| The quick budget (0.4 s) for the new tests without the label `long`, Release | All within it on this machine, each at most 0.32 s with another build running. *TURN and PLACE in one frame* takes 0.19 s; CI had refused it at 1.26 s on 1c007fbe. `quick_budget.py` itself needs a complete run, so its verdict comes on the train's pull request into `main` (a train step skips the Linux build) |
| `ctest --preset graphics -j4 -L 'soak\|slow' -R kinetra_skatepark` | passed, 25 of 25, 105 s: `holes` 5, `riders` 7, `watch_soak` 13 |
| `cmake --build --preset dev --target <the 8 targets of the table>` | passed |
| `ctest --preset dev-fast -j4 -R <the table's regex>` | passed, 717 of 717, 745 s |
| `cmake --preset tidy`, `tools/tidy/tidy_changed.py --base origin/integration/262-skatepark-parks` | clean |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `check_test_input.py`, clang-format 23.1.5 | passed |

The tests fail without their fix:

| Tests | Run on | Result |
| --- | --- | --- |
| The first 4 cases on the count | The builder before this pull request | 3 fail, output above; the fourth, on turning, removing and undo, holds there too |
| The 3 cases with *in one frame* in their name | This branch without `ask` in `put` | All 3 fail; 124,968 triangles in the tester's |

Earlier, on 2228b4d9 only: `kinetra_skatepark` compiled and linked for Windows (MinGW), and `kinetra_skatepark_presentation` for the web (Emscripten 7.0.3). Not run: the `soak` and `slow` suites in `dev` (Debug), and any test on Windows.

## Review notes

- Only `build_mode.cpp`, its header and two test files (`build_screen_tests.cpp`, `parks_screen_tests.cpp`) change; `parks_screen.cpp` is not touched.
- The tester's three findings are fixed in one commit, 1c007fbe; the reply under its comment says how.

### For the next worker

- `ParkModel` leaves out the underside of what lies on the ground (`without_underside`), so any count of a part needs its height.
- `filled_until(room, park)` in `build_screen_tests.cpp` fills a park until fewer than 68 triangles above `room` are left.

Sessions: [first worker](https://claude.ai/code/session_01X7aQDCA1pJ47wLQV7dkcs2) · [tester](https://claude.ai/code/session_01X7aQDFooFt9Au74DrDgCzW) · [first orchestrator](https://claude.ai/code/session_01X7aQDGWKJpN5LGYcuUrtDc) · [manager, whose step subagent finished it](https://claude.ai/code/session_01PNJvEnN5rc5voKPtg7zYwZ)

Effort: 45.6k tokens written (≈ 70 pages) · 9.5M read · $6.40 at 2026-12 prices, 16:24 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnN5rc5voKPtg7zYwZ","role":"manager","written":45565,"read":9454018,"usd":6.4,"model":"opus","at":"2026-12-25T16:24:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
