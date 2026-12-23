# test(evo): record the standard experiment again, and play every seed of it on main

*Pull request [SMB-M87/Kinetra-Lab#1580](https://github.com/SMB-M87/Kinetra-Lab/pull/1580), merged 2026-12-23 from `fix/1547-evo-recording`.*

## What and why

Closes #1547

Evo's full standard recording differed on `main` in `own/river/9` and `own/river/12`. **Cause: an intended change of behavior in #1438**, which reached `main` with #1477. No determinism was lost.

Since #1438 a grazer that knows its camp's ford sets out for it before it is full enough to breed (issue #1138). Within the experiment's two minutes that happens in two of the twelve river seeds. #1438 did not record the experiment again, and the gate `kinetra_bench_standard:evo` plays seed 1 only, so nothing went red.

| Played: river seeds 9 and 12 | Engine | Against the old recording |
| --- | --- | --- |
| cf5d2066, where it was recorded | 7c8b4537 | equal |
| e86fab98, first parent of #1438's merge | d8316830 | equal |
| 67a76d20, the merge of #1438 | d8316830 | the issue's 10 differences |
| `main` at facc465a | 3228e312 | the same 10 differences |
| `main` at facc465a with only the crossing rule from before #1438 put back (all 60 runs) | 3228e312 | equal |

The last row shows that nothing else on `main` since the recording, in Evo or in the engine, changes a recorded run.

- **The recording is made again.** Two lines change: river 9 (its fingerprint) and river 12 (the values in the issue).
- **`kinetra_evo_bench_standard` plays every seed** of the recording. It has the label `soak`, as `kinetra_dotio_bench_standard` has: CI runs it on `main` and on manual runs, in Linux's and Windows' slow step, and not on a pull request. `verify_impact.py --run` plays it before the push of any change to Evo's logic, through Evo's existing row in the impact table, whose note now names it.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

- `ctest --preset dev -R '^kinetra_evo_bench_standard$'`: passes, 65 s in Debug on 4 cores. The same build against the old recording, river seeds 9 and 12: `10 differences from the recording`.
- `ctest --preset dev -j 4 -R '(^kinetra_evo|^kinetra_bench_standard:evo)|(^kinetra_verify_impact$)'` without the test above: 928 of 928 pass. This ran on facc465a. The branch then moved onto b42b6db4, which changes neither `labs/evo` nor the engine pointer; there `kinetra_verify_impact` ran again and passes.
- On e97d690f, after merging `main` with #481's train (b927107e, #1582): `kinetra_evo_bench_standard` passes (66 s in Debug, all 60 runs equal the recording), and the rest of the selection passes, 972 of 972.
- After the review, on 5a3da296: `kinetra_verify_impact` passes in a built tree, and in a tree that is only configured its new CI check skips, where it failed before. The commits since e97d690f change only the impact table and that test.
- On c8e86080, after merging `main` with the engine pointer 4c277a62 (747c830f): `kinetra_evo_bench_standard` passes (61 s in Debug, all 60 runs equal the recording), and the rest of the selection passes, 972 of 972.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`: nothing new.
- No C++ file changes, so clang-format and clang-tidy have nothing to check.
- A pull request's CI leaves `soak` out, so CI also runs by hand on this branch, for the new test on Linux and on Windows with GCC and Clang: [run 51278273280](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51278273280), on 42c5533a, before the tester's Python tests: every job is green. `kinetra_evo_bench_standard` passes in the slow step of Linux (14 s), Windows UCRT64 (20 s) and Windows CLANG64 (18 s).
- Tester: 2 tests, both pass ([comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1580#issuecomment-7984432731)); it also found the cause on its own, by setting both of #1438's energy bars back to 1.0.

## Review notes

**Trains that must take this recording in:**

- `integration/632-evo-layers` (#1519, with #1567 and the plan of #637, #1577) changes Evo's logic. After it merges `main`, run `ctest --preset dev -R '^kinetra_evo_bench_standard$'`; if the train changes a recorded run, it records again from its own build, on top of this one.
- `integration/481-evo` has landed (#1582) and is merged in here: it changes no recorded run.

This pull request adds no merge conflict to #632's train: those it had with `main` were there before.

**Merge order:** the Skatepark landing (#1544) and #481's train (#1582) are in, so nothing holds this one back.

### For the next worker

- To record again: `./build-headless/kinetra_bench run labs/evo/experiments/standard.json --events --output <DIR>`, then copy `<DIR>/recording.csv` over `labs/evo/experiments/standard.recording.csv`. It takes 11 s in Release on 4 cores.
- Demo and i4sim have the same gap; both recordings match in full today. Follow-up: #1596.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpsg8szxfr8jUA7dsr) · [tester](https://claude.ai/code/session_01PNJvEmKyKyjNsisMtDyiyQ) · [reviewer](https://claude.ai/code/session_01PNJvEmrMgDX4Y68UFfaGdQ) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV)

Effort: 54.5k tokens written (≈ 84 pages) · 26.9M read · $8.47 at 2026-12 prices, 10:23 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpsg8szxfr8jUA7dsr","role":"worker","written":54528,"read":26906042,"usd":8.47,"model":"opus","at":"2026-12-23T10:23:07Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
