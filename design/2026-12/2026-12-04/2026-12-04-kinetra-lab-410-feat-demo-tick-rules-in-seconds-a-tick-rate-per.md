# feat(demo): tick rules in seconds, a tick rate per variant and the convergence check (#244, step 10)

*Pull request [SMB-M87/Kinetra-Lab#410](https://github.com/SMB-M87/Kinetra-Lab/pull/410), merged 2026-12-04 from `feat/demo-tick-seconds`.*

Step 10 of *Optimization 2: the numerical foundation* (#244), per the accepted [design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#plan-in-pull-requests) (plan row 10, S5, D9, D10): Demo's rules that counted in ticks count in seconds, behind a switch that is off on `main`, plus a tick rate per bench variant and Demo's gated convergence experiment. Every standard recording (i4sim, Dotio, Demo) is unchanged.

## Problem

Demo had no step dimension: it ran at 120 ticks per second only, its bench adapter had no tick rate, and four of its rules (S5 of the design) counted in ticks, so the same rule was another one at another rate:

- `passing_adapter.cpp`: the lane guard sampled another mover every 4 ticks, and a passing plan's progress was a share of one tick's travel.
- `tick.cpp`: reciprocal avoidance's `overlap_horizon` was Kinetra's default, one update.
- Found here: `agent.cpp`'s wander drift drew once per tick scaled by `dt`, a random walk whose spread per second shrinks with the tick (∝ √dt).
- Found by the convergence experiment: `FollowScript` (Fleet, Swarm) waited a quarter second from the tick that gave its last command, dropping the remainder, so its interval rounded up to whole ticks: 0.267 s at 60 ticks per second, 0.250 s at 120, 0.254 s at 240, 0.252 s at 480. Fleet's legs per minute followed it exactly (1,880, 1,976, 1,942, 1,914).

Goals: those rules in seconds behind `NumericsSettings`, bit for bit unchanged at 120 ticks per second; a `ticksPerSecond` variant field; `convergence.json` gated at D9's margins, measured, and each failing gate a finding with its replay. Non-goals: i4sim's motion, avoidance and SAFETY STOP (other steps); any Kinetra change; changing Demo's objective.

## Decisions

Taken here under the coordinator's brief; none is a user decision except the one under *Review notes*.

| Decision | Choice | Why |
| --- | --- | --- |
| The switch | `NumericsSettings::rules_in_seconds`, read from a variant's `{"numerics": {"rulesInSeconds": true}}` | D10: one switch per step, off on `main` |
| The value in seconds | Each rule keeps its value at the reference tick, `reference_tick_seconds = float(1.0 / 120)`, the float Demo's step already is | At 120 ticks per second the switch changes no run bit for bit, so the step is a refactor there (plan row 10) |
| Wander drift without `sqrt` | One draw per reference tick of elapsed time, a double accumulator | Lab has no mathematics (`check_math.py`); the walk is the same process in seconds at every rate, and at 120 it is one draw per tick as before |
| Follow interval | Keeps its remainder (in double) | 4 commands per second at every rate; the same command ticks at 120 for runs under about 55 hours, after which the float tick (a little over 1/120 s) puts one command a tick early |
| Tick rate | Top-level `ticksPerSecond`, 60 to 480, default 120, like i4sim's `stepsPerSecond`; `CrowdRun` carries its rate, so every rate in `runs.csv` is in seconds at it | `BenchMetrics` stays stateless; tier 1 counts pair-ticks and ticks, whose goal of zero is zero at every rate |
| Contact in the convergence gate | A new descriptive metric `contact_episodes` (a pair, by handle, begins to touch), gated within 20 %, instead of `contact_pair_s` | Measured: almost every contact is a touch of one tick at the contact slop's depth, and their number is level from 60 to 480; pair-seconds shrink with the tick by the measure alone (below). The objective's tier 2 stays in pair-seconds |
| Convergence variants | Reciprocal (Demo's default), every Demo switch on (`relativeGuards`, `rulesInSeconds`), the standard scenarios, 30 seeds of 60 s, 60/120/240 against 480 | D9 and plan row 10 |

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| Rules in seconds at 120 change nothing | `bench_adapter_tests.cpp`: five scenarios × three model pairs (passing; route wander with legacy steering; relative guards), switch on equals off, every column; Release: standard scenarios on seeds 31–60, with and without passing and route wander, 300 of 300 fingerprints equal | Targeted + Release |
| Each rule keeps its value at other rates | `world_classes_tests.cpp`: `passing_coordination` at 60/240/480 (sample 2/8/16 ticks, progress distance equal), `overlap_horizon`, the wander angle after the same seconds at 60/240/480; `showcase_tests.cpp`: 240 follow commands per minute at every rate, the same ticks at 120 | Targeted |
| Tick rate in the adapter | Faults (59, 481, 120.5, a string, too many ticks per variant), ticks per variant, rates in seconds at 60 and 240 | Targeted |
| Convergence gates | File test (gates, seeds, baseline, every switch on); `kinetra_demo_bench_smoke` runs `convergence-smoke.json`, an A/A at 240 that passes every gate | Targeted |
| No recording changes | `standard.json` of i4sim, Dotio and Demo against their recordings | Release |

## What and why

- `labs/demo` logic: `NumericsSettings::rules_in_seconds` and `reference_tick_seconds` (`tuning.h`); `passing_coordination()` extracted (a refactor commit), then its sample interval and progress in seconds; `overlap_horizon` in seconds (`tick.cpp`); wander drift per reference tick (`agent.cpp`); `FollowScript` keeps its remainder (`showcase_scripts.cpp`, passed through `Showcase::update` and `ShowcaseRunner`).
- Demo's bench adapter: `ticksPerSecond`, `rulesInSeconds`, per-variant ticks, `CrowdRun::ticks_per_second`, the `contact_episodes` column (after `contact_pair_s`; older recordings without it still compare) and metric.
- `labs/demo/experiments/convergence.json` (gated) and `convergence-smoke.json` (A/A in `kinetra_demo_bench_smoke`).
- Docs: Demo's README (*Rules in seconds*, *Convergence* with results and findings, open point), the bench README.

Part of #244 (its step 10). Does not close it.

## Verification

All on GCC 13.3. Measured at Lab `8527980` (the code of this head but a clang-tidy fix) (Kinetra `7d8e833`, after merging `main`); the same runs at Kinetra `0289d25` before the merge gave every convergence run bit for bit (1,200 of 1,200 fingerprints).

### Switch on against off at 120 ticks per second (Demo's standard experiment, independent seeds 31–60)

| Variant pair | Runs | Fingerprints equal | Verdict |
| --- | --- | --- | --- |
| Reciprocal (standard) | 300 | 300 | *equivalent*, every tier [0, 0] |
| Reciprocal with passing and route wander | 300 | 300 | *equivalent*, every tier [0, 0] |

### Demo's convergence experiment, every switch on (`convergence.json`, exit 1)

Reciprocal, standard scenarios, 30 seeds of 60 s, against 480 ticks per second; 1,200 runs in 280 s on four threads.

| Ticks per second | Tier 1 (gate, none) | Contact episodes (gate, 20 %) | Legs per minute (gate, 1 %) | Waiting (reported) | Contact pair-s (tier 2, reported) | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| 60 | [0, 0] | −28.5 % [−38.9, −17.8] inconclusive | −2.4 % [−3.0, −1.7] **worse** | +8.8 % [−3.8, +21.7] | +174 %, worse | **worse** |
| 120 | [0, 0] | −10.9 % [−21.2, −0.8] inconclusive | −0.5 % [−1.1, +0.1] inconclusive | −2.5 % [−14.2, +9.9] | +68 %, worse | inconclusive |
| 240 | [0, 0] | −5.3 % [−15.4, +4.3] equivalent | 0.0 % [−0.6, +0.7] equivalent | −7.4 % [−17.0, +2.2] | +45 %, worse | **equivalent** |

The same with the switches off and with passing on, gated alike:

| Variant set | 60 | 120 | 240 |
| --- | --- | --- | --- |
| Every switch off | worse (legs −3.0 %) | inconclusive (episodes) | inconclusive (legs +0.5 % [−0.3, +1.3]) |
| Passing, every switch on | worse (legs −0.8 %) | inconclusive | **equivalent** |
| Passing, every switch off | worse (legs −1.2 %) | inconclusive (legs) | inconclusive (legs) |

With the switches on, 240 passes every gate, with and without passing; with them off it does not.

### Findings, each with its replay

`./build-release/kinetra_bench run labs/demo/experiments/convergence.json --variant V --scenario S --seed N --events`

1. **Contact in pair-seconds measures the tick** (fixed in the gate, `contact_episodes`). Instrumented on Terrain, 10 seeds of 60 s: 31, 29, 33, 33 episodes at 60, 120, 240, 480 ticks per second, of which 29, 26, 32, 31 last one tick, at a mean depth of 0.0007–0.0010 units (the contact slop); pair-seconds 0.142, 0.039, 0.016, 0.013 per run. Bottleneck alike (60–100 episodes at every rate, depth 0.0001–0.0004). So `contact_pair_s` ≈ episodes × dt; the objective's tier 2 keeps it, and in a convergence comparison it is only reported.
2. **Fleet's legs followed the follow script's interval rounded to whole ticks** (fixed, `rulesInSeconds`): before, 1,880 / 1,976 / 1,942 / 1,914 legs per minute at 60 / 120 / 240 / 480, the inverse order of the intervals 0.267 / 0.250 / 0.254 / 0.252 s.
3. **Doorway at 60 ticks per second completes one round fewer** (open): 36 legs against 42 in every seed, with every switch on and off alike. Replay `--variant tick-60 --scenario doorway --seed 1`: each round one agent arrives about a second after the others (agent 3 at 15.63 s, agent 5 at 25.03 s), rounds of 9.4 s against 8.27 s at 120, 240 and 480, whose rounds agree within 0.03 s. It is the coarse tick's motion at the door, not a rule in ticks; this is what fails 60 on legs.
4. **Fleet's and Swarm's formation legs stay step-dependent** (open): legs are a formation's arrivals between two commands 0.25 s apart, so a few milliseconds of arrival latency per leg move whole legs: Fleet −1.1 % at 120 in every seed (`--variant tick-120 --scenario fleet --seed 1`), Swarm −5.4 % [−9.1, −1.9]. This keeps 120 *inconclusive* on legs.
5. **Contact episodes fall at coarse ticks** in Maze, Bottleneck and Chaos (−33 % to −54 % at 60; `--variant tick-60 --scenario bottleneck --seed 1`), probably because the observer reads the bodies only after a tick and misses touches that begin and end in between.

No deep overlap and no exhausted sweep at any rate.

### Checks

- `kinetra_bench run labs/<lab>/experiments/standard.json --output DIR --events --recorded labs/<lab>/experiments/standard.recording.csv` for i4sim, Dotio and Demo, Release, after the merge of `main`: *Every run equals the recording* (Demo's recording predates `contact_episodes` and compares on its columns).
- `ctest --preset dev -LE soak -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_metamorphic:|_bench_adapter:|_bench_smoke$|_inspector_trace)|^kinetra_bench'`: 230 of 230 passed (dev, Kinetra `7d8e833`)
- `check_math.py --base origin/main` (nothing new), `check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py`, `clang-format --dry-run` on the changed sources: clean. `tidy_changed.py --base origin/main`: clean after one fix (`emplace_back`).
- CI (checks, linux, windows UCRT64 and CLANG64, changes): see the checks of this PR.

## Review notes

- **For the user (via the coordinator): the convergence gate on contact is in episodes, not pair-seconds.** D9 says "contact within 20 %"; in pair-seconds no tick rate can pass, since the measure itself scales with the tick (finding 1). Episodes are a descriptive metric, so the objective is unchanged; whether tier 2 of Demo's objective should also count episodes is open.
- Findings 3–5 remain: 120, Demo's own rate, is *inconclusive* against 480, and 60 *worse*. None is a rule in ticks; 3 and 4 are seen with every switch off too.
- The design's open point ("Demo's `World::step` uses two substeps per step and drops the travel of all bodies when its event budget runs out; whether either shows in Demo's convergence experiment is open until step 10"): no exhausted sweep budget at any rate from 60 to 480.
- Route wander's leg also restarts from the tick it ends on (`agent.cpp`, `leg_left = replan_interval`), up to one tick per 2 s leg; not measured, as route wander is not Demo's default. Left as it is.
- CI's first run failed on Windows CLANG64: `-Wshadow` on the new follow test's loop variable `tick`, which shadows `demo::testing::tick` under Clang only; renamed, and every changed source checked with Clang and CI's warning flags.
- The convergence files gate `contact_episodes`, so a recording made before this PR compares only on its own columns, as the harness allows.

https://claude.ai/code/session_01PNJvEp8Xa8v5jQnjsbKAUo

---
_Generated by [Claude Code](https://claude.ai/code)_
