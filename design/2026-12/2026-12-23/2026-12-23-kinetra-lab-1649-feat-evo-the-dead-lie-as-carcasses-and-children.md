# feat(evo): the dead lie as carcasses and children grow, off by default (#637, step 1 on main)

*Pull request [SMB-M87/Kinetra-Lab#1649](https://github.com/SMB-M87/Kinetra-Lab/pull/1649), merged 2026-12-23 from `landing/632-evo-layers`.*

## Problem

A creature that dies in Evo is gone within the tick, and a child is born at full size. #1606, step 1 of the plan in #1577, gave the worlds the rules for a body that lies for a minute and for a child that grows. It merged into the train `integration/632-evo-layers`; this pull request brings it to `main`. **Both rules are off by default, and nothing in Evo's window changes.** Step 2, seeing births and deaths, waits for the user's choice of a sketch.

## Decisions

The plan's decisions are in #1577, the step's own and its measurements in #1606. The ones a reader of this merge needs:

| Decision | Choice | Why |
| --- | --- | --- |
| Default | `--carcasses` and `--growth` are off in every world | The plan keeps the headless step off, so the user sees no invisible rule |
| What off means | No draw, no stored line and no recorded value of an ordinary world changes | A world without the options is the world of before |
| What to switch on later | Carcasses alone first; both together only with the ground on; never growth alone | 64 seeds from four starts (#1606): growth alone costs families, by 7 percentage points without the ground and 12 with it |
| Landing before step 2 | Yes | Nothing shows unless you ask for it |

**For the user, in the version's text:** the three questions in #1606 under *Questions for the version's text*.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Carcasses and growth work on `main` as they did in the step | Every test of #1606, on the merged content | dev, graphics |
| `main` keeps what it had | Every test of `main`, on the merged content | CI in full |
| Off changes nothing | The recorded worlds, and `main` against this branch, byte for byte | dev, by hand |
| The same on every compiler | `kinetra_evo_world_check`, on Linux and Windows | CI in full |

## What and why

Part of #637

- `--carcasses on|off`: the dead lie for 60 seconds, are eaten from and return to the ground; `carcasses.jsonl` in the observatory.
- `--growth on|off`: a child starts at half size and grows in the first fifth of its life.
- Twenty sweep files in `tools/evo_observe/examples/carcasses/`.

**What no step reviewed:** three merges of `main` into this branch.

- d122cde82 (`main` 00600091) had one conflict, in `labs/evo/CMakeLists.txt`, settled by hand: the train's three new test files stay in the list of sources and the list of long tests, and `school_run_tests.cpp`, which `main` removed, is gone from both. `main`'s `target_sources` line and its Kinetra pointer (58122c9a) stand.
- 74e650d00 (`main` 345d05b3) had none; it brought only CI's workflow and its test.
- 5f0de43ed (`main` 0f8d05cb9) had none. It brought #1635, the budget of 1 s for quick tests.

Up to 74e650d00 the branch changes the same 46 files against `main`, with the same number of lines, as the train did. After it came only the tester's tests (e4704d333, 140 lines) and one line in `tools/quick/over_budget.txt` (e94c1df1e): *a growing body along a wall never passes it* took 0.49 s on CI, over the limit of 0.4 s. It still runs in Lab's CI.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`)

| Check | Result |
| --- | --- |
| CI on this head, in full (Linux, Windows, web) | See the checks below. CI built no C++ on #1606; green on 74e650d00, and on e4704d333 with the tester's tests |
| `ctest --preset dev` with Evo's rows of the impact table, on d122cde82 | 1089 of 1089 pass |
| The same selection with the tester's seven new tests, on e4704d333 | 1096 of 1096 pass |
| Evo's dev selection after the last merge of `main`, on e94c1df1e | 1096 of 1096 pass |
| `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo'`, on d122cde82 | 94 of 94 pass |
| `main` (00600091) against d122cde82, without the new options | 14 of 14 runs give the same files and output, byte for byte: the release's open world (600 s, and 120 s with ground and seasons), a meadow and a new open world (600 s, seeds 7 and 42), and the large world with the settings of the launcher's cards from its four starts (300 s, seeds 7 and 42) |
| The same comparison with both options on | The stored world differs, so the comparison can see a difference |
| `python3 -B -m unittest discover -s tools/evo_observe/tests`; the same for `tools/ci/tests` on 74e650d00 | 101 and 212 pass |
| clang-format, clang-tidy, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, on d122cde82 | Clean |

Not run: the `asan` preset, and a comparison of pictures in the window; that the window is unchanged rests on the graphics tests and on reading the code (no code of the window or the launcher switches either option on, and the new system of the tick has no row in the menu).

## Review notes

- With `--growth on` in a window a child is still drawn and picked at full size; the drawing is step 2.
- The writer runs after this merge and also writes what #1606 needs ([list](https://github.com/SMB-M87/Kinetra-Lab/pull/1606#issuecomment-7996344585)).

### For the next worker

- For step 2 (#1577), found by the reviewer: with `--growth on`, a child that stands still beside the closed rift gate counts as one hit on it when its body grows into it (`labs/evo/src/world.cpp`, `touch_region_gate` and its counterpart for the rift). Count a hit only when the creature's own step goes into the gate. The tables of #1606 do not change: in 96 runs all 1133 hits came with a step.
- The writer also updates `evo/command-line/Evo-reference-control.md`: a tick now has fifteen systems, four of them without a row in the menu.
- Take a merge of `labs/evo/CMakeLists.txt` line by line: it has a list of test sources and a list of long tests, and a removed test must leave both.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoRevv5Thp861sJNx6) · [tester](https://claude.ai/code/session_01PNJvEoZPGdvGRsDbPqdRQE) · [reviewer](https://claude.ai/code/session_01PNJvEn8VXyC1RAx6WNhdJw) · [orchestrator](https://claude.ai/code/session_01PNJvEmMAko9mvfZzh5Tqse)

Effort: 36.7k tokens written (≈ 56 pages) · 14.2M read · $6.44 at 2026-12 prices, 17:41 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoRevv5Thp861sJNx6","role":"worker","written":36674,"read":14155469,"usd":6.44,"model":"opus","at":"2026-12-23T17:41:00Z"} -->

https://claude.ai/code/session_01PNJvEoRevv5Thp861sJNx6

---
_Generated by [Claude Code](https://claude.ai/code)_
