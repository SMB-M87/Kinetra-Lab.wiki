# test(demo): gate the mutation check on the clearance the guarantee promises

*Pull request [SMB-M87/Kinetra-Lab#1585](https://github.com/SMB-M87/Kinetra-Lab/pull/1585), merged 2026-12-23 from `test/1557-guarantee-gap`.*

## What and why

Closes #1557

Demo's check that a broken avoidance guarantee is noticed now judges what the guarantee promises: two agents stay at least the clearance (0.05 units) apart. Before, it only asked whether agents touch, and it caught a dropped hard constraint by overlaps of 7e-9 and 4e-8 units in a single tick.

- **A measure in Demo's bench adapter, `clearance_shortfall`:** the most that the gap between two agents falls short of the variant's clearance after any tick, in units. It is 0 while the promise holds and equals the clearance once two agents touch; `agent_contact_episodes` still counts the touching. It is the last column of `runs.csv`, a row of the statistics and a metric that a gate can name. Kinetra's `kinetra::distance` gives the gap, so the engine did not change.
- **The gate:** `guarantee-mutation.json` and its smoke ask for a shortfall of at most 0 in every run, beside the contact gate, which stays.
- **CI's smoke** asks that each fault fails the clearance gate. A later engine that hides the contacts again no longer turns it red.

A shortfall under `at_most 0` needs no new gate rule (the bench has no "at least"), and it follows a variant with its own clearance.

## Measured

Kinetra 3228e312, `guarantee-mutation.json`: nine scenes, seeds 1 to 30, a minute each.

| Variant | Seeds with a shortfall in some scene | Bottleneck: runs with a shortfall | Bottleneck: shortfall per run | Contact episodes, all runs |
| --- | --- | --- | --- | --- |
| `guaranteed` | 0 of 30 | 0 of 30 | 0 | 0 |
| `drop-hard-constraint` | 30 of 30 | 30 of 30 | 0.009 to 0.05 | 1 |
| `minimax-relaxation` | 30 of 30 | 30 of 30 | 0.0195 to 0.05 | 44 |

- `guaranteed` has a shortfall of exactly 0 in all 270 runs, so the limit needs no tolerance.
- Not every scene shows the faults: Doorway, Crossing and Fleet hardly do. The smoke therefore stays on Bottleneck.
- Every simulation column of the 1080 runs equals `main`'s; only the wall-clock columns and the replay command differ.
- Time, Release, alternating with `main`: the smoke takes 2.3 to 2.9 s against 2.7 to 3.1 s, three seeds of the full experiment 21 to 24 s against 23 to 25 s.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: rows of more than one area, through `tools/bench/CMakeLists.txt`)

- `ctest --preset dev -j4 -R '(^kinetra_demo(:|_control|_snapshot:|_terrain|_crowd|_characterization|_passing|_metamorphic:|_bench_adapter:|_bench_smoke$|_inspector_trace))|(^kinetra_demo_scene_file:)|^kinetra_bench'`: 334 of 334 pass, both `kinetra_bench_guarantee_mutation` tests and the standard experiments against their recordings included.
- `kinetra_bench run labs/demo/experiments/guarantee-mutation.json --jobs 4` (Release): `guaranteed` equivalent, both faults fail both gates.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py --base origin/main`, `tidy_changed.py --base origin/main` and clang-format on the changed files: clean.
- Not run here: the bench adapter tests of i4sim, Dotio and Evo, whose code did not change, and the graphics presets; CI runs them.

New tests: the shortfall equals the clearance once agents touch, also for a wider clearance and none; and each fault falls short in every seed of the smoke while `guaranteed` does not.

The tester added five in 7f851a53, no findings: the measure equals a replay over every pair of agents, a run's last tick counts, props do not, the guarantee keeps its clearance at other tick rates and a wider clearance, and a shortfall of 1e-9 survives `runs.csv` ([its report](https://github.com/SMB-M87/Kinetra-Lab/pull/1585#issuecomment-7985331023)).

## Review notes

- Look at `Observer::observe_clearance` in `labs/demo/tests/bench_adapter.cpp`. It sweeps the agents' boxes, each grown by the clearance on its low sides, so every pair closer than the clearance is a candidate; the player and props are left out, as the guarantee's contact gate leaves them out.
- `guarantee.json` keeps its contact gate only: it holds Swarm, whose authored start overlaps.
- The train `integration/demo-rules` (#911) also changes `labs/demo`, but none of the six files here (compared on 2026-12-23).
- For the writer: two wiki passages are no longer true after this change. *Checking that a gate can fail* in `Tools-bench-gates` says the guarantee must pass the contact gate and each fault must fail it; *Does the check itself work?* in `Demo-tests-checks` says only contacts are looked at and both faults cause one. Both now rest on the clearance gate, with the contact gate beside it; `clearance_shortfall` is a new column. The guarantee's own figures (6.7 % and 17 %) are measured again in #245.

### For the next worker

`kinetra_bench` in the `headless` preset builds in about two minutes and runs the full mutation experiment in four to five.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkLZGCZs3mdKZTd8r8) · [tester](https://claude.ai/code/session_01PNJvEpvFRAwuzZMkLRmd5S) · [reviewer](https://claude.ai/code/session_01PNJvEpcV5jG7H1zABqyih8) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV)

Effort: 26.0k tokens written (≈ 40 pages) · 8.3M read · $3.49 at 2026-12 prices, 09:43 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkLZGCZs3mdKZTd8r8","role":"worker","written":25986,"read":8342858,"usd":3.49,"model":"opus","at":"2026-12-23T09:43:11Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
