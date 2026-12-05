# feat(evo): add a maze habitat

*Pull request [SMB-M87/Kinetra-Lab#512](https://github.com/SMB-M87/Kinetra-Lab/pull/512), merged 2026-12-05 from `feat/evo-maze-habitat`.*

## Problem

Dotio's tribe died out in the three measured runs in Evo's open meadow (#263). A second habitat makes terrain a variable that can be changed independently of the schools, founders and seed.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Habitat | `--habitat maze` selects four walls with alternating passages. The default is `meadow`. | A fixed layout makes matched-seed comparisons reproducible. |
| Movement | Creatures slide along walls with Kinetra's swept box constraint on each axis. The square envelope conservatively clears the circular creature at corners. | Runs at different step sizes cannot cross a wall in one tick. |
| Placement | The maze uses walls in place of random rocks. Food, founders and rescues start on free floor; a loaded generation can start in either habitat. | Walls should affect where creatures move and what they sense while preserving the choice of founders. |

## Test plan

- Headless world tests check deterministic replay, safe placement, the obstacle senses, and motion at walls. The existing meadow fingerprint still holds.
- CLI tests run a loaded generation in the maze and reject an unknown habitat.
- A graphics readback checks that an interior wall and an open passage are visible. A matched-seed census measures the outcome for the two tribes.

## What and why

Evo can start with `--habitat maze` in the window, while filming, or in a headless run. Its walls affect sensing, movement and placement. A stored generation can be loaded in either habitat. The terrain option is part of the Evo playground tracked in #263.

## Verification

- Built `kinetra_evo_tests`, `kinetra_evo_presentation_tests` and `kinetra_evo` with the `dev` preset and graphics tests enabled.
- `ctest --preset dev -R '^kinetra_evo'` passed 63 tests, including the default world fingerprint, maze placement and senses, a long step against a wall, and loading a generation in the maze.
- Five Evo graphics and smoke tests passed with SDL offscreen and software Mesa. The maze readback shows both a wall and its open passage.
- clang-format 23.1.5, changed-file clang-tidy, the documentation, mathematics and input checks, and `git diff --check` passed.
- With seed 1 and both schools, Dotio had 58 living creatures in the maze and 77 in the meadow at 60 seconds. At 120 seconds the counts were 1 and 4. Both reached zero by 180 seconds. This single comparison records one run per habitat.

## Review notes

Reviewed placement, the long-step sweep, the unchanged meadow fingerprint and the common CLI path for a fresh or loaded generation. The maze changes starting positions through terrain-aware placement, so the comparison uses the same founders and the same seed. The two habitats apply the same rules for birth, food and energy.
