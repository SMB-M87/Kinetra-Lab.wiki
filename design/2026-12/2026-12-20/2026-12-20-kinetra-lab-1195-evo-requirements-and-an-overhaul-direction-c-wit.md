# Evo: requirements and an overhaul, direction C with one large world (#1174)

*Pull request [SMB-M87/Kinetra-Lab#1195](https://github.com/SMB-M87/Kinetra-Lab/pull/1195), merged 2026-12-20 from `docs/1174-evo-investigation`.*

## What and why

Closes #1174

An investigation of Evo, with no change under `labs/evo` and nothing built. The user tried the web build on Android on 2026-12-20. They found Evo "only fun as debug and with interaction". They said it needs an overhaul, called the wait at some habitats bad, and said the statistics sit in the middle of a phone's screen. This pull request is the report: what I found, the requirements, the direction the user chose (C: PLAY and LAB) and its steps in order, each as a proposed issue, and which open Evo issues fit, lapse or move. It creates no issue and changes no label or milestone. Whether C's steps enter v0.3.0 is the user's choice. The pictures are in `docs/sketches/1174/`, as the evidence the user answered on.

## Decisions

The user's answers on the form of this pull request, 20:09 UTC on 2026-12-20, literally:

> wachten=Het laadscherm; leuk=Zien hoe een wezen denkt,Ingrijpen met de hand,Een doel,(Other) "er zijn nu allerleimap maar het zou denk ik interessant zijn om een wereld te hebben die groter is waarin alles in voorkomt??? Een groote open world, veel van de habitats voelen te klein namelijk"; richting=C: PLAY en LAB (aanbevolen); statistiek=Alleen op verzoek

| Question | Answer | What follows |
| --- | --- | --- |
| Which wait | The loading screen | The school wait before 8 of the 11 cards; the fix is to remove it, not to shorten it (#841 lapses) |
| What makes Evo fun | Seeing how a creature thinks, acting with the hand, a goal, and one larger open world | All three parts of C are wanted. The larger world is a new requirement (R7) |
| Which overhaul | C: PLAY and LAB, one switch | Built A first: the cuts come before the LAB view |
| Statistics on a phone | Only on demand | A STATS button and a sheet ([picture](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/sketch-phone-statistics-c.png)); nothing on the play screen |

Further decisions of this report:

- The pictures: the six `now-*` pictures show Evo as it is. Five are native captures from a `graphics` build of `origin/main` 7e4a83e under Xvfb at 1280x800, seeds 1 and 7. The phone picture is the web build at 390x844 from #1057's evidence; this container cannot reach the Pages site or the artifact store, and has no Emscripten. The six `sketch-*` pictures are drawn over those captures and marked SKETCH.
- The pictures sit in `docs/sketches/1174/`, outside `docs/media/`, so they are build-free (`needs_build.sh`) and no test reads them.

## Findings

### 1. The wait is the school before 8 of the 11 cards

The launcher has 11 Evo cards. Three of them start at once, because their founders come compiled in: ONE LINE, OPEN WORLD and RIVER (`launcher/src/applications.cpp`, `start_evo`). The other eight first send four founders to school, where Demo, Dotio and i4sim teach them, behind a wait screen (`launcher::SchoolWait`). Those eight are SETTLERS, MEADOW WITH CAMPS, MEADOW, MEADOW WITH HUNTERS, MAZE, MAZE WITH HUNTERS, RIFT and RIFT WITH TOOLS.

- Natively the screen reads AT SCHOOL with a progress bar ([picture](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/now-wait-at-school.png)). In this container it was still waiting at 4 s and done by 10 s.
- On the web the page holds still on *PREPARING EVO*. That took 8.9 s on a CI runner (#841), and a phone is slower.
- A second start with the same seed in the same visit skips the wait, so the wait comes back with every new seed.

The user confirmed this is the wait they meant.

### 2. Direction D is half done, and the old Evo is still all there

The parts of D that are built: the pace (#999), Ada's line with the ladder, name and ring (#1032), night and day (#1048), the river map (#1119) and hunger before the crossing (#1127). D's [*From today's Evo*](https://github.com/SMB-M87/Kinetra-Lab/wiki/Evo-redesign#from-todays-evo) table also lists what goes, and none of that has gone yet:

- the schools and the old worlds;
- the census, flows and chronicle panels;
- DROUGHT, FIRE and HUNTERS as hand tools.

So ONE LINE draws the ladder on top of the old screen ([picture](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/now-one-line-desktop.png)). THEN AND NOW (#1123) has no measured difference yet: generation 1 never crosses.

### 3. "Only fun as debug" points at what the debug view shows

With the debug menu open and a creature chosen, Evo draws its senses' reach, its goal line, its brain at work, and the layers ([picture](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/now-debug-desktop.png)). In play all of that sits behind Shift+Ctrl and a click.

### 4. The statistics sit in the middle of a phone screen by design

#1074's decision 3b puts the Statistics panel across the width above the controls in portrait. On 390x844 that is the band from 47 % to 59 % of the height ([picture](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/now-phone-statistics.png)).

### 5. The habitats are small, and the open world already grows

A habitat is a 64 by 40 meadow ([Evo-habitats](https://github.com/SMB-M87/Kinetra-Lab/wiki/Evo-habitats)), on which the camera shows most of the world at once. OPEN WORLD works differently: it already reveals seeded terrain in squares of 32 units as the camera pans and as creatures travel, and it moves food to where the creatures are. Its tribes carry the names of their habitats, but its terrain does not: there are no maze walls, no rift gate and no river in it. One larger world that holds everything therefore starts from OPEN WORLD's terrain, not from a new world.

## Requirements

| | Requirement | From |
| --- | --- | --- |
| R1 | A card shows its world at once, on a phone too: no school or loading wait | Remark 2, answer "het laadscherm" |
| R2 | What debug shows, a creature's senses, goal and brain and the layers, is reachable in play without a hidden menu, on a phone too | Remark 1, answer "zien hoe een wezen denkt" |
| R3 | The hand acts at any time and its effect shows at once | Remark 1, answer "ingrijpen met de hand" |
| R4 | On a phone the world stays in view: statistics only on demand | Remark 3, answer "alleen op verzoek" |
| R5 | One play screen with the ladder, the world and the hand, without census, chronicle, graph or rows of numbers beside them | D's "Goes" list; remark 2 |
| R6 | A goal: the line's ladder from a child to a village | Answer "een doel" |
| R7 | **New:** one large open world that holds everything, the meadow, maze, rift and river among it, because the habitats feel too small | The user's own answer under "leuk" |

## Direction C, with R7

The same running world has two views, switched by one PLAY / LAB button that keeps the time, the camera and the chosen creature ([picture](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/sketch-direction-c.png)).

- **PLAY** is D with its cuts made ([picture](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/sketch-direction-a.png)): the ladder, Ada's line, a hand of FOOD, WOOD and STONE, and the statistics only on demand.
- **LAB** shows what debug shows today, as the play of that view ([picture](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/sketch-direction-b.png)): tap a creature for its senses, goal and brain, a SEE row of layer buttons, the world's rules as live sliders, and the other hand tools.

**R7 in C: one large open world.** OPEN WORLD's terrain gets regions of the habitats' kinds: meadow, maze walls, a rift with its gate, and a river with its fords. Ada's line starts in a meadow region and finds the river as it spreads. The eight habitat cards return as places in that world, not as small worlds of their own.

- **Cost:** about 3 pull requests. The first is a headless measurement with no window, the second adds the regions to the terrain, and the third changes the launcher and the map. It is the largest new rule of C, but the open terrain, its squares and its food moving already exist.
- **Risks:**
  - Frame time on a phone: more ground and more creatures. The measurement step decides this before anything is drawn.
  - D's pace: a line that spreads over a large world may thin out before FIRE. The same measurement checks FIRE before the first night.
  - THEN AND NOW: it needs one river with two fords, and that river must also be in the large world.
- **Place in the order:** after the cuts (steps 1 to 3) and the first LAB view (step 4), because the cuts remove the cards that become its regions. It also comes before THEN AND NOW and the end screen, so that those are built once, in the world that stays.

## C's steps in order, each a proposed issue

None of these issues exist. The orchestrator asks the user which steps enter v0.3.0. "Seen" means a picture the user has judged ([orchestrate, step 2](https://github.com/SMB-M87/Kinetra/blob/main/.agents/skills/orchestrate/SKILL.md#2-decide-or-ask)).

| # | Proposed issue | Goal in one line | Size | Seen before built | Replaces or absorbs |
| --- | --- | --- | --- | --- | --- |
| 1 | Evo: every card starts at once; the eight school cards leave the launcher | No loading wait: the launcher's Evo page has ADA'S LINE, RIVER and OPEN WORLD, all with compiled-in founders | Small | Not needed: removes cards, adds no screen | Replaces #841 (lapses); #592 lapses |
| 2 | Evo PLAY: one screen with the ladder, the world and the hand; statistics only on demand | Census, flows, chronicle, graph and the text rows leave the play view; a STATS button opens them as a sheet | Medium | Seen: [phone](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/sketch-phone-statistics-c.png) and [desktop](https://github.com/SMB-M87/Kinetra-Lab/blob/2803ec7fdd385b6f24a7305ddd684614f770cfb6/docs/sketches/1174/sketch-direction-a.png), 2026-12-20 | Narrows #1071 to the sheet's content; supersedes #1074's decision 3b |
| 3 | Evo PLAY: the hand of D, FOOD, WOOD and STONE with charges | The play hand holds the three tools of D, each with charges that refill; DROUGHT, FIRE and HUNTERS wait for LAB | Medium (WOOD is a new rule) | Seen: D's mockups, #945, 2026-12-18 | Part of #945; #694 moves to step 5 |
| 4 | Evo LAB: the switch, inspect by tap, and the SEE row | PLAY / LAB in one world; in LAB a tap shows a creature's senses, goal and brain, and the layers are buttons, on a phone too | Medium to large | Needed for the phone: the brain panel at 390 px wide was not drawn; desktop seen 2026-12-20 | Answers R2; #630 and #843 fit as later layers |
| 5 | Evo LAB: the world's rules as live sliders, recorded so a run replays | Food, mutation, hunters and speed change while the world runs, through systems by name; the hand tools of LAB are recorded commands | Medium, `with-kinetra` (Kinetra#424, #426) | Needed for the phone layout of the sliders; desktop seen 2026-12-20 | Absorbs #993; #694's tools go here |
| 6 | Evo: one large open world that holds every habitat | The open world gains regions of meadow, maze, rift and river; Ada's line starts in a meadow region; first a headless measurement of frame time and pace | Large (about 3 pull requests: measurement, regions, launcher and map) | Needed: the large world and its map | Absorbs #579; #632, #642 and #584 lapse in favour of the one world |
| 7 | Evo: THEN AND NOW on the river of the large world | Generation 1's trails beside the latest's, once a measured difference exists across seeds | Medium, measurement first | Seen: D's mockups, #945, 2026-12-18 | Is #1123, moved to the large world's river |
| 8 | Evo PLAY: how a run ends | The end screen with the ladder's times and the family tree, AGAIN and TRY AGAIN | Small to medium | Needed: D describes it but has no picture | Uses #617; #1007 rides along |

**8 proposed steps.** Steps 1 to 3 are A, and can start at once after the user's go. Step 4 waits for its phone mockup. Step 5 also waits for Kinetra#424 and #426.

## Open Evo issues under C

| Issue | Under C |
| --- | --- |
| #841 web school wait | **Lapses**: step 1 removes the wait |
| #592 an exam per habitat | **Lapses**: the schools leave the play |
| #993 workbench contracts | **Absorbed** by step 5, the live rules of LAB |
| #1186 flaky Windows mouse test | **Independent**: a test-only fix (a synthetic motion event instead of a warp), not a step of C; it can go now |
| #945 redesign | Its direction becomes C: D stays as PLAY, with LAB and the large world added |
| #1071 statistics as a picture | Narrowed by step 2: placement is decided (on demand); only the sheet's form stays open |
| #579 a world that grows by regions | Absorbed by step 6 |
| #1123 THEN AND NOW | Step 7 |
| #694 more hand tools | Moves to step 5 (LAB's hand) |
| #617 family tree, #1007 print_ladder text | Step 8 |
| #630 zoom to the brain, #843 density layer, #615 send your own creature | Fit LAB, after step 5 |
| #641 stages of civilization, #637 births and deaths in sight, #822 feedback effects, #1148 impact row | Fit; no step of their own |
| #632, #642, #584 (layers micro to macro, multiverse, dark matter) | Lapse: one large world in place of many |
| #580 to #583, #635, #638 to #640, #645, #647, #673, #481 | Stay later |

## Verification

Risk level: Docs (`tools/verify/verify_impact.py`: every path is build-free under `needs_build.sh`).

- `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
- `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places.
- `python3 external/Kinetra/tools/check_comments.py --root . --base origin/main`: clean.

## Review notes

### For the next worker

- The live site and the Actions artifact store are blocked from a cloud container. For pictures of Evo as it is, build `--preset graphics --target kinetra` (about 4 minutes on 4 cores, cold) and capture under Xvfb with `import -window root`. The window is 1280x800 and centered, so use a 1920x1080 screen and crop. `xdotool` (apt) clicks and sends Shift+Ctrl for the debug menu. `--habitat` takes kebab names (`one-line`, `open-world`).
- Touch controls only show after a finger touches, so a native capture is never the phone layout. #1057's web captures are the phone evidence.
- Pictures for a form go under `docs/sketches/<issue>/`, not `docs/media/` or a top-level folder. Anything outside `docs/` and Markdown makes CI run the full build (`tools/release/needs_build.sh`).

Sessions: [worker](https://claude.ai/code/session_01PNJvEpxuQvMmW4mkiGqR72) · [orchestrator](https://claude.ai/code/session_01PNJvEkJZiZxN7g6V1k5yRi)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
