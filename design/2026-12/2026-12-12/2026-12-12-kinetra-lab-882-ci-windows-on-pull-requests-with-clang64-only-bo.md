# ci: Windows on pull requests with CLANG64 only, both entries on main and with the label windows

*Pull request [SMB-M87/Kinetra-Lab#882](https://github.com/SMB-M87/Kinetra-Lab/pull/882), merged 2026-12-12 from `ci/504-windows-jobs-less-often`.*

## Problem

Every Lab pull request that can change the build runs two Windows jobs, `windows (UCRT64)` and `windows (CLANG64)`, and the required `checks` waits for both (`.github/workflows/ci.yml`, job `windows`). Decided with the user on 2026-12-09: they run less often than at every pull request; how much less often is open, to be measured first (#504).

### The measurement

All runs of `ci.yml` created from 2026-12-06 to 2026-12-12 (598 runs), from the Actions API, no new runs: 388 for pull requests (265 ran the Windows jobs, 78 skipped the build as docs-only, the rest were cancelled by a newer push), 209 for pushes to `main` (110 ran Windows; 97 of the 209 were cancelled by the next merge, `cancel-in-progress`). 265 Windows runs belong to 116 branches, a median of 2 runs per pull request.

**Run times per job** (pull request runs, minutes, from start to completion):

| Job | Median | p90 | Max | Queue median |
| --- | --- | --- | --- | --- |
| `linux (build)` | 4.5 | 6.9 | 12.1 | 0.0 |
| `linux (clang-tidy)` | 1.5 | 2.7 | 4.8 | 0.0 |
| `web` | 3.1 | 3.5 | 5.0 | 0.0 |
| `windows (CLANG64)` | 4.9 | 7.1 | 12.8 | 0.0 |
| `windows (UCRT64)` | 4.9 | 7.8 | 10.9 | 0.0 |

On `main` the Windows entries take 6.6 and 6.8 minutes (median; the soak and slow tests are added there).

**Minutes and waiting per pull request run** (230 runs with every gate job green):

| | Median | p90 |
| --- | --- | --- |
| Job minutes of the run, all jobs | 16.9 | 24.5 |
| of which Windows (both entries) | 10.0 (59%) | 15.1 |
| Wall time to the last gate job, as now | 5.9 | 9.3 |
| the same with only `CLANG64` | 5.6 | 8.4 |
| the same without Windows | 4.8 | 7.3 |

A Windows entry was the last gate job to finish in 183 of 230 runs, but it adds only 0.9 minutes of waiting to a run (median; p90 2.7, max 6.6), because Linux's build takes nearly as long. No job waited for a runner (queue p90 0.1 minutes). The repository is public, so the minutes are not billed: the cost is the waiting and the runners the jobs hold.

**Where Windows failed and Linux passed:** 4 distinct breaks in 6 days, each in a pull request, all in `windows (CLANG64)`, none in UCRT64 alone:

| Date | Branch | What failed |
| --- | --- | --- |
| 2026-12-06 | `ccr-0eb80a2e-vw0mkb` | Clang's `-Woverlength-strings` on the generated `stored_open_world_text.cpp` (warnings are errors) |
| 2026-12-06 | `ccr-0eb80a2e-vw0mkb` | Evo's stored open world loaded otherwise: 4 tests |
| 2026-12-09 | `evo/650-genome` | Clang's `-Wunused-const-variable` in `labs/evo/src/code.cpp` |
| 2026-12-09 | `evo/633-boids` | Evo's "the same flocks give the same lessons, recorded on every platform" |

Besides those, MSYS2's mirror stalled in `msys2/setup-msys2` on 2026-12-11 in 4 runs (1 pull request, 2 on `main`, 1 cancelled): not a break of the code, but each failed `checks` or turned `main` red. 22 more pull request runs failed on Windows and on Linux together; a Windows-only cause behind those cannot be told apart without reading every log, and the next run of the branch would show it.

**Goals:** fewer Windows runs per pull request; `checks` stays meaningful (it fails when a Windows entry that ran failed); a Windows break that the pull request no longer catches is found on `main` by a job, not by chance, and has a named repairer.

**Non-goals:** Kinetra's CI (below); the cancelled runs on `main`; the Linux sanitizers, fuzz and coverage of `main`.


## Decisions

**Decided by the orchestrator on 2026-12-12, on the measurement above: option C.** A pull request runs `windows (CLANG64)` only; `main`, a manual run and a pull request with the label `windows` run both entries. It keeps all 4 measured Windows-only breaks inside the pull request, halves the Windows job minutes of a pull request run (10.0 → about 5 of 16.9, median) and the exposure to mirror stalls, and cuts the wall time to the last gate job from 5.9 to 5.6 minutes (median; p90 9.3 → 8.4). Option A would have saved 1.1 minutes per run (to 4.8) and let those 4 breaks land on `main`, where 97 of 209 runs were cancelled by the next merge.

### The options that were weighed

| | A. Windows on `main` and on request | B. Windows when platform paths change | C. One toolchain per pull request, both on `main` |
| --- | --- | --- | --- |
| Pull request | Linux and web only | Both Windows entries when the diff touches a listed path; else none | `windows (CLANG64)` only |
| `main` and a manual run | Both | Both | Both |
| On request | Label `windows` (read by `changes` at the next push), or a manual run on the branch | The same | Label `windows` runs both |
| Saves per pull request run | 10 job minutes, 1.1 min waiting (p90 2.0) | Little: see below | 5 job minutes, 0.3 min waiting (p90 0.9), half the mirror stalls |
| The 4 measured breaks | All 4 land on `main` | All 4 land on `main` unless the list holds all of `labs/` | All 4 caught in the pull request |
| Who finds a later break | `windows-watch` in `after-ci.yml` (below) | The same | The same, for UCRT64 only |
| Who repairs | The next pull request, a worker the orchestrator starts from the issue | The same | The same |

**B does not fit the data.** All four breaks were in ordinary lab code: a generated source file, a constant in `labs/evo/src`, two recorded runs of Evo. A path list that catches them is "every C++ file and every recording", which is nearly every pull request that builds.


### How it works

```mermaid
flowchart LR
    E{event} -->|pull request| L{label windows?}
    L -->|no| C1["matrix: CLANG64"]
    L -->|yes| C2["matrix: UCRT64, CLANG64"]
    E -->|push to main,<br/>manual run| C2
    C1 --> K[checks]
    C2 --> K
    C2 -->|run on main completed| W["after-ci.yml:<br/>windows-watch"]
    W -->|a Windows entry failed,<br/>no open issue| I["open 'Windows red on main'<br/>(label now, the range)"]
    W -->|both green,<br/>issue open| X["comment and close"]
```

*Takeaway:* `changes` picks the toolchains; `checks` judges the entries that ran; `after-ci.yml` turns a red Windows run on `main` into one issue that a worker repairs.

| Decision | Choice | Why |
| --- | --- | --- |
| Who picks the toolchains | A first step of `changes` writes the output `windows`, a JSON list of MSYSTEMs; the `windows` job's matrix is `fromJSON` of it, both entries when it is empty | One place decides; an empty output (a failed `changes`) means the full run, as `skip_build` does |
| Each entry's packages and compilers | Job-level `env` from `matrix.msystem` (`PACKAGE_PREFIX`, `COMPILER_PACKAGE`, `CC`, `CXX`) instead of `matrix.include` | An `include` entry that matches no chosen combination is added as a new one, so a static `include` would bring UCRT64 back |
| On request | Label `windows` (created, with its description), read from the event at the next push; or a manual run of CI on the branch | Adding `labeled` to the event types would start a run for every label the labeler sets, and cancel the running one through the concurrency group |
| `checks` | Its rule is unchanged: `windows` must be `success` when the build runs; it logs the toolchains | A matrix of CLANG64 alone reports that entry's result; the choice is made in `changes`, which `checks` already requires. Checked locally: success passes, `failure` and `skipped` fail while the build runs |
| A stalled mirror | `setup-msys2` with `continue-on-error`, and a second `setup-msys2` step when the first failed, 10 minutes each within the job's 45; the two steps' inputs are kept the same by a comment | The orchestrator's point: a stall is not a break, one retry before it counts. Helps pull requests too |
| Who finds | `windows-watch` in `after-ci.yml` runs `tools/ci/windows_watch.py` from `main` after each completed CI run of a push to `main`. A failed entry with no open issue opens "Windows red on main" with the label `now`, the failed entries and steps, the range since the last green Windows run of `main` (among the last 30 runs) and the pull requests merged in it. It names the last failed step of each entry (the first setup attempt fails with `continue-on-error` when the retry repairs it). A red run with the issue open writes nothing; the next green run comments and closes it. Cancelled and docs-only runs write nothing, and a run decides nothing when a newer run of `main` has a Windows result (a rerun of an older run). One watch run at a time (`concurrency`, not cancelled) | One issue, never a second; the range is where the break is |
| Who repairs | The orchestrator sees the issue (label `now`) and starts a worker on it as the next pull request; the worker sets the label `windows` to reproduce | Written in `tools/ci/README.md` and in the issue's text |
| Permissions | `windows-watch` writes only issues (`issues: write`); it reads with `contents: read` (checkout, compare) and `actions: read` (the jobs of runs) | The reads need those; nothing from the CI run is executed |
| Where the label is explained | `docs/windows.md#continuous-integration`, with a list of what to set it for; linked from the gate paragraph of `.agents/README.md`, from `tools/ci/README.md`, the `ci.yml` header and the label's description | A worker touching platform code reads the gate paragraph |
| Kinetra | No change now; the follow-up issue's text is under Review notes | This session cannot read Kinetra's Actions; Kinetra holds the platform code |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A pull request runs `windows (CLANG64)` only, and `checks` passes on it | This pull request's own CI run | CI |
| The label runs both | Add `windows` to this pull request and push: both entries run | CI |
| An empty `windows` output runs both | The workflows parse as YAML; reading the fallback expression (actionlint was refused in this session) | Targeted |
| `checks` fails when the one entry fails | `checks`' script and the toolchain step, taken from `ci.yml` and run locally with set values | Targeted |
| `windows-watch` opens one issue, writes nothing more while it is open, closes it when green | `kinetra_ci_windows_watch`: 10 unit tests against recorded job lists through a stub of `gh api` that records the writes | Targeted |
| `push` and manual runs still run both | Reading the expression; the first run on `main` after the merge | CI, after the merge |
| The saving | The same measurement (each run's jobs from the Actions API) on the week after the merge | After the merge |

## What and why

The Windows jobs of CI run less often than at every pull request (#504): a pull request runs `windows (CLANG64)`, `main` and the label `windows` run both entries, a stalled MSYS2 mirror is retried once, and a new job `windows-watch` in `after-ci.yml` turns a red Windows run of `main` into one issue that the next pull request repairs. New: `tools/ci/` (the watch, its tests and README), the label `windows`. Docs: `docs/windows.md` (when to set the label), `.agents/README.md`, `docs/README.md`, the `ci.yml` header.

Closes #504

## Verification

- `python3 tools/verify/verify_impact.py`: Full (rows `progress`, `ci-watch`, `ci`, `build`, `verify`); its commands: `cmake --preset dev` configured; `ctest --preset dev -R '(^kinetra_(progress_page|bench_history)$)|(^kinetra_ci_windows_watch$)|(^kinetra_verify_impact$)'`: 4/4 passed.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve; `check_copies.py --base origin/main`: nothing.
- `checks`' script, taken from `ci.yml` (`changes`/`skip`/`linux`/`windows`/`web`): `success false success success success` → 0; `… failure …` → 1; `… skipped …` → 1; docs-only `success true skipped skipped skipped` → 0; `failure` of `changes` → 1. The toolchain step: a pull request without labels → `["CLANG64"]`; with `windows` among its labels → both; a push → both.
- Both workflows parse as YAML. actionlint was refused by this session's permission check; this pull request's own CI run is the check of `ci.yml`, and `after-ci.yml` runs first after the merge.
- After the review: `kinetra_ci_windows_watch` has 13 tests; the two on the failed step fail with the old first-step choice. The ctest run, `check_docs.py` and `check_copies.py` again: passed.
- This pull request's CI on 521fbb0 (no label yet) ran `windows (CLANG64)` alone, and `checks` passed. With the label `windows` set, CI on dc53e01 ran both `windows (UCRT64)` and `windows (CLANG64)`, both passed, and `checks` passed.

## Review notes

- The watch is first exercised after the merge: `after-ci.yml` runs from `main` only. Its logic is in the unit tests; its API calls (`gh api` jobs, runs of `ci.yml`, compare, issues with `creator=github-actions%5Bbot%5D`) are read, not run.
- Setting labels on a new issue needs `issues: write`, which the job has.
- Review round 1 (reviewer session): the label's run, the setup timeouts, the last failed step, decisions only for `main`'s newest run, and the stale "GCC and Clang" copies in `.agents/README.md`, `README.md` and `tools/verify/impact.md`: fixed; Kinetra's verify skill goes to the follow-up issue.

**For the next worker**

- The measurement took two small scripts on the Actions API (runs of `ci.yml` with `created>=<date>`, then each run's jobs with `filter=latest`): about 600 calls, ten minutes in the background. A matrix job's entries are separate jobs named `windows (<MSYSTEM>)`.
- A Kinetra session cannot be read from a Lab session's `gh api` (refused); the git history of `external/Kinetra` can.
- `matrix.include` adds an entry that matches no combination as a new one: derive per-entry values from `matrix.<key>` in `env` when the matrix is dynamic.
- The follow-up issue for Kinetra, for the orchestrator to file:

> **Windows jobs of Kinetra's CI less often than at every pull request?**
>
> Lab runs `windows (CLANG64)` per pull request and both MSYS2 entries on `main` and with the label `windows`, since SMB-M87/Kinetra-Lab#882 (#504), on a measurement of 6 days of Lab's CI: Windows took 10 of 17 job minutes of a pull request run but added only 0.9 minutes of waiting (median), and all 4 Windows-only breaks were in CLANG64. Kinetra's `ci.yml` still runs both entries on every pull request.
>
> Also in Kinetra: `.agents/skills/verify/SKILL.md` says that Lab's gate has "the two Windows builds"; since SMB-M87/Kinetra-Lab#882 it is CLANG64, with UCRT64 under the label `windows`.
>
> To do: measure Kinetra the same way (each run's jobs from the Actions API over the last week: the Windows minutes and the waiting next to `linux`, `web` and `lab`, and every run where a Windows entry failed and the others passed, with the failing step). Kinetra holds the platform code (`math.h`, `random.h`, the platform layer), so a UCRT64-only break is likelier there than in Lab. If the picture matches Lab's, Kinetra gets the same change first (the `changes` output, the label, the retry of `setup-msys2`, a watch issue) and Lab keeps its copy in step; if not, Kinetra keeps both entries and this issue records why.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoCd7AvRLneBRNobsU) · [orchestrator](https://claude.ai/code/session_01PNJvEntYg1ioAvdVD73sMD)

Effort: 64k tokens written (≈ 98 pages) · 12.0M read · $4.79 at 2026-12 prices, 00:58 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoCd7AvRLneBRNobsU","role":"worker","written":63542,"read":12024680,"usd":4.78656556,"at":"2026-12-12T00:58:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
