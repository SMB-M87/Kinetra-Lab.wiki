# feat(dotio): feedback for hits, kills, a cleared wave and the death

*Pull request [SMB-M87/Kinetra-Lab#1261](https://github.com/SMB-M87/Kinetra-Lab/pull/1261), merged 2026-12-22 from `feat/822-dotio`.*

## Problem

A hit, a kill or a touched enemy in Dotio changed a bar and played a sound, but the picture showed nothing at the place where it happened, and a round simply stopped. Plan: step 3 of [the plan on #822](https://github.com/SMB-M87/Kinetra-Lab/issues/822#issuecomment-7929131818).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where a moment comes from | The simulation lists this frame's moments (kind, place, the enemy's color): cleared at each `run_frame`, at most 32, the oldest dropped first | A kill and its place are known only inside the tick |
| What a moment says about its enemy | Its `slot` and `generation`, and `hunters_left`: how many others were still after the player then | One frame can hold several events, so the end of the frame cannot tell which kill took the last hunter (the tester's two findings) |
| Place of a moment | Kept in the window's coordinates and shifted with it, like projectiles and crates; `Feedback` turns it into the absolute place | The plan said absolute in the logic; this is the same result without a second kind of coordinate there |
| Not saved | Moments are outside `store`, `fingerprint` and the replay; `restore` empties the list | Nothing a snapshot or a recording holds changes |
| Strength | Only Kinetra's `feedback_playful` | Chosen by the user |
| "WAVE CLEARED" (accepted by the orchestrator, 2026-12-21) | A kill takes an enemy that was after the player while no other is left after them at that moment, and at least 3 different ones were seen since the hunt began; the 3 is the constant `wave_enemies` | Dotio has no waves; the user's review can change the number |
| Who is "after the player" | Pursuing, **attacking** or kamikaze | The plan named pursuing and kamikaze. An enemy that sees the player attacks instead of pursuing, so without it the text came 3 times in 960 s on Easy, with it 29 times |
| Ring of a hit that leaves the enemy standing | White | Must differ from a kill, whose ring has the state's color; the set `feedback_color::rings` is now in the palette check |
| Place of the texts | The highest free row, centered, in the upper third, below the toolbar and clear of the player, map, bars and statistics | The user can drag the bars and the map, so a fixed row would collide |

**How often "WAVE CLEARED" comes:** the committed agent on seeds 2001 to 2008 per difficulty, at most 120 s each, measured on fbacf2c1 (the same as before the fix of the tester's findings):

| Difficulty | Seconds played | WAVE CLEARED | Kills |
| --- | --- | --- | --- |
| Easy | 960 | 29 | 233 |
| Medium | 935 | 8 | 197 |
| Hard | 383 | 0 | 85 |
| Legendary | 163 | 0 | 19 |

**For the user's review:** on Hard and Legendary the agent never saw the text, because some enemy is always still after it. A lower `wave_enemies` would not change that; another meaning of a wave would.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each moment from the simulation's own update, once, at its place; none when invulnerable or after the death | `kinetra_dotio_feedback` | dev |
| A moment keeps its place across a window shift | `kinetra_dotio_feedback` | dev |
| The wave needs 3, ends by a kill, not by an enemy that gives up, stays behind or is touched | `kinetra_dotio_feedback` | dev |
| Calm: no offset, no scale, no flash, each steady form for its time | `kinetra_dotio_feedback` | dev |
| The world runs the same watched and unwatched; snapshots and replays unchanged | `kinetra_dotio_feedback`, `_snapshot`, `_replay` | dev |
| "ROUND OVER" shows after a death in a session and is gone at the end screen | `kinetra_dotio_graphics` | graphics |
| Each effect drawn on 1280x800, 390x844 and 844x390, the texts inside the screen | `kinetra_dotio_graphics` | graphics |

## What and why

Closes #822 (step 3 of 3; steps 1 and 2 are #1254 and #1258).

- **The player is hit:** the view shakes and flashes red.
- **An enemy is hit or killed:** a ring pulses there, white for a hit, the enemy's state color for a kill.
- **An enemy is touched for mana or health:** the player swells and a blue ring pulses.
- **A wave is cleared:** "WAVE CLEARED" for a second and a half.
- **The player dies:** a full shake, a flash and "ROUND OVER" until the end screen takes over.

In calm mode nothing moves or flashes: a border, an outline on the player, still rings, and the text at once. The killcam, the replay studio and the end screen show none of it.

An extra commit carries the reviewer's nit on #1254: Demo's effects row in the impact table also names `renderer.h` and `theme.h`.

## Release video

- **Title card:** Feel every hit
- **Plain narration:** An arrow hits and the screen shakes red. Hit an enemy and a ring marks it; take down the last one after you and the wave is cleared. With calm mode on, the same moments show without any motion. Film Dotio on Easy with seed 42: a hit, a kill, a wave cleared, then the same in calm mode.
- **Programmer narration:** The simulation lists what happened in a frame and the presentation turns the list into effects on real time, so no snapshot, fingerprint or replay changes.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`).

On fbacf2c1, the head the review read:

- CI: every job green, clang-tidy among them (`bench` is skipped by design).
- `python3 tools/verify/verify_impact.py --run --graphics`: dev 516 of 516, graphics 151 of 151, offscreen.

On 6f6a59c0, which adds one test and the skipped text layout:

- `verify_impact.py --run --files` for the two changed files: 44 of 44 in dev; Dotio's graphics cases 84 of 84, offscreen.
- The new case fails when `session.cpp` keeps the feedback running at the end screen: 4606 of 4690 letter pixels stay, 0 with the code.
- CI: the merge waits for it.

Checks:

- `clang-format --dry-run --Werror` on the changed files: clean. `tidy_changed.py` was not run locally on this head; CI's clang-tidy job was.
- `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`: nothing new.
- Open for the user: how it feels in play.

## Review notes

- Extra commit fbacf2c1 carries the reviewer's nit on #1258: i4sim clears its rings when a blueprint closes, with a graphics case that fails without it.
- Known limit: the hunters seen so far are forgotten only when a frame ends without a hunter or a moment has none left. If the last hunter leaves without a moment (it gives up, or explodes on an invulnerable player) and a new one comes within the same frame, the earlier ones still count when the new one is killed, then or later.
- The killcam and the replay studio need no test that they draw no effects: neither takes a `Feedback`.
- The agent touched no enemy in the runs above, so the touch is covered by tests only.

### For the next worker

- `run_frame` empties the list of moments first: a test that calls `end_round` or `add_moment` between two frames of a session shows no effect. Add an arrow or a bolt and let the frame run.
- A new row in the impact table that matches `labs/dotio/src/simulation.cpp` breaks `test_verify_impact.py`: add the target to Dotio's logic row.

Sessions: step subagent of [first manager](https://claude.ai/code/session_01PNJvEm3i2obbjgVcC54ZaR) · [manager](https://claude.ai/code/session_01PNJvEnR4BnznJ4wMB4sq3C) · [tester](https://claude.ai/code/session_01PNJvEkpH8d2wPHYkMbv22m) · [reviewer](https://claude.ai/code/session_01PNJvEobpshU6tNzaN5rVih) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 16.3k tokens written (≈ 25 pages) · 5.5M read · $2.29 at 2026-12 prices, 01:40 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnR4BnznJ4wMB4sq3C","role":"manager","written":16258,"read":5483425,"usd":2.2947246,"model":"opus","step_model":"opus","at":"2026-12-22T01:40:21Z"} -->

The first manager's: Effort: 133.7k tokens written (≈ 206 pages) · 27.3M read · $16.07 at 2026-12 prices, 00:12 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm3i2obbjgVcC54ZaR","role":"manager","written":133712,"read":27330051,"usd":16.0676,"model":"opus","step_model":"opus","at":"2026-12-22T00:12:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
