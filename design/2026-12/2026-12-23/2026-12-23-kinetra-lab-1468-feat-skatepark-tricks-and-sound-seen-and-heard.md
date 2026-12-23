# feat(skatepark): tricks and sound, seen and heard

*Pull request [SMB-M87/Kinetra-Lab#1468](https://github.com/SMB-M87/Kinetra-Lab/pull/1468), merged 2026-12-23 from `ext/262-tricks-sound`.*

## What and why

Part of #262, step L6b of the plan in #1295. The ride can be heard, the last trick stands in the strip, and the board turns under the rider in a flip and a shove-it.

**To judge, by eye and ear:** [pictures of each trick and a player for each sound](https://claude.ai/artifact/7SP4nhx9KaW6k11qu3ERdj).

| Sound | When it plays | How to hear it |
| --- | --- | --- |
| Rolling | As long as wheels touch the ground; louder and brighter with speed, its own tone on asphalt, concrete, metal, wood, grass and sand | Hold W, then ride from the asphalt onto the concrete or the grass |
| Pop | The moment the rider jumps | Hold SPACE, let go |
| Landing | Wheels down after more than 0.08 s in the air; louder after a harder landing | Pop on the flat, then drop off a platform |
| Grind, start | The trucks catch an edge; silent when the last grind ended less than 0.15 s ago | Pop beside a rail or ledge and come down along it |
| Grind | As long as the grind lasts; a bright hiss on metal, a low scrape on stone | The same; pop to end it |
| Fall | The moment the rider falls, in place of the landing | Press F with A during a low hop, so the board lands halfway |

- **Trick line:** the strip shows `Trick Kickflip` after the first landed trick, with a dot that is lit for 2 seconds. A grind and a flip that land together read `50-50 grind + kickflip`. While grinding, the state reads *Grinding*.
- **Turning board:** the drawn board turns once in 0.3 s and is whole at the earliest moment a trick can be landed. The physical board, the camera and the rider do not turn with it. When the ground comes before the turn is done, it presses the board flat; the board never goes through it.
- **Speed in the strip:** tells the speed along the ground, so a standing rider who crouches reads 0 km/h; in the air it stays the full speed. This is an extra, asked for by the manager: it had the same cause as a rolling sound at a standstill.
- **Pause, settings and explain mode** silence rolling and grinding; a preview has no sound.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Tones held | Two for the whole ride, opened at the first sound | K9 allows 8; one surface changes into the next without a click |
| Turn in 0.3 s, where the logic counts 0.4 s | The picture ends where the help starts to catch a trick (`catch_help`) | A trick landed early would otherwise jump to whole |
| A trick cut short is pressed flat by the ground | `BoardTurn` gets the clearance under the wheels, five casts per tick | Lifting the board instead would push it through the shoes. In a fall, a board that is far over comes flat within one or two ticks |
| The board drops 6 cm while it turns | In `board_turn.cpp` | Without it the deck's edge passes through the shoes |
| Draw calls | None added | The frame budget is nearly used |

## Release video

A kickflip, then a pop onto the long rail and a grind to its end, from behind the board, with sound: it shows the turning board and lets rolling, pop, grind and landing be heard one after the other.

## Verification

Risk level: Full (`verify_impact.py`, rows of more than one area)

Run here on `20f80375a4aec8a0dc2a735689de5970681c490a`, which contains `integration/262-skatepark` at `f9b4993a` (engine SMB-M87/Kinetra@1f6b3619):

- `cmake --build --preset dev`, then `ctest --preset dev` for Skatepark and the menu: 444 tests, all green, the slow and long ones included.
- `ctest --preset graphics -L graphics -R 'kinetra_skatepark_graphics|kinetra_smoke:skatepark'` with software rendering: 27 tests, all green, the budget test with eight riders among them.
- `tools/tidy/tidy_changed.py`, clang-format, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` and the cards check: clean.
- Without their fix, the tests for the rolling sound at a standstill, the board through the ground and the strip's Speed fail.
- Feet and board: the drawn board's skin is compared with both shoes over each turning trick, landing included, both footings, both directions. It never goes deeper into a shoe's box than when standing.
- Not run: the web page, a real phone and real speakers. Levels and tone were measured on rendered audio; nobody has listened yet.

## Review notes

- **Outside `labs/skatepark`:** only the one sentence about the ride in Skatepark's paragraph of `README.md`, which still said that the board does not turn and only the buttons sound.
- **Merged with L4 (#1463):** conflicts in `CMakeLists.txt`, `session.cpp`, `play_tests.cpp` and `presentation_tests.cpp`; both sides are kept in each.
- **No test records a ride or pins a number of one.** All of them pass unchanged on the repaired engine.
- `fly_at`, a rail and a low ledge moved from `trick_tests.cpp` to `ride_helpers.h`, because the new tests use them too.
- Known: with the shadows off, the soft oval under the board does not turn along in a shove-it.
- `src/cards.h` is generated from `docs/cards.md`.

### For the next worker

- **L8, watching:** keep one `BoardTurn` per rider. `RideSound` holds two of the eight tones, so not every rider can have its own.
- **L10, L11:** `RideSound` reads the surfaces of the park when it is made; make a new one with each park.
- **Another sound or level:** every tone stands in a table or a function at the top of `ride_sound.cpp`.

Sessions: [worker](https://claude.ai/code/session_01X7aQDCrwvokQrSqXSX39EB) · [tester](https://claude.ai/code/session_01X7aQDD86WJA6qM37DL5Y4u) · [reviewer](https://claude.ai/code/session_01X7aQDGkJgvuBPAKVsXQDhS) · [orchestrator](https://claude.ai/code/session_01X7aQDCqfnJPRcPDY8nDs5G)

Effort: 118.4k tokens written (≈ 182 pages) · 34.1M read · $12.90 at 2026-12 prices, 00:30 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCrwvokQrSqXSX39EB","role":"worker","written":118400,"read":34079179,"usd":12.9,"model":"opus","at":"2026-12-23T00:30:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
