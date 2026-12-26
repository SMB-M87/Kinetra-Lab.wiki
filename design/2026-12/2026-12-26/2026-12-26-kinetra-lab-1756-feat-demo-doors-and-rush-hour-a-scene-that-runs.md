# feat(demo): doors, and RUSH HOUR, a scene that runs on a timetable (train of #911)

*Pull request [SMB-M87/Kinetra-Lab#1756](https://github.com/SMB-M87/Kinetra-Lab/pull/1756), merged 2026-12-26 from `integration/demo-doors`.*

## Problem

A scene file of Demo can let groups of agents in on a timetable (#1595), but a wall in it could not open or close, nothing on the screen said what the rules were about to do, and no built-in scene used them. This pull request brings steps 3 and 4 of the plan in #1537 to `main` in one merge.

## Decisions

The user's choices for #911 are in #1537 (1 B, 2 A, 3 A), and each step's own are in its pull request. These are the ones a reader of this merge needs.

| Decision | Choice | Why |
| --- | --- | --- |
| What a door is | A wall with a `name`, and a rule with `open` and `for` in place of `enter` | It joins the same list of rules in the order of time |
| A door that should shut on somebody | It waits until the doorway is clear | Nobody is pushed or shut in a wall |
| What the player sees | A ring that runs out where a group will walk in, with its number of agents; a color per group; a red outline for a shut door, green on the floor for an open one | It works for every scene file with `rules`, in 2D, 2.5D and 3D |
| RUSH HOUR | Two groups share one gap, until a door beside it opens for 12 seconds | The timetable of the clips the user chose from |
| Snapshots | Their version goes to 4 and older ones are refused | They hold the doors. #1749 took 3 for the flow fields while this train was open, and #1733 had taken 3 for the doors: 4 is the first that holds both, and either 3 is refused |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Doors, rings and RUSH HOUR work on `main` as they did in the steps | The tests of both steps, soak and long included, on the merged content | dev, graphics |
| `main` keeps what it had | The suites the impact table names; the whole Release build with the quick budget | dev, graphics, ci |
| Nothing changes for the scenes that exist | The recorded fingerprints of the twelve scenes | dev |

## What and why

Part of #911

| Step | Pull request | What it brought |
| --- | --- | --- |
| 3 | #1733 | Walls that open and close by the rules of a scene, in the logic, the file and the snapshot |
| 4 | #1744 | The rings, the colors of the groups, the outlines of the doors, their cards, and the scene RUSH HOUR |

**What no step reviewed:**

- Five merges of `main`, up to `dc5df334`. None had a text conflict.
- One conflict that git does not show: the two formats of snapshot version 3. Settled in `f498ae12`; no recording moved.
- `db8a6535`: a test that agents follow the walls when a door moves, on #1749's flow fields and on routes with pursuit, also after a restored snapshot. Seven temporary mutations each turned it red. The code needed no change for it.
- `8f40d13a`: a row in `tools/verify/impact.md`, from the review.

`external/Kinetra` equals `main`'s `88f3ceec`. The steps were measured with Kinetra `486b1b24`; up to `88f3ceec` no engine file that Demo includes has changed. RUSH HOUR's numbers in #1744 were measured before #1749; its own tests, flow and recording included, pass unchanged with it.

## Release video

- **Title card:** RUSH HOUR: a scene that runs on a timetable
- **What to film:** Demo, scene RUSH HOUR, seed 42, 2D, from the start to 26 s; then the same in 3D from 10 s to 20 s. At 6 s and again at 13 s both groups squeeze past each other in the one gap; the door opens at 12 s and the south group that enters at 16 s takes it; at 24 s it shuts.
- **Plain narration:** A ring counts down and says how many are coming. Two groups want through the same gap, and have to squeeze past each other. Then a second door opens, and the crowd finds it by itself.
- **Programmer narration:** Nothing here is scripted per agent. The scene file says when a group enters and when a wall goes away; the navigation is rebuilt when it does, and every agent plans a new route.

## Verification

Risk level: Full (`python3 -B tools/verify/verify_impact.py --base origin/main`)

Two local runs, everything rebuilt before each. The second is for what came with #1753, which shares only the launcher's `menu_tests.cpp` and the quick list with this train:

| Check | `02868610`, `main` at `b74944f6` | `2a35e61e`, `main` at `dc5df334` |
| --- | --- | --- |
| dev | 1885 of 1885: every suite `verify_impact.py` names, soak and long included | 195 of 195: launcher, quick budget, impact table |
| `ctest --preset graphics -L graphics` (offscreen, software Mesa) | 663 of 663: every lab | 86 of 86: launcher, smokes |
| `ctest --preset ci`, everything (Release) | 5834 of 5834 | 5940 of 5940 |
| `tools/quick/quick_budget.py --preset ci` | exit 0: 3906 quick tests | exit 1 for one test of Evo that came with #1753, `with GROUND on, help names everything else as before in every view`: 0.40 to 0.43 s alone in this container, limit 0.4 s. Nothing of Demo, the palette or the launcher |
| `tools/tidy/tidy_changed.py --base origin/main` | 25 of 25 runs clean | not run again: the same changed files |
| clang-format, `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_math`, `check_test_input`, `make_cards --check` | | passed |

Not run here: CI's headless, asan, fuzz, coverage and slow presets, Windows, web, a touch screen, a real GPU.

Each step had a tester and a reviewer; both reviews ended with *Ready to merge*. This pull request's CI is the first full one for both steps: Windows, web and the quick budget.

## Review notes

- Known limits, from the steps: agents that settle within about 4 units of a door can drift into the doorway and keep it open; with passing on, each agent that leaves ends every running passing plan; in a file with four or more groups, a group's color can look like the player's under color blindness (#1751); an agent of a `script` with a stop less than 1.2 units from a door's middle turns round at the shut door as if it had arrived (#1760).
- `kinetra_capture_release_stream` is red without this branch too (#1627); CI's presets leave it out.

### For the next worker

- `Demo-scenes-waves` on the wiki (lines 58 and 86) still quotes `without it the group enters once`; the program now says `without it the rule runs once`. Doors, the ring, the colors and RUSH HOUR are new there.
- #1537 closes #911 after this merge.

Sessions: [manager 19](https://claude.ai/code/session_01PNJvEmgowzN32q7hRKJyDW), steps 3 and 4 · [manager 25](https://claude.ai/code/session_01PNJvEn37bK2D1EhCCPSg7N), from #1744 on · [reviewer](https://claude.ai/code/session_01PNJvEkZ8p7CwXRZwuXEkn9) · [orchestrator](https://claude.ai/code/session_01PNJvEmrKgzebcqbdzcmJXV)

Effort: 159.6k tokens written (≈ 246 pages) · 43.5M read · $35.73 at 2026-12 prices, 04:57 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn37bK2D1EhCCPSg7N","role":"manager","written":159582,"read":43506999,"usd":35.73,"model":"opus","at":"2026-12-26T04:57:44Z"} -->

https://claude.ai/code/session_01PNJvEn37bK2D1EhCCPSg7N

---
_Generated by [Claude Code](https://claude.ai/code)_
