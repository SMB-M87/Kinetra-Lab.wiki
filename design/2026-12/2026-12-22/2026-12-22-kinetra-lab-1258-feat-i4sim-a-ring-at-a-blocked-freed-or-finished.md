# feat(i4sim): a ring at a blocked, freed or finished robot

*Pull request [SMB-M87/Kinetra-Lab#1258](https://github.com/SMB-M87/Kinetra-Lab/pull/1258), merged 2026-12-22 from `feat/822-i4sim`.*

## Problem

i4sim showed nothing at the moments that matter in a factory: a robot blocked, a robot freed, an order done. Plan: step 2 of [the plan on #822](https://github.com/SMB-M87/Kinetra-Lab/issues/822#issuecomment-7929131818).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Strength | Rings from Kinetra's `feedback_tight` (0.25 s, growing to 1.6 times); no local numbers beside it | Chosen by the user on the pictures |
| No shake, flash or growing robot | A pulse ring only (accepted by the orchestrator on 2026-12-21) | Stalls are frequent and i4sim is watched, not played; a robot's drawn size is a measurement |
| Where a moment comes from | Each robot's state is compared with the previous frame: stalled (`stalls().details`) or failed. The plan named the stall records | Only 64 records are kept, so an end could be dropped unseen; and a stalled robot that fails ends its stall, which the records would show as freed |
| A stall that starts and ends within one frame | No ring | Nothing changed between the two pictures |
| Repairing a robot that is still stalled | No gray ring until the stall ends too | It is still blocked: gray means that it can move again |
| A finished order in the same frame as another moment | The order's ring comes last, so it lies on top and a full pool keeps it | The rarer moment wins |
| Many moments at once | Sixteen rings; a new one replaces the oldest | Bounded cost at many ticks per frame |
| A failure a scenario schedules at second 0 | No ring | It is part of the starting condition, not a change during the run |
| Load, restart, an earlier tick, comparing | The observation starts anew; compare mode draws no rings | No burst of old moments; compare mode shows two worlds |
| Time | Real seconds of the frame, also while paused | Feedback to the viewer, not simulation |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Blocked, freed and order done: one ring each, at the right robot | `kinetra_i4sim_feedback` | dev |
| 256 ticks in a frame keep to the pool; the oldest is replaced | `kinetra_i4sim_feedback` | dev |
| Load, restart, an earlier state and a clear show no old moments | `kinetra_i4sim_feedback` | dev |
| Same fingerprint with and without feedback | `kinetra_i4sim_feedback` | dev |
| Calm: the ring stands still for its time and is gone after | `kinetra_i4sim_feedback`, `kinetra_i4sim_graphics` | dev, graphics |
| The ring is drawn at its robot; none after breaking one in compare mode | `kinetra_i4sim_graphics` | graphics |
| Ring colors told apart under every color vision | `kinetra_lab_palette` | dev |

## What and why

Part of #822 (step 2 of 3).

A robot in i4sim now pulses a ring when it stalls or fails (red), when it is freed or repaired (gray) and when it finishes an order (the accent gold). The ring follows its robot. In calm mode it stands still for its time instead of growing.

## Release video

- **Title card:** The factory tells you what happens
- **Plain narration:** A red ring: this robot is stuck. A gray ring: it moves again. A gold ring: an order is done. Film the 1680x960+ blueprint with seed 42 (in 10 simulated minutes at the default step: 72 blocked, 72 freed, 46 orders done), then select a robot and press B twice to break and repair it, and the same in calm mode.
- **Programmer narration:** The rings compare each robot's state with the previous frame and only read the simulation, so a watched run keeps the same fingerprint.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`).

- `python3 tools/verify/verify_impact.py --run --graphics`, on the first commit: graphics 64 of 64 passed; dev 643 of 665. The 22 failures, both causes resolved:
  - 21 `kinetra_i4sim_pressure` cases could not find their fixtures, because this container's `CCACHE_BASEDIR` makes `__FILE__` relative. Rebuilt without ccache: 21 of 21 passed.
  - `kinetra_verify_impact` rejected the new row of the impact table, which was too wide. Fixed in the second commit; it passes.
- On the second commit: `ctest --preset graphics -R kinetra_i4sim_graphics` and `kinetra_verify_impact` passed; the rest of the dev run was not repeated, as the second commit changes only the impact table and `presentation_tests.cpp`.
- On the head (13b91c4), after the tester's cases and the fix of its second point: `kinetra_i4sim_feedback` 13 of 13 in dev, `kinetra_i4sim_graphics` and the smoke test 65 of 65 offscreen; CI green.
- `clang-format --dry-run --Werror` and `tools/tidy/tidy_changed.py --base origin/main`: clean.
- `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`: nothing new.

## Review notes

- A robot that finishes an order and stalls in the same frame gets two rings over each other, the newest on top.
- For the user to judge on a real screen: whether the red rings are too many on the 4320x2400 blueprint (317 stalls in 10 simulated minutes, about one every two seconds), and whether red and gray look like blinking on 1680x960+, where 51 of 72 freed robots blocked again within 2 s (4 of 87 on 4320x2400).

### For the next worker

- `CCACHE_BASEDIR` breaks tests that find fixtures through `__FILE__` (`pressure_tests.cpp`): build those with `CCACHE_DISABLE=1`.
- A new area row in `tools/verify/impact.md` must not match a logic file that `test_verify_impact.py` expects in one row; add the target to the existing row instead.

Sessions: step subagent of [manager](https://claude.ai/code/session_01PNJvEm3i2obbjgVcC54ZaR) · [tester](https://claude.ai/code/session_01PNJvEoQbSV5zn9o8ZRnuZ3) · [reviewer](https://claude.ai/code/session_01PNJvEm9kAhYhjZwjP594VH) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 143.1k tokens written (≈ 220 pages) · 30.9M read · $17.29 at 2026-12 prices, 00:33 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm3i2obbjgVcC54ZaR","role":"manager","written":143080,"read":30943797,"usd":17.2929,"model":"opus","step_model":"opus","at":"2026-12-22T00:33:45Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
