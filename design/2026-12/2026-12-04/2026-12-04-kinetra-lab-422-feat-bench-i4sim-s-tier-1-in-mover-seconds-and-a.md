# feat(bench): i4sim's tier 1 in mover-seconds and a one-sided not_worse gate (#244)

*Pull request [SMB-M87/Kinetra-Lab#422](https://github.com/SMB-M87/Kinetra-Lab/pull/422), merged 2026-12-04 from `feat/bench-tier1-seconds`.*

Two decisions of the user of 2026-12-04, recorded in #244 (decisions 1 and 2), carried out in `kinetra_bench` and i4sim's adapter. Part of #244; does not close it.

## What and why

1. **i4sim's tier 1 in mover-seconds.** `BenchMetrics`' tier 1 is `steering_contact_s`: SAFETY STOP's cuts above the negligible length plus the contact pair-ticks, divided by the variant's steps per second. Within one step the seconds are the ticks over a constant, so the bootstrap draws the same pairs, every interval scales and keeps its sign, and no verdict changes (measured below). Across steps only seconds compare. The separate gate metric `steering_contact_s` of #397 is now tier 1 itself, and the ticks metric `steering_contacts` is removed; the convergence reports lose the reported tier 1 in ticks and its findings.
2. **A one-sided gate, `"rule": "not_worse"`.** A general gate option of `kinetra_bench`: `{"metric": M, "rule": "not_worse", "floor": F, "relative": R}` passes (*not worse*) when the upper end of the interval of candidate − baseline, oriented so that positive is worse, stays below max(F per run, R × the pooled baseline mean); a smaller value never fails it. It is *worse* when the interval also lies wholly above zero, *inconclusive* otherwise. On a metric pooled by log ratio the floor becomes a share of the baseline. i4sim's three convergence files set it on tier 1 with `floor` 0.05 mover-s and `relative` 0.1. A configuration with an unknown rule, a `margin` under `not_worse`, a missing `floor` or `relative`, both zero, or `floor`/`relative` on an equivalence gate is refused before any run.
3. **Demo's contact gate stays two-sided.** It already has a 20 % margin and passes while both tick rates touch; fewer episodes at a coarse tick are touches the coarse tick steps over (Demo's README, *Convergence*), which a one-sided gate would pass unseen.

**No recording or golden changes.** The standard recording has no tier-1 column: the metric is derived in `BenchMetrics::values()` from the counters `safety_cuts`, `negligible_cuts` and `contact_ticks`, whose units do not change. So `standard.recording.csv` is not recorded anew.

Code: `tools/bench` (`Rule`, `Tier::floor`, `Verdict::not_worse`, `judge_not_worse()`, `with_gate()` with rule and floor, the gate parser, the report), `labs/i4sim/tests` (`BenchMetrics`), the three `convergence*.json`. Docs: `tools/bench/README.md` (new section *A one-sided gate: not worse*, the verdict rule, concepts, invariants, tests), i4sim's test guide (objective, convergence checks, open points), Demo's README (why its contact gate stays).

## Verification

### Verdicts before and after, within one step

Every bundled experiment with a `baseline` whose variants share one step, run in Release (four threads) with `kinetra_bench` of `origin/main` (`cf4d957`, a worktree) and of this branch (before the merge of main), each output's pooled tier rows of `comparison.csv` compared. **All 51 tier verdicts, their relative intervals to the digit and every exit code are the same**; only tier 1's means change unit (ticks ÷ steps per second).

| Experiment | Candidate | Tier 1 before (mover-ticks/run) | Tier 1 after (mover-s/run) | Tier 1 change and interval (both) | Verdict before → after | Exit |
| --- | --- | --- | --- | --- | --- | --- |
| comparison-smoke (i4sim) | original-again / original-half-speed | 0 → 0 | 0 → 0 | [0, 0], equivalent | equivalent / worse (tier 2) → same | 1 → 1 |
| departure-check | reciprocal | 210.7 → 212.2 | 1.054 → 1.061 | +0.68 % [−3.75, +5.77], inconclusive | inconclusive → inconclusive | 3 → 3 |
| departure-check-improved | improved | 1107 → 1585 | 5.53 → 7.93 | +43.2 % [−8.3, +107.6], inconclusive | worse (tier 3) → worse (tier 3) | 1 → 1 |
| original-reciprocal | reciprocal | 14.05 → 212.2 | 0.070 → 1.061 | +1410 % [+1339, +1486], worse | worse (tier 1) → worse (tier 1) | 1 → 1 |
| arrival-progress | improved-reset | | | | equivalent → equivalent | 0 → 0 |
| arrival-progress-reciprocal | reciprocal-reset | | | | equivalent → equivalent | 0 → 0 |
| metamorphic-quarter | quarter-, three-quarter-turn | | | | equivalent → equivalent | 0 → 0 |
| metamorphic | half-turn / near-move / far-move / shuffled | | | | equivalent (finding: better on tier 1) / inconclusive (gate) / equivalent / equivalent → same | 3 → 3 |
| comparison-smoke (Demo) | reciprocal-again / legacy | | | | equivalent / worse → same | 1 → 1 |
| avoidance (Demo) | legacy | | | | worse → worse | 1 → 1 |

The rows of the other tiers are equal in every experiment too (products per hour, waiting; Demo's four tiers), as the core change touches no two-sided judgment.

### The convergence checks under tier 1 *not worse* (after only)

On `main`'s defaults, this branch; the old rule's verdict on the same interval in brackets. No gate verdict changes, so both files still exit 1:

| Profile, step | Tier 1 mover-s/run, 1600 → step | Difference [interval] | Bound | Tier 1 (old) | Products/h (1 %) | Waiting (20 %) | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Reciprocal 200 | 0 → 1.061 | +1.061 [+1.006, +1.123] | 0.05 | worse (worse) | +0.5 % inconclusive | −49.1 % better | **worse** |
| Reciprocal 400 | 0 → 0 | [0, 0] | 0.05 | not worse (equivalent) | +0.1 % equivalent | +7.6 % inconclusive | inconclusive |
| Reciprocal 800 | 0 → 0 | [0, 0] | 0.05 | not worse (equivalent) | −0.1 % equivalent | −0.3 % equivalent | **equivalent** |
| Improved 200 | 2.671 → 7.926 | +5.25 [+1.76, +10.10] | 0.267 | worse (worse) | −0.6 % worse | +360 % worse | **worse** |
| Improved 400 | 2.671 → 2.818 | +0.15 [−1.49, +1.59] | 0.267 | inconclusive (inconclusive) | −0.3 % equivalent | −40.3 % inconclusive | inconclusive |
| Improved 800 | 2.671 → 3.862 | +1.19 [−0.78, +3.72] | 0.267 | inconclusive (inconclusive) | −0.1 % equivalent | −31.8 % inconclusive | inconclusive |

The new rule changes a verdict where both sides cut a little or the candidate cuts less: Reciprocal with S1+S3 at 200 (0.007 [0.005, 0.010] mover-s per run against 0, measured in #411/#417) now passes tier 1. `convergence-smoke.json` (A/A) exits 0, *every gate passes*, tier 1 *not worse*. Wall times 1,560 and 934 s.

### No recording changes

The recording has no tier-1 column, so it is not recorded anew. `kinetra_bench run labs/<lab>/experiments/standard.json --output DIR --events --recorded labs/<lab>/experiments/standard.recording.csv` (Release, this branch before and after the merge of main): **Every run equals the recording** for i4sim, Dotio and Demo (Demo's run names `contact_episodes` as not in its recording, as on `main`). `git diff origin/main -- '*.recording.csv' '*golden*'` is empty.

### Checks

- Before the merge of main: `cmake --build --preset dev --target kinetra_bench kinetra_bench_tests kinetra_i4sim_bench_adapter_tests kinetra_demo_bench_adapter_tests kinetra_dotio_bench_adapter_tests` (no warnings), `ctest --preset dev -R '^kinetra_(bench|i4sim_bench_adapter|(dotio|demo)_bench_adapter:|(dotio|demo)_bench_smoke$)'`: **69 of 69 passed**, the new case `a gate under the rule not_worse passes below max(floor, relative share of the baseline)` and `kinetra_bench_end_to_end` among them.
- After merging `origin/main` (`5937214`, Kinetra `326e10a`): `cmake --build --preset dev` of the targets `tools/verify/verify_impact.py` lists, then `ctest --preset dev -j4 -LE soak -R '(^kinetra_(i4sim|bench))|(^kinetra_(bench|i4sim_bench_adapter|dotio_bench_adapter:|dotio_bench_smoke$|demo_bench_adapter:|demo_bench_smoke$))'`: **380 of 380 passed**. The three standard experiments again end with **Every run equals the recording** (i4sim 100 s of 150, Dotio 5 s, Demo 33 s).
- `check_docs.py`, `check_copies.py --base origin/main` (its one hit is the sentence that says `steering_contacts` is gone), `check_math.py --base origin/main`, `clang-format --dry-run --Werror` on the changed C++: clean.
- CI: see the checks of this head.

## Review notes

- **Test plan, as asked**: A/A passes; a smaller value passes (no cuts at all, where an equivalence gate without a margin fails it as *better*); just above the floor (+0.06 against 0.05) fails *worse* and just below (+0.04) passes; the floor against 10 % takes the larger, both ways (0.1 over 0.05 and 0.2 over 0.1); a wrong configuration is refused with a message naming the gate (unknown rule, `margin` under `not_worse`, missing or negative `floor`/`relative`, both zero, `floor`/`relative` on an equivalence gate), in the file parser and in `with_gate()`/`compare()`. Plus: on a rate pooled by log ratio the bound is relative.
- **Worse vs inconclusive under `not_worse`.** The decision fixes when the gate passes. For a failure I kept the shared verdict rule: *worse* when the interval also lies wholly above zero (exit 1), *inconclusive* when it straddles zero (exit 3), so a loss is called worse only once it is shown.
- **The candidate's verdict when every gate passes stays *equivalent*** (exit 0); the report says *every gate passes* when a gate is only *not worse*. The report's "also not equivalent" list of failed gates keeps its wording.
- **`steering_contacts` removed, not kept descriptive.** It would duplicate tier 1 at a constant, and keeping it reported its findings again in every convergence report. An older output still compares, since the metric is computed from `runs.csv`'s counters.
- **Demo's contact gate stays two-sided** (reason above); Demo's tier-1 gate is zero at every tick and passes as [0, 0].
- Figures in ticks in the docs (verdict rule, i4sim's convergence tables) stay as measured then, marked so.
- NumericsSettings in `labs/i4sim/src/simulation` is untouched; `bench_adapter.cpp` changes only in `BenchMetrics::values()`.

https://claude.ai/code/session_01PNJvEoJ62AHf7M1V6eSJuZ

---
_Generated by [Claude Code](https://claude.ai/code)_
