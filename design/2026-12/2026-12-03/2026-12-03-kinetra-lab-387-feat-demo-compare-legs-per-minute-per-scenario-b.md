# feat(demo): compare legs per minute per scenario by log ratio

*Pull request [SMB-M87/Kinetra-Lab#387](https://github.com/SMB-M87/Kinetra-Lab/pull/387), merged 2026-12-03 from `feat/demo-bench-tier3-per-scenario`.*

## What and why

A follow-up to #384, settled with the user on 2026-12-03 (#243). Demo's tier 3, legs per minute (higher is better, margin 1 %), is a log-ratio rate. But Terrain commands no legs, so the rate is 0 in every Terrain run. Under the fallback from #371, tier 3 was therefore pooled by difference in every experiment with Terrain. Fleet's and Swarm's thousands of legs per minute then outweighed Maze's and Doorway's tens, so a loss in one small scenario hid within the 1 % margin.

The new rule: tier 3 compares legs per minute per scenario by log ratio wherever that is defined, and every scenario weighs the same in the pooled estimate. Scenarios without legs leave tier 3 out.

- `bench::Pooling::log_ratio_where_defined`, a new pooling. A scenario in which a pair has the metric zero on both sides is left out of the pooled row, and the report names it. The other scenarios are pooled by Kinetra's `log_ratios` and `stratified_bootstrap`, each weighing the same. The pooling never falls back to a difference.
- When a pair has the rate zero on one side only, it takes the metric's continuity on both sides before its log ratio (Haldane's correction). For legs per minute that is half a leg per run, i.e. `0.5 * 60 / seconds` legs per minute (`BenchMetrics::continuity`). The log ratio then exists, and a total loss shows as *worse*. A metric with this pooling but no positive continuity is refused.
- When no scenario is left, the tier has no verdict and passes to the next. Under a gate on that tier the result is *inconclusive*.
- Demo's `BenchMetrics::Metric` now states its pooling as an enum, and `legs_per_min` uses the new pooling. `main.cpp` passes the experiment's `seconds` to the lab's `continuity()`. i4sim's metrics and every other tier keep their pooling. The shared verdict rule is unchanged.
- The open point in `tools/bench/README.md` is replaced by both rules, under *The verdict rule*, plus an invariant. No open point is left. Demo's README is updated with the remeasured numbers.

## Decisions

- Settled with the user on 2026-12-03: per scenario by log ratio, each scenario weighing the same, and scenarios without legs leave tier 3 out. The statistics are Kinetra's. The other tiers and the verdict rule stay as they are.
- Read literally: *a scenario where a run has zero legs on both sides* means that one such seed takes the whole scenario out. In the bundled experiments this happens only in Terrain.
- Decided on 2026-12-03 by the coordinator, under the user's delegation: a run with zero legs on one side only is a real loss, so half a leg per run goes on both sides of that pair.
- A test note: a single zero seed out of twelve, with every other pair equal, is missed by about 35 % of the bootstrap resamples ((11/12)^12). Its interval therefore reaches down to zero and it is *inconclusive*. The test pairs the zero seed with a 1 % loss in Maze's other seeds. That loss alone is *equivalent*; with the zero seed added, the tier is *worse*.

## Verification

| Check | Result |
| --- | --- |
| `kinetra_bench:legs per minute pooled where defined: a loss in Maze alone is worse, Terrain left out` | passed. Maze −10 %: the old fallback is *equivalent*; the new pooling is *worse*, −3.5 % on tier 3 |
| `kinetra_bench:… an A/A comparison with Terrain is equivalent` | passed |
| `kinetra_bench:… zero on one side only takes the continuity, and no scenario with legs no verdict` | passed. One Maze seed without legs plus a 1 % loss: *worse*, while the 1 % loss alone is *equivalent*. Also covers a missing continuity being refused, Terrain only (no verdict, the next tier decides) and the gate (*inconclusive*) |
| `kinetra_demo_bench_adapter:*` | passed. Checks `legs_per_min`'s pooling and continuity (0.5 per minute at 60 s, 3 at 10 s) |
| `avoidance.json` (release, 600 runs, 57 s) | legacy still **worse** on tier 2, contact +4508 % [+4024, +5021]. Tier 3 is −37.0 % [−37.6, −36.4] over nine scenarios, Terrain left out (it was −60.3 % by difference) |
| Demo `standard.json` A/A (`compare` of the output with itself) | **equivalent**, tier 3 [0.0 %, 0.0 %], Terrain left out |
| Demo `standard.json --events --recorded standard.recording.csv` | Every run equals the recording |
| i4sim `standard.json --events --recorded standard.recording.csv` | Every run equals the recording (132 s of 150) |
| Dotio `standard.json --events --recorded standard.recording.csv` | Every run equals the recording |
| `verify_impact.py` targets (dev): build and ctest of the demo and bench areas | passed, 241 of 241, no warnings |
| `check_docs.py`, `check_math.py --base origin/main`, clang-format | passed |
| `check_copies.py` | 8 hits on *pooled by difference*, *outweigh* and *falls back to a difference*. All are deliberate: the new text contrasts with the old pooling, and one hit in Kinetra's conventions is unrelated |

No simulation, recording or golden changes.

## Review notes

- `pooled_row` keeps the old paths: `log_ratio` still falls back to a difference, and `difference` is unchanged. Only `log_ratio_where_defined` is new.
- `main.cpp`'s `pooling_of` reads Demo's `pooling` enum, or i4sim's `log_ratio` flag when the enum is absent, so i4sim's adapter is untouched.

---
_Generated by [Claude Code](https://claude.ai/code)_
