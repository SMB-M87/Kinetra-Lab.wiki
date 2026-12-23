# feat(dotio): gifts from kills, cracked crates and emergency aid

*Pull request [SMB-M87/Kinetra-Lab#1493](https://github.com/SMB-M87/Kinetra-Lab/pull/1493), merged 2026-12-23 from `feat/478-gift-sources`.*

## Problem

Step 1 (#1476) laid gifts in the maze's dead ends. A player who fights still finds nothing new: an enemy that falls, a crate and an empty mana bar give what they always gave. This is step 2 of the plan in #1429: the other three sources of a gift, and the time a dropped gift has left.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A gift from a kill | `DifficultySettings::kill_gift_chance`: EASY 30%, MEDIUM, HARD and LEGENDARY 25%, on top of today's kill bonus | The plan's start values; the measurements below give no reason to change them |
| How long a dropped gift lies | 900 ticks, 15 s of game time. `ticks_left` counts down in TAKE GIFTS, after the player's touch, so the gift can be taken on its last tick. It also runs out after the player's death | The world goes on behind the end screen, so the gift does too |
| Outside the loaded window | A dropped gift goes; one of a dead end is laid again by the seed | The plan |
| Which crates break | One of three, by a random stream of the seed and the crate's cell. The same stream picks the gift: two of three mana, one health | It does not depend on the window, and every crate stays where it was |
| How a cracked crate breaks | At the player's second bolt. The first one pushes it, as before. Arrows and bolts after the player's death only push | "Two bolts of the player" |
| A broken crate | Comes back only where the floor is loaded and open; stays away until the next round, also when its part of the maze loads again. A crate that left the loaded maze comes back whole | As a taken gift; without it, walking away and back would make gifts |
| "4 to 6 cells away, reachable on foot" | The walking distance along open floor, with Kinetra's `DistanceField`. No crate and no other gift lies there | A place 4 cells away behind a wall can be a long walk |
| Mana under 10 for 8 s | 480 ticks in a row, read after the shot of the tick | A bar that nobody shoots from is past 10 again in less than 2 s, so aid reaches a player who keeps firing on an empty bar |
| No place for aid | The 8 s start again | Else the search would run on every tick |
| Random numbers | One new stream, `RandomStreams::gifts`, for the chance and kind of a kill's gift and the place of aid | The maze, the spawns and the enemies' choices keep their numbers |
| Several gifts taken together | One text above the last one: a line per kind, equal kinds added up (`+60 MANA`, above it `+25 HEALTH`). A gift taken while the text shows joins it and starts its second again | Found by step 1's tester: only the last text showed. With dropped gifts this happens often |
| The look | Option B of the sketch: cracks and a small mark of what is inside (a diamond, or a cross for health). The ring is Kinetra's `Solids::ring`, also for the gifts of dead ends, so the floor shows between ring and disc | The plan |
| Explain cards | A card of its own for the cracked crate; the gifts' cards say that a dropped one runs out | Everything Dotio draws has a card |
| Debug menu | No row for the chance | The sketch adds no control |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The chance per difficulty over 6000 kills each, the kinds, the place, the bonus that stays; none without a kill or after death | `pickups_tests.cpp` in `kinetra_dotio_tests` | Targeted |
| A dropped gift ends on its tick, alive or dead, and can be taken on the last one; gone outside the window | the same | Targeted |
| The share of cracked crates and their kinds; two bolts, no arrows; whole crates never break; a broken one stays away until the next round | the same | Targeted |
| Aid: its conditions, the 45 s, the new round, the walking distance, crates, walls, no room, a dead player | the same | Targeted |
| The crates of a seed lie where they lay; a run with a gift from every kill and one with none have the same enemies, kills and crates | the same, and the recorded terrain and runs in `dotio_tests.cpp`, unchanged | Targeted |
| Snapshot, fingerprint, killcam and replay with these gifts, struck and broken crates and the wait for aid | `kinetra_dotio_snapshot_tests`, `kinetra_dotio_replay_tests` | Targeted |
| Several gifts at once | `kinetra_dotio_feedback_tests`, and drawn at both sizes | Full |
| The ring runs out clockwise from the top over the floor; a cracked crate, at 1280×720 and 390×844 and in every view | `kinetra_dotio_presentation_tests` | Full |
| The cards | `kinetra_dotio_explain_tests` | Targeted |

## What and why

Closes #478

**Merges after Kinetra's train `integration/engine-next`**: this branch records Kinetra 154bdabc, the merge of SMB-M87/Kinetra#832 (`Solids::ring`) into that train, which is not on Kinetra's `main` yet.

A fallen enemy sometimes leaves mana or health where it fell. One of three crates shows cracks and a small mark: two bolts break it and its gift lies there. Who keeps firing on an empty mana bar for 8 s gets one mana gift a short walk away, at most once in 45 s. All three are gone after 15 s, and the ring shows how much of that is left.

`replay_version` and the versions of the snapshot stay those of step 1: they are not on `main` yet.

**Recorded again, and why**

| File | Why | What changed |
| --- | --- | --- |
| `labs/dotio/tests/data/replay-v2-seed-42.txt` | The fingerprint now holds the time a gift has left and the wait for aid, and kills leave gifts | Fingerprints |
| `labs/dotio/tests/records/hard-11.run` | The same fingerprint | Fingerprints, and one idle frame less before the first command |
| `labs/dotio/agent/check.jsonl` | The same fingerprint; in one of 16 rounds the player walked over a dropped gift | Fingerprints; HARD seed 1004 now lasts 32.3 s instead of 31.3 s. This check plays its own fixed seeds 1001 to 1004; nothing was measured or tuned on them |
| `labs/dotio/experiments/standard.recording.csv` | The experiment's player shoots and walks, so it takes gifts of kills and cracked crates | 35 of 48 runs. Kills over 12 seeds of 3 minutes go from 653 / 545 / 425 / 323 to 628 / 575 / 431 / 318, deaths from 0 / 55 / 114 / 192 to 0 / 50 / 124 / 195 (EASY to LEGENDARY). With the dropped gifts and cracks switched off in the code, every run still equalled the old recording |

The recorded hashes in `dotio_tests.cpp` still hold.

**The agent** (rules policy, seeds 2001–2032, cap 600 s, LEGENDARY 1200 s; median / 10th percentile / rounds that reached the cap)

| | EASY | MEDIUM | HARD | LEGENDARY |
| --- | --- | --- | --- | --- |
| Today, in the plan | not in the plan | 600 / 267.2 / 27 | 50.2 / 32.1 / 1 | 17.0 / 13.2 / 0 |
| 25% of kills give 30 mana, in the plan's probe | | | 59.8 / 32.2 / 5 | 17.0 / 13.2 / 0 |
| With this change | 600 / 600 / 32 | 600 / 267.2 / 27 | 53.4 / 31.8 / 1 | 17.7 / 13.2 / 0 |

HARD rises less than in the probe, because the agent does not walk to a gift: it takes only what lies on its way. The start values stay.

## Release video

- **Title card** Gifts where you fight
- **Plain narration** Enemies can leave a gift when they fall, and a cracked crate breaks after two hits. Be quick: the ring shows how long it lasts.
- **Programmer narration** Gifts draw from a random stream of their own, so every wall, crate and enemy of a seed stays exactly where it was.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/dotio-features`). A train step gets only CI's light checks, so this is its build evidence. Built against Kinetra 154bdabc77741e69958b5b936c7f7e213f5dd41a, the commit the last commit of this branch records.

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `--preset graphics`, the targets of `verify_impact.py` | no warnings |
| `ctest --preset dev`, Dotio's suites and the palette | 538 of 538 pass |
| `ctest --preset dev`, the control, record and file picker suites of the other labs, and `kinetra_verify_impact` | 91 of 91 pass |
| `ctest --preset graphics -L graphics`, the list of `verify_impact.py` | 173 of 173 pass |
| `kinetra_bench run labs/dotio/experiments/standard.json --recorded …` (Release) | every run equals the new recording |
| `tidy_changed.py`, clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `make_cards.py --check` | clean |
| Each new rule taken out or changed once, 34 times: chance, kinds, crates, aid, running out, window, random stream, fingerprint, snapshot, ring, cracks, texts | a test fails each time; the replay test did not notice one at first and now jumps back to a moment with a gift in the world |

I looked at the drawn game at 1280×720 in 2D, 2.5D and 3D, and at 390×844.

After the tester (7 tests) and with the ghost (#1488) merged in, on `93b42ed2`: `ctest --preset dev` on Dotio's suites, the palette, the saved settings and `verify_impact` 587 of 587; `kinetra_dotio_graphics` and `kinetra_smoke:dotio` 175 of 175; the standard experiment equals its recording (run before the merge of the ghost, which changes no rule); `tidy_changed.py`, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py` clean.

Not run: Kinetra's own suites (Kinetra's train tests that commit), `ci`, `headless`, the sanitizers, the web and Windows.

## Review notes

- Finding a place for aid takes about 3 ms in Release, at most once in 45 s, and once in 8 s when no place is free.
- `observe` names the dropped gifts as it names those of dead ends, without the time left, and still names no crates.
- A pickup of health is still silent, and a broken crate makes no sound of its own. No sound was added.
- `initialize` now clears the crates of an earlier round first; a second call with another seed kept them.
- For the wiki, after the train: the four sources on Dotio's playing page, and the crate that breaks.

### For the next worker

- `Projectiles::update_bolts` returns where enemies fell and which crates broke; `Simulation::update_bolts` turns that into gifts. An elite or a hunter that always leaves a gift goes through `Pickups::drop`.
- `RandomStreams::gifts` is the stream for a chance of an elite's gift. Draw once per statement.
- `BoltHits::fallen` holds places only. Give it the enemy's kind when an elite's gift differs.
- `Crates::strike` counts only the player's bolts. An ally that shoots bolts through `Projectiles` breaks crates too.
- `drop()` always takes 15 s; a gift that stays lies through `add_gift` with `lasts` 0.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1), step built by a subagent · [tester](https://claude.ai/code/session_01PNJvEmkgNACDnLBVPcbfYA) · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1

---
_Generated by [Claude Code](https://claude.ai/code)_
