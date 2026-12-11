# ci(tidy): clang-tidy findings in the Security and quality tab

*Pull request [SMB-M87/Kinetra-Lab#872](https://github.com/SMB-M87/Kinetra-Lab/pull/872), merged 2026-12-11 from `ci/528-clang-tidy-sarif`.*

## Problem

clang-tidy's findings live only in a failed job's log: no history, no way to dismiss one with a reason, and nothing next to CodeQL's alerts in the **Security and quality** tab.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the converter lives | In `tidy_changed.py` (`findings`, `sarif`, `--sarif FILE`) | The issue's first step; it reads the output the tool already collects, so no second clang-tidy pass and no new tool |
| Severity | The level clang-tidy gave before `--warnings-as-errors` (a check's finding is `warning`, a compile error `error`) | `--warnings-as-errors=*` turns every line into `error`; the tab should still tell a check's finding from code that does not compile. The failed step stays the gate either way |
| Duplicates | A header's finding seen through two sources counts once | One alert per place, not one per including file |
| When to upload | Every run of the `clang-tidy` entry, pull request and push to `main`, also after a finding failed the step; skipped for a fork's pull request | The failed run is the one with findings to show. A push to `main` gives pull requests a base analysis of the category to compare with. A fork's token cannot write `security-events`, and the gate must not fail on that |
| Open question: a weekly full run on `main` | **No.** No follow-up issue | `main` is clean by the gate, so a full run would upload an empty log every week for about six minutes on four processors. The only ways a finding reaches `main` without a pull request touching its file are a `.clang-tidy` change, which is checked with `--all` before it merges ([README](https://github.com/SMB-M87/Kinetra-Lab/blob/ci/528-clang-tidy-sarif/tools/tidy/README.md#the-checks)), or a new clang-tidy, which Ubuntu 24.04 keeps at 18. And a full run in category `clang-tidy` would be replaced by the next push's changed-files upload on `main`, which closes its alerts again; it would need a category of its own to stick. Worth revisiting only if `.clang-tidy` changes without an `--all` run |
| Permissions | `security-events: write` on the `linux` job; the workflow stays `contents: read` | Only the job that uploads gets the write right |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| clang-tidy 18's lines become findings: path from the root, first check, level, notes and outside files left out | `SarifTest.test_findings_have_paths_from_the_root_and_their_first_check` | Unit |
| SARIF 2.1.0 with rules, help pages, each finding once | `SarifTest.test_sarif_lists_each_finding_once_with_its_rule`, `test_help_pages_of_checks`, `test_no_findings_is_an_empty_run` | Unit |
| A failed run writes its findings; no changed file writes an empty log | `RepositoryTest.test_sarif_holds_the_findings_of_a_failed_run`, `test_sarif_is_empty_when_no_file_changed` | Unit, stand-in clang-tidy |
| Real clang-tidy output converts | A `bugprone-use-after-move` sample through local clang-tidy 18.1.3 → one `warning` result at 3:69 | Manual |
| The upload works in CI | This pull request's `linux (clang-tidy)` run: the upload step succeeds with an empty log | CI |

## What and why

Closes #528

`tidy_changed.py --sarif FILE` also writes the findings as SARIF, and CI's `clang-tidy` entry uploads it with `github/codeql-action/upload-sarif@v4` under category `clang-tidy`, so the findings show in the **Security and quality** tab next to CodeQL's, keep a history and can be dismissed with a reason. The failed step stays the gate. Scope is the issue's first step only.

## Verification

- `python3 -B -m unittest discover -s tools/tidy/tests`: 18 tests OK; `ctest --preset dev -R '^kinetra_tidy_changed$'`: passed.
- `check_docs.py`: all links resolve; `check_copies.py --base origin/main`: nothing; `check_math.py --base origin/main`: nothing new.
- No C++ changed: no build, clang-format or clang-tidy run needed locally. The workflow parses as YAML; the upload itself is checked by this pull request's own run.

## Review notes

- Look at the upload step's `if` in `ci.yml`: `!cancelled()` so it runs after a failed tidy step, `hashFiles('tidy.sarif')` so it skips when the tool stopped with a usage error, and the fork guard.
- Review round 1: `SECURITY.md`'s *Code scanning* now names clang-tidy next to CodeQL, links the tool's [code scanning](https://github.com/SMB-M87/Kinetra-Lab/blob/ci/528-clang-tidy-sarif/tools/tidy/README.md#code-scanning) section, and says the alert mirror takes clang-tidy's alerts on `main` alike (`alert_mirror.py` does not filter by tool). Kinetra's `docs/github.md` (its *Code scanning* section, and the table row that calls clang-tidy "planned") is a Kinetra change: reported to the orchestrator as a follow-up rather than changed from here.
- The issue's line "Moved to v0.4.0" is stale: this rides in v0.3.0's GitHub track.

**For the next worker:** clang-tidy 18 with `--warnings-as-errors=*` prints every finding as `error: … [check,-warnings-as-errors]`; the original level is only recoverable from that suffix. Code scanning closes an alert that is missing from the next upload of the same category and branch, so any partial run (changed files only) and a full run must never share a category.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoavo4y1K7VtCFR4N4) · [orchestrator](https://claude.ai/code/session_01PNJvEm9djAxUXTaRV54rei)

Effort: 26.1k tokens written (≈ 40 pages) · 6.8M read · $2.55 at 2026-12 prices, 21:24 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoavo4y1K7VtCFR4N4","role":"worker","written":26090,"read":6836914,"usd":2.55487524,"at":"2026-12-11T21:24:10Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
