# feat(bench): kinetra_bench tune by CMA-ES with tuning files and held-out validation (#248 step 7)

*Pull request [SMB-M87/Kinetra-Lab#474](https://github.com/SMB-M87/Kinetra-Lab/pull/474), merged 2026-12-05 from `feat/bench-tune`.*

Step 7 of [#248](https://github.com/SMB-M87/Kinetra-Lab/issues/248) ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#tuning-by-search)): `kinetra_bench tune` and its tuning files. Needs Kinetra main 7378ba8 (CMA-ES, Kinetra #216), which Lab's main records since the automatic pointer pull request #471; this branch has main merged in, with #472 (step 6).

## Problem

The harness compares variants, but nothing searches their parameters. #248 tunes every lab's parameters by CMA-ES (D9), choosing the candidate with the best worst seed (D10), validated on held-out seeds 101–130, with tuned values adopted only in step 14 (D11). Steps 11 to 13 need the command and its file format; this step builds them. Acceptance: one Dotio force tuned over two generations of the smoke experiment gives the same result twice; a candidate that fails a constraint ranks last; a validation report is written. CI runs only the smoke, never a full tuning (the design's review note on tuning time).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What a tuning file names | An experiment file (relative path) for the lab, seconds, variants and gates; optionally narrower `scenarios`, training `seeds`, `validationSeeds` (default 101–130, never a training seed), the `baseline` (default the experiment's), `parameters`, `metric`, `constraints` written as gates, `seed`, and a budget of `generations` and/or `evaluations`, optionally `population` and `initialStep` | The experiment stays the one place of a lab's setup; the validation reuses its gates |
| A parameter | A JSON pointer into the baseline's variant object, a range, `"scale": "log"` and `"integer": true` optional, an optional `start` (else the baseline's value, else the middle) | Generic for every lab: a lab reads a candidate as any variant. The log scale uses Kinetra's portable logarithm, so a seed gives the same candidates on every platform |
| Dotio's parameters | Its adapter reads `"forces": {wander, attack, pursue, recover, kamikaze}`, each 0 to `max_state_force`; a force left out keeps its default | The acceptance tunes a Dotio force; defaults keep every recording (the standard slice passes) |
| The score (D10) | Per scenario, the worst training seed in the tuned metric as a share of the baseline's mean there; the worst over the scenarios. A baseline mean of zero is refused | As the design; a share of zero is undefined |
| Constraints | Each candidate judged alone against the baseline under the constraints as gates (95 %, no Holm over the generation, so a verdict does not depend on the population); an invariant violation fails `invariants`. CMA-ES is told the oriented score (within ±1e6) plus 1e7 per failed constraint | A failing candidate ranks after every passing one, by the number it fails |
| The best candidate | The lowest value told over the whole search, the earliest on ties | A candidate that was run, not CMA-ES's untried mean |
| Validation | `tune` writes `validation.json` (the experiment on the held-out seeds, variants baseline and `tuned`) and runs it by `run` into `validation/`, so every held-out run has a replay command. Passes when the best passed every constraint, its worst held-out seed beats the baseline's in every scenario, and the comparison passes (gates or tiers; Dotio without gates compares nothing) | Reuses `run` and its report; exit 0 passes, 1 not, 3 comparison inconclusive, 2 errors |
| Outputs | `tuning.csv` (every candidate, the baseline as generation 0, numbers in their shortest exact form), `tuned.json`, `validation.json` and `validation/`, `report.md` | Equal for the same file and build, whatever `--jobs` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Tuning twice gives the same result | `kinetra_bench_tune_smoke`: `tune-smoke.json` (Dotio's pursue force, two generations of four on Hard) at `--jobs 2` and `--jobs 1`; `tuning.csv`, `tuned.json`, `validation.json`, `report.md` equal | Targeted |
| A failing constraint ranks last | Unit: `ranking_value` and `best_row` on made-up rows; smoke: its constraint (`routeless_ticks` at most 50) bites, every failing line has ranking ≥ 1e7 and the best passes | Targeted |
| The validation report | Smoke: `report.md` holds the training and the held-out seeds 101, 102; unit: the conclusion and exit status per case | Targeted |
| The file format and its faults | `kinetra_bench:` tuning cases (parsing, parameter scale, training and validation experiments, variant objects, score in both directions) | Targeted |
| Dotio's forces | `kinetra_dotio_bench_adapter:` reading, faults, effect, defaults written out equal none; `kinetra_bench_standard:dotio` equal to the recording | Targeted |

## What and why

- `kinetra_bench tune TUNING.json --output DIR [--jobs N]` ([tools/bench/src/main.cpp](tools/bench/src/main.cpp), class `Tuner`): Kinetra's `kinetra::CmaEs` over the parameters, each generation run on the runner's threads, scored by the best worst seed, constraints as gates, then the validation by `run`.
- The lab-neutral part in [bench/tuning.h](tools/bench/include/bench/tuning.h): the tuning file, the parameter scale, the candidates' variants, the score, the ranking, `tuning.csv` and the report. Seeds and gates are read as an experiment's (a refactor commit moves them to an internal header and splits `run_experiment_file` out of `run_command`).
- Dotio's adapter reads the state forces of a variant.
- The smoke tuning [tools/bench/tests/tune-smoke.json](tools/bench/tests/tune-smoke.json) and the docs in [the harness README](tools/bench/README.md#tuning) and Dotio's README.

Part of #248 (step 7).

## Verification

Targeted (Lab's impact table for `dotio` and `bench`), `dev` preset (Debug), locally:

- `cmake --build --preset dev --target kinetra_capture_tests kinetra_dotio_tests kinetra_dotio_metamorphic_tests kinetra_dotio_bench_adapter_tests kinetra_dotio_cornered_benchmark kinetra_bench kinetra_dotio kinetra_bench_tests kinetra_i4sim_bench_adapter_tests kinetra_demo_bench_adapter_tests`, then `ctest --preset dev -R '(^kinetra_capture:)|(^kinetra_dotio(:|_metamorphic:|_bench_adapter:|_bench_smoke$|_cornered_smoke$|_inspector_trace))|(^kinetra_(bench|i4sim_bench_adapter|dotio_bench_adapter:|dotio_bench_smoke$|demo_bench_adapter:|demo_bench_smoke$))'`: 221 of 221 passed, `kinetra_bench_standard:dotio` ("Every run equals the recording") among them.
- After the author's review fixes: `ctest --preset dev -R '^kinetra_bench(:|_tune_smoke$|_end_to_end$|_standard:dotio$)'`: 44 of 44 passed; `kinetra_bench_tune_smoke` takes about 15 s in Debug.
- The smoke by hand: two runs (`--jobs 4`, `--jobs 1`) wrote the same `tuning.csv`, `tuned.json`, `validation.json` and `report.md`. Its search: generation 1 candidate 4 (pursue 0.64) has the best score, 0.384 of the baseline's mean, but fails `routeless_ticks` and ranks last; the best is generation 1 candidate 1 (pursue 1.047), score 1.201 against the baseline's 1.465, and its worst held-out seed (101) is 0.40 s against 0.45 s: exit 0.
- `python3 tools/tidy/tidy_changed.py --base origin/main` after `cmake --preset tidy`: 6 runs clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new. clang-format on every changed C++ file. `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
- After merging main (with #472, step 6; conflicts in Dotio's adapter resolved by keeping `strength` and `forces`, `play_behavior` taking `player` then `forces`): `ctest --preset dev -R '^kinetra_(bench|dotio_bench_adapter:|dotio_bench_smoke$)'` 63 of 63 passed; the smoke tuning wrote the same `tuning.csv` as before the merge.
- Pending: CI's gate (Ubuntu and both Windows builds).

## Review notes

- Found in the author's review and fixed: constraints were first judged for a whole generation at once, so Holm's correction made a candidate's verdict depend on the population; each candidate is now judged alone. `tune` was one function of 170 lines; it is now a `Tuner` with a method per phase.
- With two training seeds a gate judged on an interval has no interval (it needs ten pairs) and fails as *inconclusive*; the smoke therefore uses `at_most`. The README says so.
- The smoke's metric shows why held-out seeds matter: a pursue force that ends few pursuits gets a short `pursuit_s`; on two seeds the search overfits, which the validation reports.
- Open, in the README: a held-out i4sim run on a floor given as a path relative to the experiment replays from `validation.json`'s directory and does not find it.
- #472 (Dotio step 6) also changed `play_behavior` and `parse_variant`; resolved in the merge of main, `forces` after `player`.

https://claude.ai/code/session_01PNJvEoB94kVkjmsiaZPeg2

---
_Generated by [Claude Code](https://claude.ai/code)_
