# feat(bench): gates as a list, gated convergence checks and the numerics switches (#244, step 2)

*Pull request [SMB-M87/Kinetra-Lab#397](https://github.com/SMB-M87/Kinetra-Lab/pull/397), merged 2026-12-03 from `feat/optimization-gates`.*

Step 2 of *Optimization 2: the numerical foundation* (#244), per the accepted [design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#plan-in-pull-requests) (D1–D10 settled with the user on 2026-12-03). No simulation, recording or golden changes.

**Where the code is.** This branch's commits `ce26450` (numerics switches and `steering_contact_s`), `f933ba9` (gates as a list and the gated convergence experiments), `442739b` and `0aacd10` (docs) reached `main` through #394, which was built on them. After merging `main`, this pull request adds only a corrected comment on Demo's `numerics` field. It stays the record of step 2: the design choices below, the convergence results, the diagnosis of S1–S3, and the proposal for the user.

## Problem

The harness of #243 could gate one tier, but a convergence check has to hold three at once (D1: cuts, throughput and waiting). i4sim's tier 1 counts mover-ticks, and those grow with the step. The convergence experiments were reports, so nothing failed when a step did not converge. Each later step of the plan lands its behavior change behind a switch that is off by default (D10), and nothing could set such a switch yet. Which of S1–S3 causes Reciprocal's step dependence had not been measured.

Goals: gates as a list; tier 1 compared in mover-seconds in a convergence experiment; i4sim's convergence experiment gated at D1's margins against 1600 steps per second; `NumericsSettings` and the adapters' `numerics` object, empty for now; the share of the gap each of the S1, S2 and S3 prototypes closes, measured on a branch that is not merged. Non-goals: any behavior change on `main`; Demo's convergence experiment (step 10).

## Decisions

The design's decisions stand as settled. The design left these implementation choices open. I made them here, and none of them is a user decision:

| Decision | Choice | Why |
| --- | --- | --- |
| How a list of gates decides | Each gate asks for equivalence. The gates decide in their order, as tiers do without gates: the first that is *better* or *worse* gives the verdict, otherwise the first that is *inconclusive*. The report and stdout name every gate that is not *equivalent* | The same lexicographic rule as the tiers, so exit status 1 means a difference was shown and 3 means one is open. The report says which gates failed, as the design asks |
| Tier 1 in mover-seconds | A new metric of i4sim, `steering_contact_s`: tier 1's ticks divided by the variant's steps per second. A gate may name a metric that is no tier, and that metric is then judged as a tier numbered after the lab's own. The objective's tier 1 stays in ticks and is reported beside the gate | The design keeps the objective unchanged and asks for seconds only in a convergence experiment. Whether the objective's tier 1 should move to seconds is left open for the user (below) |
| `gate` becomes `gates` | The single `gate` object is removed, and a file that still has it is refused with a pointer to `gates`. `metamorphic.json` and `metamorphic-quarter.json` now use a list of one | One form, no alias to maintain |
| Two baselines | `convergence.json` checks Improved and the new `convergence-reciprocal.json` checks Reciprocal, because an experiment has one baseline | Two small files instead of a baseline per variant; later steps can add the latter if they need it |
| Prototypes | Branch [`proto/numerics-diagnosis`](https://github.com/SMB-M87/Kinetra-Lab/tree/proto/numerics-diagnosis), not merged, with three switches in its `NumericsSettings` | As the plan says: the switches each later step lands, here in prototype form |

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| Gates as a list decide as stated | `comparison_tests.cpp`: a gate on a metric that is no tier (judged as tier 4); several gates: A/A passes every one, tier 1 without a margin included; the first non-equivalent gate decides, an inconclusive gate before a later worse one; the report names every gate that failed; a gate given twice is refused | Targeted |
| The file format | `bench_tests.cpp`: `gates` parsed in order; every fault named (not a list, empty, not an object, no metric, bad margin, unknown property, duplicate); the old `gate` refused with a pointer; the convergence files carry D1's three gates, 30 seeds and the 1600 baseline | Targeted |
| An A/A at one step passes every gate | `kinetra_bench_end_to_end` runs `convergence-smoke.json` (Reciprocal at 200 against an equal copy, one side with `"numerics": {}`): exit 0, *every gate equivalent* | Targeted |
| Tier 1 in seconds | `bench_adapter_tests.cpp`: `steering_contact_s` is tier 1's ticks at the variant's step, a quarter at 800 | Targeted |
| `numerics` | i4sim's and Demo's adapter tests: `{}` accepted, a non-object and any key refused, and the object kept apart from the motion settings | Targeted |
| The checks fail on main as the design measured | `convergence-reciprocal.json` and `convergence.json`, full size | Release, by hand |
| No result changes | The standard experiments of i4sim, Dotio and Demo against their recordings | Release, by hand |

## What and why

- **`tools/bench`**: an experiment's `gates` is a list of `{"metric", "margin"}`; every gate must be *equivalent*. A gate may name any metric of the lab. `CandidateResult::failed_gates` lists the gates that are not *equivalent*, and `report.md` and `run` name them.
- **i4sim**: `BenchMetrics` gets `steering_contact_s`, tier 1 in mover- and pair-seconds. `convergence.json` (Improved) and `convergence-reciprocal.json` are gated at D1's margins: tier 1 in seconds with no margin, products per hour within 1 %, waiting per goal-hour within 20 %, at 200, 400 and 800 against 1600, five floors, 30 seeds, 600 s with 60 s of warm-up. `convergence-smoke.json` is their A/A for CI.
- **`NumericsSettings`**: an empty struct in i4sim's `MotionSettings` and in Demo's `MotionTuning`. The bench adapters read a variant's `numerics` object into it; no step has a switch yet, so only `{}` is accepted. It is not a blueprint or scenario field.
- **Docs**: the bench README (a new section *Several gates: the convergence check*), i4sim's test guide (*Convergence checks*, with the results below), and Demo's README.

Part of #244 (its step 2). Does not close it.

## Verification

### The convergence checks on main: both fail as the design measured

`kinetra_bench run labs/i4sim/experiments/convergence-reciprocal.json` and `convergence.json`, Release, four threads, at Lab `b84fa27` with this branch and Kinetra `5abbcf6`. Each step is compared against 1600 steps per second and pooled over the five floors (30 seeds, 600 s, 60 s warm-up). Both exit 1.

| Profile, step | Tier 4, cuts in mover-s (gate, no margin) | Products per hour (gate, 1 %) | Waiting per goal-hour (gate, 20 %) | Tier 1 in ticks (reported) | Verdict |
| --- | --- | --- | --- | --- | --- |
| Reciprocal, 200 | 1.06 against 0 per run [+1.01, +1.12], worse | +0.5 % [-0.1, +1.1], inconclusive | -49.1 % [-68.3, -32.7], better | 212 against 0, worse | **worse** |
| Reciprocal, 400 | 0 against 0, equivalent | +0.1 % [-0.6, +0.8], equivalent | +7.6 % [-14.8, +29.1], inconclusive | 0 | inconclusive |
| Reciprocal, 800 | 0 against 0, equivalent | -0.1 % [-0.8, +0.6], equivalent | -0.3 % [-19.4, +17.3], equivalent | 0 | **equivalent** |
| Improved, 200 | 7.93 against 2.67 (+197 % [+66, +378]), worse | -0.6 % [-1.1, -0.2], worse | +360 % [+150, +732], worse | -62.9 % [-117, -20], *better* | **worse** |
| Improved, 400 | +5.5 % [-56, +60], inconclusive | -0.3 % [-0.6, 0.0], equivalent | -40.3 % [-83, -7], inconclusive | -73.6 %, *better* | inconclusive |
| Improved, 800 | +44.6 % [-29, +139], inconclusive | -0.1 % [-0.3, +0.2], equivalent | -31.8 % [-70, +2], inconclusive | -27.7 % | inconclusive |

This meets the acceptance: Reciprocal at 200 is decided *worse* on tier 1 and *better* on waiting. Wall times were 1,633 s for Reciprocal and 908 s for Improved; the budgets are now 1,800 and 1,200 s.

**A/A at one step passes every gate.** `convergence-smoke.json` (Reciprocal at 200 against an equal copy, one side with `"numerics": {}`) exits 0 with *every gate equivalent* in `kinetra_bench_end_to_end`, and `comparison_tests.cpp` checks the same on made-up runs.

### Diagnosis: the share of Reciprocal's gap each prototype closes

The prototypes are on branch [`proto/numerics-diagnosis`](https://github.com/SMB-M87/Kinetra-Lab/tree/proto/numerics-diagnosis) (commit `4040730`, not to merge), with three switches in `NumericsSettings`:
- **S1** `exactRelaxation`: steer()'s response time and the avoidance's overlap horizon become the effective time constant of an exact relaxation over one step, 1/(1−e^(−1/τ)) in steps.
- **S2** `preferredResponse`: Reciprocal's preferred velocity one response time on.
- **S3** `pairTimeOfImpact`: every mover first takes its velocity. SAFETY STOP then cuts every pair at the time of impact of its relative move, both movers, in rounds that each read the last round, before any mover moves. Borders are cut as before.

With every switch off, the prototype build equals `standard.recording.csv`. Each configuration ran 200 against 1600 steps per second under D1's gates, with the same floors, seeds and warm-up. The share closed is measured on the log ratio for waiting and on the difference for cuts:

| Reciprocal | Cuts, mover-s per run, 200 − 1600 | Share closed | Waiting, 200 against 1600 | Share closed | Throughput | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| main | 1.061 | — | -49.1 % [-68.3, -32.7] | — | +0.5 %, inconclusive | worse |
| S1 | 0.076 | 93 % | -23.6 % [-53.9, -2.4] | 60 % | -0.3 %, inconclusive | worse (cuts) |
| S2 | 1.061 | 0 % | -68.1 % [-81.7, -56.5] | -69 % (wider) | +2.6 %, better | worse |
| S3 | 0.002 | 99.8 % | -53.7 % [-71.4, -38.8] | -14 % | +0.7 %, inconclusive | worse (cuts) |
| S1 + S3 | 0.011 | 99 % | **-4.5 % [-18.9, +9.6], equivalent** | 93 % | -0.2 %, **equivalent** | worse on tier 1 alone |
| S1 + S2 + S3 | 0.016 | 98.5 % | -51.7 % [-65.9, -38.6] | -8 % | +1.8 %, inconclusive | worse |

- **S1 is the main cause of the waiting gap and S3 of the cut gap; together they close both.** S1+S3 passes the throughput and waiting gates. Only tier 1 still fails: 0.011 mover-seconds per run at 200 against none at 1600 can never be *equivalent* with no margin.
- **S2 as specified (D5) widens the gap.** At 200 it changes nothing, since one response time is one step there. At 1600 it lowers throughput (896 → 858 products per hour, −4 %), doubles the waiting (117 → 187 per goal-hour) and strands movers (34 → 93 stuck at the end). It also spoils the combination: S1+S2+S3 is no better than main on waiting, and has 193 movers stuck at the end at 1600.
- **Improved** (the design's open point): S1 closes its cut gap (+197 % → −5 % [−63, +41], inconclusive), but throughput at 200 falls further (−2.1 % [−4.3, −0.8]), and waiting stays four times as long (+298 % against +360 %). So Improved's waiting at the default step comes mostly from something other than S1. S3 as prototyped does not suit Improved. Its movers lock: SAFETY STOP time is 40,142 mover-seconds at 200, against 1,189 on main. And one run of 300 overlapped: `improved-s3`, 1600, `8640x4800`, seed 25, from tick 329,587. The prototype cuts a pair to a fraction of its move, and it drops the sliding along a face. Step 8 has to keep that slide.

Cost of the diagnosis: seven experiments of 300 runs each, 567 to 946 s each on four threads.

### Checks

- `cmake --build --preset dev` of every target `tools/verify/verify_impact.py` lists, then `ctest --preset dev -j4 -LE soak -R '<its regex>'`: **535 of 535 passed** (before the merge of main). After merging main, which moved Kinetra to `42b3080`, `ctest -R '^kinetra_(bench|i4sim_bench_adapter|(dotio|demo)_bench_adapter:|(dotio|demo)_bench_smoke$)'` passed 66 of 66.
- **No result changes.** At this head, `./build-release/kinetra_bench run labs/<lab>/experiments/standard.json --output DIR --events --recorded labs/<lab>/experiments/standard.recording.csv` ends with *Every run equals the recording* for i4sim, Dotio and Demo, before and after the merge of main.
- `check_docs.py`, `check_copies.py --base origin/main`, `check_math.py --base origin/main`, `check_test_input.py` and `clang-format --dry-run` on the changed sources: all clean.
- CI (checks, linux, windows UCRT64, windows CLANG64, changes): see the checks of this PR.

## Review notes

- **Open, for the user: should the standard objective's tier 1 move from mover-ticks to mover-seconds?** The evidence: Improved at 200 against 1600 is *better* on tier 1 in ticks (−63 %, 1,585 against 4,274 ticks per run) and *worse* in seconds (+197 %, 7.9 against 2.7 mover-seconds). The same cuts reverse their verdict with the unit, because one second is eight times as many ticks at 1600. Within one step, as in every comparison the objective has made so far, the two units give the same verdict; the ticks are the seconds times a constant. Moving to seconds changes no verdict at one step, makes tier 1 comparable across steps, and removes the need for a second tier-1 metric in the convergence files. It changes the numbers in `comparison.csv` and in the documented results. My proposal: move to seconds.
- **D1's tier 1 without a margin cannot pass while both steps cut.** An interval with margin 0 is *equivalent* only at [0, 0]. Improved cuts at every step (2.7 mover-seconds per run at 1600), so its convergence check stays *inconclusive* or *worse* on tier 1, however well it converges. Even S1+S3 for Reciprocal fails on 0.011 mover-seconds per run. This needs a decision before steps 7 and 8, whose acceptance asks Improved's and Reciprocal's checks to pass. One option is a margin on tier 1 in seconds, or an absolute floor.
- **D5 (S2) as settled widens Reciprocal's gap** (above). The plan's step 5 is built on it, and the order of steps 6–8 rests on this diagnosis. Both are for the user to weigh.
- `gate` → `gates` is a format change of the experiment file, refused with a pointer to the new form. Only i4sim's metamorphic files used it, and they are converted.
- The objective's tier 1 in ticks stays a reported tier in the convergence reports, so its *better* or *worse* appears there as a finding. That is noise for a step comparison, but it is also the evidence above. It goes away if tier 1 moves to seconds.
- Two convergence files rather than a baseline per variant: steps 4–10 compare the previous step's switches against this step's, and the reference step against every switch so far, so a per-variant baseline may pay off later. Not needed for this step.

https://claude.ai/code/session_01PNJvEkoVkcgwLbMQ41hbiS

---
_Generated by [Claude Code](https://claude.ai/code)_
