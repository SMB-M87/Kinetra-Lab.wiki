# fix(dotio): the speed gate limits the search, not a ratio that a faster game breaks

*Pull request [SMB-M87/Kinetra-Lab#1559](https://github.com/SMB-M87/Kinetra-Lab/pull/1559), merged 2026-12-23 from `fix/1543-dotio-strength-speed`.*

## Problem

`main` is red: `kinetra_dotio_strength_speed` failed after #1392 with "level 4 keeps 43.6 % of level 0's updates per second" against a floor of 50 %. No strength level got slower. The gate divided level 0's time by a level's time, and #1392's new `Crates::update` made level 0 itself much faster. The search's cost stayed the same, so its share of a shorter run grew.

| 4 seeds, Hard, 3600 updates, GCC Release, one cloud machine | Level 0 | Level 4 | Difference |
| --- | --- | --- | --- |
| ed2b4f8, last green | about 0.79 s | about 1.37 s | about 0.58 s |
| b123e145, `main` | about 0.45 s | about 1.0 s | about 0.55 s |

## Decisions

Decided by orchestrator 20 on the user's delegation, **for the user to look at**: a new gate, no change to the agent's play.

| Decision | Choice | Why |
| --- | --- | --- |
| What the gate measures | The time a level adds to level 0, as a share of a fixed workload in the test | The old ratio fell when the rest of the game got faster, without a slower search |
| The fixed workload | Dependent chains of integer steps, a walk through a 2 MB table and divisions, timed beside the games; no game or engine code | No change to the game moves it. A first version with a sort ran twice as fast under Clang as under GCC; this one takes the same time under both |
| Its size | 4.4 million rounds: about 0.74 s where level 0 took about 0.79 s at ed2b4f8 | The old gate let a level add at most level 0's whole time, so 100 % of the workload is the old limit at the last green commit, a little tighter |
| The limits | Level 2: 35 %, level 3: 70 %, level 4: 95 % | All below the old 100 %. Highest reading on a CI runner: 26.2, 57.7 and 83.6 % (CLANG64) |
| A lower bound | A level that adds less than 5 % fails | Found by the tester: a level that no longer searches would pass. Without a search the test reads 1.7-1.9 %. A search made about three times faster would also bring level 2 under the bound; lower it then |
| Noise | Each game and the workload three times per seed, the best counts | Single runs moved more; the test takes about 10 s |
| The search | Same plans, less work: the distance table is built only when a pursuer stands in the window, and a move checks the capture of the piece that moved | Takes about a tenth off the time level 4 adds |
| Not done | A smaller budget for level 4 (53.4 % on the old gate at 2500) or a smaller search table (49.3 %) | Both change how the agent plays |

**Where the new gate is weaker than the old one:**

- Against today's faster level 0, the old rule would allow level 4 to add about 0.45 s here; the new one allows about 0.70 s, and level 3 about 0.52 s. That stricter rule is the one that fails `main` without a slower search.
- It no longer notices when level 0 gets slower; the old gate did not fail on that either, it got easier.
- A moderate slowdown can pass at every level. In the tester's four runs with doubled budgets level 2 never went over its limit, level 3 once and level 4 three times (85.2-98.8 %); 1.5 times the budgets passed all four. The old gate allowed levels 2 and 3 more still. Level 4 has room for about 14 % more search time on CLANG64 and about 27 % on the Linux runner.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The gate passes with a margin of at least 5 points | 6 Release runs, alternating with a build without the search fix | Local, below |
| It holds on every CI runner | A manual run of CI, which runs the soak tests | CI |
| The agent plays the same | World fingerprints at levels 0-4 against `main`, seeds 1-6, Hard and Legendary | Local, below |
| A capture found by the last move is the capture the whole position shows; the noise and the late distance table hold too | Four new tests in `pursuit_search_tests.cpp`, three of them the tester's | Targeted |
| A level that searches nothing fails the gate | The test run once with every level set to 0: it fails | Local |

## What and why

Closes #1543

Repairs red `main`: the speed gate of Dotio's strength levels now limits what the search itself costs, and the search does less work for the same plans. The engine pointer stays 69a6189c.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`)

- Six alternating Release runs, share of the fixed work per level:

| Build | Level 2 (limit 35) | Level 3 (limit 70) | Level 4 (limit 95) |
| --- | --- | --- | --- |
| This branch | 15.3-19.1 % | 38.2-44.4 % | 59.9-68.6 % |
| Without the search fix | 23.8-26.4 % | 46.9-53.0 % | 69.6-74.5 % |

- The old measure on this branch: level 4 keeps 46.8 % of level 0's updates (43.8 % on `main`; median of 6), so the old floor would still fail.
- CI, manual run [51253462599](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51253462599) at 7943a61fa, one reading per runner. That commit kept the limits at zero, so its soak step fails on purpose:

| Runner | Level 2 | Level 3 | Level 4 |
| --- | --- | --- | --- |
| linux (build) | 17.7 % | 47.5 % | 74.6 % |
| windows (UCRT64) | 22.9 % | 51.0 % | 75.9 % |
| windows (CLANG64) | 26.2 % | 57.7 % | 83.6 % |

- World fingerprints equal to `main` at every level compared (60 runs).
- `ctest --preset dev` with the regex of `verify_impact.py` plus the speed test, which skips in Debug: 343 of 343.
- `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_math`, clang-format and `tidy_changed.py`: clean.
- A manual CI run with the limits in place, at 753909fb8: [51261792516](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51261792516): every job green, and `kinetra_dotio_strength_speed` passes on linux (build), UCRT64 and CLANG64.

## Review notes

Judge the gate itself: is it weaker anywhere than the old one, beyond the points listed above?

### For the next worker

- A gate that divides by something the game does moves when the game gets faster; divide by fixed work.
- Kinetra's search templates hold more exact speed: SMB-M87/Kinetra#868 (46.8 % to 50.7 % on the old measure in a trial).
- A soak test prints its numbers in CI only when it fails.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpoHimKqGdJre4c3Kx) · [tester](https://claude.ai/code/session_01PNJvEkLdymf3EQQYY7mih6) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 71.3k tokens written (≈ 110 pages) · 21.1M read · $7.57 at 2026-12 prices, 06:44 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpoHimKqGdJre4c3Kx","role":"worker","written":71285,"read":21100331,"usd":7.57,"model":"opus","at":"2026-12-23T06:44:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
