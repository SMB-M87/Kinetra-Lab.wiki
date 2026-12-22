# fix(evo): each mode refuses the options it does not take

*Pull request [SMB-M87/Kinetra-Lab#1398](https://github.com/SMB-M87/Kinetra-Lab/pull/1398), merged 2026-12-22 from `fix/1279-mode-options`.*

## What and why

Closes #1279

An Evo mode now refuses every option it does not take. Before, each mode in `labs/evo/src/main.cpp` listed the options it refused, and some were forgotten: `kinetra_evo --open-world --seconds 5 --night on` ran without the night and said nothing.

The parse loop now records the names of the options given. Each mode has one list of the options it takes and makes one call, `refuse_others(given, allowed, message)`. An option added later is refused by these modes until someone puts it on their list.

Newly refused, all silently ignored before:

| Mode | Options |
| --- | --- |
| `--load-world`, `--open-world` | `--night`, `--night-pack`, `--no-across`, and `--school-cells`, `--school-boids`, `--school-debug-layers` (no one goes to school in a stored world) |
| `--tournament` | the same six, and `--classes`, `--exam-seconds`, `--hold-school`, `--school-exam` |
| `--hold-school`, `--hold-hunter`, `--school-exam` | `--night`, `--night-pack`, `--no-across` |
| `--tournament`, `--hold-school`, `--hold-hunter`, `--school-exam` | `--data`, `--log`, `--log-level`, because these modes keep no store and write no log |

`--control-port`, `--replay`, `--stored-schools` and `--speed-table` use the same call. They now accept and refuse the same options as before, with one exception: `--speed-table` and `--stored-schools` counted the words, so they also refused a repeated option; now the last one counts, as in every other mode.

The message for a stored world now also names `--admit-graduates`, `--data`, `--log`, `--log-level` and `--control-port`, which it already took. The message for a wrong `--habitat` already names `river` on `main`; its test now checks the whole list.

**Callers.** I searched the tools, workflows, captures, launcher, tests, docs and the wiki for command lines that a mode would now refuse, and found none.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/scrub-labs`: rows of more than one area, and `main.cpp`'s own rows).

This is a train step, so CI runs only the light checks and the local run is the build evidence:

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo_explain_tests kinetra_evo_control_tests kinetra_evo_record_tests kinetra_evo_bench_adapter_tests kinetra_evo_world_check kinetra_bench kinetra_evo` and `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo`: built.
- `ctest --preset dev -j4 -R '^kinetra_evo_arguments:'`: 139 of 139 passed. 17 are new: 16 refusals, and one that runs a stored world with 14 of the options it takes.
- `ctest --preset dev-fast -j4 -R '(^kinetra_evo|^kinetra_bench_standard:evo)|(^kinetra_evo_(arguments:|generations$|control_))'`: 862 of 862 passed. `dev-fast` leaves out the tests labelled `soak` or `slow`; of those only `one-founder-pace` ran, in the line above.
- `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 71 of 71 passed.
- `clang-format --dry-run --Werror` on `main.cpp`, `tools/tidy/tidy_changed.py`, `tools/math_check/check_math.py`, `tools/logic_io/check_logic_io.py`, and Kinetra's `check_docs.py`, `check_copies.py` and `check_comments.py`, against `origin/integration/scrub-labs` where they take a base: clean.
- A build from before this change, on ten such command lines: the four with `--open-world` ran, and the other six (`--load-world`, `--tournament`, `--hold-school`, `--hold-hunter`) went past the option check and stopped only at a file that does not exist.

After the tester's push, on 392875482cc19c2c6246eb7de0685e303b4fe627 (tests only): `ctest --preset dev -j4 -R '^kinetra_evo_arguments:'` passed 141 of 141. Its two new tests are `mode-options`, a table of what each mode takes and refuses for every option in the usage text, and `school-exam-options` ([its comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1398#issuecomment-7959043445)).

## Review notes

- A run record keeps the options as they were typed. A record made earlier with `--control-port`, a stored world and one of the newly refused options no longer replays; it stops with the message above. The repository holds no Evo record.
- Not changed, because the issue is about the modes with a list: a run in the window still ignores `--report`, and `--night-pack` still does nothing when the night is off.

### For the next worker

- A new option also goes into the table of `labs/evo/tests/mode_options.cmake`; that test fails until it does.
- A new option that founds a world goes into `founding_options`, or `--control-port` and `--replay` refuse it. One that a stored world also takes goes into `stored_world_options` and that mode's message.
- `--one-founder` and `--start` are checked before the modes and have messages of their own.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnhRCcCBpgQUgguQTY) (this step in its subagent) · [tester](https://claude.ai/code/session_01PNJvEkEF1Yiznwb6Ga3B7g) · [reviewer](https://claude.ai/code/session_01PNJvEppiHqRrvSeJrE9kgM) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEnhRCcCBpgQUgguQTY

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
