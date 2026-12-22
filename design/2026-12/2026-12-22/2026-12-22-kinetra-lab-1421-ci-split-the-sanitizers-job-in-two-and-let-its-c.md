# ci: split the sanitizers job in two and let its compiler cache fit

*Pull request [SMB-M87/Kinetra-Lab#1421](https://github.com/SMB-M87/Kinetra-Lab/pull/1421), merged 2026-12-22 from `ext/1383-sanitizer-time`.*

## Problem

`linux (sanitizers)` took 28 to 44 minutes on `main` on 22 December, against a limit of 45 that was raised to 60 in the meantime. Measured from the logs of nine runs on `main` (595bd97b to 4d34dfa6):

| Part | Fastest run | Slowest run | What it says |
| --- | --- | --- | --- |
| Configure and build | 490 s | 733 s | 75 to 85% of the files are compiled again, on every run |
| Tests | 1146 s | 1872 s | 4385 to 7174 s of tests, on average 3.8 side by side |
| Everything else | about 40 s | about 110 s | Installing packages varies |

- **Why some runs are slower: the machine.** In the slow runs nearly every test takes 1.4 to 1.9 times as long as in the fastest run (median 1.5 to 1.7), and the build is slower too. No single test is the cause. The logs do not name the processor, so this is inferred from the times.
- **The tests already fill the machine.** `-j 4` keeps 3.8 tests running from start to end on a runner with four cores. More tests side by side gains nothing.
- **The compiler cache is too small.** A full `asan` build needs about 290 MB and the limit is 100 MB, so most of it is thrown away before the next run.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Tests | Two entries, `sanitizers-1` and `sanitizers-2`; each runs every other test (`ctest -I 1,,2` and `-I 2,,2`) | Halves the longest part. Over the nine runs the longer half would have taken 594 to 1007 s |
| How to divide | By position, not by label | `long`, `slow` and `gate` together hold about 90% of the time, so a split by label leaves one half nearly as long. By position, new tests divide themselves |
| Build | 400 MB of compiler cache for these two entries | In a cloud session the build took 848 s without a cache, 15 s with a full one, and 46 s with the cache of a commit two merges away |
| Limit | Back to 45 minutes, as for the other entries | The slowest run measured becomes about 30 minutes even when nothing comes from the cache |

**Not chosen.** Only the cache: the slowest run would still take about 34 minutes, with the Skatepark lab's long tests still to come. Only a higher limit: it hides the growth. Moving the longest tests out: they would no longer run under the sanitizers.

**What it costs.** One more machine per push to `main`, which builds everything too, and two caches of up to about 400 MB where there was one of about 200 MB. The repository's caches share GitHub's allowance, and the oldest go first; only the newest of each is used.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No test is lost | The two halves of `ctest --show-only` together equal the list without the split | Local, done |
| The new times | Two manual runs of CI on this branch, which run the jobs of `main`. Both build without a cache, because only a push to `main` saves one | CI |
| The goal of the issue | Three runs in a row on `main` under 35 minutes | `main`, after the merge |
| Neither half can be dropped unnoticed, and together they cover what the single job ran | A test in `tools/ci/tests` runs the step's own script for each entry against a small ctest project | Local and CI, done |

## What and why

Closes #1383

The sanitizers run on two machines, each with half of the tests, and keep their compiled files from one run to the next. No test is weakened, skipped or removed.

## Verification

Risk level: Full (`verify_impact.py`)

- `ctest --preset asan -LE 'soak|release-shot' --show-only=json-v1`, whole and with `-I 1,,2` and `-I 2,,2`, on a full `asan` build of 86a42b6d: 2095 tests, all in one of the halves. Only `kinetra_evo_control_observed_folders` is in both: it prepares folders for a test, and ctest adds it where it is needed.
- `python3 -B -m unittest discover -s tools/ci/tests`: 173 tests, OK, seven of them the tester's.
- The new test fails, as it should, with a half dropped from the matrix, a half dropped from the step's condition, a stride of 3, `long` left out as well, and a third entry without a new stride.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_math.py` and `check_logic_io.py`: nothing found.
- **Times on CI, without a cache:** two manual runs, the first is running ([51137122470](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51137122470)).

## Review notes

- **The limit goes from 60 minutes back to 45.** 49c9c5f, another workstream's change, raised it for this job after a run was cancelled on time. With the tests over two machines, the slowest run measured comes to about 30 minutes without any cache, so 45 leaves room for a machine half as slow again.
- **The change to the shared workflow** is in the `linux` job only (besides the new test): the limit, the list of entries, `CCACHE_MAXSIZE` and the sanitizer step. The `lab` job and the trains are untouched.
- The job's name changes from `linux (sanitizers)` to `linux (sanitizers-1)` and `linux (sanitizers-2)`. Neither runs on a pull request. `windows_watch.py` recognises them by `linux (`.
- The first run after the merge starts without a cache, because the caches have new names.

### For the next worker

**A new long test, such as the Skatepark lab's:**

- Two seconds or more on CI: label it `long`. Tens of seconds in Release: `slow`. Neither changes which half it lands in, and both still run under the sanitizers.
- Many minutes long, through code that a shorter test also reaches: `soak`. That one is left out here and runs on `main` in the Release build. Do not give it to a test that runs under the sanitizers today.
- A single test cannot be divided. Ten minutes of riders is better as several cases than as one.
- The room: about 2400 s of added test time, summed as the sanitizer job reports it on a slow machine, brings the longer half to 35 minutes without any cache. The step after that is a third entry.

Sessions: [worker](https://claude.ai/code/session_01X7aQDDSvLQtcKAD4y3SJmj) · [tester](https://claude.ai/code/session_01X7aQDFb8zZt7zEoAHSPaFx) · [orchestrator](https://claude.ai/code/session_01X7aQDCNWetKyrPBsUvWh9B)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01X7aQDDSvLQtcKAD4y3SJmj

---
_Generated by [Claude Code](https://claude.ai/code)_
