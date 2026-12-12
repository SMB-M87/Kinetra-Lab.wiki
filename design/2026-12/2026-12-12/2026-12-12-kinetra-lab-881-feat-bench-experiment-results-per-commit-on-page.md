# feat(bench): experiment results per commit on Pages

*Pull request [SMB-M87/Kinetra-Lab#881](https://github.com/SMB-M87/Kinetra-Lab/pull/881), merged 2026-12-12 from `feat/531-bench-results-pages`.*

## Problem

The experiment harness ([tools/bench](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/bench/README.md)) judges a change only when someone runs `compare_with_main.sh` by hand. A change that makes a lab slower or worse can merge unnoticed, and nothing keeps the results over time. #531's first step: after a push to `main`, run a few fixed experiments, append the results as JSON to a data branch, and show them as charts on the Pages site of #503, beside `/progress/` and `/coverage/`.

Three facts shape the design:

- **Only a CI run of a push to `main` in this repository may deliver** (the rule of #874 and #879). The coverage report already works that way: CI makes an artifact, `site.yml` takes it on `workflow_run` and publishes the whole site.
- **Pages is not switched on yet**, so `site.yml`'s `site` job does not run. The history must still grow from the merge on, so appending a point cannot live in the `site` job.
- **Seeded runs are deterministic, timings are not.** The three `standard.json` experiments (the refactor's safety net, with committed recordings) give the same scores for the same build on any machine; wall time on a shared runner varies by 10 % or more (pitfalls). Measured here on 4 cores, Release: i4sim 168 s, Demo 42 s, Dotio 9 s.

```mermaid
flowchart LR
    Push["push to main"] --> CI["ci.yml: job bench<br/>(read-only token)"]
    CI -->|"3 × standard.json,<br/>record_point.py"| Art["artifact bench-point<br/>(one JSON point)"]
    Art --> Data["after-ci.yml: job bench-data<br/>(workflow_run of CI, contents: write)"]
    Data -->|"append_point.py:<br/>validate, append"| Branch["branch bench-data:<br/>results.jsonl"]
    Branch --> Site["after-ci.yml then calls site.yml<br/>(publishes only when Pages is on)"]
    Site -->|"build_page.py"| Page["/bench/: SVG charts"]
    Page --> Progress["/progress/ links /bench/"]
```

*Takeaway:* CI measures with a read-only token; a separate job that runs no built code writes the one validated point to the data branch, whether Pages is on or not; the site draws the charts from that branch.

## Decisions

Open questions of #531, decided by the orchestrator, 2026-12-11, as advised:

| Decision | Choice | Why | Alternatives |
| --- | --- | --- | --- |
| **Q1. Which experiments** | The three labs' `standard.json`, every variant, run once per push to `main`. Charted: the seeded scores (means of `runs.csv` columns per variant, pooled over scenarios), with a change listed where a variant's results changed at all. Timings: only the wall time per experiment, on its own chart marked *a shared runner varies*, never judged | Seeded scores move only at a commit that changes behavior, which is exactly the step to see; the standard set is already the maintained safety net, so no new files to keep. About 4 minutes on CI's 4 cores | Smoke files (2 seeds: too few to mean anything); new dedicated files (more to maintain); timing charts as a signal (a single run on a shared runner cannot show a 10 % step) |
| **Q2. Comment on the pull request at a step down** | No, and no follow-up issue. The page names each step's range of commits and the pull requests merged in it | A behavior change on `main` is usually intended and already judged in its own pull request (`compare_with_main.sh`, the recordings). A comment needs `pull-requests: write` in a `workflow_run` job, and the means stored here cannot give the paired verdict, so a naive "lower than before" comment would be noise | A comment on every change of a charted mean; a comment on the next open pull request |

Made in this pull request (with the orchestrator's points of the go):

| Decision | Choice | Why |
| --- | --- | --- |
| Where it runs | A new job `bench` in `ci.yml`, only on a push to `main` and on `workflow_dispatch` (not on pull requests), skipped like `linux` when the `changes` job finds a docs-only push; `headless` preset (Release, no runtime) through its own ccache, on the runner's GCC; `timeout-minutes: 40` (15 for the experiments), `continue-on-error: true`, not part of `checks` | The coverage report's pattern; a docs-only commit changes no result, so it gets no point; a slow or failed measurement never turns `main` red or blocks a merge |
| Who writes the data branch | A job `bench-data` in a new workflow `after-ci.yml`, on CI's `workflow_run` only, for a run of a push to `main` in this repository; `contents: write`; it downloads only the artifact `bench-point` into a new empty folder, reads only its `point.json` (a regular file, no symlink), and runs `append_point.py` from `main`. Two appenders at once: a refused push is retried with the other's point fetched, up to five times. Then `after-ci.yml` calls `site.yml`, which loses its own `workflow_run` trigger | CI keeps its read-only token; the job with the write token runs nothing from the artifact. No concurrency group: a newer waiting run would replace an older waiting one and lose its point. Not in `site.yml` (review round 1): `release.yml` calls it with `contents: read`, and GitHub refuses a called workflow whose jobs ask for more, whatever their `if`. Calling `site.yml` after the append still shows the new point at once |
| Data branch | Orphan branch `bench-data` with `results.jsonl`, one point per line, and a short `README.md`; created by the first run | One file to append and to read; git packs the appends compactly. Kept apart from `main`, so the history never touches a pull request |
| The point | `{"format": 1, "commit", "kinetra", "date", "run", "compiler", "experiments": [{"lab", "file", "fingerprint", "wall_s", "jobs", "variants": {name: {"digest", "scenarios": {name: {"runs", "means": {column: value}}}}}}]}`: every numeric column of `runs.csv` but `seed`, `replay` and the fingerprints, averaged per variant and scenario; `digest` hashes the variant's results without its timing columns | Raw per scenario, so later charts need no rerun; the digest shows any change, also one the means hide; the experiment's fingerprint (from `run.json`) and the compiler line break a line into a new segment instead of a false step. About 36 kB per point; the date is the commit's, in UTC, and orders the points |
| Validation | `append_point.py` refuses a point whose commit is not the `workflow_run`'s head sha, of the wrong format or shape, non-finite numbers, or over 200 kB; a commit already in the file is skipped, so a re-run appends nothing | The artifact is data from another job; it must not grow or corrupt the history |
| What is charted | `tools/bench/history/charts.json` (this commit): per lab its objective's raw columns and a few descriptive ones, with a label and an optional direction | Explicit and reviewable; the point keeps every column, so the choice can change later without losing history |
| The page | `/bench/` from `build_page.py`: per lab a table, a row per variant and a column per charted metric, each cell an inline SVG sparkline of the last 100 points on its own scale (spanning at least 2 % of its values) with the newest value; each point's `<title>` names commit, date and value. A wall-time chart per lab. *Where the results changed*: each pair of neighbouring points whose digests differ, with the charted means before and after (*better*/*worse*), and the **range** of commits between the two points, its compare link and the pull requests merged in it, never one commit blamed (orchestrator's point 2). No scripts, the look of `/progress/` | Planned as one chart per metric with a line per variant; on real data i4sim's `rvo` flattened every other line, so a 3 % step was barely visible. Sparklines need one colour only, so no categorical palette and no legend to match |
| Linking | `/progress/` gets *Experiment results* in its top bar with `--bench`, only when `/bench/` was built, as `--coverage` does | Never a dead link |
| Before Pages is on | `bench-data` still appends; the `site` job does not run | The history starts at the merge, as the brief wants |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A point from both `runs.csv` layouts (`mode,blueprint` of i4sim; `variant,scenario`) | `record_point.py` unit tests on small fixtures: means, excluded columns, digest unchanged when only timings differ | Unit (`tools/bench/history/tests`, a CTest case like `kinetra_progress_page`) |
| A real point | CTest: `kinetra_bench run` of each lab's `smoke.json`, then `record_point.py`, `append_point.py` and `build_page.py` on the result | Integration, seconds |
| The history is not corrupted | `append_point.py` tests: wrong commit, bad format, NaN, oversized, duplicate (skipped), first run (file created) | Unit |
| The page | `build_page.py` tests: a sparkline per variant and configured column, a line break at a new experiment fingerprint, the change ranges with their pull requests, order, escaping, no `<script>`, an empty history; screenshots in light, dark and at phone width | Unit, by eye |
| Every charted column exists | A test checks each `charts.json` column against the lab's `runs.csv` header from the smoke run | Integration |
| The workflows | YAML parse and `bash -n` of the new scripts; the `bench` job by one `workflow_dispatch` of CI on this branch (its artifact cannot deliver: `bench-data` accepts only a push to `main`); the `workflow_run` path first runs at the merge | CI |
| Docs | `tools/bench/history/README.md`, `tools/progress/README.md`'s publishing section and diagram, `site.yml`'s and `ci.yml`'s headers; `check_docs.py` | Docs |

## What and why

Closes #531

The first step of #531: CI runs the three standard experiments on every push to `main`, the Site workflow appends the results to the data branch `bench-data`, and `/bench/` on the Pages site charts them, so a change that makes a lab worse shows as a step in a line, with the range of commits and pull requests it lies in.

- `tools/bench/history/`: `record_point.py` (outputs to a point), `append_point.py` (checks and appends), `build_page.py` (the page), `charts.json` (what is charted), tests and a [README](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/531-bench-results-pages/tools/bench/history/README.md).
- `ci.yml`: job `bench`. New `after-ci.yml` (on CI's `workflow_run`): job `bench-data`, then a call of `site.yml`, which replaces `site.yml`'s own `workflow_run` trigger. `site.yml`'s `site` job builds `/bench/` and passes `--bench` to the progress page, which links it.
- Docs: the progress page's publishing section and diagram, the harness README, `docs/README.md`, the agent guide's CI line and functionality index, the impact table.

## Verification

Level **Full** by `tools/verify/verify_impact.py` (rows ci, progress, bench, build, verify); C++ unchanged, so no clang-format or clang-tidy run.

- `cmake --build --preset dev --target kinetra_bench kinetra_bench_tests kinetra_i4sim_bench_adapter_tests kinetra_dotio_bench_adapter_tests kinetra_demo_bench_adapter_tests`: built.
- `ctest --preset dev-fast -R '(^kinetra_(progress_page|bench_history)$)|(^kinetra_(bench|i4sim_bench_adapter|dotio_bench_adapter:|dotio_bench_smoke$|demo_bench_adapter:|demo_bench_smoke$))|(^kinetra_verify_impact$)'`: 113 tests; the new `kinetra_bench_history_smoke` failed on the dev build's Debug and `-dirty` `run.json`, fixed in 043c7f7 (`--any-build`, for a test only), then `^kinetra_bench_history` 2/2 passed.
- `python3 -B -m unittest discover -s tools/bench/history/tests`: 15 tests OK; `tools/progress/tests`: OK, with the new `--bench` link test.
- The real thing, Release on 4 cores: the three `standard.json` (i4sim 168 s, Demo 42 s, Dotio 9 s), `record_point.py` → a 36 kB point; a synthetic history of 12 of main's commits with a 3 % step in i4sim's `improved` → `/bench/` screenshotted in light, dark and at 390 px (no horizontal page scroll; the table scrolls in its box). The step shows plainly, and the change lists `4504cfc…71cc19e`, merged in it #873, *Products per hour 763.8 → 740.9 (−3.0 %) worse*.
- `check_docs.py`: all links resolve; `check_copies.py --base origin/main`: nothing; `check_math.py --base origin/main`: nothing new; `tools/verify/tests`: OK.
- Workflows: both parse as YAML and their new scripts pass `bash -n`; actionlint was not available here (its install was refused), so CI's run is the check. The pull request's CI at 043c7f7 passed (`checks` green; `bench` skipped, as on every pull request). The manual CI run on this branch ([48901307171](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/48901307171)) ran the `bench` job green in under 6 minutes (build 1.5 min from a cold cache, the three experiments 4 min) and uploaded `bench-point`; that point cannot deliver, since `bench-data` takes only a push to `main`. Its `linux (clang-tidy)` failure is the manual run's empty base, not this change ([comment](https://github.com/SMB-M87/Kinetra-Lab/pull/881#issuecomment-7639265084)). The `workflow_run` path first runs at the merge.
- Review round 1 (d044d7f): `bench-data` moved from `site.yml` into `after-ci.yml`, since `release.yml` calls `site.yml` with `contents: read`. Checked by a script that compares, for every `uses: ./.github/workflows/…` job, the called workflow's job permissions with the caller's grant: at 043c7f7 `site.yml`'s `bench-data` asked `contents: write` against `release.yml`'s `read`; at d044d7f both callers (`release.yml`, `after-ci.yml`) grant everything `site.yml` asks. actionlint stays unavailable here. `check_docs.py` and `tools/verify/tests` pass again.

## Review notes

- **Where to look first:** `after-ci.yml`'s `bench-data` job (the only job with `contents: write`) and `append_point.py`'s `checked`, which together keep the artifact data.
- The `workflow_run` path runs first at the merge; before that only the `bench` job can be seen, through one manual CI run on this branch, whose artifact never delivers (`bench-data` takes only a push to `main`).
- The first point creates the branch `bench-data` with the workflow token; if a ruleset limits creating branches, that run fails with a hint to allow `bench-data` for GitHub Actions.

For the next worker: `kinetra_bench`'s `run.json` already holds the commits, compiler and wall time, so a point needs no other source. `runs.csv`'s first two columns are the variant and the scenario in every lab, though i4sim names them `mode` and `blueprint`. Dev-build bench runs are far slower than Release; measure in Release.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoTuNsmLUE5DicToLK) · [orchestrator](https://claude.ai/code/session_01PNJvEntYg1ioAvdVD73sMD)

Effort: 20k tokens written (≈ 31 pages) · 2.8M read · $1.53 at 2026-12 prices, 23:51 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoTuNsmLUE5DicToLK","role":"worker","written":20428,"read":2798991,"usd":1.53255478,"at":"2026-12-11T23:51:56Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
