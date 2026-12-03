# feat(bench): Demo's adapter for kinetra_bench and Demo's first benchmark

*Pull request [SMB-M87/Kinetra-Lab#373](https://github.com/SMB-M87/Kinetra-Lab/pull/373), merged 2026-12-03 from `feat/demo-bench-adapter`.*

Step 9 of the [optimization test foundation](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#plan-in-pull-requests) (#243): the Demo adapter for `kinetra_bench` and Demo's first benchmark. The plan and its decisions D1–D15 are in the design; this pull request settles only how the step is cut, below. The plan's acceptance: **determinism under threads; A/A equivalent; legacy steering against reciprocal avoidance gives a decided difference.**

## What and why

Demo had no benchmark: nothing measured whether a crowd moves better ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#what-it-takes-over)).

- **Demo's adapter** in its test helpers, `kinetra_demo_bench_adapter` (`demo/testing/bench_adapter.h`). Scenarios are the showcases by their `--scenario` names (`maze` … `swarm`) and `terrain-N` (Terrain with N initial agents); Gravity is refused, it has no agents (D11 keeps it out). Variants are the agents' motion: `{}`, `"avoidance": "legacy"`, `"passing": true`, `"wander": "route"`. A run drives `demo::Simulation` as `Application::advance` does without input (camera follows, the world streams, one tick per frame at 120 ticks per second), with a new session's camera; a case checks that a run without offsets equals the `Application`'s bit for bit.
- **Seeded start offsets (decided with the user, option B).** Of the showcases only Chaos draws from the seed, so every seed ran the others alike. Before the first tick the adapter moves each showcase agent from its authored start by at most `start_offset` (0.1 world units), direction and distance drawn from the seed with Kinetra's random functions; a draw that would make the agent touch a body it did not touch, or overlap one deeper (Swarm's authored slots overlap), is drawn again, and after eight draws the agent keeps its start. Seed 0 keeps the authored scene; Terrain, whose world and crowd the seed already makes, is never moved. The benchmark thus measures a family of runs near each authored scene, as Demo's README says. Demo itself does not change.
- **Metrics of Demo's objective (D11)**, observed after every tick: `deep_overlaps` (pair-ticks of moving bodies deeper than 0.01 units, the crowd invariants' tolerance) and `sweep_exhausted`; `contact_pair_s` (pairs that touch, through Kinetra's `BoundsCache`/`OverlapSweep` and `collide()`); `legs` that arrive, `legs_timed_out` and `legs_per_min`; `formation_error` (Fleet and Swarm: mean distance to the slot); `waiting_agent_s` by `kinetra::ProgressWindows` (0.1 s, 0.01 units: 2.5 % of top speed, as i4sim's 10 mm/s of 400). Descriptive: `awake_agent_s`, `deepest_overlap`, `avoidance_limited_agent_s`; and a `fingerprint` of every moving body's position and velocity after every tick. A nonfinite motion fails the run.
- **Report** per variant: the mean of each statistic per scenario (through `kinetra::describe`), and `statistics.csv` with `--output`; `--events` writes `tick,agent,event,detail` (`arrive`, `timeout`, `deep_overlap`, `sweep_exhausted`), so `recording.csv` works as for every lab.
- **Experiments** in `labs/demo/experiments/`: `standard.json` (every showcase and `terrain-48`, 30 seeds of 60 s, reciprocal avoidance) with `standard.recording.csv`, `avoidance.json` (legacy against reciprocal), `smoke.json` for CTest.
- **`tools/bench`**: only the registration: `lab: "demo"` dispatches to the adapter, `kinetra_bench` links it. No comparison or report code changed; main (with step 6, #371) is merged in. Docs: Demo's README (*Experiments*, tests), the harness README, architecture, the agent guide's boundary table and index, Lab's impact table.

Refs #243

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a run is driven | The `Simulation`, in `Application::advance`'s order without input | Moving bodies before the first tick needs the mutable simulation, which `Application` does not expose; equality with the `Application` is tested |
| Seed and showcases | Seeded start offsets of at most 0.1 units, seed 0 authored (the user's choice, option B) | A paired comparison over seeds needs a spread in every scenario |
| Terrain's crowd | Explicit in the scenario name, `terrain-N` | The default count (48) lives in the presentation layer; the adapter may not include it |
| How a leg ends | Arrived unless the agent now holds exactly where it stood before the tick with a changed goal (Demo's timeout rule) | `Agent` exposes no arrival flag; this reads the documented behavior |
| Waiting destination | A travelling agent's goal; a wanderer's home | A wanderer's aim point moves every tick; with its home, a wanderer that stands still waits |
| The A/A and decided checks | Doctest cases with Kinetra's statistics (`stratified_bootstrap`, `percentile_interval`, `equivalent`), tier by tier | Step 6's verdict needs a metrics type with margins per tier; Demo's margins are not decided (D4 sets i4sim's) |

**Open, for the user** (reported to the coordinator):
- *Demo's metrics in the comparison.* A `BenchMetrics`-like type for Demo would let `kinetra_bench run`/`compare` give a verdict on Demo's experiments; it needs margins per tier and a rule for the formation error, which is a tier only in Fleet and Swarm.

```mermaid
flowchart LR
    F[labs/demo/experiments/*.json] --> B[kinetra_bench: lab demo]
    B --> A[Demo adapter: showcases, terrain-N, motion variants]
    A --> P[play_crowd: Application, one tick per frame]
    P --> O[Observer: overlaps, contact, legs, formation, waiting, fingerprint]
    O --> T[runs.csv and statistics.csv]
```

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| Determinism under threads | Adapter case: 16 runs at 1 and 4 threads equal and equal to `play_crowd()` alone; `kinetra_demo_bench_smoke` (2 threads, then 1, `--compare` with event logs); `standard.json` at `--jobs 1` against the 4-thread output | Targeted, Release |
| A/A equivalent | Adapter case: the same settings under two names, Chaos and `terrain-24`, 10 seeds: every tier's 95 % bootstrap interval is [0, 0] and `equivalent(interval, 0)` | Targeted |
| Legacy against reciprocal decided | Adapter case: Bottleneck, 10 seeds of 10 s, tiers in order; the first tier not equivalent at zero excludes zero with legacy on the worse side | Targeted |
| Start offsets | Adapter cases: at most 0.1 units, no new contact, deterministic per seed, seed 0 and Terrain unmoved; a run without offsets equals the `Application`'s fingerprint (Corridor, Chaos, `terrain-24`, both models) | Targeted |
| The adapter | Scenarios, variants and their faults, ticks, legs and formation, the event log counts what the run counted, the columns, the statistics, every bundled experiment | Targeted |
| Nothing else changes | i4sim's and Dotio's safety nets; Demo's characterizations and goldens | Release, Targeted |
| Windows | CI's UCRT64 and CLANG64 jobs | Full |

## Verification

- `kinetra_demo_bench_adapter_tests` (13 cases, Release and Debug with warnings as errors) pass. The decided case: *Decided on contact_pair_s: legacy minus reciprocal in [1.90831, 5.36669]* (tier 1 zero at zero); A/A: every tier's interval [0, 0], equivalent.
- `kinetra_bench run labs/demo/experiments/standard.json --jobs 1 --compare` (the 4-thread output) `--recorded labs/demo/experiments/standard.recording.csv`: *Every run equals the recording*, *Every run equals the earlier output's, but for the times* (300 runs).
- `avoidance.json` (30 seeds of 60 s, with offsets), means, reciprocal / legacy: contact pair-s Bottleneck 0.085 / 7.873, Swarm 0.085 / 2.310, Corridor 0.000 / 0.413, Chaos 0.022 / 0.172; legs per minute Circle 96 / 63.3, Chaos 434 / 326, Doorway 42 / 29.3; formation error Fleet 1.30 / 2.82, Swarm 1.88 / 4.82 units; deep overlaps 0 everywhere.
- Safety nets on the branch with main merged: i4sim `kinetra_bench run labs/i4sim/experiments/standard.json --output DIR --events --recorded labs/i4sim/experiments/standard.recording.csv` → *Every run equals the recording*; Dotio's standard experiment → *Every run equals the recording*. No existing recording or golden changed (`git diff origin/main --stat` touches only `labs/demo/experiments/standard.recording.csv`, new).
- `cmake --build --preset dev` without warnings; `ctest --preset dev -j4`: 651 of 651 passed.
- `check_docs.py`, `check_math.py --base origin/main`, `check_test_input.py`, `test_verify_impact.py`, `clang-format`: clean.
- CI on 3707973: `checks`, `linux`, `windows (UCRT64)`, `windows (CLANG64)`, `changes` green; the build jobs' logs show `kinetra_demo_bench_adapter:*` and `kinetra_demo_bench_smoke` passing.

## Review notes

- The offsets are drawn in the adapter, not in Demo: a showcase run with seed N ≠ 0 is not what `kinetra_demo --scenario X --seed N` shows; seed 0 is.
- The recording is on Linux with GCC. Demo's logic takes its trigonometry from Kinetra and its characterization lines hold on Windows, so the recording should too, but only CI's smoke run (equality between two runs) is checked there.
- `formation_error` is zero outside Fleet and Swarm, and `legs_per_min` counts the follow scripts' quarter-second retargets as legs there; the objective reads formation error for those two (D11).

https://claude.ai/code/session_01PNJvEmrpxjELesBuuj8yJc

---
_Generated by [Claude Code](https://claude.ai/code)_
