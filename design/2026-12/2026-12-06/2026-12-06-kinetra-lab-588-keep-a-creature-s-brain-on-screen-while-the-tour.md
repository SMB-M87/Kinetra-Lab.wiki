# Keep a creature's brain on screen while the tour explains it

*Pull request [SMB-M87/Kinetra-Lab#588](https://github.com/SMB-M87/Kinetra-Lab/pull/588), merged 2026-12-06 from `ccr-0eb80a2e-vw0mkb`.*

## What and why

The tour's chapter *Evo: senses, a network and a genome* explained a creature's brain for forty seconds over a meadow without the brain panel: in the video of `v0.1.0` the panel shows for half a second after the click and is gone. The user saw it on 2026-12-06.

**The cause**, found by playing the whole tour with the selection traced (frames of the tour at `b225859`):

| Frame | What happened |
| --- | --- |
| 44379 to 44559 | The pointer chased *the best fed young grazer in the middle of the window*, asked again every frame. The answer changed five times in three seconds (creatures 536, 525, 524, 525, 559, 545), so the pointer never reached one |
| 44559 to 44580 | After `click_on`'s three seconds it made one planned move to where creature 545 then was, and clicked there a third of a second later, when 545 had moved on |
| 44580 | Evo selected the creature nearest to the click, as it should: creature 535, with 0.08 units of energy left |
| 44611 | Creature 535 starved, 31 frames after the click, and the selection ended with it |

So it was the first of the issue's two candidates, a click that took a neighbor, and the neighbor happened to be dying. No later click cleared the selection.

**The repair**, in `tools/capture` only; Evo is unchanged:

- **One creature, chosen once, that lives long enough.** A meadow is deterministic and nothing a viewer does reaches it, so `lasting_evo_creature` runs a copy of the world on for a minute and returns the best fed grazer in the middle of the window that is still alive then. The pointer follows that creature by its id.
- **The click is checked.** `select_evo_creature` clicks again, three times at most, when Evo selected another creature, and stops the tour when it still has.
- **What the voice claims, the script checks.** At the end of each of the three lines that explain the brain, the tour stops when the panel is closed or shows another creature, as it already does for the tribe that takes over the meadow.
- **The camera lock of #571: kept in this chapter, avoided in the maze.** A click now also locks the camera on the creature. At the overview's zoom that slides the whole meadow about and leaves much of the window empty, so the tour turns the wheel nine notches and comes close: the creature stays in the middle, with the circle of its sight, its neighbors and the line to the food it smells around it, which is what the voice is explaining. In the maze the tour used to click a hunter and then click beside it. With the lock that left the maze off centre for the rest of the chapter, about forty seconds, because nothing brings the overview back (#586). The pointer now follows a hunter without clicking.

Closes #572

## Verification

- `ctest --test-dir build-release -R '^kinetra_capture' -LE 'soak|slow'` and the same on the `dev` preset, which compiles with the warnings on: 48 of 48 passed, no warning.
- New case `kinetra_capture:lasting_evo_creature takes the highest ranked creature that outlives the given time`: in a meadow whose founders are 80 seconds old, the highest ranked creature by age is a founder that dies within 30 seconds; asked for one that lasts 30 seconds, the function passes over every such founder, and the world itself, run on, bears that out.
- The whole tour, played with the repaired script (`kinetra_capture --tour -` into ffmpeg): it played to its end, 58,408 frames and 973 s, with none of its checks stopping it. The three lines start at 739.65 s, 753.07 s and 766.08 s, the seconds the issue names, so nothing before the chapter moved; the brain panel shows creature 528 at 752 s and still at 775 s, and the maze is whole at 796 s.
- The Evo part on its own (`kinetra_capture --tour - --frames 9500 evo`), looked at as stills: the brain panel shows creature 528 from the click to the click on HABITATS, at 75 s, 85 s and 100 s of the part; the maze is whole and centred at 118 s, 122 s, 130 s and 140 s.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 3 runs clean. `clang-format --dry-run` on the three changed C++ files: clean.
- `python3 external/Kinetra/tools/check_docs.py`, `check_copies.py --base origin/main` and `check_test_input.py` over the test folders and `tools/capture`: clean.
- The pull request's gate on `c314469`: `linux (build)`, `linux (clang-tidy)`, `windows (UCRT64)`, `windows (CLANG64)` and `checks` all passed.

## Review notes

- **The forecast holds only where nothing but time reaches the world.** That is every enclosed habitat. In the open world the camera reveals terrain, so a copy run on is not its future; the function's comment says so, and the tour does not use it there.
- **A minute of forecast** covers the 42 seconds from the choice of the creature to the click on HABITATS, with room for a longer line. The three checks at the ends of the lines are what guards the claim; the constant only has to be long enough.
- **Not rendered**: the video with its voice (`capture_tour.sh`), which is made when the user asks for one. The thumbnail's four moments lie before this chapter and were not looked at again.
- **The video of `v0.1.0` stays as it is**, as decided in #572; the video of `v0.2.0` (#487) shows the brain properly.
- Follow-up: #586, the overview that does not come back after following a creature.

Sessions: https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

---
_Generated by [Claude Code](https://claude.ai/code)_
