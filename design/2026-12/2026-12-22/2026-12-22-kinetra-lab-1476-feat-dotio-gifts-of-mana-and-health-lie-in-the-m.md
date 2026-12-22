# feat(dotio): gifts of mana and health lie in the maze's dead ends

*Pull request [SMB-M87/Kinetra-Lab#1476](https://github.com/SMB-M87/Kinetra-Lab/pull/1476), merged 2026-12-22 from `feat/478-pickups`.*

## Problem

Nothing in Dotio's maze is worth a detour: mana and health come only from waiting and from kills. #478 puts gifts in the maze. This is step 1 of the plan in #1429: the gift itself, its first source (the dead ends), its look, and the new versions of the replay and the snapshot.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What a gift gives | Mana +30 or health +25, up to the player's most; a touch takes it. With that bar full it stays lying | The plan; mana refills by itself, so a player who explores would else use up most gifts for nothing |
| Which dead ends | Every open cell with one way out, by `kinetra::dead_end_length` over the maze's own cells in absolute coordinates | So a gift does not depend on the window that is loaded |
| What lies there | 4 of 9 mana, 2 of 9 health, 3 of 9 nothing, drawn from the seed and the cell with a random stream of its own | Two thirds hold a gift, a third of those health. The maze and the spawns stay as they were |
| The empty ends | `dead_end_at()` answers for any cell: no dead end, or one with its gift or without | Step 4 puts its cages in the empty ones |
| A taken gift | Its cell is kept for the round, also in the snapshot; the next round lays it again | It must not come back when its part of the maze loads again |
| When in a tick | A system of its own, TAKE GIFTS, after the crates and before the bolts and arrows | Health taken in a tick counts against an arrow in that tick |
| Debug menu | TAKE GIFTS has no row | The sketch adds no control |
| Look | Option B of the sketch. The full ring is drawn as two stacked discs | Kinetra has no public ring with a width; the part of a ring that shows time left (step 2) belongs there |
| Text of a pickup | `+30 MANA` or `+25 HEALTH` above the place of the gift, for one second, in the gift's color. In calm it stands still at once, with a steady ring | The highlight outline of the big texts made these small letters hard to read on a phone, so they keep their black outline in calm |
| Explain cards | One for each kind, under the crates and bodies that can stand on a gift | Everything Dotio draws answers to `?` |
| `observe` | `gifts`, each with `kind`, `x`, `y` and `radius`, within 32 units (8 cells) of the player | Just past the edge of a 1280 wide window |
| A gift that runs out | `Gift` has `lasts` and `ticks_left`, stored in a snapshot and moved with the window; nothing counts down yet | Room for step 2 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each kind, its cap, the reach, a dead player, one tick of the game | `pickups_tests.cpp` in `kinetra_dotio_tests` | Targeted |
| Same seed, same gifts; another seed, others; the shares; no dependence on the window; taken stays taken until the next round | the same | Targeted |
| The maze and the spawns are those of before | the recorded terrain hashes and seeded runs in `dotio_tests.cpp`, whose values did not change | Targeted |
| Snapshot, killcam and replay with gifts, also after a jump back over a pickup; older versions refused | `kinetra_dotio_snapshot_tests`, `kinetra_dotio_replay_tests` | Targeted |
| `observe` names the gifts near the player | `kinetra_dotio_control_tests` | Targeted |
| The pulse and the text, and their calm form | `kinetra_dotio_feedback_tests` | Targeted |
| Shown at 1280×720 and 390×844, calm or not, mana and health with different shapes, and in 2D, 2.5D and 3D | `kinetra_dotio_presentation_tests` | Full |
| Mana and health told apart under every color vision | `kinetra_lab_palette_tests` | Targeted |

## What and why

Part of #478

Two of three dead ends now hold a gift: mana, or health in one of three. Walk over it and you have it, with a pulse and a text that says what you got. Kills give what they gave before.

The first commit moves `external/Kinetra` from d8316830 to 5ca6725a9b1b258533ec76ef82c4a1ec46741912, on Kinetra's `main`, for `dead_end_length`. With only that commit, Dotio's recorded runs and the agent's check were still equal to their recordings.

`replay_version` goes from 1 to 2, and the snapshot's `state_version` and `snapshot_version` from 2 to 3. A replay file of before is refused with the existing message when it is opened; the REPLAYS list leaves a kept one out without a word, as it did for any file it cannot read.

**Recorded again, and why**

| File | Why | What changed |
| --- | --- | --- |
| `labs/dotio/tests/data/replay-v2-seed-42.txt` (was `replay-v1-…`) | New replay version, and the fingerprint now holds the gifts and one more system | The version and the fingerprints |
| `labs/dotio/tests/records/hard-11.run` | The same fingerprint | Only fingerprints |
| `labs/dotio/agent/check.jsonl` | The same fingerprint | Only fingerprints: every round lasts as long and has as many kills as before. This check plays its own fixed seeds, 1001 to 1004; nothing was measured or tuned on them |

`standard.recording.csv` and the recorded hashes in `dotio_tests.cpp` still hold, so they are untouched.

**The agent** (rules policy, seeds 2001–2032, cap 600 s; median / 10th percentile / rounds that reached the cap)

| | MEDIUM | HARD |
| --- | --- | --- |
| Today, in the plan and measured again on the base | 600 / 267.2 / 27 | 50.2 / 32.1 / 1 |
| With this change | 600 / 267.2 / 27 | 50.2 / 32.1 / 1 |

Measured again on `7f5566e3`, after the change that leaves a gift lying at a full bar: the same medians, 10th percentiles and capped rounds. Before that change the rounds were also compared and were equal one by one. The agent does not look for gifts: in these 64 rounds it took one, on MEDIUM, and that changed no result. So these numbers say that nothing else moved; they say nothing about how much the gifts help a player who explores.

## Release video

- **Title card** Gifts in the dead ends
- **Plain narration** A dead end used to be a mistake. Now it may hold something: blue gives you mana, red gives you health.
- **Programmer narration** The seed and the cell alone decide what lies there, so the maze can unload a corridor and lay the same gift again, unless you took it.

## Verification

Level Full, base `integration/dotio-features`; a train step gets only CI's light checks, so this is its build evidence.

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `--preset graphics`, every target | no warnings |
| `ctest --preset dev -R …`, the list of `verify_impact.py`, slow tests included | 943 of 943 pass |
| `ctest --preset dev-fast`, all labs | 3048 of 3069 pass at first. The 21 of `kinetra_i4sim_pressure` failed because my build set `CCACHE_BASEDIR`: that makes `__FILE__` relative, and these tests find their scenarios with it. Built again without it, 21 of 21 pass |
| `ctest --preset graphics -L graphics`, all labs | 471 of 471 pass |
| Kinetra at the new commit, the list of `verify_impact.py` | dev 1778 of 1778, graphics 326 of 326 pass |
| `kinetra_bench run labs/dotio/experiments/standard.json --recorded …` (Release) | every run equals the recording, again on `7f5566e3` |
| `tidy_changed.py`, clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `make_cards.py --check` | clean |
| Each new rule taken out once: cap, reach, seed, window, taken cells, shares, dead player, next round, shift, tick system, both parts of the snapshot, reach of `observe`, pulse text, replay version, drawing, shapes, drawn text | its test fails each time |

After the last commit (a gift stays lying while its bar is full) Dotio's suites ran again: dev 564 of 564, graphics 664 of 664 of Dotio's selection. The second commit of tests only changes two lines that clang-tidy named; the replay and graphics cases of the gifts ran again after it. I looked at the drawn game at 1280×720 and 390×844, in every view, calm and not.

After the review, on `d73653b2` (explain cards): `^kinetra_dotio_explain:` 45 of 45, its new test seen failing without the registration; `kinetra_dotio_graphics` and `kinetra_smoke:dotio` 168 of 168; clang-tidy on the changed files, `make_cards.py --check`, `check_docs.py`, `check_comments.py` and `check_math.py` clean. The other suites did not run again.

The tester ran Dotio's and the palette's dev tests (344 of 344, slow ones included) and Dotio's graphics and smoke tests (168 of 168) on `7f5566e3`.

Not run: `ci`, `headless`, the sanitizers, the web and Windows.

## Review notes

- Laying the gifts costs about 1.1 ms in Release, each time the window moves (16 cells or more), beside about 2 ms for new terrain.
- A pickup of mana plays the existing pickup sound, because that sound listens for a jump of mana; a pickup of health is silent. No sound was added.
- A crate can start on a dead end, by estimate in one of about 800 chunks; that gift then lies under the crate.
- `observe` does not name the player's mana, as before.
- For the wiki, after the train: gifts on Dotio's playing page, and TAKE GIFTS in the list of a tick's systems.

### For the next worker

- Step 2 drops a gift with `Simulation::add_gift()`. It must count `ticks_left` down, put it in the fingerprint, and drop gifts that fall outside the window.
- The ring that runs out needs a part of a ring with a width in Kinetra first: `draw_ring` in `effects.cpp` is private and always whole.
- The agent cannot tune the dead ends, since it hardly takes a gift.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1) (step built by a subagent) · [tester](https://claude.ai/code/session_01PNJvEnMsCydVSRfeFHEaZ6) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1

---
_Generated by [Claude Code](https://claude.ai/code)_
