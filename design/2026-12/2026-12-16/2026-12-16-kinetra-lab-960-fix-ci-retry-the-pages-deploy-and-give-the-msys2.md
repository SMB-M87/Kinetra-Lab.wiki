# fix(ci): retry the Pages deploy and give the MSYS2 retry its own folder

*Pull request [SMB-M87/Kinetra-Lab#960](https://github.com/SMB-M87/Kinetra-Lab/pull/960), merged 2026-12-16 from `ci/957-site-pages-artifact`.*

## Problem

The *Site* workflow failed on `main` at *Publish the site* (`actions/deploy-pages`): `No artifacts named "github-pages" were found for this workflow run`, one step after `upload-pages-artifact` finalized it.

**Cause.** `deploy-pages` lists the run's artifacts once (`ArtifactService/ListArtifacts`), with no retry, about 0.4 s after the upload finalized, and that list can lag behind the upload:

| Run | Actions | Finalized → listed | Found |
| --- | --- | --- | --- |
| 49818634080 (before #931) | upload-pages-artifact v4, deploy-pages v4 | 0.46 s | 0 → failed |
| 49829899879 | v5, v5 | 0.47 s | 1 → passed |
| 49832645090 | v5, v5 | 0.40 s | 0 → failed |
| 49838654297 (After CI) | v5, v5 | 0.35 s | 0 → failed |
| 49834279477 attempt 2 (re-run) | v5, v5 | 0.52 s | **2** → failed, "Multiple artifacts" |

So #931 (the Dependabot bump) is not the cause: the same failure came at v4, before it merged (49818634080 at 14:22, 49820061373 at 14:28; #931 merged at 14:29). The action shas were the same in the runs that passed and those that failed. And a re-run can never help: the list holds every attempt's artifact, so attempt 2 found the first attempt's `github-pages` too.

**Second failure, same day.** CI's `windows (CLANG64)` on d627d1e: `mirror.msys2.org` stalled, and the retry step stopped at once with `Trying to install MSYS2 to D:\a\_temp\msys64 but that already exists` — setup-msys2 refuses a folder the first try left behind, so the retry as written could never work.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Lagging artifact list | `continue-on-error` on the first `deploy-pages`, wait 30 s, a second `deploy-pages` | Retries the very lookup that fails; it fails before a deployment is made, so the second try starts clean. Polling the REST artifacts API first would test a different endpoint than the one `deploy-pages` reads. Splitting into a build and a deploy job would break the one-unit concurrency group `pages` (game pick and deploy). |
| Re-runs | Artifact named `github-pages-<run_attempt>`, passed to both actions | `deploy-pages` refuses two artifacts of one name; per attempt, a re-run finds exactly its own. |
| Pin back #931 | No | v4 failed the same way. |
| MSYS2 retry | `location: ${{ runner.temp }}/msys2-again` on the second setup-msys2 | Installs next to the half-done first try instead of deleting it (a stalled install can leave processes holding files); setup-msys2 rewrites the `msys2` shell wrapper to the new install. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Workflows parse | YAML load of both files | Docs |
| Docs and links | `check_docs.py`, `check_copies.py --base origin/main` | Docs |
| Site green on `main` three times in a row | The *Site* runs after this merges (push and After CI) | Runs |
| Retry path | A run whose first publish fails shows the warning *Site published on the second try* and ends green | Runs |
| MSYS2 retry | Only reachable on a stalled mirror; CI's Windows jobs must stay green on this pull request | Runs |

## What and why

Closes #957

The Site workflow now survives the lag in the artifact list that `deploy-pages` reads, and a re-run no longer fails on an earlier attempt's artifact. CI's MSYS2 retry after a stalled mirror installs to a folder of its own, so it can actually work.

## Verification

- `python3 -c "import yaml; …"` on `site.yml` and `ci.yml`: both parse.
- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve in 66 files.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: 0 places.
- actionlint was not available in the session; CI and the review cover the workflow syntax.
- The site's own runs on `main` after the merge are the real check (Done when: three green in a row).

## Review notes

- `steps.deploy.outcome` is `failure` while its `conclusion` is `success` under `continue-on-error`; the follow-up steps test `outcome` on purpose.
- The environment URL takes the page URL from whichever deploy step ran.
- `site.yml` is also called by `release.yml` and `after-ci.yml`: no new permissions, so the callers are unchanged.

### For the next worker

- `deploy-pages` logs `Found N artifact(s)` right before its error: 0 means the list lagged, 2 or more means a re-run or a second upload. Compare the timestamps of *successfully finalized* and *Fetching artifact metadata* in the job log.
- Do not re-run a failed Site run by hand before this merges: attempt 2 always fails on the first attempt's artifact.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmxNL7BP55AtvGGBC3) · [orchestrator](https://claude.ai/code/session_01PNJvEnuhd12JKSn8qRFytb)

Effort: 2.0k tokens written (≈ 3 pages) · 0.8M read · $0.33 at 2026-12 prices, 18:19 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpiDNuDngZqeJcqiHo","role":"worker","written":2005,"read":777568,"usd":0.33,"at":"2026-12-16T18:19:21Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
