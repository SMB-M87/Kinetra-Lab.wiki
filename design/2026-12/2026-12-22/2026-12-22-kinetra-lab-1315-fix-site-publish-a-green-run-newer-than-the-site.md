# fix(site): publish a green run newer than the site while main moves on

*Pull request [SMB-M87/Kinetra-Lab#1315](https://github.com/SMB-M87/Kinetra-Lab/pull/1315), merged 2026-12-22 from `fix/1298-site-publish`.*

## Problem

`pages_gate.py` let a first CI run publish only while its commit was `main`'s head. When merges follow each other faster than a CI run takes, every run finds a newer head and gives way, and nothing is published. On 2026-12-22 the runs of fdb1c942 and 7376c42b went green, but the site stayed on the deployment of 28574825 (00:13 UTC).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the deployed commit is read | From the live site: `main_page.py` stamps the commit of the web build in the root page ("main at …"), and the gate reads that stamp from `https://<owner>.github.io/<repo>/` | It names what the root really shows, and a public page needs no token right. A deployment's `sha` in GitHub's API does not: a `workflow_run` records `main`'s head of that moment, which can be newer than the build on the site |
| What is newer | GitHub's compare call: the run's commit must not be the deployed commit or an ancestor of it | Works with the job's `contents: read`, without a full clone |
| Which run behind `main`'s head publishes | Only a green one; a failed or cancelled one gives way as before | Only a green run brings a build the root can take |
| The deployed commit cannot be read (no answer, a version's page without a stamp, an unknown commit), or is not in `main`'s history | Publish, with a warning in the run | One publication too many is harmless, because the site is built from the newest green run; a skipped one is this bug |
| Two runs that finish close together | `site.yml` always checks out `main` | Both may pass the gate, and the older may deploy last. Built from its own commit it would take the site back; from `main`, inside the group `pages`, each publication shows the newest green build at that moment. If the group drops a waiting run, the one that remains publishes that run's build too |

The last row reverses a choice of #1089, which built a first attempt from the run's own commit so that `main`'s later head was not published before its own CI. The progress page may now again list a merge whose CI still runs, as it already did for a rerun (#1272); the labs at the root always come from a green run.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A green run behind `main`'s head but ahead of the site publishes; one the site already covers does not | `test_green_runs_behind_mains_head_move_the_root_forward_only` (the real shell of both workflow steps, a stand-in for `gh`, a local web server as the site) | Targeted |
| Two runs pass the gate and the older comes last | `test_an_older_run_that_passed_the_gate_publishes_the_newer_build_when_it_comes_last` | Targeted |
| The site gives no answer, no stamp, an unknown commit, or a commit outside `main` | `test_a_green_run_publishes_when_the_sites_commit_cannot_be_read_or_is_not_in_main` | Targeted |
| A failed or cancelled run behind `main`'s head does not publish | `test_a_run_that_is_not_green_does_not_publish_after_main_moved_on` | Targeted |
| The rerun case of #1271 still holds | The existing tests of `test_green_rerun_reaches_root.py`, unchanged | Targeted |

## What and why

Closes #1298

The site follows `main` again while merges follow each other: a green CI run publishes when its commit is newer than the one the site shows, also after `main` has moved on.

## Verification

Risk level: Full (`verify_impact.py`)

- `cmake --preset dev` and `ctest --preset dev -R '(^kinetra_(progress_page|bench_history)$)|(^kinetra_ci_windows_watch$)'`: 3/3 passed.
- `actionlint -shellcheck= -pyflakes=` (the version CI pins): clean.
- `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `check_logic_io.py --base origin/main`, `check_math.py --base origin/main`: pass.
- The comparison against GitHub's real API: with 28574825 on the site, fdb1c942 and 7376c42b publish; with 7376c42b on the site, fdb1c942 does not.
- Not verified: reading the live site (this container may not reach it) and the workflows themselves, which run only after a CI run of `main`. The first green run after the merge is the real check.

## Review notes

- No workflow gets a wider permission.
- The test that replayed the merges of 2026-12-18 and expected one publication is gone: a green run behind `main`'s head is now meant to publish. The replay of 2026-12-22 takes its place.
- A green run of a documentation-only merge behind `main`'s head also publishes when it is newer than the root's build; the root then stays and the progress page moves on.
- Writer: the wiki's `tools/Tools-ci.md` (from line 61) and `way-of-working/Work-ci-site.md` (the diagram, step 3, *When a rerun turns green*) still say that only `main`'s newest commit publishes on a first run.

### For the next worker

- `git/ref/heads/main` still decides first: if it cannot be read, a first run publishes nothing, as before.

Sessions: [manager](https://claude.ai/code/session_01PNJvEno7zrPiXQmhaisJ8F) · [tester](https://claude.ai/code/session_01PNJvEmJoctCkhNt2Y6DRzQ) · [reviewer](https://claude.ai/code/session_01PNJvEpoXcAj1RTke6QKRpu) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 72.0k tokens written (≈ 111 pages) · 12.6M read · $9.50 at 2026-12 prices, 02:15 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEno7zrPiXQmhaisJ8F","role":"manager","step_model":"opus","model":"opus","written":71983,"read":12592305,"usd":9.50419998,"at":"2026-12-22T02:15:29Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
