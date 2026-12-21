# fix(inspector): a finger drag scrolls the inspection card on a phone

*Pull request [SMB-M87/Kinetra-Lab#1224](https://github.com/SMB-M87/Kinetra-Lab/pull/1224), merged 2026-12-21 from `fix/1170-inspection-card-motion`.*

## What and why

Closes #1170

**Cause (a loss, not a choice).** Kinetra's `InspectorView` caps the inspection card at half the screen's height (`inspector_area`). Until Kinetra#642, it scrolled what did not fit only by the mouse wheel or a pinch. A one-finger drag did nothing, so on a phone the groups below the fold could not be reached. The card already drew a scrollbar, so the layout meant to scroll; touch could not drive it.

Measured through Dotio's real session at phone size (viewport in CSS pixels, as the web build's `SDL_GetWindowSize` gives it):

| Lab, viewport | Lines shown | Visible |
| --- | --- | --- |
| Dotio, 390x844 upright | 21 of 21 | all |
| Dotio, 844x390 on its side | 11 of 21 | MOTION cut after its first rows |
| i4sim, 844x390 on its side | at most 11 | STATE (10 lines or more) fills it; MOTION gone |

The i4sim case matches the user's report ("only general information and details"). The full analysis and patch are in [the issue's comment](https://github.com/SMB-M87/Kinetra-Lab/issues/1170#issuecomment-7899750741).

**Fix.** It is in Kinetra: SMB-M87/Kinetra#642 (merged at `395aa5275d5109ea1c3ba7a0a563b6ee0c16a79e`). A one-finger drag that begins on the card scrolls it with the finger, once the finger has moved past the tap slop; a drag begun beside the card scrolls nothing.

The `lab-pointer` workflow's #1223 recorded that Kinetra commit in Lab and has merged; this pull request merges `main` in and adds what Lab needs to prove the fix on a phone on its side (844x390). In each lab the card's rows are read as pixels with the game frozen (`advance(0, …)`), so only a scroll can change them. Each file has local helpers `card_rows` and `finger_drag`:

- **Dotio**, two tests:
  - A finger drag begun beside the enemy's card leaves its rows as they were; one begun on the card scrolls them, and the enemy stays selected.
  - A drag reaches the line the wheel ends at (the card's last), and a drag down returns to the first.
- **i4sim**, one test: a mover tapped with a finger in `corridor-passing` gets a card that a drag scrolls. The card stays open, the floor's camera does not pan, and a drag down returns to the first line.
- **Demo**, one test: an agent tapped with a finger gets a card that a drag scrolls down and back.

Each test fails on Kinetra 4fd4c3a and passes on 395aa52. The tester's report gives a mutation that fails each of its tests.

## Release video

- **Title card:** The inspector scrolls under your finger.
- **Plain narration:** On a phone on its side, an agent's card is too short for everything it knows. Drag it up with a finger, and its motion comes into view.
- **Programmer narration:** The card caps its height at half the screen. Its overflow used to scroll only by the mouse wheel or a pinch. A one-finger drag that begins on the card now scrolls it with the finger, and a drag beside it still pans the world.
- Shot: i4sim `corridor-passing` on a phone on its side; tap a mover, then drag its card up until MOTION shows.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area: the Kinetra pointer, Dotio's and i4sim's presentation)

- `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
- `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places.
- `python3 external/Kinetra/tools/check_comments.py --root . --base origin/main`: exit 0.
- `cmake --build --preset graphics --target kinetra_demo_presentation_tests kinetra_demo kinetra_dotio_presentation_tests kinetra_dotio kinetra_i4sim_presentation_tests kinetra_i4sim`: no warnings.
- `ctest --preset graphics -L graphics -R '(kinetra_demo_graphics|kinetra_smoke:demo)|(kinetra_dotio_graphics|kinetra_smoke:dotio)|(kinetra_i4sim_graphics|kinetra_smoke:i4sim)'` (offscreen SDL): 154 of 154 pass.
- The four #1170 tests on Kinetra 4fd4c3a: each fails.
- clang-format 23 `--dry-run --Werror` is clean on the three test files.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 3 files clean.
- Kinetra's own checks ran on the same patch before Kinetra#642 (the engine's graphics suite 83 of 83, its dev runtime suites 448 of 448) and in that pull request's CI.
- `check_math.py`: not run, since nothing under `labs/*/src` or `labs/*/include` changes.

## Review notes

- The tests read the card's rows by pixels because the scroll offset is private to `InspectorView`. The `+26`/`-2` offsets keep the title bar and the scrollbar out of the capture.
- Review round 1 (should fix): the copied capture, drag and i4sim set-up now live in file-local helpers. i4sim's two tests are one, built on `corridor_session()` and `card_rect`, and it selects the mover by `touch_tap`. The checks that copied `InspectorView`'s private 13-pixel line height are gone; a change of the rows alone proves the scroll.

### For the next worker

- The web page (smb-m87.github.io) is not reachable from a session. At phone size, a headless `kinetra_lab::Session` with `camera.viewport = {844, 390}` and the explain registry's `*.inspector.panel` rect reproduces the layout.
- The window size is in CSS pixels on the web build, so 390x844 and 844x390 are the right sizes.
- A Kinetra fix from a Lab worker: `add_repo` with push was refused. The orchestrator had the patch posted on the issue for a Kinetra worker.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmn7SsAnpk6sQSkfRy) · [tester](https://claude.ai/code/session_01PNJvEotQmWHQtXXAWanTmq) · [orchestrator](https://claude.ai/code/session_01PNJvEoGToExEumGNmuZGRn)

Effort: 74.0k tokens written (≈ 114 pages) · 28.4M read · $8.72 at 2026-12 prices, 03:45 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmn7SsAnpk6sQSkfRy","role":"worker","written":74036,"read":28381037,"usd":8.71802752,"model":"opus","at":"2026-12-21T03:45:16Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
