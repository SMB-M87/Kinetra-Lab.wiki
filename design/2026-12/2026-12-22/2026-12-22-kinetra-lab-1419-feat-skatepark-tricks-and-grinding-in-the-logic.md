# feat(skatepark): tricks and grinding in the logic (#262, L6a)

*Pull request [SMB-M87/Kinetra-Lab#1419](https://github.com/SMB-M87/Kinetra-Lab/pull/1419), merged 2026-12-22 from `ext/262-tricks`.*

## What and why

Part of #262, step L6a of the plan in #1295: the headless half of tricks and grinding. In the air, TRICK with a direction does a kickflip (left), heelflip (right), shove-it (down) or grab (up). A grind starts by itself when the board comes down close to an edge and almost along it. A trick that lands gets its name. No drawing and no sound: those are L6b.

Without a trick or a grind the ride is the same, and `first-ride.run` replays unchanged.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What turns in a flip | Only the board under the rider (`TrickState::board_turn()`); the rolling body does not turn | Rider and board are one body in the physics |
| Landing in a flip | Under 25% done: dropped. Up to 75%: a fall. From 75%: caught. Without help only a whole flip lands | "Real physics with help" |
| How many | One trick per flight and one per press | Holding TRICK does not start tricks on every small hop |
| When a name is earned | When four wheels are down, or the board locks onto an edge | A trick that ends in a tumble does not count |
| Backwards | The name gets "fakie"; left stays a kickflip | The feet stay where they are on the board |
| Direction while TRICK is held | Does not steer during the pop, nor turn the rider while a flip runs or can still start; else it turns | One stick serves both |
| Grind | Catches only on the way down and above 1 m/s, lets go under 0.4 m/s | Else it flickered on the way up and when almost still |
| One grind or two | After an edge is lost the board waits 0.1 s before it catches again. Up to 0.15 s of air stays one grind; after more, the next catch is a new grind with its own time, direction and name | One start per grind for the sound, and a name for each rail |
| Leaving a grind | A pop; with left or right the rider goes off that side. At the edge's end the rider stands up a little | Without the last, slow grinds along a ledge fell twice as often |
| Fingerprint | Counts the trick state only once there is one | Old recorded rides stay valid |
| What happens when | `Rider::step` returns `RideEvents`, which is not part of the state | A sound needs the moment, a stored ride does not |

All numbers are in `feel.h`, in one block.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area, because `CMakeLists.txt` changes).

At 10ba6579, with `main` at 74d3ae64 taken in, locally:

- `ctest --preset dev -R '^kinetra_skatepark(_holes)?:|^kinetra_skatepark_arguments:parts$|^kinetra_skatepark_control_'`: 120 of 120 pass, the recorded ride among them.
- `ctest --preset graphics -R 'kinetra_skatepark_graphics|kinetra_smoke:skatepark'`: 12 of 12 pass.
- `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py` and clang-format: clean. `check_docs.py` skipped its wiki checks (no `origin/wiki` here).
- `tidy_changed.py`: clean.

Measured with a throwaway program 320 jumps at 2.5 to 6 m/s per edge: a grind started in 153 on a square rail, 153 on a round rail and 155 along a ledge; 0, 2 and 17 of those ended in a fall. In 40 minutes of random keys in the park without TRICK, falls stayed at about 3.4 a minute with and without grinding (measured on the first version).

## Review notes

Known limits:

- Only grinds along the edge (50-50); a board across the rail is not held by the rolling body.
- A slow grind off the end of a ledge can still fall (17 of 155).
- #1434 (a rider placed on a slope stands frozen) is not solved here. Standing the board on the ground's own slope in `standing_at` frees both places the issue names, but one other spot in the terrain still froze.
- Nobody has judged the feel by hand.

### For the next worker

- **Sounds:** `Rider::step` returns `RideEvents`: `popped`, `landing_speed` (m/s into the ground, only after 0.08 s in the air), `trick_started`, `trick_landed`, `grind_started`, `grind_ended`, `grind_landed` (the grind's name), `fell`. A frame can take several steps, so collect them over the steps. Let a grinding tone follow `Rider::grinding()`: a restart ends a grind without an event.
- **Trick line:** `name(state().tricks.last)`; `tricks.landed` counts up, so the same trick twice is seen. A grind and the flip off its edge can land in one step: then `landed` goes up by 2, `last` is the flip and `grind_landed` holds the grind.
- **Drawing the board:** multiply the board's rotation by `state().tricks.board_turn()`; `tricks.holds_the_board()` is a hand on the board. The wheels of a grinding board may touch nothing.
- **`airborne()` is already true for a tick while the rider crouches,** because the wheels unload. A test that wants a jump must also ask for height.
- **`settle_help` stays on:** no trick here lifts one axle on purpose. Switching it off after a grind made more falls, not fewer.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGcEG8sWTW5Zqsnran) · [tester](https://claude.ai/code/session_01X7aQDCLx8oKsdkzSKS4ig1) · [reviewer](https://claude.ai/code/session_01X7aQDFd3qy81qbE4bM3svB) · [manager](https://claude.ai/code/session_01X7aQDCEQjxaojR9CgJ1fH9)

Effort: 78.4k tokens written (≈ 121 pages) · 25.5M read · $8.83 at 2026-12 prices, 20:13 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGcEG8sWTW5Zqsnran","role":"worker","written":78406,"read":25533675,"usd":8.83,"model":"opus","at":"2026-12-22T20:13:38Z"} -->

https://claude.ai/code/session_01X7aQDGcEG8sWTW5Zqsnran

---
_Generated by [Claude Code](https://claude.ai/code)_
