# ci(pages): one publication per merge, after CI's own run

*Pull request [SMB-M87/Kinetra-Lab#1089](https://github.com/SMB-M87/Kinetra-Lab/pull/1089), merged 2026-12-19 from `ci/1039-pages-once`.*

## Problem

On 2026-12-18 After CI published the site four times for 482def6 (runs 50322024128, 50322094824, 50322967009, 50323446634) and once for 97402ad while its own CI run was still going (run 50327109200). The cause, from the CI runs of that hour: no other workflow is named `CI` and no pull request run reached After CI. The CI push runs of 62c2f6c, ba69e11, 3441cf6 and cbb7ecd completed between 15:03 and 15:10, after 482def6 was already `main`'s head. Each started After CI, whose `site` job checks out `main`, so each published 482def6. The CI run of 482def6 itself completed at 15:29:57, after 97402ad had been pushed at 15:16, so that run published 97402ad early.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the check lives | A job `newest` in `after-ci.yml` runs `tools/ci/pages_gate.py`; `site` needs it and runs only on `publish == 'true'` | A script can be unit-tested; the workflow test then only has to guard the wiring |
| Newest commit | The run's `head_sha` must equal `main`'s head, read from `git/ref/heads/main` when the job starts | An older run that finishes late gives way to the run of the newer commit, which publishes after its own CI completes |
| Once per sha | Only `run_attempt == 1` publishes | A push to `main` has one CI run per sha; its first attempt already publishes, even when it failed, so a rerun would only publish again. A hand run of `site.yml` still republishes |
| A failed gate | Publishes nothing (empty output) | A missed publication is repaired by the next merge or by hand; a double one cannot be undone |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A merge still deploys exactly once, also with a failed CI run or bench point | `test_pages_publication.py` (existing tests, now with the gate's output) | Unit |
| A run the gate holds back, or a failed gate, deploys nothing | `test_a_ci_run_the_gate_holds_back_deploys_nothing`, `test_a_failed_gate_deploys_nothing` (fail when the `site` condition drops the gate: tried) | Unit |
| The gate reads the CI run's own commit and attempt | `test_the_gate_reads_the_ci_runs_own_commit_and_attempt` | Unit |
| The sequence of 2026-12-18 publishes 97402ad once and nothing else | `PagesGate.test_the_merges_of_2026_12_18_publish_once_each_after_their_own_run` | Unit |
| A rerun does not publish again; the step writes `publish=` | `PagesGate` tests | Unit |
| One `pages` deployment per merge, after its CI run, on two merges | Read the deployments of the next two merges after this one | After the merge |

## What and why

Closes #1039

After CI publishes the Pages site once per merge again, after that merge's own CI run: only for the CI run whose commit is `main`'s head, and only its first attempt.

Ride-along: SMB-M87/Kinetra-Lab#1031's test part. `entries_that_run_ctest` in `tools/ci/tests/test_ci_workflow.py` now also counts `cmake --workflow` steps (the `fuzz` entry is now seen), with a test. Its doc part cannot go in this pull request: `tools/ci/README.md` is now the wiki page `tools/Tools-ci.md` on the `wiki` branch, so the writer names the PyYAML guard there, together with the gate.

## Verification

- `python3 -B -m unittest discover -s tools/ci/tests`: 105 tests, OK (PyYAML installed). With the gate removed from `site`'s `if`, two tests fail.
- `cmake --preset dev` and `ctest --preset dev -R '(^kinetra_(progress_page|bench_history)$)|(^kinetra_ci_windows_watch$)'`: 3/3 passed.
- `python3 tools/verify/verify_impact.py`: Level Full (rows of more than one area).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
- `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places.
- `python3 external/Kinetra/tools/check_comments.py --root . --base origin/main`: clean.
- actionlint: not installed, not run.

Risk level: Full (verify_impact.py)

## Review notes

### For the next worker

- `tools/ci/README.md` no longer exists; its text is `tools/Tools-ci.md` on `origin/wiki`. The writer should add `pages_gate.py` to the *test_pages_publication.py* paragraph and name the PyYAML guard (#1031, #1026), including that `cmake --workflow` steps count.
- The issue's "shown on two merges" can only be checked after the merge: list `repos/SMB-M87/Kinetra-Lab/deployments?environment=github-pages` for the next two merge commits.
- `gh issue view` fails here (GraphQL 403); `gh api repos/.../issues/<n>` works.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkwppE77hdegJrNnPo) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01PNJvEmMS8jDYtFKgn3Knyj)

Effort: 11.7k tokens written (≈ 18 pages) · 1.9M read · $1.00 at 2026-12 prices, 14:37 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkbzxfWdTcof53RS9J","role":"tester","written":11717,"read":1908840,"usd":1.00332358,"at":"2026-12-19T14:37:07Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
