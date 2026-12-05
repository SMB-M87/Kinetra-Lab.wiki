# test(bench): mutation check of the guarantee gates (#245, step 9)

*Pull request [SMB-M87/Kinetra-Lab#518](https://github.com/SMB-M87/Kinetra-Lab/pull/518), merged 2026-12-05 from `feat/guarantee-mutation-check`.*

Step 9 of #245's [plan](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-geometry-guarantee#plan-in-pull-requests): a mutation check of the guarantee gate. Kinetra's part, `kinetra::GuaranteeMutation`, merged in [Kinetra#225](https://github.com/SMB-M87/Kinetra/pull/225); its pointer is on `main` (#517).

## Problem

A gate that never fails proves nothing. The [acceptance](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-geometry-guarantee#acceptance) asks that a mutation that drops one hard constraint, or reverts to the minimax relaxation, makes tier 1 nonzero and fails the guarantee gate (`guarantee.json` per lab, i4sim and Demo), while without a mutation the gate passes as now.

Goals: both mutations reachable only from tests and bench variants, never from the defaults; a fast check with an exit code CI reads; the full check on 30 seeds by hand. Non-goals: changing the guarantee, its gates or any recording; i4sim's profiles (step 8); Dotio.

## Decisions

Technical choices made here (no open decision for the user; the Demo scope below agreed with the orchestrator):

| Decision | Choice | Why |
| --- | --- | --- |
| Where the fault lives | `AvoidanceSettings::mutation` in Kinetra (`GuaranteeMutation`, `none` by default, not read with `off`); in the labs `GeometrySettings::guarantee_mutation`, set only by a bench variant's `"geometry": {"guaranteeMutation": "<name>"}` and only with `guaranteedAvoidance` | The faults sit inside `avoid_collisions`; a test-only copy of the solver would check the copy, not the code the labs run. A variant's geometry object is how every switch of #245 is reached, and nothing else sets it |
| Drop one hard constraint | Of each solve's hard constraints, the one with the smallest margin (the neighbor the agent may move toward the least, the first by id on a tie); its ORCA plane stays | The constraint most likely to bind: the strongest single-constraint mutant |
| Revert to the minimax relaxation | `off`'s minimax relaxation over the hard planes and the ORCA planes alike, from the agent's velocity, without the check of the result against the hard constraints | What the guarantee replaced: a hard plane gives way as an ORCA plane does |
| Which gate the check runs | i4sim: `guarantee.json`'s floors, seeds, run and both gates (`guarantee-mutation.json`). Demo: its contact gate alone (`agent_contact_episodes` at most 0), over every scenario but Swarm | Demo's `guarantee.json` fails on `main` without a mutation: Swarm's authored start overlaps, outside the guarantee by its contract, and legs per minute are 6.7 % *worse* ([the guarantee](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/demo/README.md#the-guarantee)). A mutation check needs a gate the guarantee passes, so Demo's checks the gate that guards the guarantee, where it holds |
| CI | `kinetra_bench_guarantee_mutation:<lab>` (label `unit`): each lab's `guarantee-mutation-smoke.json` through `tools/bench/tests/guarantee_mutation.cmake`, which requires exit 1, the guarantee *equivalent* (passes) and each mutation *worse* on the contact gate. i4sim: 4320x2400 and 8640x4800, seeds 1–2, 120 s at 200 steps per second (~11 s in Release); Demo: Bottleneck, seeds 24 and 27, 60 s (~2 s) | Small and deterministic; seeds chosen where both mutations touch. The throughput gate needs ten pairs and stays in the hand-run file. A future change that makes a mutation stop touching in the smoke fails the test, which then needs new seeds |

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| Each mutation breaks the guarantee | Kinetra: the head-on pair the guarantee keeps apart comes within the clearance under each (`kinetra_avoidance_guarantee`) | Targeted |
| The gate catches each mutation, and passes the guarantee | `kinetra_bench_guarantee_mutation:i4sim`, `:demo`; by hand `guarantee-mutation.json` per lab, 30 seeds | Targeted, by hand |
| The mutation is reached only by a bench variant | Adapter tests: default `none`; the names; an unknown name and a mutation without `guaranteedAvoidance` refused | Targeted |
| The files carry the guarantee's gates | `kinetra_bench_tests` (i4sim) and Demo's adapter tests compare them with `guarantee.json` | Targeted |
| Defaults and recordings bit for bit | `kinetra_bench_standard:demo`, `:dotio`, `:i4sim` against their recordings; with `none` the solver's path is unchanged | Targeted |

## What and why

- i4sim (`mover_steering.cpp`, one line beside the guarantee's) and Demo (`tick.cpp`) pass the variant's mutation to Kinetra; `labs/shared/tests/.../guarantee_mutation_names.h` names the values for both adapters.
- `guarantee-mutation.json` and `guarantee-mutation-smoke.json` in both labs; the CTest script and its two tests; docs in `tools/bench/README.md`, i4sim's tests README and Demo's README.

Part of #245.

## Results

MEASUREMENT

## Verification

- `cmake --build build-headless --target kinetra_bench kinetra_bench_tests kinetra_i4sim_bench_adapter_tests kinetra_demo_bench_adapter_tests kinetra_dotio_bench_adapter_tests` (Release, Kinetra `da55585`), then `ctest -R '^kinetra_(bench|i4sim_bench_adapter|dotio_bench_adapter:|dotio_bench_smoke$|demo_bench_adapter:|demo_bench_smoke$)'`: 108 of 108 pass, the three standard recordings ("Every run equals the recording") and both mutation checks among them.
- Kinetra: the simulation suites of the impact table, 422 tests with the slow property suite, pass.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 9 runs clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new. `check_test_input.py`: clean. `python3 external/Kinetra/tools/check_docs.py`: links resolve.
- i4sim's and Demo's logic suites are left to CI's gate: their only change is the one assignment beside the guarantee.

## Review notes

- The drop mutant is weak in Demo: at 30 seeds it touches in 5 of 270 runs, as the other hard constraints and the ORCA planes still hold most pairs apart; the gate, which asks zero in every run, still catches it. In i4sim it touches on most floors.
- `minimax_relaxation` in i4sim touches borders more than other movers: borders are hard-only, with no ORCA plane, so the relaxation gives them up first.
- No recording, golden, `.csv` or `.png` changes.

---
_Generated by [Claude Code](https://claude.ai/code)_
