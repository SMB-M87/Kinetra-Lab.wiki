# refactor(capture): the general tour goes, the workflow renders a version's video

*Pull request [SMB-M87/Kinetra-Lab#1487](https://github.com/SMB-M87/Kinetra-Lab/pull/1487), merged 2026-12-23 from `refactor/1005-tour-goes`.*

## Problem

The general tour video is no longer published, but every change to the interface still breaks its script. The *Tour* workflow also falls back on it for every version except v0.2.0, so v0.3.0 would get a tour instead of its own video.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What is shared and stays | The recorder of the launcher's UI clips (`tour/` → `walkthrough/`, `Tour` → `Walkthrough`), the clip recorder, the pointer's path and the canvas; the voice, name pronunciations and WAV writer (`tour_voice.py` → `speech.py`) | `ui_clips.cpp` films with the first; v0.2.0's `speak.py` speaks with the second |
| What goes | `tour_script.cpp`, the narration, chapter cards, slides and captions, `--tour` and `--tour-format`, `tour_text.py`, `tour_thumbnail.sh`, the timing half of the voice, and their tests | Only the general tour used them |
| How a version is filmed | `capture_video.sh VERSION` runs `releases/<version>/film.sh BUILD OUTPUT VOICE`. Without that file it stops with one line, before anything renders | No version is hard-coded any more |
| v0.3.0 until #644 | Its new `film.sh` delivers the loose shots, and the draft calls them footage, not a finished video | The story, voice and edit belong to #644 |
| Names | *Tour* → *Video*, `kinetra-lab-tour*` → `kinetra-lab-video*`, the draft's section `tour` → `video` | They say what they are |
| Old names that are still read | The files of the releases v0.1.0 and v0.2.0, and the section `tour` in an existing draft | Copying a released video, or adding shorts to the v0.2.0 draft, would otherwise lose the video |
| The workflow's file name | `tour.yml` becomes `video.yml` in the last commit, after the run on this branch | GitHub starts a workflow by hand only when its file is on `main` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The UI clips do not change | Every frame before and after, by checksum | By hand |
| Every version folder can be filmed; a version without one says so and writes nothing | `test_video_tools.py` | Python |
| A film that writes no video, or fails, is an error | `test_video_tools.py` | Python |
| A draft with the old section name keeps its video | `test_video_tools.py` | Python |
| A run for v0.3.0 renders its footage | The workflow on this branch | By hand, done |

## What and why

Closes #1005

Refs #1262, #1322 and #1490: this finishes them too, and the orchestrator closes them at the merge.

The general tour is gone, and the workflow renders a version's own video. About 2,600 lines go, most of them the tour's script.

Two smaller things ride along. The headless build now runs the capture tools' Python tests, which need no compiled program. And CI's documentation check no longer fails when a pull request merges into `wiki` during a run (#1490).

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`)

At ab58230d, with `main` after #1500 merged in:

- `cmake --build --preset dev --target kinetra_capture_tests kinetra_capture kinetra_evo` and `ctest --preset dev -R '(^kinetra_capture)|(^kinetra_verify_impact$)'`: 41 of 41.
- `cmake --build --preset graphics --target kinetra_capture_reversi_tests kinetra_capture kinetra_capture_flash_tests kinetra_capture_motion_tests kinetra_evo` and `ctest --preset graphics -L graphics -R '(^kinetra_capture_reversi:)|(kinetra_capture_smoke)|(^kinetra_capture_flash:)|(^kinetra_capture_motion:)'`: 24 of 24.
- In a headless build tree, `kinetra_verify_impact` and `kinetra_capture_video_tools` pass.
- `tidy_changed.py`, clang-format, `check_math.py`, `check_docs.py`, `check_comments.py` and `check_logic_io.py`: pass.
- **The workflow, started by hand for v0.3.0:** [run 51229250850](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51229250850) passed in 9 minutes. It rendered the seven shots (1920×1080) into the unpublished draft *Video v0.3.0*, whose text calls them footage. A late frame of each was looked at.

CI on ab58230d had one failing test in `linux (build)`, `kinetra_ci_windows_watch`: `test_wiki_branch.py` spells out the fetch command that #1490 changes. Commit 221a04c2 updates that line.

At a95ea855, after the rename: the tests of `tools/ci`, `tools/verify`, `tools/capture` (Python), `tools/math_check` and `tools/tidy` pass, and so does `check_docs.py`. `check_copies.py` names only the renamed workflow's own job names.

Earlier, at 6cd94a1, before `main` was merged in: the five UI clips rendered with `main` and with this branch, 956 frames compared, none differ.

At 8ff134c5, after the tester: the script's fix for a left-over video. `ctest --preset graphics -R '^kinetra_capture_motion:'` (11 of 11), `kinetra_capture_video_tools`, `kinetra_verify_impact` and `kinetra_ci_windows_watch` pass, and `capture_video.sh v0.3.0` rendered all seven shots from start to end.

Not run: the workflow under its new name (GitHub starts it by hand only once the file is on `main`), the v0.2.0 film with its voice, and the whole dev and graphics suites (CI runs those).

## Review notes

- The renamed file's first run happens on `main`, after the merge.
- The headless build used to leave out all of `tools/capture`. A row in `tools/verify/impact.md` that names its Python tests then failed `kinetra_verify_impact` there, so those tests are now registered in every build.
- Kinetra's `release-review` skill (step 4) still tells the reader to download `kinetra-lab-tour.mp4` and its transcript. It needs a small change in Kinetra to `kinetra-lab-video*`; this session cannot write there, so the orchestrator places it.

### For the next worker

- **The review** (8ff134c5): no bug found, and three points about issues and texts, answered without a commit. The reviewer still has to confirm them.
- **What is left after the review:** 1. The merge, by the orchestrator. 2. One run of `video.yml` on `main` for v0.3.0, read to the end. 3. The writer, for the wiki pages named below.
- The notes for #644 are in a comment on that issue.
- Moving the film code into Evo itself is #1484.
- The wiki still describes the tour, among others in `Tools-capture`, `Tools-capture-releases-v0_2_0`, `Tools-release-versions`, `Work-ci`, `Work-agent-guide`, `Ci` (under `moved/`), `Tools-capture-video`, `Tools-capture-change`, `Work-ci-release` and `Releases-making`: work for the writer after the merge.

Sessions: [worker](https://claude.ai/code/session_01PNJvEm4Phz2L1wWm9odpcW) · [tester](https://claude.ai/code/session_01PNJvEnSYV1A3XoirzSbvfh) · [first worker](https://claude.ai/code/session_01PNJvEp3FKg5fcqd71fxSNY) · [reviewer](https://claude.ai/code/session_01PNJvEkLR6CpTH59VRutrAy) · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo)
Effort: 75.0k tokens written (≈ 115 pages) · 33.6M read · $10.69 at 2026-12 prices, 03:33 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm4Phz2L1wWm9odpcW","role":"worker","written":74978,"read":33579419,"usd":10.69,"model":"opus","at":"2026-12-23T03:33:09Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
