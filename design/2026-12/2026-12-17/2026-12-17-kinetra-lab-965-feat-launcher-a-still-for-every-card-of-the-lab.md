# feat(launcher): a still for every card of the lab pages

*Pull request [SMB-M87/Kinetra-Lab#965](https://github.com/SMB-M87/Kinetra-Lab/pull/965), merged 2026-12-17 from `feat/937-card-stills`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| PNG decoder | The launcher's own inflate and PNG reader (`launcher/src/png_reader.cpp`, about 350 lines), not zlib | The plan chose zlib, but the release's Windows zip is cross-built with MinGW without zlib and checks that the executables import only Windows libraries and `SDL2.dll` (`release.yml`). A small reader keeps every build as it is, the web one included, and needs no Emscripten flag |
| How a still is taken | `kinetra_capture --stills [name...]`: the card's configuration at seed 42, a few seconds in, the middle region of a window twice its size (four times for none), box-filtered by two to 480 × 270 | The labs draw their UI at the window's edges (toolbar, statistics, HUD bars, Dotio's map, Evo's census): the middle half holds none of it. i4sim fits its floor to the whole window, so its camera scale is multiplied by 0.55 after the fit to bring the floor into the middle; Space starts it past RUN. Per lab in `framing()` |
| Names | `launcher/previews/<lab>-<configuration words>.png` (`still_name()`); a sign ending a label is a word, so i4sim's `1680x960+` and `1680x960-` differ | One file per card, found by its card's own label; a new card fails `kinetra_menu` until `capture_stills.sh` gives it one |
| The four lab cards | Share a card's still: Demo's Doorway, Dotio's MEDIUM, i4sim's `1680x960+`, Evo's MEADOW | The looks the old lab stills had, without a second file per lab |
| The old `*-preview` scenes | Stay as docs/media screenshots; `capture_media.sh` no longer turns them into stills | Retiring them is step 6's (captures and docs) |

## What and why

Part of #937, step 4 of the plan in #950: every card on a lab's page shows a still of its own configuration, and the launcher decodes them at start. 35 stills (12 Demo, 3 Dotio, 11 i4sim, 9 Evo), 568 KB of PNG, where the four raw lab stills were 2 MB.

- `tools/capture/src/stills.cpp`, `include/capture/stills.h`: `still_cards()` (every card of the registrations that starts a configuration) and `write_stills()`; `main.cpp` adds `--stills`.
- `tools/capture/capture_stills.sh`: renders into `launcher/previews`, removes stills whose card is gone, rebuilds the capture tool.
- `launcher/EmbedPreviews.cmake`: embeds every `previews/*.png` as bytes in `still_files.h`; `launcher/src/stills.cpp`: `still()` decodes on first use and keeps one image per still; `applications.cpp` gives every card its still.
- Evo's worlds: stills of today's look only; Dotio's three difficulty cards plain (#941 builds on them).

## Release video

- **Title card** Every card shows its scene
- **Plain narration** Before you pick a scenario, a difficulty or a world, its card already shows what you will see.
- **Programmer narration** The stills are rendered from the real sessions at seed 42 by the capture tool, stored as PNG and decoded by the launcher's own small inflate, so no build gains a dependency.
- **Shot** Demo's page of twelve cards, then i4sim's page with the floors and showcases, at seed 42.

## Verification

- `cmake --build --preset dev` of the targets `verify_impact.py` names; `ctest --preset dev -R '(^kinetra_capture:)|(^kinetra_launcher:)|(^kinetra_menu:)|(^kinetra_capture)'`: 108 of 108 passed.
- `ctest --preset graphics` with the impact table's graphics regex and `kinetra_menu`: 71 of 71 passed.
- `tools/capture/capture_stills.sh` run a second time: every PNG byte-identical (software Mesa, seed 42).
- The reader against PIL's PNG files: RGBA with all four row filters (`optimize=True`), and stored blocks (`compress_level=0`): pixels identical.
- clang-format 23.1.5 `--dry-run --Werror` on the changed C++ files; the Clang syntax check with `-Wconversion -Wsign-conversion -Werror` on the new sources; `tidy_changed.py --base origin/main`: clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main` (it lists the `*-preview` scene names, which still exist as screenshots).

## Review notes

- A tester session adds durable tests on this branch before the review (Kinetra#401).
- Look at `launcher/src/png_reader.cpp` (bounds: the inflated size is fixed by IHDR and checked, every chunk's CRC and the Adler-32 are checked) and at `framing()` in `tools/capture/src/stills.cpp`.

### For the next worker

- Stills come from `tools/capture/capture_stills.sh`, never by hand; a new card or a renamed configuration fails `kinetra_menu:every card of a lab's pages shows its own still...` until it is run.
- i4sim fits its floor in the first frame it *draws* after loading, not on a step: a camera change before that `render()` is overwritten.
- Step 6: the `*-preview` scenes and their rows in `docs/media/README.md` no longer feed the launcher and can go; `kinetra_capture_tests` no longer checks their size.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoVgHHnnYCdGy6SC74) · [manager](https://claude.ai/code/session_01PNJvEoLcpoB7GBTfSTuxKg)

Effort: 87.2k tokens written (≈ 134 pages) · 37.0M read · $10.93 at 2026-12 prices, 23:24 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoVgHHnnYCdGy6SC74","role":"worker","written":87215,"read":37002390,"usd":10.9334285,"at":"2026-12-17T23:24:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
