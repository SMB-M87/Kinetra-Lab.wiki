# ci: fail a pull request on new mathematics in the applications

*Pull request [SMB-M87/Kinetra-Lab#272](https://github.com/SMB-M87/Kinetra-Lab/pull/272), merged 2026-12-01 from `ci/math-check`.*

## Problem

The refactor program decided that every mathematical function exists once, in Kinetra, and that a CI script keeps new copies out of Lab ([design, the program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-program)). The math sweep moved the known copies; nothing stops a pull request from writing the next one. At `fd36076`, `labs/*/src` and `labs/*/include` still hold 70 lines of mathematics in 33 file-and-rule pairs, such as `labs/dotio/src/ai/state.cpp:113` (`sqrt(pow(...) + pow(...))`), `labs/dotio/src/navigation/grid.cpp:192` (an interpolation written out) and `labs/demo/src/world/scenarios.cpp:123` (`random() % count`).

Goals:

- A pull request that adds mathematics to `labs/*/src` or `labs/*/include` fails CI, with the line and the Kinetra function to call.
- The cases of today pass, on an allowlist that can only shrink.
- A case that has to stay in Lab is recorded with its reason.
- The rule stands in Lab's agent guide.

Non-goals: moving or rewriting any of the 70 lines (the lanes do); Dotio's step onto the base; the rule in the review checklist, which lives in Kinetra.

## Decisions

The program settled the check, its scope and the allowlist. These are the agent's choices within it; none is load-bearing, since each changes only the tool.

| Decision | Choice | Why |
| --- | --- | --- |
| What a suspect pattern is | Eight rules, each a regular expression over one line without comments and literals: `trig`, `root`, `wrap` (`remainder`, `fmod`), `pi`, `product` (dot, cross and squared length written out), `interpolation`, `random` (distributions, `std::shuffle`, `rand`, a draw reduced by hand) and `raster` (`floor`, `ceil`, the rounding functions) | The design names free geometry, interpolation, random and raster functions. A call qualified with `kinetra::` and a member call do not count. Chosen over parsing function definitions, which needs a C++ parser |
| What the allowlist records | A count per file and rule, not line numbers | Editing around a case changes nothing, and a line that moves inside a file stays allowed. The cost: on a higher count the script prints every matching line of that file and rule |
| Two kinds of line | `current <path> <rule> <count>` for the cases of 2026-12-01, `exception <path> <rule> <count> <reason>` for a case that stays; the reason is required | The design: an allowlist of the current cases that empties, and an exception needs a line with its reason |
| How the list only shrinks | A count must equal the file's: fewer matches fail as a stale line. With `--base`, the total of the `current` lines per rule may not be larger than at the merge base | A total per rule lets a class split move a case to another file with its line, which the lanes do, while a new case cannot become `current`. Chosen over comparing line by line, which would fail every split |
| Where it runs | A step in CI's `changes` job, on every pull request and push | That job has the history for the merge base and needs no build or submodule, and its failure already fails the required `checks`. No required check or branch protection changes. Chosen over the `linux` job, which is shallow and skipped for a docs-only change |
| Whose script decides | The pull request's own script and allowlist | A change to either shows in the diff and is reviewed. Unlike `needs_build.sh`, a weakened copy skips nothing else |
| What starts on the list | Every line found, as `current`, also rounding for a label and step counts from a horizon | Whether each of those becomes an `exception` or a Kinetra function is the choice of the lane that reaches it |
| Scope | `labs/*/src` and `labs/*/include`, `labs/shared` included; tests are not read | As the design says; the math sweep recorded that a test computing its expected value by hand is an independent check |

How it works: `check_math.py` blanks comments, string, raw string and character literals, counts per file the lines each rule matches, and compares the counts with `tools/math_check/allowlist.txt`. A higher count is new mathematics, a lower one a stale line, and `--base REF` adds the comparison of the `current` totals. Exit 0, 1 with a message per problem, 2 on a usage or Git error.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each rule finds its pattern, and Kinetra calls and plain arithmetic pass | `RuleTests` in `tools/math_check/tests/test_check_math.py` | Targeted |
| Comments and literals are not code | `test_comments_and_literals_are_not_code` | Targeted |
| New mathematics fails with its line; a stale count fails; an exception needs a reason | `CheckTests`, `AllowlistTests`, in a temporary tree | Targeted |
| A case can move between files but not appear | `test_base_lets_a_case_move_but_not_appear`, in a temporary Git repository | Targeted |
| The tree of today passes | `test_this_tree_matches_its_allowlist`, and CI's step | Targeted, Full |
| The table of verification by impact covers the new case | `kinetra_verify_impact` | Targeted |

## What and why

Base step 4 of the refactor program; part of #236.

- `tools/math_check/`: `check_math.py`, `allowlist.txt` with the 70 lines of today as `current`, a README, the tests and the CTest case `kinetra_math_check`.
- `.github/workflows/ci.yml`: the step *No new mathematics in the applications* in the `changes` job.
- `.agents/README.md`: the rule *No mathematics in Lab* under Scope, the local command under Verification in Lab, and a row in the functionality index.
- `tools/verify/impact.md`: the row `math`; `README.md` and `docs/README.md` link the tool.

No file under `labs/` changes.

## Verification

- `python3 -B -m unittest discover -s tools/math_check/tests`: 18 tests pass.
- `cmake --preset dev`, `cmake --build --preset dev --target kinetra_capture_tests kinetra_capture`, `ctest --preset dev -R '(^kinetra_capture:)|(^kinetra_math_check$)|(^kinetra_verify_impact$)'`: 38 of 38 pass (`README.md` changed, which the capture tests read).
- `python3 tools/math_check/check_math.py`: 148 files, 70 allowlisted lines, nothing new.
- `python3 external/Kinetra/tools/check_docs.py` and `check_copies.py`: clean. `git diff --check`: clean.
- Failure evidence: a `std::atan2` line appended to `labs/dotio/src/ai/wander.cpp` exits 1 with that line and the hint; the same line with a new `current` line exits 1 against `--base` ("count 4, and 3 at HEAD"); with the comment stripper bypassed, 2 of the 18 tests fail.
- Pending: the pull request's CI. The new workflow step ran only as its commands locally; this pull request is its first run, where the base has no allowlist and the totals are not compared.

## Review notes

- The patterns are suspects over one line: an expression split over two lines can pass, and a line that only rounds a number for a label counts as `raster`. The tool's README says so; the review judges the first and an `exception` records the second.
- The check reads `labs/` only. `tools/capture/src` and `launcher/` hold application code and are not read (README, Open points).
- The design also names the rule for the review checklist, which is Kinetra's `.agents/skills/pr-review/checklist.md`: a follow-up Kinetra pull request, not part of this one.
- From the merge on, a pull request that moves or removes a counted line changes its line in `allowlist.txt` in the same pull request; this holds for Kinetra-Lab#239 and Dotio's step.
- Found and not changed: in a fresh build tree, `kinetra_capture:the i4sim preview floor…` fails until `kinetra_capture` is built, which copies the blueprints; the `capture` row for `README.md` in `impact.md` names only `kinetra_capture_tests`.
- Merge order: none; Lab only, the Kinetra pointer does not move.
- Built in one session and opened and merged from the coordinating session of the parallel run, where the user allowed the sessions to push and merge.

---
_Generated by [Claude Code](https://claude.ai/code)_
