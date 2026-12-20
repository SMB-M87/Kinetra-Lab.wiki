# feat(dotio): replay a run in a replay studio, with download and upload

*Pull request [SMB-M87/Kinetra-Lab#1126](https://github.com/SMB-M87/Kinetra-Lab/pull/1126), merged 2026-12-20 from `feat/477-dotio-replay`.*

## Problem

A Dotio run is gone when it ends: the killcam shows its last five seconds once, and nothing else of it can be watched again, kept or sent to someone. Part 3 of #477: a finished run is played again from its record and shows the same run, on the desktop and the web, with download and upload, and a replay of another version or a damaged one refused or warned.

## Decisions

The plan is in the [worker task comment](https://github.com/SMB-M87/Kinetra-Lab/issues/477#issuecomment-7876794256) and its [update for sketch C](https://github.com/SMB-M87/Kinetra-Lab/issues/477#issuecomment-7877109353); its answers 1 to 7 stand as decisions (orchestrator, 2026-12-19). The engine part is SMB-M87/Kinetra#589, which merges first.

| Decision | Choice | Why |
| --- | --- | --- |
| How a replay is played | The replay studio, sketch C of the [sketches](https://claude.ai/artifact/VG9DNRsRAcBur2KEpVs9LP): the user's answer "C: replay-studio" (form, 2026-12-20 00:00 UTC), not the recommended B | The user's choice |
| The killcam of part 2 | Kept as it is: the user's answer "Goed zo" (form, 2026-12-19 23:50 UTC, on the web build at 6c52f525) | The user's judgement |
| What a replay is | Kinetra's run record with sparse checkpoints (`checks sparse`, one frame line a second), kind `dotio-replay`, version `dotio::replay_version` 1, with the commands `steps`, `view`, `go`, `shoot`, `cease` written only when they change | Its own kind and commands, not the control channel's `dotio` record: a control record dropped on the studio is refused by its kind instead of played wrong |
| The aim | Written only on a frame in which a bolt was fired (`Simulation::bolts_shot()`, a counter beside the kills) | The aim is read only by `Player::shoot`, so a frame without a shot plays the same with any aim. Without it a run took 73 to 78 KB a minute, with it 10 to 11 KB at 60 frames a second and 22 KB at 144 (bot runs, `kinetra_dotio_replay` size case): under the plan's 60 KB a minute |
| A frame of no tick | Held, and written only when the next frame's view differs, with the state before that frame as its checkpoint | Streaming at the same view is idempotent; a view change at 0 steps does load and unload enemies |
| Numbers in the record | 8 hex digits of a float's bits | Exact, and half Kinetra's 16-digit `float_text`, which suits doubles |
| Kills and hits on the bar | Config lines `kills`, `kill-ticks`, `hit-ticks` and `date`, added when the run ends | The list and the bar read them without playing the replay |
| Which runs keep one | A run that counts for the record, up to 20 minutes; the debug menu on at any frame, GHOST or INVULNERABLE drops it (plan answer 7) | The debug menu's teleport and tuning act outside `run_frame` |
| Where they are kept | `dotio/replays/<time stamp>-<seed>.txt` through `write_within(budgets::dotio_replays)`, ten, oldest trimmed first; a new record also writes `best-<difficulty>.txt`, pinned, and the list shows that run once, as BEST | The ghost of SMB-M87/Kinetra-Lab#1120 reads the pinned best replays |
| A replay that does not fit | Kept in memory until the next run, WATCH and DOWNLOAD still work, and the studio and the list say "Not kept: it does not fit with the other replays; DOWNLOAD keeps it." | The plan said the end screen says so; the end screen has no free line beside its seed row, the studio's card does |
| Where the list opens | REPLAYS on the end screen, beside WATCH and LAUNCHER (the plan's "start screen": Dotio has none of its own) | A REPLAYS row in SETTINGS was tried: it makes Dotio's settings panel too tall for 640 by 480 (the launcher's panel case). A way in before the first death fits the ghost's issue, SMB-M87/Kinetra-Lab#1120 |
| Download | The web: the browser's download (`PageFiles`, now in `GuideMemory`, set by the launcher); the desktop: `downloads_folder()` (`USERPROFILE\Downloads`, `XDG_DOWNLOAD_DIR` or `~/Downloads`), never over a file of the same name (`-2`, `-3`), and the studio names the path | Plan answer 5 |
| Upload | The web: OPEN A FILE in the list; the desktop: a file dropped on the window while the end screen, the list or the studio shows; a good file is kept under the time it was opened, a refused one is not kept and the list says why | During a live run a drop would end the run, so it is ignored there |
| FREE camera | Pan (WASD) and zoom (wheel, the debug zoom limits) around the replayed player, kept apart from the run's input | The streamed window moves the world's coordinates; an offset from the player stays put on screen across a shift |
| LAYERS | Shows the debug layers on the replayed `Application` (its `debug` flag, display only: `mark_aided` sets a drawing flag) | The checkpoints would catch a layer that changed the run; none did |
| Stepping and seeking | A snapshot every 15 seconds of play; back restores the one before and runs forward, at most 900 frames per drawn frame | Stepping back costs at most 15 seconds of re-run |
| A run of 20 minutes in a test | Not run: 72,000 ticks are too slow for `dev-fast`; the bound is a constant the recorder checks each frame | The size case bounds the bytes a minute instead |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A recorded run replays to the same end | `kinetra_dotio_replay`: two seeds at mixed frame times (60, 144, 30, 120) replay to the live fingerprint, tick, kills and marks | Unit |
| Seeking, stepping and speeds show the same run | `kinetra_dotio_replay`: a seek back equals a straight play, step and step back return to the same fingerprint, 4x and the clamps | Unit |
| Another kind, version or a damaged file is refused | `kinetra_dotio_replay`: empty, garbage, kind `dotio`, version 7, a cut file and a missing difficulty, each with its reason | Unit |
| A build that plays the run otherwise is caught | `kinetra_dotio_replay`: a changed checkpoint stops the replay there with its divergence | Unit |
| An aided run keeps none, a restart starts a new one | `kinetra_dotio_replay`: the debug menu drops the replay; after `restart` the new run replays | Unit |
| A frame of no tick | `kinetra_dotio_replay`: three views written for a run with a view change at 0 steps, and it replays | Unit |
| The size | `kinetra_dotio_replay`: under 60 KB a minute at 60 and 144 frames a second, three seeds | Unit |
| A change to the logic must still play the kept replay | `kinetra_dotio_replay`: `labs/dotio/tests/data/replay-v1-seed-42.txt` plays without divergence on every CI entry that runs Dotio's tests (not the web build, as plan answer 2 says) | Golden |
| Kept replays | `kinetra_dotio_replay_file`: ten kept, the oldest trimmed, the best pinned and listed once and first, the web's 2 MB, a damaged entry left out, the download name | Unit |
| Downloads | `kinetra_lab_storage`: the downloads folder per system, a download never overwrites, a text file reads back within its limit | Unit |
| The studio in the session | `kinetra_dotio_graphics`: a run to its death, WATCH plays it while the live run stays at its death, Esc returns to the end screen with the camera back, REPLAYS opens the list and Esc closes it | Graphics |

## What and why

Closes #477

The replay part of #477: a run is played again from its seed and input, in a replay studio with its own camera, the debug layers, frame stepping and kills and hits on the bar, and it can be downloaded and opened again on the desktop and the web.

- `labs/dotio/include/dotio/replay.h`, `src/replay.cpp`: `ReplayRecorder` (the live run into a sparse record), `open_replay` (refusals) and `ReplayPlayer` (stepwise over Kinetra's `RunReplayer`, snapshots, speed, seek, step), in the new headless library `kinetra_dotio_replay` (logic plus `Kinetra::Control`; the logic itself still links only `Kinetra::Simulation`).
- `labs/dotio/include/dotio/presentation/replay_file.h`, `src/presentation/replay_file.cpp`: the kept replays in the store.
- `labs/dotio/include/dotio/presentation/replay_studio.h`, `src/presentation/replay_studio.cpp`: the studio and the list; `session.cpp` wires them to the end screen, SETTINGS, dropped files and downloads.
- `labs/shared`: `downloads_folder`, `save_download`, `read_text_file`; `GuideMemory::files`.
- Cards `dotio.replay.studio`, `dotio.replay.bar`, `dotio.replay.list` in `labs/dotio/docs/cards.md`; two rows in `tools/verify/impact.md`.
- The submodule records Kinetra `main` with SMB-M87/Kinetra#589.

## Release video

- **Title card** A run replayed from its seed
- **Plain narration** Die in Dotio and press WATCH: the whole run plays again, exactly as it went. Pause it, step a frame back and forth, fly the camera free, turn on the debug layers to see what each enemy wanted, and download the run to send it to a friend, who drops it on their window to watch it.
- **Programmer narration** The replay keeps only the seed and the input that changed, about 10 KB a minute, and runs the game again tick by tick; a fingerprint each second proves it is the same run, and a build that plays it otherwise stops at that second with a warning. Film seed 42 on LEGENDARY: die, WATCH, pause, step back, FREE, LAYERS, DOWNLOAD.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: rows of more than one area, and the submodule).

- `cmake --build --preset dev` (all targets, warnings as errors) and `ctest --preset dev-fast -j8`: 1834 tests, 1812 passed. The 21 `kinetra_i4sim_pressure` cases fail in this container only: their fixture path comes from a relative `__FILE__` (ccache's base directory), and they pass when run from `build-dev` (560 assertions); i4sim is untouched. `kinetra_verify_impact` failed on the first impact rows and passes after 0d49b676 (`python3 -B -m unittest discover -s tools/verify/tests`: OK).
- `cmake --build --preset graphics` and `ctest --preset graphics -L graphics` for the rows of `verify_impact.py`: 80 cases; after the SETTINGS row was taken out again, `kinetra_dotio_graphics` (64 cases, the new studio case among them) and the launcher's panel case pass.
- Kinetra's rows through `verify_impact.py --run --graphics`: 760 dev cases and 69 graphics cases passed.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; `tools/tidy/tidy_changed.py --base origin/main`: 17 runs clean; `tools/math_check/check_math.py --base origin/main`: nothing new; Kinetra's `check_comments.py`, `check_docs.py` and `check_copies.py`: clean; `make_cards.py ... --check`: 114 cards match.
- Not run here: the web build (no Emscripten in this container); CI's `web` job builds it.
- Looked at: the studio and the REPLAYS list, rendered by the new graphics case at 1280 by 800.

## Review notes

- The submodule records Kinetra `main` at 4f65edf, the merge of SMB-M87/Kinetra#589 (2f1e0116); Lab `main` with the killcam fade (#1124) is merged in (155ac6b5), and the Dotio graphics and replay cases pass on it.
- *Seen by the user* for the sketches stands on the [worker task comment](https://github.com/SMB-M87/Kinetra-Lab/issues/477#issuecomment-7876706359), added by the orchestrator.

### For the next worker

- A replay test must not change the player's health or anything else before the run: the record starts from the seed, so the start checkpoint catches it. Legendary bot runs die in 7 to 14 seconds without help.
- `Session::render` must end with `runtime.end()`, or the read-back shows the previous frame.
- The end screen's action row is full at 1280 wide: WATCH and REPLAYS fit beside LAUNCHER with one gap between them.
- `verify_impact.py --run` builds a ctest regex too long for CTest ("Too many parentheses") when a change spans many rows; run `ctest --preset dev-fast` whole instead.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpeSQeKKV4eCqoU1Lp) · [tester](https://claude.ai/code/session_01PNJvEmN6a8DNdWVkmke22z) · [reviewer](https://claude.ai/code/session_01PNJvEoz36q7yzsTmoDMo8j) · [orchestrator](https://claude.ai/code/session_01PNJvEmn7gfXyRwTpiTqYzi)

Effort: 285.1k tokens written (≈ 439 pages) · 106.8M read · $32.43 at 2026-12 prices, 01:35 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpeSQeKKV4eCqoU1Lp","role":"worker","written":285073,"read":106771974,"usd":32.432,"model":"opus","at":"2026-12-20T01:35:44Z"} -->

https://claude.ai/code/session_01PNJvEpeSQeKKV4eCqoU1Lp

---
_Generated by [Claude Code](https://claude.ai/code)_
