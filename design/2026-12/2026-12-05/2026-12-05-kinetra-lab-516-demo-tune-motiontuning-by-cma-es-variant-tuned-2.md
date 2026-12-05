# Demo: tune MotionTuning by CMA-ES, variant tuned (#248 step 12)

*Pull request [SMB-M87/Kinetra-Lab#516](https://github.com/SMB-M87/Kinetra-Lab/pull/516), merged 2026-12-05 from `feat/demo-tuning`.*

Step 12 of [#248](https://github.com/SMB-M87/Kinetra-Lab/issues/248) ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#tuning-by-search)): Demo's `MotionTuning` tuned by `kinetra_bench tune` (step 7, #474), the result as variant `tuned` in Demo's experiments. The defaults stay as they are, so the standard recording and the goldens are unchanged; step 14 adopts the values with the one re-recording.

## Problem

The design tunes Demo's `MotionTuning` (response time, look-ahead, clearance, separation radius and weight, horizon, passing bias) for contact (tier 2 of Demo's objective) by the best worst seed, under no deep overlap and legs per minute not worse, and accepts the tuned variant when, on held-out seeds 101–130, every gate of Demo's experiment passes and the worst seed of the tuned metric is better in every scenario. Demo's adapter could set none of these values, and `tune` refused every scenario without contact.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a variant sets the values | `"motion": {...}` in Demo's adapter: `responseTime`, `lookahead`, `clearance`, `separationRadius`, `separationWeight`, `horizon`, `passingBias`, each at its default unless set, checked by `demo::validate()`; top speed and acceleration are no tuning parameters | Every name of the design; defaults written out give today's run bit for bit |
| Tuned parameters | Response time, horizon, clearance and passing bias | Demo runs reciprocal avoidance; look-ahead and separation are read by legacy steering alone, so they are flat directions for the search |
| Scenarios | Every showcase on training seeds 1–30; Terrain left out | Terrain's contact episodes are all of props, which these values do not reach: on the held-out seeds the first tuning left 27 of its 30 runs equal, so it can never show a better worst seed, and its constant share floored the score |
| Scenarios without contact | `tune` no longer refuses a scenario whose baseline mean of the tuned metric is zero: it is not scored, its runs judge the constraints, and its worst held-out seed may not get worse | The first tuning, trained on the scenarios with contact alone, lost 67 % of Circle's legs per minute and 9 % of Crossing's unseen (finding below) |
| Acceptance experiment | [motion-tuning.json](labs/demo/experiments/motion-tuning.json): every showcase and `terrain-48` on seeds 101–130, `reciprocal` against `tuned`; gates: deep overlaps and exhausted sweeps at most 0 in every run, contact episodes *better* beyond tier 2's 5 %, legs per minute *not worse* within 1 % | The design's tuning acceptance over all of Demo's scenarios, which the tuning's own validation covers only for its training scenarios |
| Tuning file | [tuning/motion.json](labs/demo/experiments/tuning/motion.json), beside the experiments in a subdirectory | The experiments directory holds experiment files only, which a test reads one by one |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The motion object and its faults | `kinetra_demo_bench_adapter:` reading, defaults, unknown names, invalid values; defaults written out equal no object (fingerprint), another horizon changes the run | Targeted |
| The tuning file builds valid candidates | `kinetra_demo_bench_adapter:` every corner of the search box builds an adapter; the start is today's `MotionTuning` | Targeted |
| A scenario without the tuned metric | `kinetra_bench:` tuning cases: not scored, all-zero refused, worst held-out seed not worse, the report | Targeted |
| The tuning acceptance | `kinetra_bench tune labs/demo/experiments/tuning/motion.json`, then `kinetra_bench run labs/demo/experiments/motion-tuning.json` (Release, by hand) | Measurement |
| Defaults unchanged | No change to `tuning.h`; `kinetra_demo_bench_smoke` and the standard recording | Targeted |

## What and why

- Demo's adapter reads `"motion": {...}` ([bench_adapter.cpp](labs/demo/tests/bench_adapter.cpp)); at its defaults the run is today's.
- `tune` scores only the scenarios whose baseline mean of the tuned metric is not zero; the others judge the constraints and, validated, may not get worse ([tuning.cpp](tools/bench/src/tuning.cpp), [harness README](tools/bench/README.md#tuning)).
- [tuning/motion.json](labs/demo/experiments/tuning/motion.json) and [motion-tuning.json](labs/demo/experiments/motion-tuning.json) with the variant `tuned`; the measurement in [Demo's README](labs/demo/README.md#tuning).

Part of #248 (step 12).

## Result

Second tuning: every showcase on seeds 1–30, Terrain left out; 20 generations of 8, 160 evaluations of 300 runs of 60 s, 4 jobs, 88 minutes with the validation (Linux, GCC, Release). Convergence: the median score of a generation 3.33 → 1.40, the horizon's spread 0.59 → 0.05 s, moving to its lower bound 0.5; the score counts episodes, so Maze, under one per run, moves it in steps. Best: generation 17 candidate 2, score 0.714 against the baseline's 5.56, every constraint passed.

| Value | Today | `tuned` |
| --- | --- | --- |
| `responseTime` (s) | 0.25 | 0.696 |
| `horizon` (s) | 1.5 | 0.517 |
| `clearance` (units) | 0.05 | 0.194 |
| `passingBias` | 0.05 | 0.059 |

Tuning acceptance on the held-out seeds 101–130 (`motion-tuning.json`, every showcase and `terrain-48`, exit 0): **every gate passes**.

| Gate | Today → `tuned` | Verdict |
| --- | --- | --- |
| Deep overlaps and exhausted sweeps, at most 0 | 0 in all 330 runs | within the limit |
| Contact episodes, *better* beyond 5 % | 2.97 → 1.23 per run, −58.6 % [−63.3, −53.8] | better |
| Legs per minute, *not worse* within 1 % | +0.8 % [−0.1, +1.6] | not worse |
| Waiting (reported) | −24.2 % [−49.4, +4.1] | inconclusive |

Worst held-out seed in contact episodes (the tuning's validation): Maze 3 → 1, Bottleneck 14 → 5, Chaos 5 → 2, Swarm 12 → 6, Rally 12 → 7, better in every showcase with contact; 0 → 0 in the others. Terrain (not trained) 3.7 → 3.67 per run.

**Reported, not gated:** legs per minute per scenario: Bottleneck +12.6 %, Rally +12.0 %, Chaos +8.2 %, Swarm +3.7 %, Maze +1.9 %, Doorway, Crossing equal, Corridor −0.2 %, **Fleet −9.4 %** and **Circle −16.7 %** (every seed). The pooled gate weighs each scenario the same and lets these two pay for the gains elsewhere. One value at a time (seeds 101–102): Circle's loss is the horizon's alone (80 with it, 96 with each other value), Fleet's mostly the clearance's (1938 against 2020). For step 14 to weigh.

## Findings

**First tuning** (commit 69a5274) (training on Maze, Bottleneck, Chaos, Swarm, Rally and `terrain-48`, the scenarios with contact; 15 generations of 8, 121 evaluations of 180 runs of 60 s, 4 jobs, 60 min): best candidate responseTime 0.555, horizon 0.778, clearance 0.132, passingBias 0.008, three of them near a bound; score 5.56 → 1.43. On the held-out seeds over its six scenarios: contact episodes −52.9 % [−57.9, −48.0], legs per minute +10.1 % [+8.8, +11.5], no deep overlap; the worst seed better everywhere but Terrain (10 against 10). Over all eleven scenarios it fails the legs gate: Circle 96 → 31.7 legs per minute (−67 %), Crossing 66 → 60 (−9 %), which training never saw. Hence the change to `tune` and the second tuning.

## Verification

Targeted (Lab's impact table for `demo` and `bench`), locally:

- `cmake --build --preset dev --target kinetra_bench kinetra_bench_tests kinetra_demo_bench_adapter_tests kinetra_i4sim_bench_adapter_tests kinetra_dotio_bench_adapter_tests`, then `ctest --preset dev -R '^kinetra_(bench|i4sim_bench_adapter|dotio_bench_adapter:|dotio_bench_smoke$|demo_bench_adapter:|demo_bench_smoke$)'`: 103 of 103 passed, `kinetra_bench_tune_smoke` among them.
- Defaults unchanged: `kinetra_bench run labs/demo/experiments/standard.json --events --recorded labs/demo/experiments/standard.recording.csv` (Release): "Every run equals the recording". No opname or golden changed.
- The tuning and the acceptance by hand, as above (Release, 4 jobs).
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 5 runs clean; `python3 tools/math_check/check_math.py --base origin/main`: nothing new; clang-format on every changed C++ file; `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
- Merges with current main without conflict.
- Pending: CI's gate (Ubuntu and both Windows builds).

## Review notes

- The design names seven values; four are tuned, since Demo runs reciprocal avoidance and look-ahead and separation are legacy steering's. The adapter reads all seven.
- The design's acceptance asks a better worst seed "in every scenario": Terrain cannot have one (its contact is of props), and the showcases without contact cannot be better than zero, so the check is: better where scored, not worse elsewhere.
- The horizon ends at 0.517 s against a bound of 0.5, and is what costs Circle its legs; a narrower range, or a per-scenario legs constraint, is the lever if step 14 wants Circle kept.
- A worker restart killed the second tuning after generation 9; `tune` has no resume, so it was rerun from the start (deterministic, the same candidates).

https://claude.ai/code/session_01PNJvEoBXdUGmhBRYbVn5Fh


---
_Generated by [Claude Code](https://claude.ai/code)_
