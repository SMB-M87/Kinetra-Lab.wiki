# feat(launcher): Evo is the fourth row, and the tour starts it there

*Pull request [SMB-M87/Kinetra-Lab#551](https://github.com/SMB-M87/Kinetra-Lab/pull/551), merged 2026-12-05 from `feat/evo-in-launcher`.*

## Problem

The launcher started three of the four labs. Evo ran only as `kinetra_evo`, a program of its own that the Windows zip did not hold, so someone who watched the tour of `v0.1.0` could try Demo, Dotio and i4sim from the download and Evo only from source. The tour showed it: every view of the launcher listed three rows, and the voice said that the fourth world "is not in the launcher". The capture tool worked around the gap with a mechanism of its own, guests of a `Tour`, and with a copy of the recipe that sends Evo's founders to school.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A row, or a program beside the launcher | Both: EVO is the fourth row, and `kinetra_evo.exe` goes into the zip | The user asked for the row after watching the preview. The other three labs have a row and a program of their own |
| What the row offers | Four habitats: a meadow or a maze, each without hunters or with eight. Every school; the hunters' founder is Demo's pupil | It is what `kinetra_evo --school all` gives, with `--habitat maze` and `--hunters demo`, and what the tour shows. One school alone, a duel, a creature's code, imitation, stored generations and a film take arguments that a page of rows has no place for; they stay on `kinetra_evo`'s command line |
| When the founders go to school | In the row's factory, at the first start of Evo; the registration keeps them for the run | About two seconds in a Release build. At the launcher's start, everyone would wait, also who never opens Evo. They follow from the seed alone, so keeping them changes no meadow |
| Who owns the list of habitats | The launcher (`launcher::EvoHabitat`) | The rows combine two of Evo's settings, the habitat and the hunters. Which combinations a menu offers is how the launcher starts Evo. Demo's scenarios and Dotio's difficulties are one setting each and stay the application's; the launcher's guide names the exception |
| The way back | HABITATS as the first button of Evo's settings panel | As SCENARIOS and DIFFICULTY: `SessionRequest::configurations`. In `kinetra_evo`, which has no page, the button ends the run, as it does in `kinetra_demo` |
| One recipe for the founders | `evo::school::founders()` in the school's library, used by `kinetra_evo` and the launcher | `kinetra_evo` and the tour each had it; the launcher would have been the third copy |
| The tour | Clicks the row and a habitat, leaves through HABITATS and LAUNCHER; the guests of a `Tour` are removed | The tour shows what the launcher does. The guests had no other user |
| A notice while the founders are at school | Not here: #550 | It needs a frame between the click and the session, which the engine's host does not draw |
| Evo's rift, which `main` gained while this was open (#552) | Not a row here: #553 | Which rows it gets, and whether they switch on learning from experience, is a choice of its own, and it would change the page of habitats in the tour once more |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The launcher lists four applications in `Variant` order, each with its own still | `kinetra_menu`: the order case with EVO, the stills pairwise distinct | Unit |
| EVO offers four habitats in the order of `EvoHabitat`, the meadow first | `kinetra_menu`: new case | Unit |
| A click on EVO opens its habitats and a click on one picks it, at three window sizes | `kinetra_menu`: the picking case, with Evo | Unit |
| Each habitat starts with the launcher's seed, three schooled tribes, and hunters where its row says; a wrong row throws | `kinetra_graphics`: new case | Graphics |
| The row's meadow is the one of the school's recipe by hand, also from kept founders | The same case: status after five seconds against `evo::school::founders()` and `evo::create_session()`, twice | Graphics |
| HABITATS shows on the panel's first button and asks for the configuration page | `kinetra_graphics`: the button case with Evo; it fails when the label is LAUNCHER | Graphics |
| `kinetra --variant evo` starts and draws 120 frames | `kinetra_smoke:launcher-evo` | Smoke |
| `kinetra_evo` prints and does what it did before the founders moved | Output of seven sets of arguments before and after: identical | Regression by hand |
| The founders' function: no school, a hunter that changes no grazer founder, a schooled founder as the recipe by hand | `kinetra_evo`: two new cases | Unit |
| The tour starts Evo from its row, shows both habitats and returns to the launcher; Demo's tribe still takes over the meadow | The whole tour rendered with its voice: the guard in the script, every line in its slot, the frames looked at | By eye, and the script's guard |
| The launcher's captures show four rows and Evo's still | `launcher`, `launcher-evo-habitats`, `evo-preview` recorded; the scene-list case | Unit, by eye |
| The zip holds `kinetra_evo.exe` and it needs only SDL2 and Windows libraries | The *Release* workflow dispatched on this branch | CI run |

## What and why

Closes #539

- **Launcher** (`launcher/`): `Variant::evo`, `EvoHabitat`, the registration with its four habitats and the founders it keeps, `--variant evo`, the still `previews/evo.rgba`.
- **Evo** (`labs/evo/`): `school/founders.h` with `grazer_founders()`, `hunter_founder()` and `founders()`, which `kinetra_evo` now calls; HABITATS in the session's settings panel.
- **Capture tool** (`tools/capture/`): the tour's Evo part goes through the launcher and the opening names four applications; `Tour` loses its guests; new scenes `evo-preview` (the row's still) and `launcher-evo-habitats`; `capture_media.sh` scales the fourth still.
- **Release** (`tools/release/`, `release.yml`): `kinetra_evo.exe` in the zip; the text of `v0.1.0` no longer sends the reader to the source for Evo.
- **Docs**: the launcher's and Evo's guides, the capture guide, the media guide, the architecture pages, the agent guide's layer table, the project README; a graphics row for the registrations in the verification table.

## Verification

- `xvfb-run ctest --test-dir build-graphics -R 'kinetra_menu|kinetra_graphics|kinetra_smoke|kinetra_launcher|kinetra_capture|kinetra_evo|kinetra_verify_impact'`: 182 of 182 passed, in a Release build with software rendering.
- The button case fails when Evo's button says LAUNCHER: tried with that label and the right request, the case stopped on the pixel of the label (`the button does not show its label`).
- `kinetra_evo` before and after the founders moved to `evo::school::founders()`: the output of seven sets of arguments (`--school` each and all, `--unschooled`, `--hunters demo` and `random`, two seeds) is the same, byte for byte.
- Starting Evo: `kinetra --variant evo --seed 42 --frames 30` takes 2.6 s in all in a Release build, the schools included.
- The tour's opening and Evo part rendered (`kinetra_capture --tour - opening evo`, 198 s of video). On contact sheets: the launcher lists four rows and shows Evo's still when the pointer is on EVO; the page of habitats; the meadow from the frame after the click; HABITATS in the settings panel, the page with the running habitat selected, the maze with hunters; HABITATS and LAUNCHER back to the list with EVO selected. The script's guard held: Demo's tribe takes over the meadow.
- The captures: `capture_media.sh build-graphics evo-preview launcher launcher-evo-habitats`; `launcher.png` shows the four rows.
- `check_docs.py`, `check_test_input.py` on `launcher/tests` and `tools/capture/tests`, `check_math.py`, `clang-format-18 --dry-run --Werror` on the changed sources: clean.
- `tools/tidy/tidy_changed.py --base origin/main`: clean on the 17 changed sources.
- The *Release* workflow dispatched on this branch ([run 47545320014](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/47545320014)): the cross-build links `kinetra_evo.exe`, which imports `kernel32.dll`, `msvcrt.dll` and `SDL2.dll` only, and the zip packages with it (9.2 MB). It published nothing, as on any ref but `main` and a tag.
- `main` gained Evo's tournaments (#549) meanwhile and is merged in: one conflict, in the tests paragraph of Evo's guide, which keeps both sentences. After the merge `kinetra_evo` builds and its argument, duel, generation and smoke tests pass (22 of 22); the guides that list what stays on `kinetra_evo`'s command line name the tournament.
- The whole tour rendered with its voice (`capture_tour.sh --version v0.1.0`, 34 minutes): 889 s of video, 88 spoken lines that each fit their slot, a description of 4872 characters (the platform takes 5000), and a thumbnail whose four moments still land on Demo, Dotio, i4sim and Evo. On contact sheets: the launcher with four rows at the opening and on the return from i4sim, Evo's still under the pointer, the page of habitats, both habitats, HABITATS in the settings panel; in i4sim's H crossing the four movers swap corners and park.
- `main` then gained Evo's rift and learning from experience (#552) and is merged in as well: one conflict, in `kinetra_evo`'s source, which keeps the habitat names of `main` and the founders function of this branch. On the merged tree the suites above pass (187 of 187). The tour's opening and Evo part rendered again: the same timings as before (the transcripts are identical), the guard held, and the frames show the same meadow and maze. `evo-preview`, `launcher` and `launcher-evo-habitats` recorded again are the committed files byte for byte, so the rift changed no meadow of the launcher's rows.
- This pull request's checks on the merged head: `linux (build)`, `linux (clang-tidy)`, `windows (UCRT64)` and `windows (CLANG64)` passed.

## Review notes

- The first start of Evo holds the window still for about two seconds (half a minute in a Debug build). Nothing on screen says why: #550.
- A habitat with hunters sends one more pupil to school, at the first such start: about one second more.
- `kinetra_graphics` grows by about eight seconds: the new case sends founders to school twice, once through the launcher and once by hand.
- Kinetra's shared-UI clip `ui-launcher` is recorded from Lab's launcher and still shows three rows in Kinetra's README. Its script now passes the fourth row; the GIF itself lives in Kinetra and is refreshed with the next Kinetra change that touches the launcher.
- The tour video of `v0.1.0` changes with this: its preview is rendered again from `main` after the merge.
- The rift and learning from experience are on `kinetra_evo`'s command line only; the guides say so and #553 holds the row.

Sessions: https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

---
_Generated by [Claude Code](https://claude.ai/code)_
