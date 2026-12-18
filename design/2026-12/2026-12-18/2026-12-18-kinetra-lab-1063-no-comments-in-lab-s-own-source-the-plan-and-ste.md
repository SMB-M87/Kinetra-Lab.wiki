# No comments in Lab's own source: the plan, and step 1, the gate

*Pull request [SMB-M87/Kinetra-Lab#1063](https://github.com/SMB-M87/Kinetra-Lab/pull/1063), merged 2026-12-18 from `chore/1002-no-comments`.*

## What and why

Refs #1002. Plan for #1002, Lab's part of SMB-M87/Kinetra#438: Lab's own source holds no comments, and CI's gate keeps it so. Kinetra did its part in SMB-M87/Kinetra#490 (the check), #492/#493 (the rules) and #494 (the strip, merged at `d52fb0a`). Lab follows the same split: what conflicts with nothing goes now, the mechanical strip waits for a quiet window.

**What is there today** (measured 2026-12-18 on `e4d6637`, with Kinetra `main`'s `check_comments.py --root .`): **21,700 comments**, 12,676 of them `///`. By file type: `.h` 10,379, `.cpp` 9,138, `.py` 711, workflow `.yml` 537, `CMakeLists.txt` 361, `.sh` 295, `.cmake` 196, `.mjs` 66. By area: `labs/evo` 4,814, `labs/i4sim` 4,427, `labs/dotio` 3,370, `labs/demo` 3,241, `tools/capture` 1,857, `labs/shared` 1,040, `tools/bench` 940, `.github/workflows` 537, `launcher` 847, the rest of `tools` about 500. Lab tracks no third-party or generated source that the check would wrongly flag.

## Plan

### Step 1: the gate (this pull request, `chore/1002-no-comments`) — no window needed

- **Kinetra's check through the submodule, no copy:** CI's `changes` job runs `python3 external/Kinetra/tools/check_comments.py --root . --base HEAD^1`, like `check_math.py` beside it; only lines a pull request adds count until step 2 flips it to the whole tree. Kinetra's exceptions (directives, shebang, licence, `__doc__` help, config files) hold for Lab unchanged; a copy would drift and `check_copies.py` exists to prevent exactly that.
- Builds on the pointer move past `d52fb0a`: #1062 (the `lab-pointer` workflow's bump) went red because `make_cards.py` writes no comments any more; #1064 (merged, #1062 closed) recorded `d52fb0a` with the four regenerated `cards.h` and `FixNamespaceComments: false`. Both are out of this diff now.
- Evo's rule in the agent guide changes with it: "`///` contracts on Evo's public headers" becomes "the contracts of Evo's public headers in its README", as Kinetra's rule and `labs/evo/README.md`'s *Invariants and contracts* have it.
- The rules: `AGENTS.md`'s *Docs* rule and Lab's agent guide name the check; `verify_impact.py` lists and runs the check beside the docs and copies checks. No new impact row: `.github/**` already covers `ci.yml`, and the tester's `tools/ci/tests/test_comment_gate.py` runs under the `ci-watch` row.
- Verify: Docs/Targeted level from `verify_impact.py` (CI and docs only); the check run on a probe branch that adds a comment, failing as it should.

### Step 2: the mechanical strip (own pull request, `chore/1002-strip-comments`, Full) — prepared, run only at the orchestrator's go

The step is prepared, never run, before the go: the orchestrator gives it once #1055 and #1061 have merged.


- Kinetra's `tools/strip_comments.py --root .` (through the submodule), then clang-format on the C++ files; `--verify origin/main` proves equal code token streams in every file. The check flips to the whole tree; the strip's sha goes into `.git-blame-ignore-revs`.
- Before the strip, in the same pull request: the workflows' CI reasons (why `always()`, why a cache is saved on `main` only, …) move to the wiki's CI page.
- Raw material `--raw` and `--names` to the wiki branch, as Kinetra's #495 did.
- Dry-run route as in Kinetra: script, tester and review on a dry run before the window; at the window a fresh `origin/main`, rerun, `--verify`, push, CI's full gate (Ubuntu, both Windows entries, web, recordings and fingerprints). Window about 1 h with the dry run.
- **The window:** no open Lab code pull request. Open today: #1061 (`feat/1050-evo-seed-bound-name`), #1055 (`feat/1053-evo-touch`) and the pointer #1062. The orchestrator holds new code pull requests from the dry run's go until the strip merges; open branches merge `main` in afterwards.

## Decisions

Answered by the orchestrator on 2026-12-18:

| Decision | Choice |
| --- | --- |
| 1. The strip | A second pull request under #1002; this one says `Refs #1002`, the strip closes it |
| 2. Raw material | Kinetra's `wiki` branch, `raw/comments/lab/<source path>.md`, unpublished |
| 3. `FixNamespaceComments: false` | In this pull request (and in #1064, the pointer fix: #1062 went red on stale `cards.h`) |
| 4. The window | Prepare the strip with a dry run; run it only at the orchestrator's go, after #1055 and #1061 merge |
| 5. The gate's base | `--base HEAD^1`, the first parent of CI's merge-commit checkout, as Kinetra found: the event's base sha can be older than the `main` GitHub merged with |

## Verification

Risk level: Full (`verify_impact.py`: `.github/workflows/ci.yml`).

- `check_comments.py --root . --base origin/main` on this branch: exit 0. With a probe `// probe` appended to `labs/demo/src/application.cpp`: `labs/demo/src/application.cpp:196: // probe`, exit 1.
- `clang-format --dry-run --Werror` over every tracked `*.h` and `*.cpp` with the new `.clang-format`: 0 errors.
- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve; the kernel stays inside its budget.
- CI green on `f52b032` (changes, checks, linux build and clang-tidy, both Windows entries, web, record, CodeQL).

## Review notes

Tester (`7691ca1`, 9 tests on the gate's own command in a repository shaped like GitHub's merge commit): finding 1 fixed in `76183e4`. Finding 2: a push to `main` checks only its tip commit, which matters only for a direct push of several commits, and step 2's whole-tree check closes it. Finding 3: the suite list in `tools/ci/CMakeLists.txt`'s header comment is left as is, because editing a comment line adds a comment that the new gate rejects; step 2 removes it.


For the next worker: Kinetra's check takes `--root`, so it runs on Lab from the submodule; it lists tracked files, and the submodule's gitlink is no file, so Kinetra's own comments never count in Lab. The first commit's `Claude-Session` trailer names the wrong session; this session is `session_01PNJvEp1pVqG1kqcYkTyYUX`.

Review: approved on `f52b032` (5 of 5 goals, 10 of 10 checklist). Its nit on the wording of `AGENTS.md`'s *Verify* line changes a rule line, so it rides along in the strip pull request instead of a new round here.

Sessions: [worker](https://claude.ai/code/session_01PNJvEp1pVqG1kqcYkTyYUX) · [tester](https://claude.ai/code/session_01PNJvEmAQ7RmakWHMsP5KP1) · [reviewer](https://claude.ai/code/session_01PNJvEkNMQmbPZLiiykFaPa) · [manager](https://claude.ai/code/session_01PNJvEmn2Um17rgEjjg1Dc3)

Effort: 56.6k tokens written (≈ 87 pages) · 22.9M read · $7.34 at 2026-12 prices, 23:39 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEp1pVqG1kqcYkTyYUX","role":"worker","written":56572,"read":22854558,"usd":7.3372384,"model":"opus","at":"2026-12-18T23:39:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
