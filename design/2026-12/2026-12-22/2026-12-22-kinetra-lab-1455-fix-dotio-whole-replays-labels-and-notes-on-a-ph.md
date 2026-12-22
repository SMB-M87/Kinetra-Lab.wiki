# fix(dotio): whole REPLAYS labels and notes on a phone, no input behind the end card, spawning in a full table

*Pull request [SMB-M87/Kinetra-Lab#1455](https://github.com/SMB-M87/Kinetra-Lab/pull/1455), merged 2026-12-22 from `integration/dotio-fixes`.*

## What and why

Closes #1290
Closes #1296
Closes #1384
Closes #1411

This brings the train of Dotio's four repairs to `main` in one merge. Each was tested and reviewed in its own pull request.

- **#1290** (#1395): on a phone the REPLAYS buttons stand in two rows where a label would not fit its button.
- **#1296** (#1405): tests only; they show that the longest notes under the REPLAYS list stay whole and inside the panel from 360 pixels wide. The repair itself was already on `main`.
- **#1384** (#1400): no input reaches the world behind the end screen, so M no longer opens the map there. A large map that is open when the run ends closes.
- **#1411** (#1437): enemies keep spawning when all 666 slots are taken, because the farthest frozen ones make room.

**#1411 makes the end of a long round harder** for a player who stays in one place. Average spawns per minute over minutes 16 to 20, eight seeds:

| | Before | After |
| --- | --- | --- |
| LEGENDARY | 2 | 116 |
| MEDIUM | 6 | 69 |

A player who keeps moving never fills the table and notices nothing. `snapshot_version` goes from 1 to 2, so a snapshot saved by an older build is refused; `replay_version` stays 1 (reasons in #1437).

**What no step reviewed: the merge of `main` and one repair**

`main` at 178774ee, which holds the 2D, 2.5D and 3D views of #1447, is merged in 9008cdd7. Two files conflicted:

| File | Both sides | Settled |
| --- | --- | --- |
| `labs/dotio/CMakeLists.txt` | The train's `spawn_room_tests.cpp`; `main`'s `picking_tests.cpp` | Both kept |
| `labs/dotio/tests/replay_studio_tests.cpp` | New tests of each side at the end of the file | All kept, the train's first |

`external/Kinetra` is `main`'s d8316830.

**A fault that the merge made without a conflict, repaired in fb187465.** In 2.5D and 3D an enemy that appears grows in within 0.4 s, counted from its arrival. `Arrivals` took a slot as newly filled when it was empty before the spawning and taken after it. With #1411 one call can empty a slot and fill it again, so that enemy had no arrival and stood there at once, or kept the arrival of the enemy before it. `Arrivals` now compares the slot's generation, which goes up at every spawn. The new test in `spawn_room_tests.cpp` fails on the plain merge and passes with the repair.

**Other places read for the same kind of fault.** Nothing else needed a change:

- **Input behind the end card**, in `DotioSession::advance`: the new `select_enemy` is inside the branch that checks `!end_screen_`, and the new `pointed_at` for aiming gets `played`, which is idle there. `take_next_view_key` still gets the real `input`, so TAB changes the view on the end screen, once per press because the settings panel gets the idle `panels`.
- **Enemies by slot:** `select_enemy_in` stores the generation with the slot. `pointed_at` returns a slot that is used in the same frame, before any spawning. The trails and the passing plans compare generations. The growing in, in `draw_bodies`, reads `Arrivals`.
- **Snapshot:** `main` did not change its format, so version 2 stands. `Arrivals` is not in the snapshot, as #1447 made it.
- **REPLAYS panel:** `main` changed the replay studio's camera and drawing, not the list, its buttons or its note.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/main`: Dotio's presentation)

Run locally on the content of fb187465, on Linux without a graphics card:

| Command | Result |
| --- | --- |
| `cmake --build --preset dev`, `--preset graphics`, every target | no warnings |
| `ctest --preset dev-fast -j4 -R '^kinetra_dotio\|^kinetra_capture:\|^kinetra_launcher\|^kinetra_menu\|^kinetra_smoke:dotio'` | 683 of 683 pass |
| `ctest --preset graphics -L graphics -j4`, all labs | 456 of 456 pass |
| `ctest --preset dev -L '^(soak\|slow)$' -R '^kinetra_dotio\|^kinetra_bench.*dotio' -j2` | 3 of 3 pass; `kinetra_dotio_strength_speed` measures nothing in a Debug build |
| `cmake --build --preset asan` for Dotio's targets, `ctest --preset asan -j4 -LE '^(soak\|slow)$' -R '^kinetra_dotio'` | 295 of 295 pass |
| `tidy_changed.py`, clang-format, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, against `main` | clean |

On the plain merge, before the repair: 936 of 936 pass in `dev-fast` for Dotio, the captures, the launcher and the shared code; the new test, run apart, fails there.

Not run: the other labs' `dev` suites, `ci`, `headless`, the web and Windows. CI runs its own on this pull request. `main` has since moved to 898c8e9b (#1424, Reversi's captures); that is not merged here, and a trial merge has no conflict.

## Review notes

- New to review are 9008cdd7 and fb187465; the rest was reviewed in the four steps.
- The pages for the wiki come after the merge: `dotio/Dotio-playing.md` (nothing under the end card reacts, and a large map closes at the run's end) and `dotio/maze/Dotio-maze.md` (the farthest frozen enemies make room).

Sessions: [manager](https://claude.ai/code/session_01PNJvEoLaLt446PrxhqiCF9) · [reviewer](https://claude.ai/code/session_01PNJvEkXcXd3bsgtckvKSzp) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: 156.5k tokens written (≈ 241 pages) · 42.4M read · $27.57 at 2026-12 prices, 21:49 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoLaLt446PrxhqiCF9","role":"manager","written":156507,"read":42418361,"usd":27.57,"model":"opus","at":"2026-12-22T21:49:45Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
