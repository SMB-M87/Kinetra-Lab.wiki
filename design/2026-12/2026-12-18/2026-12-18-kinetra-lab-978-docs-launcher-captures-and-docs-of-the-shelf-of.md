# docs(launcher): captures and docs of the shelf of cards (#937 step 6)

*Pull request [SMB-M87/Kinetra-Lab#978](https://github.com/SMB-M87/Kinetra-Lab/pull/978), merged 2026-12-18 from `feat/937-captures-and-docs`.*

## What and why

Part of #937: step 6, the last, of the plan in #950. The plan pull request #950 merges after this one and closes #937 (the manager's brief); the Kinetra remainder below is the manager's own Kinetra docs pull request, which it starts from Lab main after this merge. The launcher is a shelf of picture cards since steps 1 to 5 and 3b; its screenshots and the docs still showed the old list with LEARN, PLAY and BUILD.

- **Captures.** `launcher.png`, `launcher-demo-scenarios.png`, `launcher-difficulty.png` and `launcher-evo.png` re-captured as cards; `launcher.png` now rests the pointer on DEMO, so its overlay shows. Evo's `launcher-evo-play.png` and `launcher-evo-learn.png` are gone with their pages. The `*-preview` scenes (`demo-`, `dotio-`, `i4sim-`, `evo-preview`) and their images go too: stills come only from `capture_stills.sh` (#965). Evo's reference now shows `launcher/previews/evo-meadow.png` where it showed `evo-preview.png`.
- **Docs.** Demo's, Dotio's and Evo's READMEs, the root README, `docs/scenes.md` (no SAVE AS FILE or MY SCENES in the launcher until the `+` card, #919: start from an example and `--scene`), `docs/launcher-overlays.md` (the application list as cards, Evo's page, not its PLAY page), `docs/media/README.md`, `tools/capture/README.md` and Evo's UI study.
- **Left from earlier steps:** `start()`'s doc comment in `runtime_tests.cpp` back above `start()` (#958); `--scene` keeps its still and is on no card, said in the launcher README, `launcher-overlays.md` and the media README (#969); the `kinetra_menu` row names the gamepad's A and B closing MY DATA's notices, and the MY DATA section says that code casting a session a registration created looks through `WithMyData::lab()` with `Options::my_data` (#975). The mockup screenshots `2026-12-16-launcher-cards-*` live on #950's branch and stay.
- **Web page.** `tools/web/web_smoke.mjs` gets a card check in a 1920 x 1080 page: each of the first page's four pictures shows its still, and on Demo's page the overlay of the card under the pointer plays. CI's `web` job runs it; this session could not run a web build (no Emscripten, artifact downloads blocked).

## Release video

- **Title card:** Pick a lab by its picture.
- **Plain narration:** The launcher shows every lab and every scenario as a card with a picture; resting on one plays it in a larger window, with a line on what it shows.
- **Programmer narration:** The overlay is a second session of the same configuration, stepped with the menu and drawn into a rectangle of the window.
- **Film:** the first page, the pointer resting on DEMO, its page, the pointer moving over CROSSING and DOORWAY with the overlay playing, START. Seed 42.

## Verification

Lab block: `verify_impact.py`'s targets built in `dev` (`kinetra_capture_tests kinetra_evo_tests kinetra_evo kinetra kinetra_capture`) and `ctest --preset dev-fast` on its regex; graphics `kinetra_runtime_tests kinetra kinetra_capture kinetra_capture_flash_tests` and `ctest --preset graphics -L graphics` on its regex: 31/31 passed. clang-format 23 clean on the changed C++; `tidy_changed.py`: 4 runs clean; `check_math.py`: nothing new; `check_docs.py`: all links resolve; `check_copies.py`: exit 0, its one note is the blueprint `1680x960+`, which still exists (only its preview row left the media README). `node --check` on `web_smoke.mjs`; the card check itself runs first in CI's `web` job.

## Review notes

- Kinetra's `docs/media/ui-launcher.gif` is from 2026-12-11 and still shows the list, and Kinetra's README and media README describe "sections Learn and Play". `capture_media.sh build-graphics ui-launcher` renders the new GIF (done here, 516 KB), but this session has no push access to Kinetra: the manager re-runs it from Lab main after this merges and updates both texts in a Kinetra docs pull request.
- The web card check's rectangles are measured on `launcher.png` (1920 x 1080, `MenuLayout` scale 2); a change of `MenuLayout` moves them.
- Tester (def6ff2): a test that every image in Lab's `docs/media` has a scene or a row of its own. Its findings: the card check's viewport (fixed in a142d42, `setViewportSize`; CI's `web` job now passes all three card checks) and two stale lines in the media README (fixed in a0742db). Its note that DEMO's overlay covers the DOTIO card's name in `launcher.png` is layout B's overlay growing over its neighbour, as designed in steps 1 and 2; the picture keeps it so a reader sees the overlay.
- `evo::school_summaries()` no longer has a page in the launcher (only its tests use it); left in place, its README row says so.

### For the next worker

- Artifact downloads (`blob.core.windows.net`) are blocked from a session, so the web build can only be checked through CI's `web` job.
- `launcher-demo-scenarios` opens on Demo's last page (TERRAIN focused), as the page does.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkr1KbRqc6xKLNvfBL) · [manager](https://claude.ai/code/session_01PNJvEoLcpoB7GBTfSTuxKg)

Effort: 46.0k tokens written (≈ 71 pages) · 27.9M read · $7.91 at 2026-12 prices, 05:00 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkr1KbRqc6xKLNvfBL","role":"worker","written":46009,"read":27949638,"usd":7.90904096,"at":"2026-12-18T05:00:15Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
