# fix(ci): repair the red main: the tests' allocation counter, and time for coverage and the sanitizers

*Pull request [SMB-M87/Kinetra-Lab#1767](https://github.com/SMB-M87/Kinetra-Lab/pull/1767), merged 2026-12-26 from `fix/1766-red-main-demo-new`.*

## What and why

Closes #1766

`main` is red at 8aae19bf on `linux (sanitizers-1)` and `linux (coverage)`. `linux (sanitizers-2)` was cancelled at its own limit of 45 minutes, and its log holds the same AddressSanitizer error. There are three causes:

- **An incomplete replacement in a test.** `labs/demo/tests/world_classes_tests.cpp` counts allocations by replacing `operator new` and `operator delete`, but not the nothrow `new`. The doors of #911 are the first code in that suite to use `std::stable_partition`, whose buffer comes from the nothrow `new` and went back through the replaced `delete`: `alloc-dealloc-mismatch (operator new vs free)` in two door tests. The product code is right. The replacement now covers the plain, nothrow, array and sized forms, and a test takes memory from each form and expects each to be counted.
- **The coverage step ran out of its 30 minutes.** No test failed. The step had been close to its limit of 1,800 seconds for days: it took 1,287, 1,681 and 1,793 seconds on the last three green runs of `main` (dc5df334, b74944f6, 898b8c2c). This run met a slow machine: 1.8 times slower than the green run before it, also in Dotio and i4sim, which #1756 does not touch. Most of the time went into the engine, which this preset built without optimization and with counters, although the report leaves the engine out. The engine is now built with `-O2` and without counters; Lab's own code is built and counted as before.
- **The sanitizers' second half ran out of its 45 minutes** with two tests to go; its green run before took 43. The same tests are now divided over three entries instead of two.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Time for coverage | Optimize the engine and leave its counters out | No test leaves the step and the limit stays. The label `gate` on slow tests, the documented remedy, would take tests out of the step |
| How the preset asks for it | The option `KINETRA_LAB_COVERAGE` instead of `CMAKE_CXX_FLAGS` | Global flags reach the engine too; the option adds `--coverage` after the engine's folder |
| Time for the sanitizers | A third entry | No test, check or limit changes; it costs one more Linux machine on each push to `main`, none on a pull request |
| Aligned `new` and `delete` | Not replaced | Both stay the library's own, so they match each other |

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`)

A pull request's CI runs neither preset, so these local runs on 010e2351 (4 cores) are the evidence (the tester's commits after it add tests only, and it ran the asan row again: 231 of 231):

| Command | Before (8aae19bf) | After |
| --- | --- | --- |
| `ctest --preset asan -R '^kinetra_demo:' -LE 'soak\|release-shot' -j 4` | 2 of 228 fail, the two of CI | 229 of 229 pass |
| `cmake --build --preset coverage`, then `ctest --preset coverage -j 4` (complete) | 2539 of 2539 pass; tests 954 s | 2540 of 2540 pass; tests 558 s (42 % less), build 362 s with an empty compiler cache |

- One serial run of the same two tests on dc5df334 and 8aae19bf shows that their slowdown in CI was the machine: Dotio's "today's weights written out" 119.4 and 117.7 s, i4sim's 8640x4800 factory 113.6 and 113.9 s. The new demo door tests cost 67 s, about 17 s of the step.
- `compile_commands.json`: all 58 engine entries have `-O2` and no `--coverage`; all 383 of Lab have `--coverage` and no `-O`.
- **Why the report loses nothing.** `coverage_report.py` counts only files under `labs/` and `tools/bench/`, so the engine's counters were made and thrown away. Lab's own code keeps its counters and stays unoptimized, so each line and branch is counted as before. The reports of the two complete runs measure the same 28,450 lines, 4,005 functions and 33,841 branches. They cover 26,359 and 26,357 lines, 3,865 and 3,865 functions, 28,380 and 28,378 branches.
- The two lines and two branches are noise of the counters, which threads share without a lock (known, in *Tools-coverage*): the Demo, Dotio and i4sim tests run again on both builds without that race give the same counts in all 221 files.
- What to expect in CI, as an estimate: the red run would have needed about 38 minutes; the same slow machine would now need about 24 of the 30, and the slowest green one about 19. Both assume a warm compiler cache. The first run on `main` has none for coverage (every object's flags change) and none for `sanitizers-3` (a new key), so on a very slow machine coverage could still pass its limit that once: about 31 minutes by the reviewer's estimate.
- `python3 -B -m unittest discover -s tools/ci/tests` (each test runs in exactly one sanitizer entry) and `-s tools/coverage/tests`: pass.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_test_input.py`, `check_math.py --base origin/main`, clang-format: pass. `tidy_changed.py --base origin/main`: clean.
- Not run: the complete asan preset (the tester ran the two tests that `sanitizers-2` never finished: pass), and CI's own timing of the three sanitizer entries and of coverage; the first run on `main` shows both.

## Review notes

### For the next worker

- `external/Kinetra/tests/solid_scene_tests.cpp` replaces the same three functions and has the same gap: it fails as soon as code it calls uses a stable algorithm. That is Kinetra's to repair.
- `cmake --fresh --preset coverage` is needed once in an existing `build-coverage`: its cache still holds the old `CMAKE_CXX_FLAGS`.
- For the writer: the wiki's *Work-ci-jobs* names two sanitizer entries, and *Tools-coverage* says how the preset is built.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnxZH4WNMzUQZ5oyF3) · [tester](https://claude.ai/code/session_01PNJvEksqhss99eHYhGQpXp) · [reviewer](https://claude.ai/code/session_01PNJvEoGT3M8CdNMVXsBYB3) · [orchestrator](https://claude.ai/code/session_01PNJvEmrKgzebcqbdzcmJXV)

Effort: 71.0k tokens written (≈ 109 pages) · 16.8M read · $9.94 at 2026-12 prices, 08:30 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnxZH4WNMzUQZ5oyF3","role":"worker","written":71001,"read":16772791,"usd":9.94,"model":"opus","at":"2026-12-26T08:30:22Z"} -->

https://claude.ai/code/session_01PNJvEnxZH4WNMzUQZ5oyF3

---
_Generated by [Claude Code](https://claude.ai/code)_
