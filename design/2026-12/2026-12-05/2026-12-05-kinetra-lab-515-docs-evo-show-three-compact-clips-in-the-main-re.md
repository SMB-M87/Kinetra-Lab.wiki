# docs(evo): show three compact clips in the main README

*Pull request [SMB-M87/Kinetra-Lab#515](https://github.com/SMB-M87/Kinetra-Lab/pull/515), merged 2026-12-05 from `docs/evo-wiki-gifs`.*

## What and why

Show three Evo captures in the main README alongside the other labs. The meadow and maze use the same seed and all three schools. A third clip shows the brain inspector for the i4sim tribe in its own maze. The media guide lists which clips to refresh and gives the recording and encoding commands. Part of #263.

## Verification

- `ctest --test-dir /workspace/scratch/kinetra-evo-build -R '^kinetra_capture|^kinetra_evo|^kinetra_smoke:evo' --parallel 2 --output-on-failure` passed all 108 tests with offscreen SDL and software Mesa, including the capture smoke test.
- `python3 external/Kinetra/tools/check_docs.py`, the copy check and `git diff --check` passed.
- Decoded all three 640 × 400 loops and inspected their first, middle and last frames. Running the media guide's capture and encoding commands again produced byte-identical copies on the same machine.
- The wiki publisher's dry run selected the project overview and media guides.

## Review notes

The three GIFs total 3.6 MB at 10 fps. Replacing the previous maze GIF brings the current gallery's net increase to 1.3 MB. The captures use Evo at `2acf93a`.
