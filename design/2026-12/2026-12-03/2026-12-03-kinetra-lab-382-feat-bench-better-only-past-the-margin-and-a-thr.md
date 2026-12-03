# feat(bench): better only past the margin, and a throughput gate for long metamorphic runs

*Pull request [SMB-M87/Kinetra-Lab#382](https://github.com/SMB-M87/Kinetra-Lab/pull/382), merged 2026-12-03 from `feat/bench-better-margin-gate`.*

## Problem

Two decisions on `kinetra_bench`'s verdict, settled with the user on 2026-12-03 for Optimization 1 (#243), were not yet in the tool:

1. *Better* was any interval wholly below zero, whatever the margin. So a gain inside the noise that a tier's margin allows still won the tier: departure-check's waiting, −2.9 % [−5.8, −0.02] with a margin of 5 %, was *better*.
2. The long metamorphic runs (`metamorphic.json`, `metamorphic-quarter.json`) were judged by the tiers of an improvement. Tiers 1 and 3 (cuts, waiting) have heavy tails at 30 seeds, so a relation could be "better on tier 1" while what it has to show is equivalence.

Goals: the new rule for *better* in `judge()`, with tests; departure-check's waiting becomes *inconclusive*, and original-reciprocal stays *worse* on tier 1. A gate for the long metamorphic runs, in the simplest form the experiment format allows, with a test.

Non-goals: no simulation, recording or golden change. No new margins.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| *Better* (user, 2026-12-03) | Only when the whole interval lies past −margin (its upper end below −margin). *Worse* is unchanged (wholly above zero and reaching past the margin). *Equivalent* is wholly within ±margin. Anything else is *inconclusive*, and the next tier decides | The asymmetry is deliberate: a real loss is still caught quickly, and a gain must be shown beyond the margin. With margin 0 (tier 1), better means wholly below zero, as before |
| Gate of long metamorphic runs (user, 2026-12-03) | Throughput equivalent within 1 % is the gate. Tiers 1 and 3 are reported, and a decided difference there is a finding with its replay, not the verdict | Cuts and waiting are heavy-tailed at 30 seeds |
| Form of the gate (implementation) | An experiment-level `"gate": {"metric": "products_per_hour", "margin": 0.01}` naming one of the lab's tiers by its metric, with its margin. `bench::with_gate()` makes it the objective's only deciding tier (`Objective::gate`) and judges the other tiers alike as *reported*. Under `report.md`'s *Finding, not the verdict* go the better or worse ones, with their worst seed per scenario and its replay command. `run` prints them after the verdict | This fits the existing format without a new concept per lab. A gate naming no tier is refused before any run. Dotio and Demo have no tiers, so they refuse a gate |
| Exit status under a gate | A gate asks for equivalence, so *better* fails it as *worse* does (exit 1). *Inconclusive* gives 3. Only *equivalent* gives 0 | This follows from "equivalent within 1 % is the gate". A transformed floor that makes clearly more products also breaks the relation |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| *Better* only past −margin; departure-check's waiting interval *inconclusive*; margin 0 unchanged | `kinetra_bench:a tier is better wholly past minus the margin, …` | Targeted |
| The gate names a tier, alone decides, fails on *better*, and turns another tier's difference into a finding in `report.md` | `kinetra_bench:a gate names one tier, …`, `kinetra_bench:under a gate, a difference on another tier is a finding …` | Targeted |
| `gate` in the experiment file and its faults; the metamorphic files carry their gate | `kinetra_bench:an experiment file is read as written`, `…names its fault`, `every bundled experiment loads, …` | Targeted |
| departure-check and original-reciprocal under the new rule | `kinetra_bench run` of both (Release) | By hand |
| The gate on the real metamorphic runs | `kinetra_bench run` of both metamorphic files (Release) | By hand |
| Safety nets unchanged | i4sim's, Dotio's and Demo's standard experiments against their recordings (Release) | By hand |

## What and why

- `judge()` now gives *better* only when the whole interval lies past −margin.
- An experiment's `gate` makes one tier the only one that decides. That tier asks for equivalence, and the other tiers are reported as findings with their replay commands.
- `metamorphic.json` and `metamorphic-quarter.json` gate on products per hour within 1 %.
- Documented in `tools/bench/README.md` (the verdict rule, a new section on the gate, concepts, invariants, tests, open points) and in i4sim's experiments docs (`labs/i4sim/tests/README.md`: the gate, and the metamorphic table measured anew under it).

Part of #243 (the step after #379: "the verdict rule for *better* and the long runs' gate").

## Verification

- `cmake --build --preset dev` of the targets from `tools/verify/verify_impact.py` (i4sim and bench rows). Then `ctest --preset dev -LE soak -R '(^kinetra_(i4sim|bench))|…'`: **348 of 348 passed**, among them the 24 `kinetra_bench` cases and `kinetra_bench_end_to_end`.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `clang-format --dry-run` on the changed files: clean.
- **departure-check.json** (Release, 300 runs). Before this PR (#379), the verdict was *better* on waiting. Now:

  | Tier | Change | Interval | Verdict |
  | --- | --- | --- | --- |
  | 1 cuts | +0.7 % | [−3.8, +5.8] | inconclusive |
  | 2 products/h | +0.1 % | [−0.3, +0.4] | equivalent |
  | 3 waiting | −2.9 % | [−5.8, −0.02] (margin 5 %) | **inconclusive** (was *better*) |

  Overall: **inconclusive**, named by tier 1; exit 3.
- **original-reciprocal.json** (Release, 300 runs): still **worse on tier 1**, +1410.4 % [+1338.9, +1486.2]. Throughput −4.9 % [−5.3, −4.5] and waiting +176.6 % are also *worse*. Exit 1.
- **metamorphic-quarter.json** (180 runs, 9 s): quarter and three-quarter turns are *equivalent* on the gate, and tiers 1 and 3 are *reported, inconclusive*. Exit 0.
- **metamorphic.json** (750 runs, 423 s, no invariant violation):
  - half-turn: *equivalent*, with a finding of *better* on tier 1, −47.8 % [−100.8, −10.0], listed with its replay commands;
  - near-move: *inconclusive* on the gate, −0.5 % [−1.5, +0.3];
  - far-move: *equivalent*;
  - shuffled: *equivalent*.

  Exit 3.
- Safety nets (Release, this branch): i4sim's `standard.json --events --recorded standard.recording.csv` ends with **Every run equals the recording** (110 s); Dotio's and Demo's standard experiments likewise **equal their recordings** (6 s, 40 s).

## Review notes

- The tier-1 figures in i4sim's metamorphic table are now without negligible cuts (#379). The table from #378 still counted every cut. Tiers 2 and 3 did not change.
- `comparison.csv` keeps its columns. The gate is visible in `report.md` (the verdict column reads *…, the gate* or *…, reported*).
- Not decided here; open for the user, should it matter: a gate on another metric or with another margin is possible in the format, but only the metamorphic files use one.

---
_Generated by [Claude Code](https://claude.ai/code)_
