# ci(site): publish main's coverage report at /coverage/

*Pull request [SMB-M87/Kinetra-Lab#879](https://github.com/SMB-M87/Kinetra-Lab/pull/879), merged 2026-12-11 from `ci/530-coverage-pages`.*

## Problem

The coverage report of `main` should be browsable per file on the GitHub Pages site, at `/coverage/` (#530, first step), instead of downloaded as the `coverage-report` artifact. `tools/coverage/coverage_report.py` already writes gcovr's detailed HTML (`--html-details`, `index.html` plus a page per file) next to the table, so the code side is small. What the issue does not settle is **where `site.yml` gets the report's files**:

- Pages holds one site, and every deploy replaces all of it (#874). So the report never deploys alone: it joins `site.yml`'s assembly, next to the game at the root and the progress page at `/progress/`, and every deploy must carry it again, or `/coverage/` goes offline at the next merge.
- The report is made by CI's `linux (coverage)` entry, on a push to `main` only, about 20 minutes after the merge (build and 850 tests). `site.yml` starts on the same push and is done in a few minutes, long before that report exists.
- Main's `coverage-report` artifacts exist today: about 1.5 MB each, kept 14 days, one per merge.

```mermaid
flowchart LR
    Push["push to main"] --> CI["ci.yml: linux (coverage),<br/>~20 min"] --> Art["artifact coverage-report<br/>(retention 90 days)"]
    Push --> Site["site.yml"]
    CI -->|"workflow_run: completed"| Site
    Art -->|"newest of main,<br/>gh api + gh run download"| Site
    Site --> Dir["site/coverage/"]
    Site --> Rest["site/ (game), site/progress/"]
    Dir --> Deploy["deploy-pages"]
    Rest --> Deploy
```

*Takeaway (option A, advised):* `site.yml` takes the newest `coverage-report` artifact of a CI run on `main`, and also runs when that CI run completes, so a merge shows on the progress page at once and its coverage about 20 minutes later.

## Decisions

Decided by the orchestrator on 2026-12-11, all five as advised, with three points (a–c):

| Decision | Choice | Why |
| --- | --- | --- |
| Where the report's files come from | `site.yml` takes the `coverage-report` artifact of the newest CI run of a push to `main` in this repository that has an unexpired one (`actions/workflows/ci.yml/runs?branch=main&event=push`, then each run's artifacts), and also starts on `workflow_run` (*CI*, completed, `main`) | No build twice; the progress page stays minutes after a merge, the merge's own report follows when CI completes. Rejected: building coverage in `site.yml` (20 minutes per deploy, the page waits), a data branch (a commit per merge, `contents: write` in CI) |
| Only main's own report (point a) | The `switch` job's `if` lets a `workflow_run` through only for `event == 'push'`, `head_branch == 'main'` and `head_repository.full_name == github.repository`; the artifact is looked up only among CI runs of a push to `main` in this repository | A pull request's or a fork's run (a fork's branch can be called `main`) never starts a deploy and its artifact never reaches the site |
| The artifact is data (point a) | It is downloaded, checked for `index.html` and copied into `site/coverage/`; nothing in it runs in the workflow | gcovr's own `index.js` and `index.css` are part of the report and run only in the reader's browser |
| One unit, one guard (point b) | The coverage step is part of the `site` job, so both triggers share its `pages` concurrency group and #874's guard: no deploy without a release that has `Kinetra-Lab-web.zip` | Two deploys per merge (push, then CI done) never overtake each other, and neither can drop the game |
| Retention | Main's `coverage-report` is kept 90 days, a branch's (by hand) 14 | A quiet month must not let the last report expire, or the next deploy drops `/coverage/`; 1.5 MB each |
| Without any report | The site deploys without `/coverage/`, with the notice *No coverage report*; a failed download warns and does the same | The game and the progress page matter more; the next CI run on `main` brings it back |
| The link | *Test coverage* (`../coverage/`) in the progress page's top bar after *Downloads*, only with `build_page.py --coverage`, which `site.yml` passes when it unpacked a report; CI's coverage summary on `main` names the page | One more link in the existing nav; never a dead link |
| Which commit the report shows | `coverage_report.py --title`; CI passes `Kinetra-Lab logic coverage, <branch> at <sha7>` | A reader sees whether the report is one merge behind |
| `Part of #530` (point c) | The issue calls this its first step | The orchestrator closes the issue |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| `site.yml` picks only CI runs of a push to `main` in this repository, newest first, and the first with an unexpired report | The step's two `gh api` queries run against the real runs: 30 runs, the newest (48888141779) has the report, two cancelled ones have none | Targeted |
| The report's title names the commit | `test_the_title_names_what_ci_measured`, and a real gcovr 8.9 report of a local coverage build with `--title` | Targeted |
| The report lands at `site/coverage/`, the progress page links it, the link opens it | The step's copy and `build_page.py --coverage` run into a local site, served and followed in Chromium: the title shows, a file page opens, no console error | Targeted |
| No report: no link | `test_build_writes_an_escaped_page_with_its_clips` checks that the page has no coverage link without `--coverage`; `test_links_the_coverage_report_when_the_site_has_it` checks it with | Targeted |
| The workflows | YAML parses; `workflow_run` and the deploy run only from `main`'s copy, so their first real run is after the merge | Docs |

## What and why

Part of #530: its first step, main's gcovr HTML report on the Pages site at `/coverage/`, assembled by `site.yml` with the game and the progress page. The issue names no later step, but calls this one the first, so this pull request does not close it. `site.yml` puts the `coverage-report` artifact of CI's newest run on `main` into the site at `/coverage/`, and runs again when CI's run of a merge completes, so the merge's own report follows about 20 minutes after it. The progress page links it, and the report's title names the commit. Nothing is published until the user's one-time steps of #874.

## Verification

- `ctest --preset dev -R '(^kinetra_progress_page$)|(^kinetra_coverage_report$)'`: 2 of 2 passed (17 and 7 Python tests).
- `check_docs.py`: all links resolve; `check_copies.py --base origin/main` and `check_math.py --base origin/main`: nothing new.
- The step's queries against the real CI runs, and a local site assembled from a real gcovr 8.9 report (coverage preset, one test case) followed in Chromium from *Test coverage*: title `Kinetra-Lab logic coverage, main at 1234567`, no console error. The figures were 0 % because the test case was stopped before writing counters; only the structure was checked.
- No C++ changed, so no clang-format or clang-tidy. `verify_impact.py` says Full (workflow rows): CI's checks complete it.
- Not run: downloading a real `coverage-report` artifact (its storage host is refused from this container), `actionlint` (not installed here), and the workflows themselves (they run only from `main`).

## Review notes

- Look first at `site.yml`: the `switch` job's new `if` (the only gate for `workflow_run`) and the *Unpack main's coverage report* step; then the 90-day retention expression in `ci.yml`, and `actions: read` added to `release.yml`'s `site` job (a called workflow cannot hold more than its caller grants).
- Review round 1 (fixed in e5b8ceb7): a failing `gh api` lookup in the coverage step failed the whole `site` job; every lookup and the download now warn and publish without `/coverage/`. Nits: no untrue notice after a failed download, a README comma, a docstring wrap.
- For the next worker: the artifact's storage host is refused from a cloud session, so a test of a step that downloads an artifact needs a locally made report; a coverage build of one test case is enough for gcovr's HTML (stop it after a case, not the whole crowd suite, which ran over five minutes under coverage).
- The plan commit's `Claude-Session` trailer has a mistyped session id; history is not rewritten for it (the worker's link is below).

Sessions: [worker](https://claude.ai/code/session_01PNJvEpDwmVmcFmqYC4gVGV) · [orchestrator](https://claude.ai/code/session_01PNJvEnwGdFbgM7yYvZGGaV)

Effort: 43.2k tokens written (≈ 67 pages) · 12.8M read · $4.33 at 2026-12 prices, 23:25 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpDwmVmcFmqYC4gVGV","role":"worker","written":43233,"read":12839911,"usd":4.32550686,"at":"2026-12-11T23:25:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
