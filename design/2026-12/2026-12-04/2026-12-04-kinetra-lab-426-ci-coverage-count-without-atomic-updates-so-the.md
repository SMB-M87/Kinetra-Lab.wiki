# ci(coverage): count without atomic updates, so the coverage job fits again

*Pull request [SMB-M87/Kinetra-Lab#426](https://github.com/SMB-M87/Kinetra-Lab/pull/426), merged 2026-12-04 from `ci/coverage-under-twenty-minutes`.*

## What and why

CI's `linux (coverage)` job runs past its 45 minutes and is cancelled, on `main` too (74e8b6f, cancelled at 45:00). That blocks every merge. Measured on `main`'s jobs: in a slow run every test took about 3.5 times as long as in a good one (8,948 against 3,491 test-seconds). The good one already needed 19 minutes. The build takes 2 minutes; the rest is the tests.

The cause is `-fprofile-update=atomic` (added on 2026-12-03 in 366be9a against negative gcov counts from threads, GCC bug 68080). It makes every counter update atomic and every suite about five times slower. Locally (four cores, the full `coverage` test preset, `ctest -j 4`):

| | Wall time | Test-seconds | Lines | Functions | Branches |
| --- | --- | --- | --- | --- | --- |
| Atomic (before) | 1,447 s | 5,350 | 96.3 % (9292/9649) | 99.2 % | 88.3 % (9204/10420) |
| Plain (after) | 310 s | 1,156 | 96.3 % (9292/9649) | 99.2 % | 88.4 % (9211/10420) |

Per module the totals agree within a line or a few branches (Demo 2042 → 2041 lines; i4sim 3812 → 3813 lines and +8 branches; Bench −1 branch). The threads' racing updates now give a few negative branch counts (14 lines in Demo, Dotio and i4sim). The report already warns about each once per file and counts it as zero (`--gcov-ignore-parse-errors negative_hits.warn_once_per_file`, from the same commit).

Changes:
- `CMakePresets.json`: the coverage preset compiles with `--coverage` alone.
- `ci.yml`: the coverage step gets `timeout-minutes: 15`: CI measured 8.7 minutes for it (build and 409 s of tests), so a contended host fails in 15 minutes instead of hanging for 45. The job's own 45 minutes stay, since they cover the other matrix entries.
- `tools/coverage`: README and the report script's comment say why.

`ctest -j 4` stays: the runner has four cores, as the sanitizer entry uses. No test is labelled out of the coverage run: without atomic updates the longest case takes 83 s and the run fits comfortably, so the coverage keeps every suite.

Top 15 under coverage (local, test-seconds atomic → plain):

| Atomic | Plain | Test |
| --- | --- | --- |
| 371.7 | 82.5 | `kinetra_i4sim_metamorphic:with a receding mover keeping its move a scaled factory runs bit for bit scaled` |
| 362.9 | 82.7 | `kinetra_i4sim_metamorphic:with the pair time of impact a scaled factory runs bit for bit scaled` |
| 356.3 | 79.2 | `kinetra_i4sim_metamorphic:with the flush exit at touch a scaled factory runs bit for bit scaled` |
| 272.3 | 76.0 | `kinetra_demo_bench_smoke` |
| 249.8 | 48.7 | `kinetra_i4sim:the 8640x4800 factory exercises route recovery and completes products` |
| 228.2 | 41.7 | `kinetra_demo:every showcase scenario repeats without contact` |
| 168.3 | 48.6 | `kinetra_demo_bench_adapter:a variant against itself is equivalent on every tier of Demo's objective` |
| 164.2 | 33.2 | `kinetra_i4sim_metamorphic:with relative rounding guards, unscaled, a scaled factory runs bit for bit scaled` |
| 161.1 | 32.5 | `kinetra_i4sim_metamorphic:a factory with its workload and every policy, scaled by a power of two, runs bit for bit scaled` |
| 160.9 | 31.3 | `kinetra_i4sim_metamorphic:with the exact relaxation a scaled factory runs bit for bit scaled` |
| 105.7 | 19.0 | `kinetra_dotio_bench_smoke` |
| 99.3 | 19.2 | `kinetra_demo_characterization:Terrain with passing reproduces its recorded characterization` |
| 96.0 | 27.5 | `kinetra_demo_bench_adapter:with the rules in seconds, a run at 120 ticks per second is the run without them, bit for bit` |
| 79.2 | 14.6 | `kinetra_demo_characterization:Terrain under legacy steering reproduces its recorded characterization` |
| 67.6 | 6.4 | `kinetra_dotio:a seeded game runs with each system off alone, and a system switched off and on changes nothing` |

## Verification

- Local, both variants built from `origin/main` 74e8b6f: the `coverage` preset (`--coverage -fprofile-update=atomic`) and the same flags without `-fprofile-update=atomic`.
  - `ctest -LE soak -j 4 --output-junit`: 669/669 passed in both, 1,447 s against 310 s.
  - `tools/coverage/coverage_report.py` with gcovr 8.9 on each: the table above.
- `ctest --preset dev -R '^kinetra_coverage_report$'`: passed. `check_docs.py`: all links resolve. `cmake --preset coverage` gives `CMAKE_CXX_FLAGS=--coverage`.
- Level Full (`ci.yml`, `CMakePresets.json`): CI on c76ae5a, every check green. The coverage job took 9.5 minutes: the build and tests step 8 min 42 s, of which 409 s of tests (`Total Test time`), and the report 12 s. On `main` it took 19 minutes on a good host (5937214, 952 s of tests) and was cancelled at 45 on a contended one (74e8b6f).
- Coverage on CI, `main` 5937214 against this pull request: lines 96.3 % (9282/9639) against 96.3 % (9289/9649), functions 99.2 % both, branches 88.3 % (9174/10390) against 88.3 % (9203/10420). The totals differ because `main` has grown since (i4sim +10 lines); per module within a line or a few branches.

## Review notes

- **The trade-off.** Counts in code that several threads run can be lost or come out negative. The report counts a negative count as zero, so a line or branch that only the threaded suites reach may flip between runs. Measured: a line or a few branches per module, against a fivefold speed-up. No case is labelled out of the coverage run, since the job is under 10 minutes. A future fix that keeps exact counts would give the threaded suites their own atomic build, or run the experiment harness single-threaded under coverage.
- Every new scaled-factory metamorphic case in i4sim costs about 80 s under coverage now, against 6 minutes before. A suite that keeps growing would still want a label to leave its long cases out; not needed today.

https://claude.ai/code/session_01PNJvEnJVnyRNnTsVELKv6j

---
_Generated by [Claude Code](https://claude.ai/code)_
