# docs(evo): show the maze in the Lab gallery

*Pull request [SMB-M87/Kinetra-Lab#513](https://github.com/SMB-M87/Kinetra-Lab/pull/513), merged 2026-12-05 from `docs/evo-maze-preview`.*

## What and why

The main README now has an Evo section with an eight-second GIF from the app's own recorder. It shows the two school tribes foraging and reproducing in the maze over 96 simulated seconds. The media guide records the capture command so it can be refreshed.

## Verification

- Recorded on the maze merge with seed 1, both schools and offscreen SDL with software Mesa.
- Decoded all 161 frames at 640 × 400 and inspected frames from the start, middle and end.
- The capture gallery test `every scene has its file in its docs/media and media guide, and every clip is in its README` passed.
- The documentation and copies checks and `git diff --check` passed.

## Review notes

The README uses a relative URL to the committed GIF. The capture guide distinguishes Evo's recorder from the existing gallery tool.
