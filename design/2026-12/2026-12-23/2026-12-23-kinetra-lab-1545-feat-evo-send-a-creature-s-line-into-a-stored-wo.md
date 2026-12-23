# feat(evo): send a creature's line into a stored world

*Pull request [SMB-M87/Kinetra-Lab#1545](https://github.com/SMB-M87/Kinetra-Lab/pull/1545), merged 2026-12-23 from `feat/615-newcomers`.*

## What and why

Step 1 of the plan in #1539: a creature of your own walks into the stored open world as a line of its own, and the run tells how the line fares. Headless: no window shows anything new.

`kinetra_evo --open-world --send yara.evo --seconds 1800` reads the file (a name and a creature code), lets eight exact copies walk in as a new tribe, gives the line its own column in the census and ends with, for example:

> Yara's line: 105 live after 30 min 0 s (tribe 4; in this run most 121, generation 43): it lasted

`--send` also goes with `--load-world` and `--save-world`, and with a window. A world that tells one line (the one-line meadow, the river, the regions) refuses it. In a controlled run it is the command `send <name> <code>`, which the record keeps and a replay obeys.

Part of #615

## Decisions

The plan's decisions hold. What the work added or changed:

| Decision | Choice | Why |
| --- | --- | --- |
| Together or scattered? | Scattered over the world's first ground, outside every camp | The plan's bar was 12 of 16 runs alive after five minutes. Together 10 of 16 lived; scattered 13, 16 and 14 of 16, over three sets of moments |
| A brain with huge weights | A file's weights stay within a million, and a mind whose every match is shunned attends to nothing | Such a mind divided 0 by 0 in `attend` and stopped the world with a NaN turn. The cause is fixed in `brain.cpp`; no other result changes |
| What a stored arrival holds | Tick, id of the first creature, and name | The plan had tick and name; the id lets step 2 draw the name over the right creature after a restore |
| A stored world that tells one line | Refused, unchanged | The feed, the camera, the end card and the ladder tell its line without a tribe, so they would take the newcomers for it |
| `--send` with `--control-port` | Refused | A recording keeps the founding arguments, not the files they name; the command carries the code itself |
| `application.*` | One small method, `send` | The plan left it untouched, but the application owns its world, and the window of step 2 calls the same method |
| The creature with the most children a dead line ever had | Left to step 2 | Only the end card needs it. `--code` now picks through `most_children`, unchanged |

## Verification

Risk level: Full (`verify_impact.py`)

On `dev`: the targets `verify_impact.py` names, then its `ctest` line: 943 of 943 passed. After that only the report's wording and clang-tidy's two findings changed; rerun on the head: `newcomer_tests`, the `kinetra_evo_arguments` cases and the control case of a sent newcomer. On `graphics`: `kinetra_evo_graphics|kinetra_smoke:evo`, 76 of 76. Clean: `tidy_changed.py`, clang-format, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`.

After the tester's findings, on `dev`: all 19 cases of `newcomer_tests.cpp`, and `^kinetra_evo_arguments:|^kinetra_evo_control`, 159 of 159; `tidy_changed.py` clean. The graphics suite did not run again.

After the review, on eca40f9: the `dev` line of `verify_impact.py`, 956 of 956; `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`, 77 of 77. Clean: `tidy_changed.py`, clang-format, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`.

New, by the worker: ten cases in `newcomer_tests.cpp`, one in `control_tests.cpp` (a sent newcomer replays), and `--send` in `mode_options.cmake`. By the tester: ten C++ cases and two command-line checks.

The measurement: the line of a school graduate and of the best grazer of a one-line run (seed 1, 15 minutes) enter the stored open world at eight moments each, on a release build, with the code of this branch.

| Entry | Moments | Alive after 5 minutes | Lasted 30 minutes |
| --- | --- | --- | --- |
| Together, within the hand's radius | ticks 0 to 2100 | 10 of 16 | 4 |
| Scattered (this branch) | ticks 0 to 2100 | 13 of 16 | 6 |
| Scattered (this branch) | ticks 2400 to 4500, 4800 to 6900 | 16 and 14 of 16 | not read |

## Review notes

- `World::admit_line` works on a copy of the world and swaps it in at the end, so a refusal leaves the world, its random streams and its revealed ground as they were.
- `World::admit_line` stands in `newcomer.cpp`, to keep `world.cpp` free for #1530.
- A world without newcomers keeps its text and fingerprint; no new file version.

Review round 1:

| Point | Resolution | Commit |
| --- | --- | --- |
| `--send` with a window had no proof | Smoke run `kinetra_smoke:evo-send` | b767095 |
| A line in a world that tells one line | Refused in `admit_line`, by `tells_one_line` | eca40f9 |
| Nit: a stored arrival's `first` was read without a check | Checked against the ids given out and the tribe | eca40f9 |

### For the next worker

- `NewcomerWatch` follows from the moment it first sees the world: most and generation are not stored, and a line that died before a restore has no time of death.
- `newcomer_text` writes the file a player keeps; `Application::send` tells `executed` its command, so a send from a window is recorded.
- #1530 changes `world.h`, `world_state.cpp` and `main.cpp` too: the additions here stand at the end of their blocks.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnqk1Nh6Qr9wq5mAmb) · [second worker](https://claude.ai/code/session_01PNJvEmLYJiHsk932gQShKj) · [reviewer](https://claude.ai/code/session_01PNJvEnt2fihjxM9eciS9uf) · [tester](https://claude.ai/code/session_01PNJvEpG6FQQu7ZEYXuVpkC) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 23.3k tokens written (≈ 36 pages) · 10.9M read · $3.81 at 2026-12 prices, 06:44 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmLYJiHsk932gQShKj","role":"worker","written":23268,"read":10876467,"usd":3.81,"model":"opus","at":"2026-12-23T06:44:30Z"} -->

https://claude.ai/code/session_01PNJvEnqk1Nh6Qr9wq5mAmb

---
_Generated by [Claude Code](https://claude.ai/code)_
