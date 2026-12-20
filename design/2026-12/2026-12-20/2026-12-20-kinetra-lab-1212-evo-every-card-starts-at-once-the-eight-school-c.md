# Evo: every card starts at once; the eight school cards leave the launcher

*Pull request [SMB-M87/Kinetra-Lab#1212](https://github.com/SMB-M87/Kinetra-Lab/pull/1212), merged 2026-12-20 from `feat/1199-evo-cards-start-at-once`.*

## Problem

Eight of Evo's eleven launcher cards first sent four founders to school behind a wait screen (AT SCHOOL natively, *PREPARING EVO* on the web, 8.9 s on a CI runner and longer on a phone). The user named that loading screen as the wait to remove (report in #1195, finding 1).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What leaves | The eight school cards, `launcher::SchoolWait` (`launcher/src/school_wait.cpp`, its header), the founders map in `start_evo`, the smoke run `launcher-evo-school` and the eight cards' stills | The issue's scope: the wait goes with the cards; a still without a card fails the stills test and `capture_stills.sh` would drop it |
| The launcher's Evo index | `EvoHabitat` is now `one_line, open_world, river`, the card order; each card maps to its `evo::Configuration` | Card index and configuration index are the same again, so `--habitat`, the cards and the capture tools agree |
| `--habitat` | Takes `one-line` (`ada-s-line`), `open-world` and `river`; the old names are an error | A name that opened a school world would bring the wait back by the command line and on the web (`?arg=--habitat`) |
| The EVO tile on the first page | Shows the ONE LINE still instead of MEADOW's | MEADOW's still left with its card; ONE LINE is the page's default card |
| `kinetra_evo` on its own | Unchanged: it still takes all its worlds; its menu (the launcher's Evo page) shows the three cards | Out of scope: "the old worlds' code beyond the cards" |
| Capture scenes | `study-evo`, `study-evo-debug` start OPEN WORLD; `evo-explain-brain` starts ONE LINE | Their worlds left the launcher; in the open world few grazers stay in view, so the brain scene uses one line, whose grazer sits in the middle |
| The tour's Evo part | Runs in ONE LINE: brain, school, the programmers' brain chapter (moved before the speed-up, while the first grazer is in view), food and mutation sped up with the ladder, then a line naming OPEN WORLD and RIVER. The maze-with-hunters and camps chapters and their claims ("Demo's tribe takes over", carts) are gone | They named worlds that left; the tour cannot click a card that is not there. Run to its end headless (126 s, 7564 frames) |
| `kinetra_evo_school` | Stays linked to `kinetra_sessions` | The capture tool and Evo's own executable still reach the school through it; dropping the link is a separate cleanup |
| #841 and #592 | Stay open, not closed here | The user's word of 2026-12-20 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every card starts its world at once, no wait session | `kinetra_graphics: Evo starts every card's world at once, with compiled-in founders and no school`: each card's session is an `evo::Session`, its configuration, habitat, settling and seed; OPEN WORLD equals the stored world, RIVER equals a river world of the stored graduates | graphics |
| Evo's page lists three cards in order | `kinetra_menu: Evo offers the three worlds…`, `Evo's page is a card per world that starts at once…`, `each of Evo's worlds shows its explain card on its card` | dev |
| The old names no longer start a school world | `kinetra_menu: --habitat names each…` checks the eight old names throw; `kinetra_launcher:habitat-unknown` lists `one-line, open-world or river` | dev |
| Each still has a card | `kinetra_menu: every card of a lab's pages shows its own still…`, `kinetra_capture: --stills renders a committed still…` | dev |
| The web smoke | `web_smoke.mjs` runs `--habitat open-world` in place of `--habitat meadow` | CI web |

## What and why

Closes #1199

The launcher's Evo page keeps ONE LINE, OPEN WORLD and RIVER, whose founders come compiled in, so every Evo card starts at once, natively, on the web and on a phone. Step 1 of the epic #1198 (direction C, [report in #1195](https://github.com/SMB-M87/Kinetra-Lab/pull/1195)).

## Release video

- **Title card** No loading wait: Evo's page has three worlds, and each starts at once
- **Plain narration** Open Evo from the launcher and pick any of its three worlds: the creatures are there at once, no school screen first. Film: launcher, EVO, OPEN WORLD, seed 42; the cut from the click to the running world is the point.
- **Programmer narration** The founders' brains come with the program (`evo::stored_schools()`, the stored open world), so the eight worlds that trained founders at start, and the wait session that hid it, left the launcher.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: rows of more than one area, launcher CMake and tests)

On head `a6b7062e86d6959b93c70ba13ade51151519a39f` (origin/main a277ddab merged in):

- `cmake --build --preset dev --target kinetra kinetra_menu_tests kinetra_demo kinetra_dotio kinetra_i4sim kinetra_evo kinetra_capture_tests kinetra_capture`, warning-free; `ctest --preset dev -R '(^kinetra_launcher:)|(^kinetra_menu:)|(^kinetra_capture)'`: 173/173 passed.
- `cmake --build --preset graphics --target kinetra_runtime_tests kinetra kinetra_demo kinetra_dotio kinetra_i4sim kinetra_evo kinetra_capture kinetra_capture_flash_tests`; under Xvfb `ctest --preset graphics -L graphics -R <verify_impact's regex>`: 46/46 passed.
- `kinetra_capture --tour /dev/null evo` under Xvfb: runs to its end, 7564 frames, 126 s; frames looked at (Evo's page, the brain panel on SAMI, the ladder at 8x).
- `kinetra_capture <dir> study-evo-debug evo-explain-brain`: both rendered and looked at.
- clang-format 23.1.5 `--dry-run --Werror` on the changed C++; `tools/tidy/tidy_changed.py --base origin/main`: 8 runs clean; `check_math.py`, Kinetra's `check_docs.py`, `check_copies.py`, `check_comments.py`: clean.
- Desktop and 390x844: [Evo's page, desktop 1920x1080](https://github.com/SMB-M87/Kinetra-Lab/blob/a6b7062e86d6959b93c70ba13ade51151519a39f/docs/sketches/1199/evo-page-desktop.png), [Evo's page, 390x844](https://github.com/SMB-M87/Kinetra-Lab/blob/a6b7062e86d6959b93c70ba13ade51151519a39f/docs/sketches/1199/evo-page-390x844.png), both from the `launcher-evo` capture scene (the phone one with the scene's size set to 390x844 locally, not committed). Every card then starts the same session natively and on the web: no wait session exists any more. No Emscripten in this container, so the web build and `web_smoke.mjs` run in CI's `web` job.

## Review notes

- Look first at `launcher/src/applications.cpp` (`evo_starts`, `start_evo`) and the tour's `evo_part` in `tools/capture/src/tour/tour_script.cpp`.
- The tour's Evo narration is shorter now; a later step of #1198 (PLAY, the large world) changes what it shows again.

### For the next worker

- Deleting a still from `launcher/previews/` leaves `build-*/launcher/still_files.h` stale in an incremental build (the custom command's file list is not in its command): delete that header before rebuilding, or the stills test fails locally.
- The open world is much larger than one screen: at the start only about 5 of its 100 grazers are in view, so a script that needs a grazer near the middle for a minute belongs in ONE LINE.
- `kinetra_capture --tour /dev/null evo` under `xvfb-run -a -s '-screen 0 1920x1080x24'` runs only the Evo part in under 3 minutes.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmMeY92g6S8W1Mt98r) · tester: started by the manager at Full · [orchestrator](https://claude.ai/code/session_01PNJvEkJZiZxN7g6V1k5yRi)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
