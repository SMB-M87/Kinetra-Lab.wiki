# docs: three videos in the README, Evo in v0.2.2 colors, touch on phones

*Pull request [SMB-M87/Kinetra-Lab#849](https://github.com/SMB-M87/Kinetra-Lab/pull/849), merged 2026-12-11 from `docs/842-readme-videos`.*

## What and why

Closes #847
Part of #842

Step 1 of the [plan in #848](https://github.com/SMB-M87/Kinetra-Lab/pull/848): the root README showed only the newest of three videos, described Evo in the colors v0.2.2 replaced, and said phones wait for touch controls that v0.2.2 shipped.

- **Videos.** The README shows all three, oldest first, as a row of thumbnails linked to `https://youtu.be/<id>` with a one-line caption each. The first tour's thumbnail comes back from the history (`d91a023`) as `kinetra-lab-tour-2026-11-thumbnail.png`; the v0.1.0 tour's thumbnail is renamed `kinetra-lab-v0.1.0-thumbnail.png`, so the next tour render, which writes `kinetra-lab-tour-thumbnail.png`, cannot replace an older video's picture. The media guide, the capture guide and step 7 of a version now say that a new video appends its `kinetra-lab-<version>-thumbnail.png`.
- **#847.** Evo's text and alt texts say orange (Demo), sky blue (Dotio) and green (i4sim), hunters' rings orange; the five Evo clips are recorded again with the media guide's recipe and show the new palette and the census panel. The Quick start and the release guide say what a phone can do: play by touch, add the page to the home screen, run it offline; CI tests the page only in desktop Chromium.
- **Readability.** The cloud setup, CI and test reference move from the README to the agent guide's [Verification in Lab](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.agents/README.md#verification-in-lab) (the plan's home for them), keeping every fact; the README keeps two short paragraphs and links. The settings-panel paragraph becomes a link to `docs/launcher-overlays.md`, Evo's LEARN/PLAY paragraph a link to `labs/evo/README.md#run-it`, "loadscreen" becomes "blueprint screen", and the layout tree lists every `tools/` directory. The media guide's tour part (local render, its files, checking and uploading) moves to its home, the capture guide's [tour video](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/capture/README.md#the-tour-video).

## Verification

Docs level:

- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve in 48 Markdown files.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: exit 0; every removed name it lists is still named in the page it moved to.
- The gallery test's rule checked by script (no graphics build here): every clip path of `main`'s README is still in the README, and every file in `docs/media/` is listed in the media guide.
- The Evo clips: `kinetra_evo` built with the `release` preset, the five `record_evo` lines run headless; late frames of each checked by eye for the captions (census counts, orange rings, the selected green creature, the chronicle).

CI builds in full, because the change touches `README.md` and `docs/media/` (tests read them).

## Review notes

- **Not refreshed:** `docs/media/evo-preview.png`, the launcher's Evo still, still shows red, blue and gold. Refreshing it rescales the launcher's embedded still, which is a code change outside this docs step; its media-guide row now says so.
- **Captions changed with the clips:** in the new meadow run Dotio's tribe dies out, and the camps clip ends with huts, a field and the wheel but no cart, so those captions now say that.
- `tools/capture/tour_thumbnail.sh`'s comment still calls its default output "the README's" thumbnail; true for a new render until step 7 renames it. Left alone, since step 1 changes no scripts.
- The media guide's table cells are still long paragraphs apart from the rows this step touched.

**For the next worker**

- No README anchor changed: the headings are the same; `#tests-and-resources` and `#quick-start` are shorter. The README now links `docs/launcher-overlays.md` and `.agents/README.md#verification-in-lab`, so keep those anchors.
- The agent guide's Verification in Lab grew by five bullets (graphics and smoke runs, local sanitizers, selecting tests, `tools/build.sh`, cloud setup). Step 2 may want to move them to a developer page if the agent guide must stay short.
- `i.ytimg.com` is refused by this environment's network; old media is reachable through `gh api repos/<repo>/contents/<path>?ref=<sha>` with `Accept: application/vnd.github.raw`.
- A release build of `kinetra_evo` takes about 6 minutes here, and the five clips under a minute in parallel.

Sessions: [worker](https://claude.ai/code/session_01PNJvEn12aYBFoAipAtdJYJ) · [manager](https://claude.ai/code/session_01PNJvEmpY3b6gPCuGTcqPKi)

Effort: 43.6k tokens written (≈ 67 pages) · 13.9M read · $4.70 at 2026-12 prices, 17:03 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn12aYBFoAipAtdJYJ","role":"worker","written":43553,"read":13900005,"usd":4.70087078,"at":"2026-12-11T17:03:30Z"} -->

https://claude.ai/code/session_01PNJvEn12aYBFoAipAtdJYJ

---
_Generated by [Claude Code](https://claude.ai/code)_
