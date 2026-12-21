# feat(dotio): tune the rules player with CMA-ES, feel the walls, and check the weights on every platform (#1189 L3)

*Pull request [SMB-M87/Kinetra-Lab#1218](https://github.com/SMB-M87/Kinetra-Lab/pull/1218), merged 2026-12-21 from `feat/1189-l3-dotio-agent-training`.*

## Problem

Step L3 of the plan in #1191: Dotio's rules player (L2, #1209) plays with hand-set weights and dies cornered, because `observe` shows no walls. L3 tunes its weights with CMA-ES per difficulty, commits the tuned weights, gives the tuning a dispatched workflow, and checks in CI that the committed weights still play a recorded table on Linux, Windows and the web.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Walls in `observe` | `walls`: up to 8 points where a feeler from the player meets a wall within 8 world units (east, then every 45° counterclockwise), in `observe`'s world frame | The plan's first lever. Built from Dotio's `Grid::is_intersecting_any_cell` (Kinetra's `segment_grid`); a change to the channel, not to Dotio's rules: no preset or existing fingerprint moves. Walls alone lift LEGENDARY's median from 14.5 s to 17.0 s |
| Wall weights | `wall_reach` (3) and `wall_push` (2): a wall within reach pushes by `wall_push / distance`, like an enemy. A record without `walls` is read as no walls | The same shape as the enemy push, so it tunes the same way |
| The search space | CMA-ES searches the unit cube Kinetra's `CmaEs` keeps; a weight is `point × most`, with `most` per weight in `rule_weight_fields` (4× the hand-set weight; 1 for `arrow_side` and `momentum`, 2 for `aim_lead`, 8 for the wall weights) | A product is no interpolation, so no Kinetra function is missing and `check_math` stays quiet; every weight stays non-negative |
| What the training returns | The search's final mean, when it beats the start on the training seeds; else the start. The best single candidate is reported as `best_candidate_mean` | The best candidate overfits seeds 1–16: on LEGENDARY it scored 31.0 s in training but a median of 18.1 s on 1001–1032; the mean scored 26.2 s and 18.3 s |
| Objective | Mean seconds survived over training seeds 1–16, a training episode capped at 300 s (`--cap-seconds`) | Smooth enough for CMA-ES; the median of 16 seeds moves in steps |
| Generations per difficulty | LEGENDARY and HARD 60, MEDIUM 20, EASY 5 | MEDIUM's and EASY's episodes reach the 300 s cap, so a generation costs minutes; EASY starts at the cap on all 16 seeds, so its weights stay the hand-set ones |
| The CI check | `kinetra_dotio_agent_check` plays the committed weights on seeds 1001–1004 of every difficulty, capped at 60 s, and compares each episode's line (seconds, kills, reason, ticks, fingerprint) with `labs/dotio/agent/check.jsonl`, compiled in. A CTest on Linux and Windows; the web job builds it with Emscripten and runs it under node | One table for three platforms; the web needs no file system. `--write` prints a new table |
| Where the search starts | `--start hand-set` (the default), `committed` or a weights file; the workflow's `start` input offers hand-set and committed, hand-set by default | The committed files are the tuned ones: starting from them, a rerun continues the tuning instead of reproducing the files (the tester's finding 2) |
| Training executable | `kinetra_dotio_agent_train` beside `kinetra_dotio_agent`, sharing `seed_range` through a private header | Other defaults (seeds 1–16, cap 300) and options than the evaluation |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A point of weights round-trips, and a point outside the cube clamps | `kinetra_dotio_agent:a point of rule weights…` | unit |
| A weights file reads back | `kinetra_dotio_agent:a weights file reads back…` | unit |
| Training is deterministic on one thread or two, never loses ground, logs each generation | `kinetra_dotio_agent:training gives the same weights…` | unit |
| Training refuses no seeds and no generations | `kinetra_dotio_agent:training refuses…` | unit |
| A wall within reach pushes the player away, one beyond does not | `kinetra_dotio_agent:a wall within wall_reach…` | unit |
| `observe` answers the walls a feeler meets, beside a wall to the east | `kinetra_dotio_control:observe answers the walls…` | unit |
| The trainer writes weights the evaluation plays, starts from hand-set, committed or a file and refuses a missing one, and refuses zero generations | `kinetra_dotio_agent_smoke` | smoke |
| The committed weights play the recorded table | `kinetra_dotio_agent_check` (Linux, Windows), `node build-web/kinetra_dotio_agent_check.js` (web job) | CI |

## What and why

Part of #1189 (step L3 of #1191).

- `observe` gains `walls`; the rules player feels them with two new weights.
- `train_rule_weights` (CMA-ES over the 16 weights, `labs/dotio/src/agent/training.cpp`) and the executable `kinetra_dotio_agent_train`.
- Tuned `labs/dotio/agent/weights-{legendary,hard,medium}.json`; EASY keeps the hand-set weights, already at the cap.
- `kinetra_dotio_agent_check` and its recorded table `labs/dotio/agent/check.jsonl`, run by CTest and by CI's web job under node.
- `.github/workflows/dotio-agent.yml`: `workflow_dispatch` (difficulty or all, generations, seeds, cap), Release, trains, evaluates idle, flee and the tuned rules on 1001–1032, writes the table to the job summary, and uploads `dotio-agent-<difficulty>`.

**The committed weights come from** (Release `headless`, 4 cores; wall times measured with other checks running beside the last three):

```
build-headless/kinetra_dotio_agent_train --difficulty legendary --generations 60 --start hand-set --jobs 4 --out DIR   # 236 s
build-headless/kinetra_dotio_agent_train --difficulty hard --generations 60 --start hand-set --jobs 4 --out DIR        # 710 s
build-headless/kinetra_dotio_agent_train --difficulty medium --generations 20 --start hand-set --jobs 4 --out DIR      # 823 s
build-headless/kinetra_dotio_agent_train --difficulty easy --generations 5 --start hand-set --jobs 4 --out DIR         # 464 s, weights unchanged
```

The defaults (seeds 1–16, cap 300 s, step 0.15, search seed 1189, start hand-set) are the workflow's; dispatching it with the same difficulty and generations and start `hand-set` is expected to reproduce each file, since the episodes are the same on any number of threads, but a `workflow_dispatch` workflow runs only from `main`, so that has not run yet (open point in *For the next worker*). Start `committed` continues the tuning from the committed files.

**Result, seconds survived on evaluation seeds 1001–1032, cap 1200 s** (median / 10th percentile / best):

| Difficulty | idle | flee | rules, hand-set with walls | rules, tuned |
| --- | --- | --- | --- | --- |
| EASY | 13.5 / 9.2 / 35.1 | 20.5 / 14.5 / 37.8 | 1200 / 1200 / 1200 (32 capped) | the same weights |
| MEDIUM | 8.6 / 7.3 / 19.8 | 14.3 / 10.7 / 27.6 | 149.0 / 54.9 / 1200 (3 capped) | **1200 / 1200 / 1200** (30 capped; worst 738.1, seed 1003) |
| HARD | 7.2 / 5.6 / 13.1 | 10.4 / 7.8 / 21.7 | 25.1 / 20.1 / 38.7 | **47.4 / 28.4 / 356.7** (seed 1008) |
| LEGENDARY | 5.6 / 4.4 / 10.1 | 8.1 / 6.5 / 14.6 | 17.0 / 12.4 / 25.2 | **18.3 / 13.2 / 26.7** |

L2's hand-set rules without walls on LEGENDARY: 14.5 / 11.0 / 25.3. **The bar is not reached:** the best LEGENDARY seed survives 26.7 s of the 1,200 the user set. Weights alone move LEGENDARY little; the next levers are in *For the next worker*.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: rows of more than one area, CI and presets).

- `cmake --build --preset dev` of the impact table's dotio targets (with `kinetra_dotio_agent_train` and `kinetra_dotio_agent_check`), and `ctest --preset dev -R <the dotio regex>`: 305 tests, all passed but the table's own test while `check.jsonl` was still empty; after them `ctest --preset dev -R '^kinetra_dotio_agent'`: 37 of 37 passed (the check 32 s in Debug).
- Web: Emscripten 7.0.3, `cmake --preset web`, `cmake --build build-web --target kinetra_dotio_agent_check`, `node build-web/kinetra_dotio_agent_check.js`: the 16 episodes equal the table, exit 0; with an empty table it exits 1. GCC Debug and the wasm Release build print the same table.
- Clang `-fsyntax-only` with the Lab warnings on every changed file; clang-format 23.1.5 `--dry-run --Werror`; `tools/tidy/tidy_changed.py --base origin/main`: clean.
- `check_math.py --base origin/main` (nothing new), Kinetra's `check_comments.py`, `check_docs.py`, `check_copies.py --base origin/main`: clean. `python3 -B -m unittest discover -s tools/ci/tests`: 125 OK.

## Review notes

- `observe`'s new `walls` changes no fingerprint: no recorded run or existing test moved.
- After the tester: the feelers now run counterclockwise in `observe`'s frame (finding 1). The rules player sums the walls in feeler order, so the flip moved two MEDIUM episodes of the check table by floating-point rounding; all four difficulties were retrained from hand-set with the commands above and the table recorded again. The table above is from that run.
- `CMakePresets.json`'s `web` build preset now also builds `kinetra_dotio_agent_check`; it is linked with `-sEXIT_RUNTIME=1`, so node returns its exit code.
- After the review: the workflow installs `ccache` (the `headless` preset's launcher) and prints every generation's line; `check.jsonl` is pinned to `text eol=lf`; a seed range may no longer end at 2^64 − 1, whose loop would wrap; the engine row names `cma_es`.
- `tools/verify/impact.md`: the dotio rows name the two new targets. A code span there longer than 80 characters makes `check_copies.py` pair backticks wrongly, so row 30's targets are two spans.

### For the next worker

- **For L4's wiki page:** the table above is the final table. The workflow's artifacts are named `dotio-agent-<difficulty>`; each holds `weights-<difficulty>.json`, `training-<difficulty>.jsonl` (one line per generation, then a summary), and `evaluation/` with `<policy>-<difficulty>-episodes.jsonl`, `-summary.json`, `records/<policy>-<difficulty>-<seed>.run`, and the watchable `rules-<difficulty>-best-<seed>.txt` and `-worst-<seed>.txt` replays for Dotio's replay window. The job summary prints the table.
- Re-record the check table after any change to the weights or the logic: `build-dev/kinetra_dotio_agent_check --write > labs/dotio/agent/check.jsonl`.
- LEGENDARY is far from the bar. The levers not tried (more training seeds, a longer `observe`, the learned policy (b)) and the table above are in #1221, in the backlog without a version; L4's wiki page links it too.
- **Open point, after the merge:** dispatch *Dotio agent* for each difficulty with the generations above and `start: hand-set`, then compare each artifact's `weights-<difficulty>.json` with the committed file. If they differ, the runner's toolchain does not reproduce the container's training: reword the claim above and in the workflow's `start` input.
- A 30-minute background command is killed: run long training with a longer timeout.

Sessions: step subagent of the [manager](https://claude.ai/code/session_01PNJvEmC9XSZGhV1uzWrsf1)

Effort: 122.3k tokens written (≈ 188 pages) · 35.6M read · $21.75 at 2026-12 prices, 02:15 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmC9XSZGhV1uzWrsf1","role":"manager","written":122259,"read":35573040,"usd":21.7466526,"model":"opus","step_model":"opus","at":"2026-12-21T02:15:28Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
