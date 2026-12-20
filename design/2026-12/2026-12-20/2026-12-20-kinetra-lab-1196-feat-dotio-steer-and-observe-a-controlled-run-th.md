# feat(dotio): steer and observe a controlled run through the agent channel (#1189, L1)

*Pull request [SMB-M87/Kinetra-Lab#1196](https://github.com/SMB-M87/Kinetra-Lab/pull/1196), merged 2026-12-20 from `feat/1189-l1-dotio-channel-steer`.*

## Problem

Step L1 of the plan in #1191. Dotio's agent channel could run time forward and record it, but it could not steer the player or see the game. `ControlledRun` gave the interpreter no commands, every frame ran with empty `Commands`, and no row showed the player, an enemy or the round. So nothing could play Dotio through the channel. With SMB-M87/Kinetra#624 (step 1 of SMB-M87/Kinetra#623), an application command can now answer with data, and a target has an outcome.

**Goals.** An agent drives a headless Dotio run through the channel, in the process or over `--control-port`. It steers with `go`, `shoot`, `cease` and `view`. It reads the game with the query `observe`, and reads the round's end with the built-in `outcome`. A run that sends none of the new commands is exactly as before.

**Non-goals.** The player and the episode runner (L2, after SMB-M87/Kinetra#633), the training workflow (L3), and any change to Dotio's rules or difficulty.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Number form | Decimals in the C form (`go 0.6 -0.8`), via `kinetra_lab::number_argument<float>`, finite only. The replay file keeps its hex words | An agent and a person type decimals. The run record keeps the exact text, so a replay parses the same float |
| `go` range | Each component in [-1, 1], anything else refused | The player maps a stick's square onto a disc (`player.cpp`). Outside the stick's range that mapping takes the square root of a negative number |
| `view` | Sets the headless viewport, 0 to 65536. The default stays 0×0 | Enemies are brought in and dropped by the viewport's size, so an agent's evaluation must fix one view and record it. The 0×0 default keeps the committed records (`hard-11.run`) replaying unchanged |
| Held commands | `go` and `shoot` hold until changed, and `cease` stops firing and clears the aim, as held keys do | One command per change, not per frame. That keeps records small |
| `observe` | A query (never recorded) answering `player` (x, y, vx, vy, radius, health, max_health), `enemies` (id `slot-generation` as `inspect` takes it, body, `state` label, `frozen`), `arrows` (body), and `round` (seconds, kills, over) | Positions are absolute, in the frame `shoot` aims in (`to_world(position + world_offset())`), so they do not jump when the world recenters, and an agent aims at what it sees without converting. `radius` is in the same frame (`world_length()`). A held aim stays absolute and is put into the window frame each frame. `round.over` follows the latched outcome (review). Every active enemy is listed. Filtering by distance is the agent's job, which keeps mathematics out of the channel |
| `outcome` | Open while no round has ended. After the first death: `reason` `arrow` or `kamikaze`, `numbers` seconds, kills, counts (1 when no invulnerability and no balance change) | One episode is one life, whether the run restarts after a death (`AfterDeath::restart`, the default) or waits. `ControlledRun` latches the first ended outcome after the frame it ends in, so a later life never overwrites it (the tester's finding) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Steering commands are taken in decimals and held | `control_tests`: `go`, `shoot`, `cease`, `view` answer ok, and the held `Commands` and view are as sent | Targeted |
| A command that cannot run is refused and changes nothing | `control_tests`: 14 malformed lines (out of range, nan, inf, hex, a comma, too few or too many words) answer `ok:false`, and what was held stays | Targeted |
| `go` moves the player the way it points, and no steering is as before | `control_tests`: x after 60 ticks for `go 1 0`, `go -1 0` and `go 0 0` against still; the fingerprint after `go 0 0` and `cease` equals a run without commands | Targeted |
| A steered run replays | `control_tests`: recorded through `kinetra_lab::recorded_target`, it replays to the same fingerprint; over the socket, `kinetra_dotio_control_record_session:steer` on LEGENDARY | Targeted |
| `observe` answers data and is never recorded | `control_tests`: player, enemies with id and state after 120 ticks at 1280×720, `observe now` refused, and no `observe` line in the record | Targeted |
| The outcome names the round's end | `control_tests`: open at tick 0, then `arrow` or `kamikaze` with seconds > 0 and counts 1 once an idle player dies on LEGENDARY; it keeps the first life after a restart and a second death (tester) | Targeted |
| Queries leave the run alone, ids and aim agree with `observe` | The tester's tests: `observe` and `outcome` every frame keep the fingerprint, observed ids are taken by `inspect`, `shoot` at an observed point fires that way, `go 0 1` moves up in `observe`'s frame | Targeted |
| Every length and position in one absolute frame, across a recenter | `control_tests`: the observed radius and position against the player's body; the player put past column 106 moves less than 1 across the recenter frame, and the aim sent after it is the held aim minus the offset (review) | Targeted |
| Existing records still replay | `kinetra_dotio_control_replay:hard-11`, the replay and record suites | Full |

## What and why

Closes nothing yet: #1189 closes with its last step (L4).

Step L1 of #1189 (plan #1191): Dotio's channel can steer and see, so the next steps can put a player on it.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: `labs/dotio/CMakeLists.txt` falls in rows of more than one area).

- On Kinetra `main` 2fbad47, after merging Lab `main` (bcd7291): `cmake --build --preset dev` on the 16 targets `verify_impact.py` names, and `ctest --preset dev` with its regex: 262 of 262 passed. After the review fixes (06c17b8): 271 of 271.
- clang-format `--dry-run --Werror`, a Clang `-fsyntax-only` check with the strict warnings on `control_tests.cpp`, and `tidy_changed.py --base origin/main`: clean.
- `check_math.py --base origin/main` (nothing new), `check_docs.py`, `check_copies.py --base origin/main` and `check_comments.py --root . --base origin/main`: clean.

## Review notes

- `ControlledRun::frame()` now passes the held `Commands`, not `{}`. A run without the new commands sends the same `{}` it did before. The fingerprint test above checks that.
- `observe` lists every active enemy. With hundreds loaded, an answer is a few tens of kilobytes. L2's player runs in the process, where that is a parse, not a socket write.

### For the next worker

- An episode ends at `Simulation::last_round()`, not `round_over()`: the run restarts after a death by default, so `round_over()` is already gone a frame later.
- Fix the view (for example `view 1280 720`) in every evaluation and put it in the record's config. The 0×0 default brings in enemies differently.
- The notes file `kinetra-notes/lab-1189.md` (in `.git`) has the paths and the commands that work.

Sessions: [worker](https://claude.ai/code/session_01PNJvEom7xt37G2UrJX7vAM) · [tester](https://claude.ai/code/session_01PNJvEnLnDYtuyCpCMw6UqQ) · [orchestrator](https://claude.ai/code/session_01PNJvEkJZiZxN7g6V1k5yRi)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
