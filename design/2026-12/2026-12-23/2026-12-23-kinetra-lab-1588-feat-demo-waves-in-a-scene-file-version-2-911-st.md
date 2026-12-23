# feat(demo): waves in a scene file, version 2 (#911, step 2)

*Pull request [SMB-M87/Kinetra-Lab#1588](https://github.com/SMB-M87/Kinetra-Lab/pull/1588), merged 2026-12-23 from `feat/911-rules-file`.*

## Problem

Since step 1 (#1550) Demo's logic can let groups of agents enter, walk and leave, but a player cannot write that down: a scene file knows no rules. This is step 2 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1537): `demo.scene` version 2, with a list `rules`. Only `enter` exists; doors, the ring at an entrance and the scene RUSH HOUR come with steps 3 and 4.

## Decisions

The plan's decisions hold. These were made while building:

| Decision | Choice | Why |
| --- | --- | --- |
| Upper bounds of the times | `at` and `every` at most 3600 seconds, `times` at most 10000 | An hour is longer than anybody watches a scene; 10000 is the file's limit for a lure's start. Who wants more leaves `times` out |
| What must be written | `agents`, `area` and `stops`; each is a problem ("is missing") when left out | They have no default that a player would expect |
| An area without width or height | Refused, with the message for corners in the wrong order | As the area of `roam` already does |
| Stops of a group | At most 256 | The file's limit for any list of points |
| When the check for a filled entrance runs | Only when the walls, `props` and the radius have no problem of their own | Else a wall that was not read would be blamed for a second mistake |
| What counts as a wall there | The walls of the file, the edges of the field, and the two ramps that come with `props` | It is the list the world is built from (`scene_walls`), and the same search for a free place as the entrance uses |
| A version 1 file that holds `rules` | Is read with its rules | The migration changes nothing, so nothing tells the two apart after it |
| Corners outside the field, also in `roam` | Only the corner is a problem, no longer also the order of the corners | The second message came from the value that replaced the bad corner |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Nothing changes for what exists | The recorded fingerprints; every built-in scene written, read and run; `two-groups.json` stays a version 1 file and runs the same as version 2 | Demo's suites |
| A file with waves runs | `waves.json`: its numbers, its defaults, the agents inside at given seconds, and the same run after writing and reading | unit, and the smoke `demo-waves` (`kinetra_demo`) and `launcher-scene-waves` (`kinetra`) with a window |
| Every mistake is named with its place | One case per limit, on both sides of it, each with exactly one problem | unit |
| An entrance that walls fill | One wall, a row of walls, the ramps, a strip at the edge; each compared with what the world really lets in | unit |
| Whatever reads also runs | 32 rules at the limits of the times and the radius, with 0 and 200 agents | unit |
| The launcher reads the same files | MY SCENES with a version 1, 2 and 3 file and one with a mistake in a rule; IMPORT | `kinetra_menu` |
| A snapshot of Terrain refuses a script | A showcase's snapshot placed in Terrain, beside the same one in Maze | `long` |

## What and why

Part of #911

- `scene_version` is 2 and `scene_migrations()` holds the step from 1. `read_scene` (both `--scene` options) and the launcher's MY SCENES pass it. A version 3 file says "3 is newer than this build reads (2)".
- The reader fills `SceneLayout::rules` and reports each mistake; `scene_json` writes the rules and leaves the list out when it is empty.
- `entrance_open` tells whether an entrance has a place free of walls. It shares `first_place` and `clear_of` with `RuleRunner::free_place`.
- `scene_walls` builds a layout's fixed bodies, in the order they had, for the world and for that check.
- `Simulation::restored` refuses a script in a snapshot of Terrain, as it refuses rules (a nit of #1550's review).

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/demo-rules`)

A train step gets only CI's light checks, so this local run is the build evidence. It ran on 08a93d34, with `CCACHE_BASEDIR=/home/user`.

- `cmake --build --preset dev` (every target): no warning.
- `ctest --preset dev -j4 -R 'kinetra_demo|kinetra_bench.*demo|kinetra_lab|kinetra_shared|scene_file|kinetra_menu|kinetra_launcher|kinetra_skatepark'`, soak and long included: 1272 of 1272 pass. No recorded fingerprint changed.
- `cmake --build --preset graphics --target kinetra_demo_presentation_tests kinetra_demo kinetra_runtime_tests kinetra`: no warning.
- `ctest --preset graphics -L graphics` with the cases of Demo's presentation, the launcher and their smokes (`kinetra_demo_graphics`, `kinetra_smoke:demo`, `kinetra_graphics`, `kinetra_smoke:launcher`), offscreen: 103 of 103 pass.
- `clang-format --dry-run --Werror` on the changed files, `tools/math_check/check_math.py --base origin/main`, `tools/logic_io/check_logic_io.py`, and Kinetra's `check_docs.py`, `check_copies.py` and `check_comments.py --root .`, these three and `check_logic_io.py` with `--base origin/integration/demo-rules` where they take one: clean.
- `python3 tools/tidy/tidy_changed.py --base origin/integration/demo-rules`: clean.

The tester added 7 tests in 0b73be7f, a commit that changes only `scene_file_tests.cpp`, and found nothing to fix. On it, in its session: `ctest --preset dev-fast -j4 -R '(^kinetra_demo_scene_file:)|(^kinetra_demo_snapshot:)|(^kinetra_demo:)|(^kinetra_menu:)|(^kinetra_demo_arguments:)'`, 345 of 345 pass, and the format, tidy and text checks are clean.

After the review, d7722d53 adds the smoke `launcher-scene-waves`, which plays `waves.json` through `kinetra --scene`: `ctest --preset graphics -R 'kinetra_smoke:launcher-scene'`, 2 of 2 pass.

Not run: the suites of Dotio, Evo, i4sim and Reversi, and the smokes of those programs on their own; none of their files changed.

## Review notes

- Two tests of the launcher's IMPORT call `user_scenes` themselves with an empty list of migrations; they now pass `scene_migrations()`, as the launcher does. What they check is unchanged.
- `broken.json` is raised to version 2 and has a rule with two mistakes, so its test expects six problems instead of four.
- Known limit: a stop inside a wall is no problem. Its agents go to the nearest free point and try again every second when that lies 2 units or more away.
- Known limit: a file made to be as slow as possible (200 walls, the last one covering the field, and 32 rules with the whole field as entrance) takes about 1 second to read. No ordinary file comes near it.

### For the next worker

- Step 3 adds `open` in `read_rule`: the message "needs an action" names only `enter` now, and `times` needs `every` there too. A rule then holds one of two actions, so `RulePlan::enter` becomes a choice, and the check of `scene_json` and of `RuleRunner` with it.
- `scene_walls` gives the walls in the order edges, the file's walls, ramps. A door is one of the file's walls, so its index in `loaded()` is 4 plus its place in `walls`.
- The check for a filled entrance counts every wall as closed. With doors, an entrance behind a door that opens later must not be a problem.
- For the wiki page `demo/Demo-scenes.md`, when the train lands (it has little room, so likely a subpage):
  - The file is version 2; a version 1 file still works, and an older build says that a version 2 file is newer.
  - `rules` is an optional list of at most 32 groups that enter: `{"at": 2, "every": 7, "times": 3, "enter": {"agents": 10, "area": [[-21, -6.5], [-17, 0.5]], "stops": [[19, -2]], "leave": false}}`.
  - `at`: the second of the first group, 0 to 3600, 0 when left out. `every`: the seconds between two groups, 1 to 3600; without it the group enters once. `times`: how many groups, 1 to 10000, only beside `every`; without it they keep coming.
  - `agents`: 1 to 50 a group. `area`: the lower left and the upper right corner of the entrance, inside the field from [-22, -14] to [22, 14]. `stops`: 1 to 256 points inside the field, walked in order. `leave`: whether the group goes away at its last stop, true when left out.
  - The agents have the scene's `radius`. A scene holds 200 agents at once, those of `agents` included; who does not fit waits outside, so more is no mistake.
  - `script` moves only the agents of `agents`, the rules only the groups they let in; a file may have both.
  - An entrance needs one place where an agent stands free of walls, the edge of the field and the ramps of `props` included.
  - A limit to name: a group that leaves piles up when its last stop lies just over half a unit from the stop where another group stays.
  - `labs/demo/tests/data/waves.json` is a complete example.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoaHrSC8fpWgoWTFPw), step 2 in its subagent · [tester](https://claude.ai/code/session_01PNJvEoPe9ETXzB5q5s4DFi) · [reviewer](https://claude.ai/code/session_01PNJvEmacPBPjaoVAcKMYc6) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEoaHrSC8fpWgoWTFPw

Effort: 293.0k tokens written (≈ 451 pages) · 62.2M read · $35.33 at 2026-12 prices, 09:27 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoaHrSC8fpWgoWTFPw","role":"manager","written":293019,"read":62216811,"usd":35.33,"model":"opus","step_model":"opus","at":"2026-12-23T09:27:20Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
