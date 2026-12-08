# feat(capture): vertical shorts for X and YouTube Shorts, short 01 first

*Pull request [SMB-M87/Kinetra-Lab#657](https://github.com/SMB-M87/Kinetra-Lab/pull/657), merged 2026-12-08 from `ccr-0a1a47df-wwn4zb`.*

## What and why

Ten short vertical videos for X and YouTube Shorts, posted one by one in the week of 14 December, that bring viewers to the repository and its release `v0.2.0`. This pull request adds the pipeline under [tools/capture/shorts](https://github.com/SMB-M87/Kinetra-Lab/blob/ccr-0a1a47df-wwn4zb/tools/capture/shorts/README.md) and all ten shorts: 01 first, and 02 to 10 in its style once the user had approved the style and their hooks.

It builds on the video of `v0.2.0` instead of starting a second pipeline: its `director.patch` films Evo, its `speak.py` speaks the lines with the same Kokoro voice (`af_heart`), and the edit imports its fonts (Inter, JetBrains Mono), colors, label helpers, timeline rules and `music.py` score. New are the upright frame, burned-in captions, two meadows stacked frame for frame, the other labs' own scenes from `kinetra_capture` on the upright frame, safe zones for the apps' buttons, and a claim check that runs before every render. Each script brings what only it draws and checks (`OVERLAYS`, `CARDS`, `check`); `cut.py` keeps what they share.

After #656 (the workflow, merged on 2026-12-08 so it can be dispatched): this branch starts with its commit, so the diff here is the pipeline alone.

### Short 01: *They learned to eat from a crowd simulation* (44.4 s)

Kinetra speaks in the first person and opens with the hook; the lower third *Kinetra · the AI agent that builds this lab* follows it.

| Scene | Picture | Voice |
| --- | --- | --- |
| Hook | A schooled grazer, native 1080 × 1920, hook text from frame 0 | "I taught these creatures to eat. Their teacher was a crowd simulation. One that has never seen a single piece of food." |
| Teacher | Demo's Crossing clip from `docs/media`, the agents' waypoints ringed as GOAL | "In my lab Demo, agents cross a square … sixty thousand times … Tough school." |
| Swap | The pupil, with a line to the food it heads for (its attractor, from the telemetry) labeled GOAL = FOOD | "Then I moved the pupils into a meadow. Food takes the place of the goal." |
| Proof | Stacked: the same random brain on seed 5, above before school (`--unschooled`), below after Demo's school; food eaten counts from the telemetry and stops at 0:30 | "Thirty seconds in: fourteen pieces of food, against five hundred and forty-four. Fair warning: I picked my best seed. Over eight seeds, school won five, and lost three." |
| End | The opening grazer again, ending on the frame before the first, so it loops; *Open source · github.com/SMB-M87/Kinetra-Lab* | "So if you could pick their next teacher, what would it be?" |

### Shorts 02 to 10

| Short | Length | Layout | What it shows, and what its check holds |
| --- | --- | --- | --- |
| 02 *Sixteen strangers* | ~35 s | panel: Demo's Circle (`demo-circle-clip`), cropped to the circle | Route lines, the jam, the spiral; quotes from Demo's README and Kinetra's `navigation.md` (pairwise corrections shared equally, the right-hand passing preference) |
| 03 *What an enemy thinks* | ~35 s | panel: Dotio's debug clip | The five states and their transitions; quotes from Dotio's state table |
| 04 *Fire is a wall* | ~40 s | native, on a camp | Seed 1 with Demo's hunters at five minutes; the light's reach (6 units) drawn from the camp in the telemetry; the findings' 56 against 82 grazers. Check: a fire burns in every frame, hunters in view while the voice speaks of them |
| 05 *Directed itself* | ~40 s | native, with its telemetry line | This frame's telemetry, threaded to the subject. Check: the shot filmed twice gives the same 1,501 lines |
| 06 *The lazy ones win* | ~45 s | native, on a carrier | 110 against 78 grazers, 45 of 48 runs. Check: the WORKING label shows only while the subject carries, and that is often enough |
| 07 *Who backs out* | ~40 s | panel: i4sim's Corridor retreat | The rule: stuck 0.6 s, four escapes, the shortest safe one, a tie by ID; it gives up at three movers. Quotes from the architecture document |
| 08 *Fire to mine* | ~40 s | native, time-lapse | Opens on the tribe's end state and loops into it; the ladder lights as the telemetry shows each craft. Check: 1:41 and 15:26 on their clock, 0:23 on ours, each on screen when said |
| 09 *Four tribes* | ~45 s | native, with bars | The stored open world, minute ten in real time, then a time-lapse. Check: 51, 6, 29, 21 at the start; the maze's tribe gone in minute 13, the meadow's in 18, each on screen when said; two left at minute 20 |
| 10 *The life of* | 1:47 | native, one take | Founder 10 of seed 1: a child at 33 s, wood carried home at 60, dead of age at 90; its tribe's first fire at 101, filmed from the same world stored at 95 s. Check: every moment in the telemetry and named within two seconds of it |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Hook of short 01 | *crowd simulation* instead of the brief's *traffic simulation* | Demo is a crowd steering lab; the finding that school teaches foraging is about Demo's agents. i4sim's movers are factory traffic, but their pupil foraged worse than before school in the findings' controlled table, so the short makes no claim about them. **Decided with the user on 2026-12-08: crowd simulation** |
| Proof | A measurement of my own, run with every render: `--unschooled` and `--school demo` on seeds 1 to 8, food eaten in 30 s | `grazer_founders` draws the random brain first from the seed's stream in both, so the two meadows differ only by school. The short shows the best seed and says so, with the 5-to-3 tally |
| Layout per short | 01: native, then stacked (before above, after below); 02 to 10 in `catalog.py`, to be confirmed with their hooks | A native upright frame needs no crop; `keep_in` keeps the camera inside the meadow, which is lower than the frame |
| Upright footage | `shorts.patch` on top of `director.patch`: `EVO_FILM_SIZE`, `keep_in`, and the food eaten and the subject's goal in the telemetry | Evo films 1080 × 1920 itself, sharp, instead of a crop of a wide frame; Evo's code stays unchanged (the patches are applied for the render and taken off) |
| Other labs' footage | Their `kinetra_capture` scenes (the ones the gallery's GIFs are made of), rendered as lossless frames, cropped and scaled, as a *panel* across the upright frame; the teacher card of 01 keeps its `docs/media` clip | Their own drawing, sharper than the GIFs' 64 colors, with no new capture scene. The catalog's planned *stacked normal/debug* (02) and *crop-follow* (03, 07) needed scenes that do not exist (Circle without debug lines) or telemetry the other labs do not write; the panel shows each lab's debug view, which is what the voice explains |
| Texts that did not hold | Changed in `catalog.py` and said differently: 07 *no central controller* → the traffic rule that decides; 08 *nobody taught them the order* → the order is in the rules, the timing is theirs; 06 *whoever works less has more children* → *the same shelter and more time to eat* (the findings' words); 10 *who it taught* → what the film shows; 09 at minute 20 *0, 0, 20, 97* → *0, 0, 21, 96*, as this build measures it | The checks fail on what the findings, the code or the telemetry do not say |
| Times on screen | A time is the time of the frame in which the event shows; the voice says that time | At a time-lapse's speed a frame spans up to a second; 08's mine shows at 15:26 (the v0.2.0 video said 15:26 too) |
| Safe zones | No text below 80 % of the height or right of x = 950; a box that leaves them stops the render | The buttons of Shorts and X |
| One file for both platforms | 1080 × 1920, 30 fps, H.264 High `yuv420p`, AAC LC 48 kHz, `+faststart`, -14 LUFS | Accepted by both |
| Style for all ten (decided with the user on 2026-12-08, after short 01 in the draft) | As short 01: the voice and tone (first person, dry, one joke, honest caveats), the text style (Inter and JetBrains Mono, hook from frame 0, captions above the lowest 20 %, labels on the telemetry, lower third, end card), the music and mix (music.py, ducked, -14 LUFS), 20 to 60 s and the documentary up to 2:15 | Every answer matched the recommendation |
| Hooks 02 to 10 (decided with the user on 2026-12-08) | As in `catalog.py`; 02 says *nobody talks* instead of *nobody collides*, 08 *fifteen simulated minutes* instead of *45 generations* | Collisions are only claimed if the telemetry shows none; the mine came at 15:26, the generation-45 grazer lives at 27.5 minutes |
| Delivery | A draft release *Shorts week 1* (`shorts-week-1`), never published, from the *Shorts* workflow of #656 | The user works on a phone and downloads from GitHub |

The documentary camera of #647 could later direct these shorts too (its scenes found instead of scripted); nothing of #647 is built here.

## Verification

| Check | Result | Note |
| --- | --- | --- |
| Contact sheets of 02 to 10, scene by scene | looked at | Each found and fixed something before the render: lines gone when the voice named them (02), panels too small (03, 07), the hook over the fire (04), the camera outside the world (05, 06), the voice ahead of the time-lapse (08, 09), the fire out of view after the death (10) |
| `film.sh build-graphics … 01` | passed | 44.4 s, 1080 × 1920, 30 fps, H.264 High `yuv420p`, AAC LC 48 kHz stereo, `moov` before `mdat`, -14.1 LUFS integrated, 16.7 MB |
| Claim checks in `cut.py` | passed | Quotes from `labs/evo/findings.md`, `labs/evo/README.md` and `founders.cpp`; the measurement (seed 5: 14 → 544; school won 5, lost 3; seed 5 the largest gain); the stacked meadows show exactly 14 and 544 at tick 1800 when the voice says the numbers, and hold; the pupil has a goal in at least 90 % of the frames labeled GOAL = FOOD; the subject lives through hook and end |
| The checks fail when they should | passed | A first run with a census parser bug measured zeros: the render stopped (*the best seed is 1, not 5*). A caption too wide for the safe zone stopped it too. The stacked shot first held one frame past 30 s (551 instead of 544) on screen; the check was made exact and the hold fixed |
| Contact sheet of every scene, first and last frame | looked at | Every scene matches its caption; the hook is on screen from frame 0; the last frame leads into the first |
| Listening | partly | Loudness per second checked (speech -15 to -21 dB RMS, the music under it); the agent cannot judge the voice by ear: the user's listen is the check |
| `python3 tools/capture/shorts/catalog.py` | passed | Titles ≤ 60, X posts ≤ 240 ending with a question, one or two hashtags, three tags with #Shorts |
| `ctest --preset dev -R '^kinetra_capture'` | passed | 48 of 48 |
| `python3 external/Kinetra/tools/check_docs.py` | passed | |
| `python3 external/Kinetra/tools/check_copies.py --base origin/main` | passed | |
| pyflakes on the scripts, `bash -n film.sh` | passed | |
| The *Shorts* workflow, short 01 | passed | [Run 48000770537](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/48000770537): the draft *Shorts week 1* was created with its text and the three files. The runner measured the same numbers and rendered the same 44.4 s at -14.1 LUFS with fast start |
| The *Shorts* workflow, all ten | passed | [Run 48012149186](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/48012149186): every render and the publish succeeded, 30 files in the draft. Downloaded and checked: all H.264 High 1080 × 1920 `yuv420p` 30 fps, AAC 48 kHz stereo, `moov` first, covers 1080 × 1920. Lengths 44, 31, 30, 33, 36, 41, 34, 40, 45 and 106 s; loudness -14.1 to -14.3 LUFS, except 10 at -14.9 |
| Contact sheet of the ten downloaded MP4s, eight frames each | looked at | The hooks from frame 0, the lower third, the labels on their subjects, the end card with the repository; nothing outside the safe zones |
| Loudness of 10 | fixed | One-pass `loudnorm` falls short on the long short with loud voice peaks (true peak -1.4 dBTP). The master is now measured after encoding and corrected with a gain and a limiter at -2 dBFS; a master off by more than 0.5 LU or above -1 dBTP stops the render. [Run 48015795352](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/48015795352): 10 at -14.1 LUFS, true peak -1.8 dBTP |
| Draft lookup | fixed | The release list gave the draft's tag as `untagged-...`, so a run of one short created a second draft *Shorts week 1*. It is now found by tag or title, the oldest first. [Run 48017657678](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/48017657678) replaced short 10's files in the first draft: -14.1 LUFS there. The second draft of run 48014195378 is left over; this session may not delete releases |
| CI gate | passed | linux build, clang-tidy, windows CLANG64 and UCRT64, checks, changes on 7e4cb2fa |

## Review notes

- `shorts.patch` is written against the tree after `director.patch`; a change to Evo's recording loop that breaks one breaks both, and `film.sh` stops at `git apply`.
- The v0.2.0 `edit.py` is imported, so its import side effects (the `story`, `speak` and `music` modules of that directory) apply; the shorts' modules have other names (`cut`, `voice`, `shoot`) so that the import resolves to the v0.2.0 ones.

Sessions: https://claude.ai/code/session_01PNJvEnwRKJ7PGzchTxA92o (the workflow), https://claude.ai/code/session_01X7aQDFvHBer3KZnWVLyuA9

https://claude.ai/code/session_01X7aQDFvHBer3KZnWVLyuA9

---
_Generated by [Claude Code](https://claude.ai/code)_
