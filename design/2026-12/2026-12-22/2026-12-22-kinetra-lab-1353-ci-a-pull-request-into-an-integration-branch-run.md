# ci: a pull request into an integration branch runs the light checks only

*Pull request [SMB-M87/Kinetra-Lab#1353](https://github.com/SMB-M87/Kinetra-Lab/pull/1353), merged 2026-12-22 from `ci/1352-light-ci-on-steps`.*

## Problem

CI starts on every pull request, whatever its base, so each step of a merge train ran the full build matrix, and the train ran it again. At 08:04 UTC on 2026-12-22 Lab had 13 runs queued.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What a train step is | A pull request whose base starts with `integration/`, read from the event in each heavy job's `if` | It holds even when the `changes` job fails; word for word SMB-M87/Kinetra#741's condition |
| `skip_build` | Keeps meaning docs-only; a train step gets no output of its own | Nothing else that reads `skip_build` changes meaning. Only the documentation links step also runs for a train step, because `linux`, which checks them otherwise, is skipped |
| The gate's name on a train step | `checks (train step)`; every other run keeps `checks` | `main`'s ruleset requires `checks`. A train step moved to `main` (by hand, or by GitHub when its integration branch is deleted) keeps its head but never has that check, so GitHub reports it blocked until a push runs the full CI. The ruleset lets the admin role bypass that on a pull request, so the lock for the merging sessions is SMB-M87/Kinetra#742's `merge_pr.py`, which refuses such a head |
| No `edited` trigger | Not added | It would start a run, and cancel the one in progress, at every edit of a description |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A train step skips `linux`, `windows`, `web`, and its gate passes on the light checks | `TrainStepTests`, `ChecksTests` in `tools/ci/tests/test_ci_workflow.py`; the trial below | Unit, live |
| A failed light check fails a train step | `test_a_train_step_with_failed_light_checks_fails` | Unit |
| A pull request into `main` builds, and fails when the builds are skipped | `test_another_base_runs_every_heavy_job`, `test_a_build_into_main_with_every_build_job_skipped_fails`; this pull request's own full CI | Unit, live |
| Docs-only and pointer-only are unchanged | The existing `ChecksTests`; `needs_build.sh` and the decision step are untouched | Unit |
| A train step moved to `main` lacks the required check | `test_the_gate_of_a_train_step_is_not_the_check_that_main_requires`; the trial below | Unit, live |

## What and why

A pull request into `integration/*` now runs only the light checks: `changes` (actionlint, mathematics, logic I/O, cards, comments, documentation links) and the gate. The full matrix runs once, on the train's pull request into `main`.

**A train's pull request that is open while steps merge** does not pile up runs: the existing concurrency group is per pull request (`github.ref`) with `cancel-in-progress`, so each new head cancels the run before it. A test keeps that.

`integration/evo-1198` and `integration/481-views` get this by merging `main` in; until then their steps run the full CI.

**Merge SMB-M87/Kinetra#742 first.** Until it is in, today's `merge_pr.py` merges a train step before its gate has reported, takes it for docs-only, and does not refuse one moved to `main`. If this one has to go first: move no train step to `main`, delete no integration branch with open steps, and check by hand that `checks (train step)` is green, until the merging sessions use that copy of the script. No pointer change here.

Closes #1352

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`, row `ci`).

- `actionlint` 1.7.12 with CI's flags: clean.
- `python3 -B -m unittest discover -s tools/ci/tests -p 'test_*.py'`: 155 tests, OK (5 of them the tester's), 3 skipped.
- `ctest --preset dev -R '^kinetra_ci_windows_watch$'`: passed.
- `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `check_logic_io.py --base origin/main`: clean. `check_docs.py` skipped its wiki checks locally (no `origin/wiki` ref).
- No local C++ build: no C++ or CMake file changes; this pull request's CI runs the full matrix.
- Live trial of a train step: #1354 into a throwaway `integration/ci-test` ([run](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51009283464)): `changes` and `checks (train step)` succeeded, `linux`, `windows`, `web` and `bench` were skipped. Moved to `main` on the same head, GitHub reported it `mergeable_state: blocked` (no merge was tried), with no `checks` among its check runs. Closed, never merged. Its `record` check failed, because its description was not a real one.

## Review notes

The format check (clang-format) and the capture tool's input check sit in the `linux` job, so on a train step they run only on the train's pull request.

### For the next worker

On a train step CI builds nothing: run the verification block locally and write its commands and results in *Verification*.

For the writer: the wiki page `Work-ci-gate` says that `checks` says yes in exactly two cases, that the link check runs when nothing is built, and that the job's name must stay.

`integration/ci-test` and `ci/1352-trial-step` are left from the trial; a session cannot delete them.

Sessions: [worker](https://claude.ai/code/session_01PNJvEp4DdEm8kR1vMefQyc) · [tester](https://claude.ai/code/session_01PNJvEkchcugzDmN4Y7TLZA) · [orchestrator](https://claude.ai/code/session_01PNJvEpdB1LV4hanqhgNeCW)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEp4DdEm8kR1vMefQyc

Effort: 25.1k tokens written (≈ 39 pages) · 6.2M read · $2.76 at 2026-12 prices, 09:04 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEp4DdEm8kR1vMefQyc","role":"worker","written":25071,"read":6200278,"usd":2.76,"model":"opus","at":"2026-12-22T09:04:10Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
