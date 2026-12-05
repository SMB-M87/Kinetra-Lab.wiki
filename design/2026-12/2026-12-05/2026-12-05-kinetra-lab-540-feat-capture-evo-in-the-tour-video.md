# feat(capture): Evo in the tour video

*Pull request [SMB-M87/Kinetra-Lab#540](https://github.com/SMB-M87/Kinetra-Lab/pull/540), merged 2026-12-05 from `feat/tour-evo`.*

## Problem

The tour of `v0.1.0` is the video that shows everything, so that later videos only have to show what is new. It showed the launcher, Demo, Dotio and i4sim, and named Evo in its last line only. Evo is the newest lab and the one with the most to explain: creatures that learn from the other labs' AI and then evolve, with hunters, calls, codes, duels and imitation. The launcher does not start Evo, which is a program of its own, so the tour had no way to show it.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the tour shows Evo | As a guest: a registration the tour's host holds and its menu does not list; `start_guest` shows it in place of the menu and `end_session` closes it, each behind a fade | The video shows the launcher as it is, with three rows, and says Evo is a program of its own. A row for Evo in the tour's menu would show a launcher that does not exist |
| Not a recording by Evo's own recorder | The tour plays Evo's real session with its pointer, captions, debug menu and inspector, as it plays the others | One look for the whole video, and the click on a creature that opens its brain is the explanation |
| Where the founders come from | The tool sends three pupils to the three schools, as `kinetra_evo --school all` does, with the capture seed | The same creatures as the program shows; it costs seconds at the start of each meadow and no frame |
| What it shows | Three chapters: the meadow in plain language (school, tribes, food, generations sped up), a part for programmers (32 senses, 12 hidden units, 3 outputs, 435 weights, mutation, school as gradient descent), then a maze with hunters, calls, codes, duels and imitation | The plain part first and a part to skip, as in every other part of the tour |
| A claim the picture must keep | The voice says Demo's tribe takes over the meadow; the script counts the tribes at that moment and stops the render when the meadow went otherwise | A change to Evo or its schools can change who wins; a video that says one thing and shows another must not be made |
| The corner label | `keep_corner_free` moves the chapter's name left of Evo's population graph | The voice points at that graph, and the label covered it |
| The description's length | Shorter chapter summaries, and plain titles under *What you see* | With three more chapters it passed YouTube's 5000 characters |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The tour has the part `evo`, and an unknown part is still refused | `kinetra_capture` doctest case and the argument check | Unit |
| The tour's guest is Evo with its two meadows, and a host accepts it after the launcher's applications | New doctest case | Unit |
| Title and description with the new chapters stay within the platform's limits | `test_tour_tools.py`, and the description of the full render | Unit, render |
| The Evo part plays: fades, pointer at each tribe, the sped-up meadow, the brain panel, the maze with hunters | Trial renders of the part, contact sheets of every line | By eye |
| Every spoken line fits its time in the whole tour | `capture_tour.sh` with the voice | Render |

## What and why

Closes #532

- **`Tour`** takes guests, starts one in place of the menu and closes it, and can keep the corner free.
- **`tour_script.cpp`**: the part `evo` with three chapters; the opening names four worlds; the closing line no longer has to mention Evo.
- **`tour_text.py`**: the title names Evo, the texts fit the limit.
- **`kinetra_capture_core`** links Evo's presentation and school privately.
- The chapter card gives way to a slide, which has the same text as its heading.

## Verification

- `ctest --preset dev -R '^kinetra_capture'`: 48 of 48 passed, with the new guest case and the argument check for an unknown part.
- `python3 -B -m unittest discover -s tools/capture/tests`: 19 passed.
- Two trial renders of the part (`kinetra_capture --tour - evo`, 156 s of video): every line's frame looked at on contact sheets, the lower right corner at full size. The first trial showed the corner label over Evo's graph and the pointer opening the brain panel too early; both are fixed in the second.
- The whole tour with the voice (`capture_tour.sh --version v0.1.0`): 53,381 frames, 14:50; all 88 lines fit their time at the voice's own pace (tightest 0.1 s); the description is 4921 of 5000 characters with 17 chapters. The guard on the meadow's winner passed.
- The parts before Evo are the render that was checked for #520, 6.55 s later: every chapter they share starts exactly that much later, and 38 frames across those chapters match the earlier video (SSIM 0.97 to 1.00; the two lowest pairs looked at side by side, same scene and pointer). The opening, the three Evo chapters and the closing were looked at on contact sheets, one frame per spoken line.
- The thumbnail from that video shows Demo, Dotio, i4sim and Evo.
- `clang-format-18 --dry-run --Werror` on the changed C++ files, `bash -n` on the two scripts, `check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py tools/capture`: clean.
- Not checked here: how the voice sounds on the new lines; the user judges that from the preview.

## Review notes

- The tool builds Evo's founders in a second place, next to `kinetra_evo`'s `main.cpp`; a change to the schools there does not reach the tour until both share one function (noted under the tool's open points).
- Evo's schools take seconds in a Release build and half a minute in Debug, so no unit test starts a guest; the render does.
- A part played alone differs from the whole tour in pointer and pauses; the guard on the meadow's winner ran in both.

Sessions: https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

---
_Generated by [Claude Code](https://claude.ai/code)_
