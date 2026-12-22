# feat(dotio): zoom out and switch the debug view on in a replay, by touch too

*Pull request [SMB-M87/Kinetra-Lab#1313](https://github.com/SMB-M87/Kinetra-Lab/pull/1313), merged 2026-12-22 from `feat/1171-replay-debug-view`.*

## Problem

In Dotio's replay you could not look around the field on a phone. The FREE camera needed WASD and the wheel, LAYERS showed no layer because none was chosen, a finger on the time bar did nothing, and at 390 px wide the eight buttons ran into each other.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to zoom and look around | On the view itself: pinch and drag, wheel and mouse drag | Works by touch and takes no room on the screen |
| Where the debug view lives | A DEBUG button opens the game's own debug panel, with VIEW and LAYERS only | You know the panel from the game. Rows that tune the game would change the run that is played again |
| FRAME SCENE | Fits the area around you in which enemies move (`Application::active_view`) | Beyond it an enemy stands still, so nothing that happens falls outside. It zooms out as far as the recorded screen needs, below the game's debug limit when you watch on a smaller or turned screen |
| A press on the time bar | Holds the replay at the moment under your finger; it plays on when you let go | While the clock ran, the picture would leave the place you point at |
| The free camera | Stays at its place in the maze; it used to move along with you | You can wait at a corner until the fight arrives |
| FOLLOW | Returns to you at the game's zoom; a pinch alone keeps following, and the next press on FOLLOW only resets the zoom | One press brings the normal view back |
| LAYERS in a replay | The parts of one group are open at a time; opening another group folds the first, whose layers stay on | With all 21 rows open the panel covered the time bar and DEBUG on a small phone |
| Layers at the start of a replay | AI STATES and PATHS on; AIDS shows every enemy | In a replay you cannot pick one enemy, so AIDS for the picked enemy would show nothing |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Zoom, drag, bar, panel and rows by touch, on 390x844, 844x390, 360x640, 1280x800 and 1024x600 | `kinetra_dotio_replay_studio_tests` | dev |
| The open panel stays on the screen, off the bar and the buttons, on 15 sizes and on dense displays (the tester's tests) | `kinetra_dotio_replay_studio_tests` | dev |
| One press on FOLLOW after a pinch brings the game's zoom back | `kinetra_dotio_replay_studio_tests` | dev |
| While playing and paused, by finger and mouse: every frame of a held or dragged press on the bar shows the moment under it | `kinetra_dotio_replay_studio_tests` | dev |
| FRAME SCENE fits the whole area on 5 screens, two of them phones, with the same zoom at every moment of the run | `kinetra_dotio_replay_studio_tests` | dev |
| The free camera keeps its place when the maze shifts under you | `kinetra_dotio_replay_studio_tests` | dev |
| With all layers on, the kept replay still matches its record, also after a jump back | `kinetra_dotio_replay_tests` | dev |
| The replay from the end screen | `kinetra_dotio_graphics` | graphics |

## What and why

Closes #1171

In a replay you can now zoom out and switch the debug view on, with a finger as well as with a mouse:

- **Zoom:** pinch or turn the wheel. The camera keeps following you.
- **Look around:** drag the view, or use WASD. The button then reads FREE; press it to follow yourself again.
- **DEBUG** (or Shift+Ctrl) opens the debug panel. VIEW has DEBUG VIEW, ZOOM, GHOST CAMERA and FRAME SCENE; LAYERS has the same layers as in the game, with one group's parts open at a time. The layers stay on when the panel closes.
- **The time bar** now takes a tap and a drag of a finger.
- **On a narrow screen** the buttons stand in two rows.

The LAYERS button is gone: DEBUG took its place. Kinetra needed no change.

## For the user's review

**Sketches:** https://claude.ai/artifact/3qwBPjMjp5MazPTJtdMrdR (engine screenshots, phone and desktop)

- **A:** three zoom buttons on the view. You see at once that you can zoom, but they always cover part of the fight.
- **B, recommended and built:** pinch and drag on the view, and the debug panel behind DEBUG.
- **C:** everything as buttons in the bar. On a phone that takes three rows, with room for only two of the 21 layers.

**The issue's "Not known" points, as I read them:**

- *"precaur"*: I read it as "rough", as the relayed quote has it: watching back works but offers little. I did not look for a fragile replay.
- *Killcam, full replay or both*: the full replay. The killcam's preview is too small for layers, and WATCH beside it opens the full replay.
- *How far "around the playing field" goes*: FRAME SCENE shows everything that moves around you, 4.5 screens to each side. The maze has no edge; by hand you zoom out as far as FRAME SCENE, or a little further when you watch on the screen of the run.

**Please try on your phone:** is it clear without a hint that you can pinch, and are the panel's rows large enough to tap? If not, A's buttons can be added to B.

## Release video

- **Title card:** See the whole fight
- **Plain narration:** Watch a run back, zoom out with two fingers, and see where every enemy was and what it was up to.
- **Programmer narration:** Dotio, seed 42, Legendary: die, press WATCH, then DEBUG and FRAME SCENE. The game runs again tick by tick, so its layers can be switched on afterwards without changing the run.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`)

| Check | Result |
| --- | --- |
| `ctest --preset dev-fast -R '(^kinetra_dotio)\|(^kinetra_verify_impact$)'` | 427 of 427 passed |
| `ctest --preset graphics -L graphics` on Dotio's graphics suite, its smoke runs and the launcher's cases (software Mesa) | 91 of 91 passed |
| `tidy_changed.py`, clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py` | clean |
| Screens at 390x844, 375x553, 360x640, 844x390 and 1280x800 with the panel open on FORCES and AIDS, looked at by eye | as meant |
| FRAME SCENE at 390x844 and 1280x800, looked at by eye | as meant |
| AIDS and its trails after a step back at 390x844, looked at by eye before the tester's round | as meant |

These ran on the branch with `origin/main` merged in on 2026-12-22. Not run: a real phone.

## Review notes

- `ReplayPlayer` carries `debug` and `layers` over when a jump back restores a snapshot, and updates the trails per tick.
- FRAME SCENE fits the largest screen the run was played on, so its zoom is the same at every moment, also when the phone was turned halfway. It counts at most 2560 pixels in each direction, or your own screen when that is larger (`studio_widest_view`): the maze draws every wall in view. A 4K recording watched on a phone therefore does not fit whole. I did not measure the drawing on a phone.
- The world follows a press on the bar one frame later, so the camera, the layers and the bar always show the same tick.
- A finger that stays down after a pinch does not free the camera.
- On a short phone (375x553) the open panel covers most of the run's card at the top; on 360x640 and larger both stay free.
- A press on a folded group whose layers are on opens it; the next press switches it off.

### For the next worker

`replay_studio_tests.cpp` drives the replay's screen without a window or a played run, from the kept replay in `tests/data`: a new control there is quick to test on every screen size.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoPDMM1LJWrAC1XM8p) · [tester](https://claude.ai/code/session_01PNJvEnZNVuSo6Dm21ctdPq) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 128.2k tokens written (≈ 197 pages) · 28.6M read · $12.15 at 2026-12 prices, 05:10 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoPDMM1LJWrAC1XM8p","role":"worker","written":128215,"read":28552824,"usd":12.15,"model":"opus","at":"2026-12-22T05:10:10Z"} -->

https://claude.ai/code/session_01PNJvEoPDMM1LJWrAC1XM8p

---
_Generated by [Claude Code](https://claude.ai/code)_
