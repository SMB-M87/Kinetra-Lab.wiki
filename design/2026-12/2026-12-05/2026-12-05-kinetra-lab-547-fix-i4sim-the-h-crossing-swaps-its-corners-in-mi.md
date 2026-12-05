# fix(i4sim): the H crossing swaps its corners in mirrored pairs again

*Pull request [SMB-M87/Kinetra-Lab#547](https://github.com/SMB-M87/Kinetra-Lab/pull/547), merged 2026-12-05 from `fix/h-crossing-swap`.*

## Problem

The H crossing showcase no longer showed what it is for. Its four movers swap diagonal corners through the middle bar by steering alone, and until 4 December they did so in mirrored pairs and arrived together. Since the exact relaxation and Improved's bounded escape are i4sim's only paths (#244, `ba8aa1d`), two of them were pushed along the bar's upper wall and stood at its exit while the other two had arrived. The README's clip, the launcher's scene and the tour video of `v0.1.0` showed it. The scene's tests ask for legs without a collision, and a jam passes those.

The run is mirrored up to the tick in which the first two movers meet. The start is mirrored only as far as `float` holds `x` and `1440 - x`, and at the scene's settings the steering turned that difference into another outcome: a start shifted by 0.02 mm, or a force changed by 1 mm/s², decided between the swap and the jam.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where to fix it | The scene's own settings: force 40,000 mm/s² and horizon 0.12 s, where it had 20,000 and 0.08 | A showcase's settings are data and belong to the scene. A change to Improved's steering moves every recorded scenario and golden line of the work on #245, a day before the first version |
| Which settings | The middle of the one patch that holds: horizon 0.12 s with forces 36,000 to 44,000 mm/s² | Over horizons 0.05 to 0.14 s and forces 14,000 to 48,000 mm/s², swap and jam lie next to each other without a pattern. In this patch 24 of 24 starts shifted by at most 0.02 mm swap tidily at every force, without a SAFETY STOP; the settings before did so in 9 of 24 |
| What the test asks | Both legs: the last mover arrives within 0.4 s of the first, and no mover is further than 25 mm from its partner's mirror image | It is what the scene shows. The swap has 0.24 s and 10 mm, the jam 0.8 s and 339 mm, so the limits sit between them with room on both sides |
| The steering's sensitivity | Not here: #546 | It is the steering's own work, with the measurements to start from |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The scene swaps in mirrored pairs and leaves no mover behind, out and back | New doctest case, which failed on the old settings (162 ticks between arrivals, 338.7 mm off the mirror image) | Unit |
| The scene still runs tick for tick like its setup built by hand | The existing case, with the new settings | Unit |
| A mover that starts late does not lock or touch the others | The existing case over four movers and four delays | Unit |
| The swap holds when the start or the force shifts | Headless sweeps with a probe (figures below) | Measurement |
| The clip shows the swap and repeats | Recorded twice, same file; contact sheet looked at | By eye |
| The tour plays the scene | The tour's i4sim part rendered, the scene's frames looked at | By eye |

## What and why

Closes #545

- **`h-crossing.json`**: force 40,000 mm/s², horizon 0.12 s.
- **`simulation_tests.cpp`**: the new case; the hand-built setup and the step conversion of the scene's settings follow the file.
- **Blueprint README**: the scene's row names the new settings.
- **The clip** recorded again: one cycle is 244 frames where the jam took 272.
- **Test table**: the simulation suite's row names the new case.

## Verification

- The new case failed before the fix and passes after it.
- `ctest --preset dev -R '^kinetra_(i4sim|capture|evo)'`: 449 of 449 passed, soak runs included. Evo's school holds the H crossing out as a scene its pupil never saw; that case passes with the new settings.
- One leg, headless:

  | Settings | Leg | Path of the four | Between first and last arrival | Furthest off the mirror image |
  | --- | --- | --- | --- | --- |
  | `f2edbcc` (4 December), 20,000 and 0.08 | 1264 ticks | 6433 mm | 37 ticks | 0 mm |
  | `main`, 20,000 and 0.08 | 1418 ticks | 7572 mm | 162 ticks | 339 mm |
  | This branch, 40,000 and 0.12 | 1230 ticks | 6805 mm | 47 ticks | 10 mm |

- Starts shifted per mover by a random amount, 40 starts of two legs each, a leg tidy at 1270 ticks or less:

  | Shift up to | 40,000 and 0.12 | 20,000 and 0.08 |
  | --- | --- | --- |
  | 0.02 mm | 77 of 80 | 45 of 80 |
  | 0.2 mm | 79 of 80 | 41 of 80 |
  | 1 mm | 66 of 80 | 44 of 80 |
  | 3 mm | 63 of 80 | 40 of 80 |

  No collision and no lock in any of them. A force changed by 1 to 3000 mm/s² either way: 17 of 17 legs between 1228 and 1232 ticks, at most 10 mm off the mirror image.
- The clip: `capture_media.sh build-graphics i4sim-showcase-h-crossing-clip` twice, the same file; on its contact sheet the four cross the middle as two mirrored pairs and reach the bar's exits in the same frame.
- The tour's i4sim part rendered with the fixed scene (`kinetra_capture --tour - i4sim`, 158 s of video): on a contact sheet of the scene's twenty seconds, one frame per second, the four cross as two mirrored pairs on both legs and stand in their corners together. The tour waits for the scene's own cycle, so its chapters after this one start about two seconds earlier.
- `check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py labs/i4sim/tests`, `clang-format-18 --dry-run --Werror` on the test file: clean.

## Review notes

- The swap is not as round as on 4 December: the two outer movers make a short step aside before the middle, where they used to curve. That is the bounded escape, at any settings.
- The fix makes the scene sturdy, not the steering: #546 holds the measurements and the questions.
- The swap is the same on Windows: both Windows jobs of this pull request (UCRT64 and CLANG64) ran the new case and passed.
- The tour video of `v0.1.0` shows this scene, so its preview has to be rendered again from `main` after the merge.

Sessions: https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

---
_Generated by [Claude Code](https://claude.ai/code)_
