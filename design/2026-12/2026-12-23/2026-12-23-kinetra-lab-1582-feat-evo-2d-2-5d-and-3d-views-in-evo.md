# feat(evo): 2D, 2.5D and 3D views in Evo

*Pull request [SMB-M87/Kinetra-Lab#1582](https://github.com/SMB-M87/Kinetra-Lab/pull/1582), merged 2026-12-23 from `integration/481-evo`.*

## Problem

Evo drew its world flat. i4sim, Demo and Dotio have had the 2D, 2.5D and 3D views since #1447; Evo was left. This pull request brings steps 5 and 6 of the plan in #1335 to `main` in one merge, and with them the last lab of #481.

## Decisions

The plan's decisions are in #1335, and each step's own are in its pull request. These are the ones a reader of this merge needs.

| Decision | Choice | Why |
| --- | --- | --- |
| The world | It stays 2D. Only the drawing and the pointing know the view | One seed and one input give the same run in every view |
| The switch | VIEW is the first row of the settings panel, and TAB goes to the next view, as in the other labs. The first start is 2D, and Evo remembers its own choice | One way of working in the labs with these views |
| Next rule in WORLD RULES | R, where it was TAB | TAB is the view's key in every lab with these views |
| Heights | All in `evo/picking.h`, one list for drawing, clicking and cards. Kinds of things differ in height; #1508 lists the few tops that can still meet | You click what you see, and tops that overlap do not speckle |
| A click in 2.5D and 3D | The creature drawn under the pointer. A rock, wall or building under it chooses nothing. On bare floor and small things it works as in 2D | You choose what you see |
| The map's frame | The rectangle around the floor in view, as far as the map goes. The map's range is unchanged | A press on the map lands where it did |

Seen by the user: https://claude.ai/artifact/LfYWseLmUxo51YCqBbExCL on 2026-12-22

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The views work on `main` as they did in the steps | Every test of both steps, on the merged content | dev, graphics |
| `main` keeps what it had, Evo's newcomers (#1545) and Skatepark's second train (#1544) among them | Every test of `main`, on the merged content | dev, graphics |
| 2D stays as it was | Evo's pictures and drawn triangles against `main` b42b6db4 | by hand |
| What CI runs only after the merge | Soak and slow, and the whole `asan` suite | dev, asan |

## What and why

Closes #481

**What a player gets.** In Evo you change the view of the running world with TAB, or with VIEW in the settings panel: 2D, 2.5D (from above at an angle) or 3D (with perspective). The world does not stop, restart or jump. Clicking, tapping, dragging, the hand's tools, explain mode, the overlays, the legend and the map work in every view.

| Step | Pull request | What it brought |
| --- | --- | --- |
| 5 | #1508 | Everything Evo draws, in three views |
| 6 | #1562 | Pointing and clicking, the VIEW switch, R for the next rule |

**What no step reviewed:** the merges of `main` into the train, at eba51778, b123e145, facc465a and b42b6db4. None had a conflict, so nothing was settled by hand; both sides had changed `impact.md` and once `labs/evo/CMakeLists.txt`. Then the merge of #1562 on top (9f716fdb), also without a conflict, where both sides had changed `labs/evo/src/application.cpp`, `application.h` and `README.md` too. The reviewer of this pull request read all five.

**For the user to judge:**

- **A creature inside a hut or a kiln can be hidden whole** in 2.5D and 3D: in 32 of 8036 looks in 2.5D and 40 in 3D. In 2D it is drawn on top. Should it stay visible there too?
- A click on a rock, wall or building in front of a creature takes the choice away, as a click on empty ground does. Or should it leave the chosen creature?
- In 3D the map's frame is larger than in 2D and reaches ahead of the camera.
- The rings around a creature lie at its top, a little above its feet.
- 3D shows walls, rocks and camps on ground your creatures have not revealed. The map does not.
- The kiln's smoke can cover the stock behind it.
- Is R a good key for the next rule?

## Release video

Follow one creature in ONE LINE, press TAB twice while it walks, and click another creature by its top in 3D. Then turn to a village with smoke, huts and a cart in 2.5D, and drop food at a creature's feet.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`)

The train's head is 9f716fdb, on `main` b42b6db4 with Kinetra 3228e312. All local runs are on Linux and on the same content.

| Check | Result |
| --- | --- |
| CI on 9f716fdb, in full: Linux, Windows (UCRT64, CLANG64), web, clang-tidy, the checks | Green |
| `ctest --preset dev-fast`, every lab | 3621 of 3621 pass, no warnings |
| `ctest --preset dev -L 'soak\|slow'` | 29 of 29 pass |
| `ctest --preset graphics -L graphics`, every lab and the launcher | 549 of 549 pass, no warnings |
| `ctest --preset asan`, all of it, which CI runs only after the merge | 2514 of 2514 pass |
| 2D against `main` b42b6db4: 28 worlds in two windows, without and with the GIF button (2 x 5112 pictures), 3200 pictures of the tester of #1508, and the triangles that touch the window in their order (5112 and 1600 pictures) | All equal |
| `python3 -B -m unittest discover -s tools/capture/tests`: Evo compiles with both film patches | Passes |
| `check_math.py`, `check_comments.py`, `check_copies.py` | Clean |

**Not run:** a real graphics card, a phone and a browser. How dragging and tapping feel in 3D needs a person.

## Review notes

- Tests with a new premise are listed in #1508 and #1562. No test was weakened, skipped, pinned again or removed there.
- `README.md` now says that Demo, Dotio, i4sim and Evo each show their flat world in three ways.
- For Kinetra: SMB-M87/Kinetra#843, one function that caps the visible floor, and SMB-M87/Kinetra#887, a side of the map's frame that rounding drops at some zooms, in 2D on `main` too.
- Known on `main` and not from this train: #1509, two explain tests under the sanitizers.

Sessions: [first manager](https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq) · [manager](https://claude.ai/code/session_01PNJvEmpgUBjC2AQDuiJFHp) · [reviewer](https://claude.ai/code/session_01PNJvEpC6PjjFK8vqPzq5JK) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEmpgUBjC2AQDuiJFHp

Effort: 55.2k tokens written (≈ 85 pages) · 22.5M read · $7.31 at 2026-12 prices, 08:53 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmpgUBjC2AQDuiJFHp","role":"manager","written":55233,"read":22496132,"usd":7.3136,"model":"opus","at":"2026-12-23T08:53:24Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
