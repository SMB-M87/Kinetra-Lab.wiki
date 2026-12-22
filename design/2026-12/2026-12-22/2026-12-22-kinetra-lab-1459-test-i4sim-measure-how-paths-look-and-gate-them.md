# test(i4sim): measure how paths look and gate them in paths.json (#247)

*Pull request [SMB-M87/Kinetra-Lab#1459](https://github.com/SMB-M87/Kinetra-Lab/pull/1459), merged 2026-12-22 from `feat/247-i4sim-path-baseline`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a path is measured | The shared `PathMeasure` that Demo and Dotio use, fed once per tick by i4sim's run harness | One definition of turning, peak curvature and path length for all three labs |
| What a leg is | From where a mover got its goal to where it arrived; a leg whose goal changes on the way is not counted | Only an arrived leg has a straight line to compare with |
| What is left out | Ticks off a route, held by an operator, or at a tenth of the top speed or slower | There a heading says nothing about the route |
| The new columns | Appended after the existing ones, unrecorded | Every existing column and the recordings stay equal |
| The variant `smoothed` | Empty until step 7b adds the switch | The two gates toward a gain fail until then, by design |

## What and why

Part of #247: step 7a of the plan in #1430. Before i4sim's routes are smoothed (step 7b), its runs must show how paths look today. `runs.csv` gains `turning_per_meter`, `peak_curvature`, `path_length_ratio`, `measured_legs` and `smoothing_fallbacks` (0 until step 7b), and `labs/i4sim/experiments/paths.json` gates them on the five standard floors with 30 seeds of 250 s. i4sim's behaviour does not change: all changes are in tests, the bench harness and the experiment.

The baseline, mean and standard deviation over seeds 1–30:

| Floor | Turning, rad/m | Peak curvature, rad/m | Path length / straight line | Products per hour | Safety stops per run |
| --- | --- | --- | --- | --- | --- |
| test-environment | 6.31 ± 3.0 | 16.3 ± 26 | 1.293 ± 0.048 | 245 ± 8 | 0.17 |
| 1680x960+ | 3.88 ± 1.0 | 4.17 ± 1.6 | 1.203 ± 0.042 | 249 ± 7 | 0.10 |
| 3840x2400 | 3.67 ± 0.55 | 4.55 ± 1.1 | 1.217 ± 0.030 | 882 ± 20 | 0.67 |
| 4320x2400 | 6.52 ± 0.54 | 17.3 ± 1.9 | 1.413 ± 0.024 | 778 ± 36 | 2.53 |
| 8640x4800 | 4.97 ± 0.17 | 11.6 ± 0.8 | 1.266 ± 0.010 | 1684 ± 30 | 6.27 |
| Mean of the floors | 5.07 | 10.8 | 1.278 | 768 | 1.95 |

No run has a contact or a broken invariant.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area). All of it ran locally.

- `cmake --build --preset dev --target …` with the 17 targets `verify_impact.py --base origin/integration/optimisation-paths-tuning` names: no warnings.
- `ctest --preset dev -j4 -R '(^kinetra_(i4sim|bench))|(^kinetra_(bench|i4sim_bench_adapter|dotio_bench_adapter:|dotio_bench_smoke$|demo_bench_adapter:|demo_bench_smoke$|evo_bench_adapter:|evo_bench_smoke$))'`: 589 of 611 passed in the first run, i4sim's standard recording and guarantee mutation among them. The 22 others passed after these two causes were removed; the whole block was not run a second time:
  - `kinetra_bench_end_to_end` was a real miss of this step: its script matched the old end of a row. Fixed in 80813be; passes.
  - 21 `kinetra_i4sim_pressure` tests did not find their blueprint: the local `CCACHE_BASEDIR` had made `__FILE__` relative. Compiled without it, all 21 pass, with no change to the code.
- `kinetra_bench run labs/i4sim/experiments/paths.json --jobs 4` (Release, 300 runs): exit 1, *not better* on `turning_per_meter` and `peak_curvature` as designed, every other gate passes, and the baseline's means repeat the table above.
- `tidy_changed.py`: 5 runs clean. clang-format, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`: clean.
- After the tester's six tests (43218e36): `ctest --preset dev -R '^kinetra_i4sim_bench_adapter'`, 25 of 25 pass.

**Cost** on `guarantee-1600.json` (`guaranteed-1600`, `8640x4800`, seed 1, 1,056,000 ticks, one job, nothing else running, three runs of each build, alternated):

| Build | Ticks per second | Peak memory |
| --- | --- | --- |
| Train branch | 7444, 7689, 7458 | 13 MB |
| This branch | 7214, 7435, 7369 | 300 MB |

About 2.5 % slower on the mean, within this machine's noise of about 10 %. The memory is one number per measured tick and mover, kept for the 95th percentile; four jobs side by side need about 1.2 GB on this floor.

## Review notes

- `test-environment`, seed 20, mover 10 (658 rad within 10 s): the measure is right and the mover is wrong. Its displacement turns exactly as much as its velocity (435.0 rad over 1.15 m from 235 to 240 s), so it really shakes to and fro on the spot. Filed as #1460, not changed here.
- `paths.json` exits 1 until step 7b gives `smoothed` its switch.

### For the next worker

- A mover alone turns only 0.45 to 1.4 rad/m, with a peak below 0.02 rad/m, so most of the turning comes from traffic. The 10 % gate on peak curvature is probably out of reach for smoothing alone.
- `export CCACHE_BASEDIR` breaks the pressure tests, which find their blueprints through `__FILE__`: build `kinetra_i4sim_pressure_tests` without it.
- A new column in i4sim's `runs.csv` also changes the row pattern in `tools/bench/tests/end_to_end.cmake`.
- `path_length_ratio` is 0 when no leg arrived, which a *not worse* gate reads as better: keep a gate on throughput beside it.
- That ticks under traffic control are left out has no test; `paths.json` runs with the traffic policies off. Add one before measuring paths with a policy on.
- `peak_curvature` is a percentile over ticks and may depend on the step size, which was not measured: do not compare it between variants with a different `stepsPerSecond`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkwiNcRZdRWHaaKakW) · [tester](https://claude.ai/code/session_01PNJvEpjp7wcY6dc7WrhwWR) · [reviewer](https://claude.ai/code/session_01PNJvEoXGmvpn8ipz1qxAYD) · [manager](https://claude.ai/code/session_01PNJvEpkxKs6nXXiH4Fgnuo) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: 13k tokens written (≈ 20 pages) · 4.4M read · $1.90 at 2026-12 prices, 21:32 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkwiNcRZdRWHaaKakW","role":"worker","model":"opus","written":12779,"read":4442650,"usd":1.90159052,"at":"2026-12-22T21:32:55Z"} -->

https://claude.ai/code/session_01PNJvEkwiNcRZdRWHaaKakW

---
_Generated by [Claude Code](https://claude.ai/code)_
