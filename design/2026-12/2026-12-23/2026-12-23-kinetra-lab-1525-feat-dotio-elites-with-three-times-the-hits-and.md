# feat(dotio): elites, with three times the hits and a large gift

*Pull request [SMB-M87/Kinetra-Lab#1525](https://github.com/SMB-M87/Kinetra-Lab/pull/1525), merged 2026-12-23 from `feat/479-elites`.*

## Problem

Every enemy of a difficulty is as strong as the next one, so a round has no enemy to watch out for. This is step 3 of the plan in #1429, the elites of #479. The hunter is a later step.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How many are elite | A share of the new enemies that grows in a straight line over the first five minutes and then stays: EASY 1% to 4%, MEDIUM 2% to 8%, HARD 3% to 10%, LEGENDARY 4% to 12% (`first_elite_share`, `later_elite_share`) | The plan's start values; the first measurement met the aim, so they stay |
| What an elite is | 3 times the difficulty's hits, 1.4 times the radius (28), and else an enemy as the others: it charges only with its last hit, and today's kill bonus stays | The plan |
| The draw | One number from a stream of its own, `RandomStreams::elites`, after a place for the new enemy is found | The maze, the spawns and the enemies' choices of a seed keep their numbers |
| A place that comes free | Is drawn again, so an elite's place can hold an ordinary enemy next | "An enemy that respawns draws again" |
| Touching the player | At the sum of the two radii. It was twice the enemy's own, the same for an ordinary enemy | An elite would have touched 8 units too early |
| Where an elite appears | At the place where an ordinary enemy would. Its whole body is still off the screen | Another place would move the spawns of a seed |
| What it leaves | Always a large gift for 15 s, instead of the chance of an ordinary kill: `+60 MANA`, or one time in three `+50 HEALTH`. Drawn and taken 1.4 times as large | The plan; the kind is drawn as for other gifts |
| The look | Option A of the sketch: a gold ring and a dot per hit. Hits left are gold and large, spent ones gray and about half as wide, so the count does not rest on color. In 2.5D and 3D they stand at the top of the body, where neither the body nor a wall hides them. The gray is lighter than in the sketch | Read at 12 dots, on a desktop and on a phone |
| Explain cards | One for the elite, around the card of its state, which stays on the body; one for the large gift | A player still finds what the enemy is doing |
| The ring of a hit, a kill or a pickup | As large as its enemy or gift | On an elite, the ring of an ordinary hit began inside its body |
| The hit sound and a replay's hit marks | From the moments of the round (`player_hit`, and `death` for the marks) instead of the loss of health in a frame | A health gift in the same frame hid the hit. The replay's format does not change: the marks are written while the round is played |
| Menu text of a difficulty | "each down in 3 hits" is now "most down in 3 hits" | Not true for an elite |
| Debug menu | No row; HITS also counts for an elite, times 3, from its next spawn | The plan |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The shares per difficulty, their growth, and that new enemies follow them | `elites_tests.cpp` in `kinetra_dotio_tests` | Targeted |
| Hits and size on every difficulty; drawn again at a new spawn, kept at a reset; HITS in between | the same | Targeted |
| Same places, fear and heading of new enemies with only elites and with none; none appears on the screen | the same | Targeted |
| Without elites the recorded runs of step 2 | `dotio_tests.cpp`, with the hashes of step 2 | Targeted |
| Touch, the charge with the last hit, a corridor with corners, passing an ordinary enemy in one | `elites_tests.cpp` | Targeted |
| The large gift: always, its kinds, time, amount, reach, emergency aid beside it, none after death | the same | Targeted |
| Snapshot, fingerprint, replay with elites and their gifts; a hit and a health gift in one frame | `kinetra_dotio_snapshot_tests`, `kinetra_dotio_replay_tests` | Targeted |
| `observe` names the elites and the reach of a large gift | `kinetra_dotio_control_tests` | Targeted |
| A copy of a run and a branch of the look-ahead hold the elites, their size and hits, the large gifts and the next draws; new dice draw anew | `kinetra_dotio_snapshot_tests`, `kinetra_dotio_control_tests` | Targeted |
| Rings, text, cards, colors under every color vision | the feedback, explain and palette suites | Targeted |
| The ring and the dots at 12 hits, spent ones smaller, at 1280×720 and 390×844 and in every view, also beside a gift; the size of a large gift; the hit sound | `kinetra_dotio_presentation_tests` | Full |

## What and why

Part of #479


Now and then an enemy is elite: larger, with a gold ring and a dot for every hit it can still take, three times as many as the others. More of them come as a round lasts longer. Beating one always leaves a large gift.

Steps 1, 2 and 6 (#1476, #1493, #1488) and Lab `main` b123e145 with the look-ahead agent (#1392) are in the train and in this branch. This branch records Kinetra 69a6189c, the commit the train records.

`replay_version` and the versions of the snapshot stay those of step 1: they are not on `main` yet.

**Recorded again, and why**

| File | Why | What changed |
| --- | --- | --- |
| `labs/dotio/agent/check.jsonl` | An elite came in 8 of the 17 rounds | Against the train: EASY 1003, MEDIUM 1002 and 1003, HARD 1001 to 1003, LEGENDARY 1002 and 1003, all with the rules; LEGENDARY 1002 now takes 46.7 s instead of 51.9 s. The round of the look-ahead holds. This check plays its own fixed seeds 1001 to 1004; nothing was measured or tuned on them |
| `labs/dotio/experiments/standard.recording.csv` | Elites come in the experiment's rounds | 46 of 48 runs. Kills over 12 seeds of 3 minutes go from 628 / 575 / 431 / 318 to 616 / 559 / 409 / 303, deaths from 0 / 50 / 124 / 195 to 0 / 52 / 119 / 192 (EASY to LEGENDARY) |
| Three hashes in `dotio_tests.cpp` | Elites in the runs on HARD | Seeds 42, 7 and 8; the first has 17 restarts instead of 16. The hash on MEDIUM holds |

With the draw of an elite off in the code, the files without elites hold. On the train with the look-ahead (e468becb), `kinetra_dotio_agent_check` plays all 17 episodes equal and the standard experiment says "Every run equals the recording". On step 2, the kept replay and the hashes passed too. The hashes of step 2 stay in `dotio_tests.cpp` as a test without elites.

Not changed: `replay-v2-seed-42.txt` and `hard-11.run`. No elite comes in those runs, and the fingerprint only grows by an elite or a large gift that is there.

**The agent** (rules policy, seeds 2001–2032, cap 600 s, LEGENDARY 1200 s; median / 10th percentile / rounds that reached the cap)

| | EASY | MEDIUM | HARD | LEGENDARY |
| --- | --- | --- | --- | --- |
| Today, in the plan | not in the plan | 600 / 267.2 / 27 | 50.2 / 32.1 / 1 | 17.0 / 13.2 / 0 |
| Step 2 | 600 / 600 / 32 | 600 / 267.2 / 27 | 53.4 / 31.8 / 1 | 17.7 / 13.2 / 0 |
| With this change | 600 / 600 / 32 | 600 / 228.9 / 25 | 50.9 / 31.0 / 1 | 18.6 / 13.7 / 0 |

The aim after all steps is HARD's median within 20% of 50.2 s and MEDIUM with at least 24 rounds at the cap. Both hold; MEDIUM has one round to spare before the hunter.

These rows are from before #1392. On EASY, MEDIUM and HARD they still hold: the committed weights leave the new levers unused on MEDIUM and HARD, and this head plays the 128 seeds below there exactly as 33a0eb84 did. LEGENDARY got new weights: 37.4 / 27.1 / 0 on this head.

On four times as many seeds (2001–2128, cap 600 s), on 630101d3:

| | HARD | MEDIUM |
| --- | --- | --- |
| The train without elites, e468becb | 52.0 / 30.2 / 5 | 600 / 600 / 118 |
| With this change | 45.7 / 27.5 / 2 | 600 / 392.1 / 111 |

So elites make both a little harder: on HARD 48 of the 128 rounds end sooner, 28 later and 52 are the same. The aim still holds: HARD is 9% under 50.2 s, and 87% of the MEDIUM rounds reach the cap (24 of 32 is 75%).

## Release video

- **Title card** Elites
- **Plain narration** A gold ring means trouble: an elite takes three times the hits. Count the dots, and pick up the large gift it leaves.
- **Programmer narration** Who becomes an elite is drawn from a random stream of its own. Switch elites off, and every recorded run of before still matches.

## Verification

Risk level: Full (`verify_impact.py --base origin/feat/478-gift-sources`). A train step gets only CI's light checks, so this is its build evidence, on the head with step 2 at 93b42ed2 and the ghost (#1488) merged in. Built against Kinetra 154bdabc77741e69958b5b936c7f7e213f5dd41a, which the branch recorded then.

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `--preset graphics`, the targets of `verify_impact.py` | no warnings |
| `ctest --preset dev`, the list of `verify_impact.py`: Dotio, the palette, the other labs' explain cards, `kinetra_verify_impact` | 1033 of 1033 pass |
| `ctest --preset graphics -L graphics`, the list of `verify_impact.py` | 180 of 180 pass |
| `kinetra_bench run labs/dotio/experiments/standard.json --events --recorded …` (Release) | every run equals the new recording |
| `tidy_changed.py`, clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `make_cards.py --check` | clean |
| Each new rule taken out or changed once, 35 times: growth, random stream, hits, size, touch, spawn place, gift, snapshot, fingerprint, `observe`, cards, marks, rings, text, sound, replay marks | a test fails each time; the spawn place went unnoticed at first, and its test now moves the player before the second look |

I looked at the drawn game at 1280×720 in 2D, 2.5D and 3D, and at 390×844.

After the tester (8 tests) and with the train merged in (507948de: steps 1, 2 and 6, Lab `main` eba51778, Kinetra 69a6189c), on `33a0eb84`: `ctest --preset dev` on Dotio, the palette, the explain, control, record and file picker suites 1151 of 1151; `kinetra_dotio_graphics` and `kinetra_smoke:dotio` 186 of 186; the standard experiment equals its recording; the static checks clean. clang-tidy did not run again after that merge.

After the review and with the train at e468becb (Lab `main` b123e145, Kinetra 69a6189c), on `630101d3`:

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `--preset graphics`, the targets of `verify_impact.py --base origin/integration/dotio-features` | no warnings |
| `ctest --preset dev`, its list | 1206 of 1206 pass |
| `ctest --preset graphics -L graphics`, its list | 192 of 192 pass |
| `ctest --test-dir build-graphics`, `kinetra_dotio_bench_soak` and `_standard` (Release) | 2 of 2 pass |
| `tidy_changed.py`, clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `make_cards.py --check` | clean |

Not run: Kinetra's own suites (Kinetra is unchanged here), `ci`, `headless`, the sanitizers, the web and Windows.

## Review notes

- Two elites are too wide to pass each other in a corridor of one cell (56 + 56 against 100), so two that meet head-on there stand stuck and close it (the tester's finding). An elite and an ordinary enemy pass. Accepted because a player will seldom meet one. The reviewer measured it with the shares as shipped, seeds from 9000, and a player who walks, shoots and is healed every frame:

  | | MEDIUM | HARD | LEGENDARY |
  | --- | --- | --- | --- |
  | Minutes played | 120 | 120 | 120 |
  | Two elites in contact for 10 s or longer | 2 times | 8 times | 12 times |
  | Longest contact | 63.8 s | 51.2 s | 46.9 s |
  | Two ordinary enemies in contact for 10 s or longer | 0 times | 0 times | 2 times |

  In a second run on HARD and LEGENDARY, 1 of 19 such contacts came on screen (for 7.2 s), and none began before 239 s. The agent's median round is far shorter: 45.7 s on HARD (128 seeds) and 37.4 s on LEGENDARY (32 seeds, with the weights of #1392).
- An elite next to a crate that was pushed to within 52 units of its cell appears 2 units over it, and the crate gives way on the next tick. Another place would have moved the spawns.
- `observe` answers `elite` per enemy, beside the `hits` left that #1392 added. This change touches no weight or policy of the agent.
- A branch of the look-ahead needed no fix: `Simulation::copy()` copies every member, so the elites, their size and hits, the large gifts and the elites' random stream come along. Two tests now keep that.
- The two sound cases that lowered the player's health by hand now shoot an arrow, because the sound follows the hit.
- For the writer, after the train: elites and the large gift on Dotio's playing page; `Dotio-combat` (the hits per enemy); `Dotio-enemies` ("every enemy there has one hit left from the moment it appears", on EASY); `Dotio-agent-channel` (`elite` in `observe`).

### For the next worker

- `Enemy::set_elite` and `restore_hits` are the place for a third strength: a hunter with 6 times the hits needs a size and a factor of its own there, in the snapshot and in `draw_elite_marks`.
- `drop(kind, at, true)` leaves the large gift, also for the hunter.
- With both shares at 0, the recordings of step 2 hold; `dotio_tests.cpp` keeps that as a test. A new kind of actor can be proven in the same way if the fingerprint grows only when one is there.
- A corridor is 100 wide. An enemy wider than 60 cannot pass an ordinary one (40) there, and one wider than 44 cannot pass an elite (56). A hunter comes towards the player, so a stuck one would be seen more often than two stuck elites.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1), step built by a subagent · [tester](https://claude.ai/code/session_01PNJvEozMhAmDKjbjL1m2mp) · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo) · [manager 2](https://claude.ai/code/session_01PNJvEonvcro82aWiA7sjkG) · [reviewer](https://claude.ai/code/session_01PNJvEpXxUi3xiiUMEMpoN3)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1


---
_Generated by [Claude Code](https://claude.ai/code)_
