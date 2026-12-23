# feat(demo): waves of agents in a scene file

*Pull request [SMB-M87/Kinetra-Lab#1595](https://github.com/SMB-M87/Kinetra-Lab/pull/1595), merged 2026-12-23 from `integration/demo-rules`.*

## Problem

A Demo scene could only hold the agents it starts with, so no scene file could show groups that come in, walk and leave. This pull request brings steps 1 and 2 of the plan in #1537 to `main` in one merge. Steps 3 (doors) and 4 (what the player sees of the rules) follow on a new train, once the user has chosen from the sketches.

## Decisions

The plan's decisions are in #1537, and each step's own are in its pull request. These are the ones a reader of this merge needs.

| Decision | Choice | Why |
| --- | --- | --- |
| What a rule is | A moment (`at`, `every`, `times`) and one action, `enter`: how many agents, in which area, along which stops, and whether they leave | One list in the order of time; step 3 can add an action |
| Time | Each start is `at + n * every` in simulated seconds, and only then a tick | The same second at 60, 120 and 240 ticks a second, also after many repeats |
| The file | `demo.scene` goes to version 2, with a migration from 1 that changes nothing | Every version 1 file keeps working, and an older build says the file is newer |
| Beside a script | The script moves the agents of `agents`, the rules only the groups they let in | The script counts its agents by index; they come first and never leave |
| Limits | 200 agents at once, 32 rules, 50 agents a group, `every` at least 1 s | The 200 is the limit the file had |
| Snapshots | Their version goes to 2 and older ones are refused | They hold the rules and who is on the way |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Waves and the file work on `main` as they did in the steps | The fast and graphics tests of both steps, on the merged content | dev, graphics |
| `main` keeps what it had, Evo's views (#1582), i4sim's landing (#1586) and Skatepark's (#1544) among them | The fast and graphics tests of `main`, on the merged content | dev, graphics |
| Nothing changes for the scenes that exist | The recorded fingerprints; every built-in scene written, read and run | dev |

## What and why

Part of #911

**What a player gets.** A scene file can hold groups of agents that enter at a second you choose, once or again and again, walk past the stops you give and leave. Every mistake in the file is named with its place. It plays from MY SCENES, with IMPORT and with `--scene`. No built-in scene uses it and nothing new is drawn: the entrance's mark, a color per group and a built-in scene are step 4.

| Step | Pull request | What it brought |
| --- | --- | --- |
| 1 | #1550 | Waves in Demo's logic, headless |
| 2 | #1588 | `rules` in the scene file, version 2 |

**What no step reviewed:** four merges of `main` into the train, at b42b6db4, b927107e, 747c830f (with Kinetra 4c277a62) and 7bae5b30. None had a conflict, so nothing was settled by hand. Two fixes came on top, from this pull request's CI and review: f96b4662 (GCC 16 on Windows stopped on `scene_migrations`) and fe73f3dc (a snapshot test that passed for the wrong reason since the version went to 2).

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/main`)

On fe73f3dc, the merged content, with `CCACHE_BASEDIR=/home/user`:

- `cmake --build --preset dev` (every target): no warning.
- `ctest --preset dev-fast -j4 -R 'kinetra_demo|kinetra_bench.*demo|kinetra_lab|kinetra_shared|scene_file|kinetra_menu|kinetra_launcher'`: 821 of 821 pass.
- `python3 tools/tidy/tidy_changed.py --base origin/main`, `clang-format` on the two fixes, Kinetra's `check_docs.py`, `check_copies.py` and `check_comments.py --root .`, `tools/math_check/check_math.py` and `tools/logic_io/check_logic_io.py`, against `origin/main`: clean.
- The snapshot test of fe73f3dc fails when `check_restored` is taken out of `restored_snapshot`.

The GCC 16 failure could not be shown here (GCC 13 and 14 do not warn): `windows (UCRT64)` in this pull request's CI is its proof.

Each step had a tester and a reviewer; both reviews ended with *Ready to merge*. This pull request's CI runs the full build, the fast tests and the graphics tests. The soak and slow tests run only on `main` after the merge; step 2 ran Demo's on 08a93d34.

## Review notes

- Known limits, from the steps: with passing on, an agent that leaves ends every running passing plan, also far away; a leaving wave piles up in a dead-end corridor 2 units wide, or when its last stop lies just over 0.5 unit from the stop where another group stays; a stop inside a wall is not named as a problem.

### For the next worker

- Steps 3 and 4 need a new train from `main`. The plan (#1537) has "Resume here" and what each step must watch.
- The wiki text is ready: for step 1 in [a comment on #1537](https://github.com/SMB-M87/Kinetra-Lab/pull/1537#issuecomment-7984398473), for `rules` in *For the next worker* of #1588. Besides `demo/Demo-scenes.md`, `shared/saved-data/Shared-saved-data-scenes.md` shows a `demo.scene` file of version 1.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoaHrSC8fpWgoWTFPw) · [reviewer](https://claude.ai/code/session_01PNJvEow6zBuMoY4m8jVqav) · [orchestrator](https://claude.ai/code/session_01PNJvEmLWpXSYkVM29jGMWY)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEoaHrSC8fpWgoWTFPw

Effort: 330.1k tokens written (≈ 508 pages) · 81.5M read · $40.64 at 2026-12 prices, 10:37 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoaHrSC8fpWgoWTFPw","role":"manager","written":330068,"read":81491005,"usd":40.64,"model":"opus","at":"2026-12-23T10:37:52Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
