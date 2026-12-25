# feat(dotio): merge main into the optimisation train, with gifts, elites, a hunter and an ally

*Pull request [SMB-M87/Kinetra-Lab#1738](https://github.com/SMB-M87/Kinetra-Lab/pull/1738), merged 2026-12-25 from `merge/247-train-main-2`.*

## Problem

The optimisation train of #1430 (smooth routes and tuned enemies, #247 and #248) and `main` each changed Dotio's default game: `main` brought gifts, elites, a hunter, an ally and the ghost (#1655), the train smoothed routes. They conflicted in 20 files, and neither side's recordings describe the two together.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The ally's walk | Cell by cell, as on `main` | The path settings are the enemies' |
| PLAN | Draws the horde's search only; the hunter's stays in the inspector | As on `main` |
| Snapshot and state | Version 4 | Both sides had used 3, for two formats |
| Replay | Version 3; 1 and 2 are refused with `main`'s message | The train's 3 was never on `main` |
| Recording | Dotio once, in a commit of its own (`1336209b`) | The rule of the plan: one recording per lab |
| Smoothed routes as Dotio's default | They stay | The verdict on the merged game passed every gate, fixed before the run ([decision and figures](https://github.com/SMB-M87/Kinetra-Lab/pull/1430)) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Both sides' behaviour is still there | Tests of both sides kept; new ones: a hunter and an elite keep the waypoints they need, and each side's seeded runs come back when the other side's change is off | `dev` |
| The merge explains every changed number | With cell-by-cell routes all 48 standard Dotio runs equal `main`'s recording; with elites off, seeds 42 and 12 give the train's numbers, and seed 6 too once gifts are also off | `dev`, bench |
| Smoothed routes hold on the merged game | One verdict run on fresh seeds 9001–9200, gates unchanged | Bench workflow |

## What and why

Part of #247 and #248. Step of the plan #1430: `main` into the train, so that the train itself can go to `main` next.

- **`412df6d0`** merges `main` at `d65bb27c` with #1655: one planner beside the other for the horde and the hunter, one `steer_along` with the train's clear test, the ally as on `main`.
- **`1336209b`** records the merged default game once: `standard.recording.csv`, `check.jsonl`, the replay of seed 42, three seeded fingerprints and Evo's Dotio exam score (0.0262). Demo's, i4sim's and Evo's standard recordings did not change.
- **`f2e78cb9`** sets the verdict's two experiment files to seeds 9001–9200.
- **`fab402e0`** merges `main` at `d3c0c345` (#1726, #1729): Skatepark, one line of an i4sim test, and the quick budget's list. No conflicts, and no overlap with the train's changes.
- **`c983d10b`** adds the tester's six tests.
- **`9972fec2`** repairs what the review found: on smoothed routes the hunter's drawn pointer swung sideways at each waypoint; it now points where the hunter steers.

Kinetra's pointer is `main`'s, `2c171376`.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`). A pull request into the train gets CI's light checks only, so the local runs are its build evidence.

| Check | On | Result |
| --- | --- | --- |
| `ctest --preset dev`, everything `verify_impact.py` names for the train and `main` together | `1336209b` | 3,893 of 3,893, and 14 of 14 `soak` |
| `ctest --preset graphics`, the same | `1336209b` | 301 of 301 |
| clang-tidy on the changed C++ | `1336209b` | 62 runs, clean |
| Bench tests, after the verdict files | `f2e78cb9` | 120 of 120 |
| Build in `dev` and `graphics` of what `verify_impact.py` names for the last merge's 9 files | the tree of `fab402e0` | 0 warnings |
| `ctest --preset dev`, that selection (i4sim, bench, Skatepark, the quick budget) | the tree of `fab402e0` | 1,647 of 1,647, 30 `soak` among them |
| `ctest --preset dev-fast -R '^kinetra_dotio:'` | the tree of `fab402e0` | 310 of 310 |
| `ctest --preset graphics`, that selection (Skatepark) | the tree of `fab402e0` | 49 of 49 |
| clang-format and clang-tidy on that merge's 8 C++ files | the tree of `fab402e0` | clean |
| The tester's run: whole `dev` build, `ctest --preset dev -R 'dotio'` with `long` and `soak`, tidy on its 4 files | `c983d10b` | 0 warnings, 806 of 806, clean |
| After the review's fix: `ctest --preset dev`, Dotio's row; Dotio in `graphics`; tidy, format and the Python checks | `9972fec2` | 604 of 604, 209 of 209, clean |
| `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_test_input`, `check_math` | the tree of `fab402e0` | clean |

**Not run:** `asan`, web, Windows, CI's full round, and after the last merge the suites of Demo and Evo and the graphics tests outside Skatepark: it changes no file they build from. `asan` and the full round come with the train's own pull request.

## Review notes

- **A changed expectation:** a hunter that only follows catches the running player in 13 of 15 starts, not 12, because smoothed routes cut corners. The one that searches does it in 14, and the test now checks that claim directly.
- **A changed test:** the snapshot test of the hunter keeps the player alive while it waits for the call, because on the merged routes the player fell before the hunter came.
- **Known and decided:** in `hard:mixed` by itself the verdict counted more stuck episodes with smoothed routes (0.165 → 0.26 per run). They are enemies resting on purpose, and the routes are not the cause ([finding on #1732](https://github.com/SMB-M87/Kinetra-Lab/issues/1732#issuecomment-8071761231)).

- **From the tester, not a finding of this merge:** enemies, nearly all elites, sometimes overlap a wall by less than 3 units, on both kinds of route ([figures](https://github.com/SMB-M87/Kinetra-Lab/pull/1738#issuecomment-8073190422)).

- **Review restarted for effort, once:** the first reviewer session ran at `high` and did not review, because the pr-review table asks `xhigh` for this change.

### For the next worker

- After this merge: #1627 (the stream shot), then the train's own pull request into `main`.
- The geometry train (#1428) conflicts with this one in seven files under `labs/i4sim/tests` and `tools/bench/tests`; whichever lands second takes the other in.

Sessions: [manager](https://claude.ai/code/session_01PNJvEpYCNTNYR7TWfMZmgv) · [tester](https://claude.ai/code/session_01PNJvEpNZSHShjDXkpJQmkE) · [reviewer](https://claude.ai/code/session_01PNJvEkjzfTF2bX9v6Qu653) · [manager that made the merge](https://claude.ai/code/session_01PNJvEkHxk61k8eEipMCSHj) · [orchestrator](https://claude.ai/code/session_01PNJvEnSzXAjvR9guKdMwUY)

Effort: 163.9k tokens written (≈ 252 pages) · 31.8M read · $25.58 at 2026-12 prices, 18:51 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpYCNTNYR7TWfMZmgv","role":"manager","written":163896,"read":31791565,"usd":25.58,"model":"opus","at":"2026-12-25T18:51:00Z"} -->

https://claude.ai/code/session_01PNJvEpYCNTNYR7TWfMZmgv

---
_Generated by [Claude Code](https://claude.ai/code)_
