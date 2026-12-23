# feat(dotio): the ghost of your best run plays beside you

*Pull request [SMB-M87/Kinetra-Lab#1488](https://github.com/SMB-M87/Kinetra-Lab/pull/1488), merged 2026-12-23 from `feat/1120-ghost`.*

## Problem

A best run is only a number on the end screen. While you play its maze again you cannot see whether you are ahead of it.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| In step with what | The live round's tick count. After each frame the ghost runs its replay up to the live tick and is drawn at the same moment between two ticks | Pause, one tick, slow motion and the end's slow-down then hold for the ghost without a rule of their own. After a pause the drawn moment never goes back: the ghost holds its place and trail until the round is past it |
| Live round goes back, or the switch goes on in mid-round | The replay starts again from its first tick and catches up at most 16 recorded frames per drawn frame, unseen until it is in step | One rule for both. No seek and no snapshots, so no frame takes long. Dotio has no way to go back in a live round today, only a restart |
| Snapshots | `ReplayPlayer` takes `ReplaySnapshots::none` for the ghost | Its snapshot every 15 seconds serves the jump back in the replay window, which the ghost does not have |
| When it is read | Once, in the first frame of a round, from `dotio/replays/best-<difficulty>`; another seed, difficulty or version gives no ghost | Reading and opening the file is far cheaper than making the world |
| Damaged replay | `open_replay` refuses a step longer than a player takes and an aim that is not finite | The same number would stop REPLAYS and the kill replay too, so it is refused for every reader |
| Best run recorded in long frames | Its kills count at the tick its recorded frame ends | Counting them when the frame is played showed them early, by up to one tick less than the frame holds |
| A record without a replay (debug menu, over 20 minutes, no room) | The older `best-<difficulty>` file stays, but gives no ghost and no `BEST` in the replay list: both need the time and the kills of the current record | The file is the player's replay, and an older run is not the best |
| The ring round the ghost | In 2.5D and 3D drawn after the bodies, in 2D before them | A flat shape makes the engine draw the waiting solids at once; the see-through ghost then hid the enemies behind it |
| A long hitch | The ghost may catch up as many recorded frames as the live round ran ticks | It blinked and lost its trail after half a second |
| Equal kills | No line | The issue names only `AHEAD` and `BEHIND` |
| A moment's text (`WAVE CLEARED`, the round's end) | The ghost's line gives way while it shows | Both stand in the upper third |
| Place of the line | Searched as the moment texts are, clear of the map, the bars and the player, from the sketch's height down | On a phone the map covers the sketch's place |
| End screen | No ghost behind it | The kill replay plays there |
| Switch | `BEST RUN GHOST`, above `RESET HUD`, with an explain card | The debug menu already has a `GHOST CAMERA` |
| Explain cards | One each for the ghost with its time, its trail, its shots and the line of kills | Explain mode answers for everything on the screen |
| Saved | `best_run_ghost` in `dotio/settings.json`, beside `difficulty`; saving one keeps the other. `SavedSetting::dotio_ghost` is new | Dotio's other settings are saved there |
| Panel's height bound in the test | 440 to 460 units, and the test now uses the scale the panel is drawn at | One more row. The panel shrinks itself when both help sections are open, which the test did not count |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| In step: uneven frames, pause, one tick, slow motion, back, a late start | `kinetra_dotio_ghost_tests` | dev |
| Its bolts, kills ahead and behind, the end, a replay that parts from its record | `kinetra_dotio_ghost_tests` | dev |
| After a pause at 60, 144 and 240 frames a second; kills in long recorded frames; far out, where the world's window moved | `kinetra_dotio_ghost_tests` | dev |
| A step or an aim no player makes is refused when the file is opened | `kinetra_dotio_replay_tests`, `kinetra_dotio_ghost_session_tests` | dev |
| An enemy behind the ghost shows through it in 2.5D and 3D | `kinetra_dotio_presentation_tests` | graphics |
| A record without a replay, another time or other kills: no ghost, no `BEST`, the file stays | `kinetra_dotio_ghost_session_tests`, `kinetra_dotio_replay_file_tests` | dev |
| A hitch of half a second keeps the ghost and its trail | `kinetra_dotio_ghost_tests` | dev |
| The live fingerprint with and without the ghost, frame by frame | `kinetra_dotio_ghost_tests`, `kinetra_dotio_ghost_session_tests` | dev |
| Only the same seed and difficulty; an older version or a damaged file; the switch and its saving; a new best saved while the ghost plays the old one | `kinetra_dotio_ghost_session_tests`, `kinetra_dotio_settings_file_tests` | dev |
| Drawn at 1280×720 and 390×844, also in calm; every view; the line clear of the map, the bars and the player | `kinetra_dotio_presentation_tests` | graphics |
| Explain mode answers on the ghost, its trail, a shot and the line, at both sizes | `kinetra_dotio_explain_tests` | dev |
| The two colors of the line are told apart under every color vision | `kinetra_lab_palette_tests` | dev |
| Settings panel at 390×844 | `kinetra_dotio_ghost_session_tests`, `kinetra_dotio_explain_tests` | dev |

## What and why

Closes #1120

Play the maze and difficulty of your best run, and its ghost plays beside you: faint, with a trail, its shots and its time, and a line that says how many kills you are ahead or behind. It leaves when its replay ends or no longer matches its own record. `BEST RUN GHOST` in SETTINGS turns it off. The ghost's enemies are not drawn.

`Ghost` (`ghost.h`, headless) plays the replay in its own `Application` through the existing `ReplayPlayer`; `ghost_view` draws it.

This is step 6 of the plan in #1429.

## Release video

- **Title card** Race your best run
- **Plain narration** Play the maze of your best run again and its ghost runs beside you. The line at the top says who has more kills.
- **Programmer narration** The ghost is the kept replay: the same seed and input, run again in a second simulation in step with the live ticks, checked against its own fingerprints each second.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/dotio-features`). The last head is `78442224`, with the fixes of the tester's and the reviewer's findings. Run on it:

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, the named targets of the whole change | passed, warning-free |
| `ctest --preset dev-fast -R '(^kinetra_dotio)'` | 525 of 525 passed |
| `ctest --preset graphics -L graphics -R '(kinetra_dotio_graphics\|kinetra_smoke:dotio)'` (offscreen SDL, software Mesa) | 172 of 172 passed |
| `tidy_changed.py` on every changed C++ file | passed |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `make_cards.py --check` | passed |
| Each fix of the review taken out once (ring, record in the ghost, record in the list, hitch) | a test failed each time |
| A picture of 2.5D and of 3D with an enemy behind the ghost | looked at; the enemy shows through |

On `aebe2a04`, the head before it: each of the tester's 3 fixes taken out once, and a test failed each time; 8,000 random one-byte changes to the kept replay, each opened and played by a scratch program, threw nothing.

Run before the fixes, on `7f949a5d`, the merge with `b2ad336c`:

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, the named targets | passed, warning-free |
| `ctest --preset dev-fast -R <the named suites>` | 1147 of 1147 passed |
| The two `slow` cases of `kinetra_reversi_thinking` that `--preset dev` adds | not run; this change does not touch Reversi |
| `ctest --preset graphics -L graphics`, Dotio's and the settings cases (offscreen SDL, software Mesa) | 173 of 173 passed |
| `tidy_changed.py`, 27 files | passed |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `make_cards.py --check`, clang-format, the tests of `tools/verify` | passed |
| Windows, web, a real GPU | not run |

Before the merge with step 1, 22 rules were broken one at a time (in step, back, end, divergence, seed, difficulty, switch, saving, drawing, cards), and a test failed for each. The first try at the divergence rule failed no test; that test now checks the first frame after the replay parts. No such try was made for an older version or for the new best saved during a round.

Cost of a frame at LEGENDARY on `7f949a5d`, not measured again after the fixes, simulation only, without drawing: Release, GCC 13.3, a shared 4-core cloud machine (Xeon 2.30 GHz) with other builds running, seeds 2001 to 2032, 14,310 frames, with a scratch program outside the repository that calls `Application` and `Ghost::follow`:

| | mean | p99 | max |
| --- | --- | --- | --- |
| Live round alone | 0.048 ms | 0.083 ms | 0.35 ms |
| With the ghost | 0.107 ms | 0.170 ms | 2.26 ms |

Opening the replay takes 0.03 ms. Making the ghost's world takes 2.8 ms, once in a round's first frame.

## Review notes

- Look at `Ghost::follow` first: every rule about time is there.
- `map_tests.cpp` loosens an existing check: the panel's height bound goes from 440 to 460 units.
- The ghost runs outside `timed_ticks`, so the tick limit does not know its cost; look at it when the web build is measured.
- The web build's cost is not measured: there is no Emscripten here. It has one thread, so the ghost's tick adds to the frame there.
- `docs/media/dotio-settings.png` misses the new row until the train's last step.

### For the next worker

- `settings_action_rows` is now 2: `BEST RUN GHOST` and `RESET HUD`, below MY DATA's rows.
- A step that changes the rules records `tests/data/replay-v2-seed-42.txt` again; `kinetra_dotio_ghost_session_tests` reads it and expects seed 42 on HARD.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1), step built by a subagent · [tester](https://claude.ai/code/session_01PNJvEoM28an9gSnbfUardR) · [reviewer](https://claude.ai/code/session_01PNJvEn3RvsMjinbBJVTCSR) · [orchestrator](https://claude.ai/code/session_01PNJvEnM2MdufZBFfMhvxbe)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1

---
_Generated by [Claude Code](https://claude.ai/code)_
