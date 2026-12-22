# fix(dotio): keep spawning when the enemy table is full

*Pull request [SMB-M87/Kinetra-Lab#1437](https://github.com/SMB-M87/Kinetra-Lab/pull/1437), merged 2026-12-22 from `fix/1411-long-round-spawns`.*

## Problem

Dotio stops spawning in a long round where the player stays around one place. The issue read the cause from the code; it is now measured. An enemy outside the activity area is frozen, but it keeps its slot until it is outside the much larger retained area. Around a player who does not leave, those frozen enemies fill all 666 slots: in minute 9 to 12 on LEGENDARY and in minute 14 to 16 on MEDIUM (eight seeds each). From then on a due spawn finds no slot, and the enemies in play drain away.

A player who keeps moving is not affected: at most 125 slots are ever taken on LEGENDARY and 82 on MEDIUM, and the run is identical before and after.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Who makes room | The enemies farthest from the player that are frozen and outside the activity area; at equal distances the lowest slot | An enemy in play never goes, and neither does a frozen one that the player has just walked back to. The choice draws no random number |
| How much room | As many free slots as a spawn makes attempts (8) | An attempt finds a place only about 30% of the time, and each free slot is one attempt. With one free slot the pace would be about a third of what the difficulty sets |
| When | From the moment a due spawn finds no free slot, until the round ends | Before that moment nothing changes, also not at 1 to 7 free slots, where today's code already makes fewer attempts. Afterwards the room is topped up at every due spawn, so kills do not bring the low pace back |
| Snapshot | It holds the new flag "the table has been full"; `snapshot_version` and the state's version go from 1 to 2 | Without it a restored round (the killcam, a replay's seek) would go on differently. A snapshot saved by an older build is refused with the existing message |
| Replays | `replay_version` stays 1 | See below |

**Old replays.** The rule for `replay_version` is to raise it when the kept replay (`replay-v1-seed-42.txt`) no longer plays right through a deliberate change. It still plays right, so the number stays. An old replay of a round whose table never filled plays exactly as before. One whose table did fill plays right up to that moment; at the next checkpoint (one a second) it diverges, and the replay screen says "This build plays the run differently from … on; it is shown up to there." Raising the number would have refused every old replay for the sake of those few.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A full table keeps the pace of one with room | `spawn_room_tests.cpp`; the 20-minute rounds below | unit; measured |
| Who makes room, equal distances, an enemy in play stays | `spawn_room_tests.cpp` | unit |
| A round whose table never fills is unchanged | `spawn_room_tests.cpp`; the existing golden, fingerprint and kept-replay tests; the moving player below | unit; measured |
| A restored round and a selected enemy | `spawn_room_tests.cpp` | unit |

## What and why

**This makes the end of a long round harder.** A player who stays in one place used to get an ever emptier game after about 10 minutes on LEGENDARY and 15 on MEDIUM. Now the enemies keep coming at the pace of the minutes before, until the round ends.

Closes #1411

Average over minutes 16 to 20, spawns per minute:

| | Before | After | A table of 6000 slots |
| --- | --- | --- | --- |
| LEGENDARY | 2 | 116 | 107 |
| MEDIUM | 6 | 69 | 69 |

The last column is the same game with a table that never fills: the pace the difficulty sets. Its seeds play differently from the start, because the size of the table changes the random draws; that spread explains the difference on LEGENDARY.

Each cell below: **spawns in that minute (lowest-highest seed) / enemies in play / frozen**, the average of seeds 1, 2, 3, 4, 5, 25, 42 and 77.

<details><summary>Every minute of the 20-minute rounds</summary>

**LEGENDARY, a player who stays within a few cells**

| Minute | Before | After | A table of 6000 slots |
| --- | --- | --- | --- |
| 1 | 54 (47-64) / 28 / 0 | 54 (47-64) / 28 / 0 | 58 (47-72) / 33 / 0 |
| 2 | 69 (51-90) / 62 / 4 | 69 (51-90) / 62 / 4 | 58 (45-69) / 56 / 5 |
| 3 | 92 (87-96) / 107 / 18 | 92 (87-96) / 107 / 18 | 83 (74-103) / 93 / 19 |
| 4 | 100 (77-118) / 143 / 52 | 100 (77-118) / 143 / 52 | 100 (82-116) / 137 / 45 |
| 5 | 104 (80-129) / 167 / 105 | 104 (80-129) / 167 / 105 | 108 (95-125) / 154 / 108 |
| 6 | 109 (86-125) / 174 / 178 | 109 (86-125) / 174 / 178 | 119 (96-131) / 181 / 174 |
| 7 | 112 (86-132) / 174 / 262 | 112 (86-132) / 174 / 262 | 105 (78-124) / 175 / 257 |
| 8 | 114 (82-141) / 185 / 339 | 114 (82-141) / 185 / 339 | 109 (81-123) / 183 / 332 |
| 9 | 102 (89-120) / 186 / 412 | 105 (89-125) / 190 / 407 | 107 (71-133) / 181 / 412 |
| 10 | 73 (15-119) / 169 / 475 | 102 (71-127) / 186 / 454 | 117 (97-131) / 198 / 488 |
| 11 | 42 (11-124) / 137 / 528 | 107 (94-124) / 189 / 470 | 114 (82-130) / 204 / 568 |
| 12 | 14 (6-30) / 99 / 567 | 112 (86-119) / 188 / 470 | 104 (81-131) / 196 / 654 |
| 13 | 9 (7-13) / 71 / 595 | 113 (65-129) / 192 / 467 | 103 (85-127) / 190 / 734 |
| 14 | 7 (4-17) / 53 / 613 | 108 (77-121) / 189 / 469 | 108 (90-130) / 198 / 808 |
| 15 | 5 (1-12) / 36 / 630 | 110 (75-124) / 180 / 478 | 113 (91-132) / 199 / 891 |
| 16 | 5 (1-11) / 28 / 638 | 113 (103-139) / 183 / 476 | 106 (92-120) / 206 / 964 |
| 17 | 3 (0-8) / 20 / 646 | 119 (105-140) / 183 / 475 | 107 (85-117) / 201 / 1047 |
| 18 | 1 (0-2) / 15 / 651 | 111 (93-124) / 177 / 482 | 101 (86-121) / 192 / 1128 |
| 19 | 1 (0-4) / 14 / 652 | 113 (87-134) / 175 / 484 | 109 (85-131) / 197 / 1204 |
| 20 | 1 (0-3) / 9 / 657 | 122 (118-131) / 175 / 484 | 109 (65-129) / 202 / 1284 |

**MEDIUM, a player who stays within a few cells**

| Minute | Before | After | A table of 6000 slots |
| --- | --- | --- | --- |
| 1 | 50 (43-55) / 24 / 0 | 50 (43-55) / 24 / 0 | 52 (49-61) / 25 / 0 |
| 2 | 57 (49-65) / 49 / 4 | 57 (49-65) / 49 / 4 | 59 (48-64) / 53 / 3 |
| 3 | 63 (49-73) / 76 / 12 | 63 (49-73) / 76 / 12 | 59 (50-69) / 78 / 12 |
| 4 | 68 (62-77) / 105 / 32 | 68 (62-77) / 105 / 32 | 61 (43-73) / 101 / 29 |
| 5 | 74 (71-81) / 126 / 67 | 74 (71-81) / 126 / 67 | 72 (62-77) / 121 / 62 |
| 6 | 69 (60-77) / 132 / 112 | 69 (60-77) / 132 / 112 | 72 (56-81) / 129 / 108 |
| 7 | 73 (67-77) / 138 / 161 | 73 (67-77) / 138 / 161 | 76 (70-83) / 139 / 156 |
| 8 | 72 (63-84) / 143 / 209 | 72 (63-84) / 143 / 209 | 66 (58-75) / 137 / 207 |
| 9 | 69 (59-78) / 142 / 260 | 69 (59-78) / 142 / 260 | 71 (63-78) / 137 / 261 |
| 10 | 72 (66-78) / 144 / 310 | 72 (66-78) / 144 / 310 | 70 (65-78) / 145 / 304 |
| 11 | 71 (59-77) / 147 / 360 | 71 (59-77) / 147 / 360 | 70 (57-77) / 144 / 357 |
| 12 | 74 (62-80) / 153 / 412 | 74 (62-80) / 153 / 412 | 68 (61-77) / 146 / 405 |
| 13 | 70 (54-81) / 152 / 466 | 70 (54-81) / 152 / 466 | 71 (61-79) / 142 / 462 |
| 14 | 60 (39-75) / 143 / 515 | 67 (53-75) / 148 / 506 | 70 (66-75) / 156 / 503 |
| 15 | 20 (3-60) / 111 / 554 | 67 (59-72) / 146 / 514 | 70 (59-78) / 154 / 557 |
| 16 | 10 (5-18) / 89 / 577 | 69 (48-80) / 148 / 511 | 72 (64-82) / 159 / 605 |
| 17 | 6 (2-13) / 65 / 601 | 71 (52-78) / 151 / 507 | 70 (62-75) / 158 / 657 |
| 18 | 6 (1-9) / 50 / 616 | 65 (54-74) / 143 / 516 | 70 (64-77) / 153 / 713 |
| 19 | 3 (0-7) / 44 / 622 | 66 (55-80) / 140 / 518 | 67 (60-78) / 156 / 760 |
| 20 | 4 (1-6) / 35 / 631 | 72 (63-79) / 142 / 517 | 67 (50-75) / 158 / 808 |

</details>

**How it was measured:** a small program outside the repository drives `dotio::Application` at 60 frames a second in a 1280x720 view. Its player cannot be hurt, shoots the nearest enemy in sight and walks to random points within 4 cells of its start, or, for the moving player, 12 cells further in one direction each time. It counts a spawn when a slot's generation goes up. This player runs out of mana after some minutes and then hardly kills, so the table fills somewhat sooner than for a good player; the issue's agent filled it in minute 12.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/dotio-fixes`). Train step: CI is light, so these local runs are the evidence.

- New suite `spawn_room_tests.cpp`, six cases: the pace of a full table equals that of one with room; who goes, also at equal distances; an enemy in play never goes; nothing goes before the table has been full, nor in the next round; a restored round goes on the same; a selected enemy that goes is no longer selected.
- **On the old code five of the six fail**, the first with 0 spawns in a minute against 120. The sixth, on the restored round, also passes there.
- No expected value of a golden, fingerprint, record or kept-replay test changed.
- Same seed, before against after: all 16 rounds of the moving player have the same counts and the same fingerprint at the end of every minute. The 16 of the staying player have them up to the minute in which the table fills.
- `cmake --build --preset dev`; `ctest --preset dev-fast -j4 -R '^kinetra_dotio|^kinetra_capture:|^kinetra_launcher|^kinetra_smoke:dotio'`: 532 tests passed.
- `cmake --build --preset graphics`; `ctest --preset graphics -L graphics -j4`: 372 tests passed.
- `ctest -L '^(soak|slow)$' -R dotio` in build-dev and build-graphics: 3 tests passed in each.
- `cmake --build --preset asan`; `ctest --test-dir build-asan -R '^kinetra_dotio' -LE '^(soak|slow|graphics)$' -j4`: 276 tests passed.
- `tidy_changed.py`, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` and clang-format: clean.

## Review notes

- What refers to an enemy by slot (the selection, the inspector, passing plans, trails, the pursuit search, feedback) also compares its generation, which goes up at every spawn. A slot can now be reused in the frame its enemy left; a killed enemy's slot already could be.
- The agent's table of #1221 covers rounds of up to 20 minutes and is to be measured again once the train is on `main`. The recorded check table stops at 60 seconds and is unchanged.

### For the next worker

- The wiki's `dotio/maze/Dotio-maze.md` ("What is awake around you") should say that the farthest frozen enemies make room once all 666 slots have been taken.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoLaLt446PrxhqiCF9) · [tester](https://claude.ai/code/session_01PNJvEpYj7ndJHeAXfQ12Zf) · [reviewer](https://claude.ai/code/session_01PNJvEpU93W6mbk7xz6b4mS) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEoLaLt446PrxhqiCF9


---
_Generated by [Claude Code](https://claude.ai/code)_
