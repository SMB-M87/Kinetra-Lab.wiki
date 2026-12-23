# feat(evo): a ground that wears and seasons, off by default (#632, steps 1 to 3)

*Pull request [SMB-M87/Kinetra-Lab#1601](https://github.com/SMB-M87/Kinetra-Lab/pull/1601), merged 2026-12-23 from `feat/632-layers-to-main`.*

## Problem

Every place in Evo's worlds is equally good for food, and stays so however long a family camps there. #632 asks for a world whose layers act on each other. Its plan is #1519. This pull request brings steps 1 to 3 to `main` in one merge. **Everything in it is off by default.** Step 4, seeing the ground, waits for the user's choice of a sketch and closes the issue.

## Decisions

The plan's decisions are in #1519, and each step's own are in its pull request. These are the ones a reader of this merge needs.

| Decision | Choice | Why |
| --- | --- | --- |
| Default | The ground and the seasons are off in every world | No setting met the bar that the plan fixed beforehand, on seeds 1 to 8 and 9 to 16 (#1584). With the ground on, 20 percentage points more families die out than with the ground only watched (seeds 17 to 64, 95% interval 14 to 28) |
| What off means | No draw, no stored line and no recorded value of an ordinary world changes | A world without the options is the world of before |
| Seasons and food around creatures | A piece that falls around a creature follows the season there, divided by the mean season over all creatures | Creatures gather where it is summer, which gave the open world 1.2 times its yearly food. The price: a group that lives together without a home feels no winter |
| Landing before step 4 | Yes | Nothing shows unless you ask for it, and #637 builds on the ground |

**For the user, in the version's text:** two things to know and three questions are in #1519 under *Questions for the version's text*.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The layers work on `main` as they did in the steps | Every test of the three steps, on the merged content | dev, graphics |
| `main` keeps what it had, Evo's newcomers (#1545) and its three views (#1582) among them | Every test of `main`, on the merged content | dev, graphics |
| Off changes nothing | The recorded values of every world, the stored worlds and the standard experiment | dev |
| What CI runs only after the merge | Soak and slow, and Evo's `asan` suite | dev, asan |

## What and why

Part of #632

| Step | Pull request | What it brought |
| --- | --- | --- |
| 1 | #1530 | `--ground on\|watch\|off`: eating, walking and smoke wear the soil, ash feeds it, and food follows it |
| 2 | #1567 | `--seasons on\|off`, and places of the large world with a ground of their own |
| 3 | #1584 | Sweep files that measure both layers, `ground.jsonl` in the findings, and the answer above |

**What no step reviewed:** the merges of `main` into the train. b123e145 and a570f106 are in the reviewed steps' history. Three came after them:

- bcae7b1a0 (`main` b42b6db4) had conflicts, settled by hand: both sides' files in `labs/evo/CMakeLists.txt`; `--ground --seasons` beside `--send` in `labs/evo/tests/mode_options.cmake` and in the message of `labs/evo/src/main.cpp`; and in `main.cpp`, a loaded world first prints its ground and seasons and then receives the newcomer.
- c8bcb62e8 (`main` b927107e) had one conflict, in `labs/evo/CMakeLists.txt`: the label list of this branch, and the `target_sources` line of `main`.
- 69b0cf2b2 and dc86c6ab7, this branch's own (`main` 7bae5b309 and b3928101b), had none. The first changed nothing in `labs/evo`; the second brought Evo's new standard recording and its test (#1580).

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`)

| Check | Result |
| --- | --- |
| CI on this head, in full | see the checks below |
| `ctest --preset dev` with Evo's rows of the impact table, soak and slow included, on c8bcb62e8 | 1047 of 1047 pass |
| `ctest --preset graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo'` on c8bcb62e8 | 94 of 94 pass |
| `python3 -B -m unittest discover -s tools/evo_observe/tests` | 98 pass |
| `ctest --preset asan` for Evo, without soak, on c8bcb62e8 | 846 of 846 pass |
| The standard experiment on dc86c6ab7, all 60 runs in Release (`kinetra_evo_bench_standard`), and `kinetra_evo_world_check` | Every run equals the recording of #1580; nothing is recorded again |
| A creature sent (`--send`) into a stored world with ground and seasons, by hand | It walks in; storing after 8 s and running on for 12 s gives the same file as 20 s in one run |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py` against `main` 7bae5b309 | Clean |

After c8bcb62e8 came only step 3's Python and JSON files, `main`'s changes outside Evo, and #1580's recording with its test. 69b0cf2b2 also moved the Kinetra pointer from 3228e312 to 4c277a62; CI on this head and the standard experiment ran with the new one, and the reviewer found no change in what Evo uses of it. The dev run hit a time limit of 30 minutes after 927 tests; the other 120 ran in two further calls on the same build.

## Review notes

- The writer runs once for all steps, after this merge.

Sessions: [manager, steps 1 to 3](https://claude.ai/code/session_01PNJvEnkXyEYamLZdRMuMwy) · [manager, this landing](https://claude.ai/code/session_01PNJvEpVrEakekWoHiCSm1p) · [reviewer](https://claude.ai/code/session_01PNJvEmL1oZo85DwJpyyP1L) · [orchestrator](https://claude.ai/code/session_01PNJvEmLWpXSYkVM29jGMWY)

Effort: 119.4k tokens written (≈ 184 pages) · 30.3M read · $13.46 at 2026-12 prices, 11:29 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpVrEakekWoHiCSm1p","role":"manager","written":119389,"read":30281478,"usd":13.46,"model":"opus","at":"2026-12-23T11:29:26Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
