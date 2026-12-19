# feat(dotio): a killcam of the last five seconds in the end card

*Pull request [SMB-M87/Kinetra-Lab#1116](https://github.com/SMB-M87/Kinetra-Lab/pull/1116), merged 2026-12-19 from `feat/477-killcam`.*

## Problem

A Dotio player who dies sees the end card of #476 and has no way to see how they died. The killcam plays the run's own last seconds again on the end screen (part 2 of #477; the replay is part 3). The 2026-12-18 decision puts it on the snapshot and state fingerprint of SMB-M87/Kinetra#426, which Dotio already implements (`dotio::store_snapshot`, `restored_snapshot`, `Application::fingerprint`).

### Sketches (real engine frames of a death, seed 42, medium)

| Sketch | What it does |
| --- | --- |
| [A. In the card](https://claude.ai/artifact/N8AvVfMxGGwp1nP9JePQpQ) (**chosen**) | The end card grows one row: a killcam panel loops beside the health line of the same seconds, with a playhead on the line. The world behind stays frozen at the death. |
| [B. Before the card](https://claude.ai/artifact/RTKcxem9bBvnh3B5ZMJ2F6) | The killcam plays once full screen between black bars, skippable; then the end card with WATCH AGAIN. |
| [C. Behind the card](https://claude.ai/artifact/YGKbHsySXrTLAKvbuK1jCy) | The killcam loops behind a smaller end card in the corner. |

## Decisions

*Seen by the user: sketch A, the killcam in the end screen's card ([sketch A](https://claude.ai/artifact/N8AvVfMxGGwp1nP9JePQpQ)), on 2026-12-19* (form, 21:14 UTC; B and C not chosen). Length: 5 seconds, the user's choice in the same form. Snapshot re-run: decided by the orchestrator, as proposed.

| Decision | Choice | Why |
| --- | --- | --- |
| Snapshot re-run or ring of drawn states | **Snapshot re-run** | A re-run draws a restored `Application` with Dotio's own world drawing, and the fingerprint proves it is the run's own: at the death the re-run's `Application::fingerprint()` must equal the live run's, else no killcam is shown. A ring of drawn states needs its own drawing path and proves nothing. |
| Length | **5 s** | The user's pick; it is the span of the card's health line, so the killcam and the line show the same seconds. A death within 5 s shows the whole run, labelled KILLCAM, THE WHOLE RUN, and the playhead starts where the run started on the line. |
| Card layout | Kinetra's `ui::EndSeries` gets an optional `EndView` beside its plot and a `marker` playhead (SMB-M87/Kinetra#585); Dotio draws the world into the view with the existing `Runtime::draw_into` | A place beside a plot and a playhead are no game rule, so they go to Kinetra; on a narrow card the view stands above the plot. This pull request records #585's branch and merges after it. |
| Where the killcam lives | `dotio::Killcam` in the logic (`labs/dotio/src/killcam.cpp`), headless; the session feeds it and the presentation draws it | Logic stays headless; nothing is saved, so no `kinetra_lab_storage`. |
| What a frame keeps | `FrameInput`: the commands, the viewport, the ticks the frame ran, ghost and invulnerable. `Application::advance` now computes the ticks from its clock and calls `run_frame(FrameInput)`, which the killcam calls too | `advance` does world work outside the tick (`stream_around_player`, `stream_enemies` on the viewport and ticks); one code path for play and re-run. A refactor commit, before the behaviour change. |
| Snapshot ring | One in-memory snapshot every 60 ticks; keep the newest whose tick is at most 5 s before now, and those after it (at most 7); frame inputs older than the oldest kept snapshot are dropped | Bounded memory. Measured in Release: a snapshot is about 600 KB of text and 1.8 ms to store, so about 4 MB and one 1.8 ms frame per second. |
| Proof at the death | `Killcam::start` restores the chosen snapshot and runs the frames to the death once before showing anything (about 25 ms in Release, at the start of the 1 s slow-down) | A mismatch shows the card as before, never a wrong replay. |
| What breaks the proof | A change to the world between frames: a debug teleport or ghost move, a balance change from the settings, or a test's `end_round` | Each shows no killcam; the existing tests that end a round with `end_round` keep their card as it was. |
| Pace and loop | The re-run plays its ticks at real time, holds 0.6 s on the death, and starts again; it pauses while the settings panel is open | The death is the end of the live ticks; the slow-down comes after it. |
| Panel look | As sketch A: a KILLCAM chip in the danger colour, a progress bar along the bottom, the world at a zoom that shows 60 % of the game's width, without the HUD; the view is drawn once the card has faded in | Sketch A. |
| The end screen's explain card | Names the killcam | The card explains everything on the screen. |
| Capture scene `dotio-end-screen-clip` | Sets the wait at death and the low health before the first frame, not after the warm-up | Set after the warm-up, they are a change between frames and the killcam refused the clip; now it can be filmed. |
| Run record of SMB-M87/Kinetra#427 | Not used | The killcam needs no file; the record belongs to the replay (part 3). |
| Mathematics | None in Lab | `check_math.py`: nothing new. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| They are the run's own last seconds | `kinetra_dotio_snapshot`: "the killcam re-runs the run's own last five seconds up to the death tick": three seeds, deaths before and after 5 s, frames of 1, 2 and half a tick; the re-run ends at the end of the death's frame with the live fingerprint | dev |
| The window | Same case: the first tick is 5 s before the death, or 0 for a shorter run | dev |
| The loop | "the killcam plays again from its first tick after a short hold at the death" | dev |
| Bounded memory | "the killcam keeps a bounded ring of snapshots however long the run"; "a long pause adds no frames to the killcam's log, and the death after it still re-runs": 144 × 60 paused frames with a moving aim and viewport, then a death that still re-runs | dev |
| A mismatch shows nothing | "a death the re-run cannot reach shows no killcam"; "a cleared killcam, or one that saw no frame, has nothing to show" | dev |
| Refactor keeps the game | The recorded replays of `kinetra_dotio_control` and every other Dotio suite, unchanged | dev |
| The card | `kinetra_dotio_end_screen`: the view beside the health line with its labels, the playhead's walk, the view inside the card and clear of the seed, LAUNCHER and PLAY AGAIN at desktop and phone sizes, the camera | dev |
| On the end screen | `kinetra_dotio_graphics`: "a Dotio death plays its last seconds again in the end card, and a new run clears it": a real death, the playhead walks, the chip is drawn; after PLAY AGAIN a death the re-run cannot reach has no killcam | graphics |
| The view and playhead in Kinetra | SMB-M87/Kinetra#585's own tests | dev, graphics |
| It can be filmed | `kinetra_capture <dir> dotio-end-screen-clip`, looked at frame by frame | by hand |

## What and why

Part of #477

When the player dies in Dotio, the end card plays the last five seconds again in a panel beside the health line of the same seconds, with a playhead on the line. The killcam re-runs the world from an in-memory snapshot with the frames' own inputs, and the state fingerprint at the death proves it is the run's own.

## Release video

- **Title card** A killcam of the last seconds
- **Plain narration** When you die, Dotio plays your last five seconds again in the end card, next to your health in those seconds, so you see the arrow that got you.
- **Programmer narration** Dotio keeps a snapshot of its world every second and the inputs of every frame; at a death it restores the one from five seconds before and runs the same inputs again, and the state fingerprint at the end of the death's frame proves it is the same run.
- Film: `kinetra_capture <dir> dotio-end-screen-clip` (seed 42, medium); the killcam loops in the card for its last four seconds.

## Verification

Risk level: Full (`verify_impact.py`: dotio presentation, capture, runtime and the public header via the pointer).

- `python3 tools/verify/verify_impact.py --run --graphics`: every command passed (Lab dev 332 tests, graphics 72, Kinetra dev 368, Kinetra graphics 68), except `kinetra_capture_release_stream` and `_energy`, which need `kinetra_evo` built; built, both pass.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new.
- clang-format 23 `--dry-run --Werror` on the changed files; `make_cards.py --check`; `tools/tidy/tidy_changed.py --base origin/main`: 10 runs clean.
- Release measurements: a snapshot 600 KB, 1.8 ms to store; the proof at the death about 25 ms.
- Looked at: frames of `dotio-end-screen-clip` show the card of sketch A with the killcam playing.

## Review notes

- SMB-M87/Kinetra#585 is merged; the pointer records its merge e5a917d3 on Kinetra `main` (3c3ea649), whose tree is the same as the reviewed 9532d4fb.
- The pointer also brings Kinetra `main`'s 35377b94 (sound cast fix).
- Review round 1 (reviewer session, effort medium): one should-fix, the frame log grew while paused; fixed in 5b5c06d5 with a test. Round 2: ready to merge.
- Check: seam, 141740 tokens, 3 findings (all nits; approve; [comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1116#issuecomment-7876136788)). It read `run_frame` and every caller of `advance` (Dotio's session, `main.cpp`, `control.h`, Evo's Dotio teacher, the web loop through Kinetra's frame loop), and the `EndView` contract (data only, the caller draws inside the rect after `end_screen`; old callers get no view and `views` has one entry per section). Its nits, left open:
  - During the card's fade-in, Kinetra draws the view's empty frame and the label while Dotio draws the killcam only at opacity 1, so an empty KILLCAM box shows for the fade's length. It needs Kinetra (`draw_into` clears its inset with `glClear`, which the renderer's opacity does not fade): filed as SMB-M87/Kinetra#586 for v0.3.0, with the Lab half in its scope.
  - The cost of the proof (25 ms) and of a snapshot (1.8 ms) was measured in a native Release build, not in the web build.

### For the next worker

- Anything that changes the world between two frames, or inside `Application::advance` but outside `run_frame` (the debug teleport and ghost pan, for example), breaks the killcam's proof; put such changes in `run_frame` or accept that the killcam is refused.
- The sketches are composed from real frames of `dotio-end-screen-clip` with the scene's lead and health raised locally.
- `make_cards.py` writes lines that clang-format 23 must not break: keep a card's `what` under about 95 characters.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmJXWTuk6zjDQUFqKq) · [tester](https://claude.ai/code/session_01PNJvEmbtXsxHUwV8Xmz2xY) · [orchestrator](https://claude.ai/code/session_01PNJvEpQR3r2sdmt4QKKZ4H)

Effort: 202.4k tokens written (≈ 311 pages) · 69.4M read · $21.88 at 2026-12 prices, 23:00 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmJXWTuk6zjDQUFqKq","role":"worker","written":202445,"read":69419192,"usd":21.883,"model":"opus","at":"2026-12-19T23:00:58Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
