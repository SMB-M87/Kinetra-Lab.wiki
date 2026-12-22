# feat(evo): the statistics as one bar of lives

*Pull request [SMB-M87/Kinetra-Lab#1448](https://github.com/SMB-M87/Kinetra-Lab/pull/1448), merged 2026-12-22 from `feat/1071-statistics-bar`.*

## Problem

STATS showed the state of a world as rows of text ([#1071](https://github.com/SMB-M87/Kinetra-Lab/issues/1071)): more than thirty numbers of the same size, beside a census, a chronicle and a small graph. A player had to read all of it to learn the one thing that matters: what this family dies of. The user chose sketch A from three sketches: the family as one bar.

## Decisions

Every number of the old sheet, and where it went:

| Number | Now | Why |
| --- | --- | --- |
| Starved, Aged, Caught, and those alive | The bar, each part with its number; a small part has its label outside | The heart of the picture |
| Births, time | "203 births in 10 minutes", beside the heading or at the foot on a phone | Says how large and how old the story is |
| Population graph | The curve, with its peak and a dot for now; hunters red at its foot where hunters live in the world | Drawn against its own peak, so it uses the whole height |
| Mean energy, mean diligence | Two rings with a percentage; diligence only in a settling world | A share reads faster than 2.08 / 5.0 |
| Highest generation | One large number | |
| Camps, fires, huts, fields, carts, kilns, metal, engines | Icons with a count; zero is a dim icon without a number | Shows what can still come |
| Mines, wedges made, rift | An icon only in a world that has them: a mine once one opened, wedges with tools, the rift once it was seen | |
| Running, UPS, seed | Debug mode; the seed also stays on the end card | The user's choice |
| Eaten, calling, mean generation, exact mean energy and time, delivered, stone mined, stones, wedges placed and helped, uses by hand | Debug mode | For studying a world, not for playing it |
| Census, chronicle, flows | Debug mode, above the picture, in a wide window with room below the map | The sketch covers a third of the screen and has no room for them. **For the user to confirm** |

| Decision | Choice | Why |
| --- | --- | --- |
| What counts as a life | Starved + aged + caught + alive, without the pack that comes by night. Hunters released by hand count, also in a world with nights | The pack leaves at dawn uncounted, so counting it would make the total jump. Released hunters stay, and can starve and breed |
| One count for the whole sheet | The bar, the curve, the rings, the generation and debug mode's exact means and callers all leave out the pack and nothing else (`census(world, Counted::residents)`) | Once the night took the family, no number of its hunters may stand there as the family's |
| The curve with nights | A sample also holds how many of its hunters are the pack; hunters that stay are red at the foot there too | Samples are not saved, so no save changes |
| The curve's last point | Who lives now; the points before it share out all samples | A peak of the last few seconds stays visible on a phone |
| A loaded world | The bar is whole (it comes from the saved tally); the curve is titled "Alive now", then "Last 20 seconds" | The samples behind the curve are not saved, and the title should not claim more than the curve knows |
| Colors | Each part has its number and its word, inside or beside it | The parts can be told apart without color |
| A short window | Draws less, never smaller. Under the bar one line keeps the generation and the births; lower still these stand beside the heading, then the bar goes too, and with no room at all the picture is empty | Letters under scale 1 cannot be read, and a picture squeezed to nothing had no finite places and ended the program |
| LAB on a low landscape phone (open world up to 360 pixels high, one line up to 375) | The bar, and one line with the generation and the births | The thumb buttons keep their 130 pixels, so the curve, the rings and the village do not fit |
| Debug mode with a chosen creature | The picture, the counts and the close button end at the brain panel's left edge where they share height; the sheet keeps its height, so rows drop where the narrower picture needs them. The census, the chronicle and the flows show only where they miss that panel. In a window narrower than about 570 pixels too little is left beside it, and the panel still covers the picture | The panel is drawn over the sheet and hid the living and the close button in the default window |
| The energy ring | The mean of `energy_share()` over the family | A larger body holds more; the ring divided by the limit of a body of size 1 |
| The v0.3.0 film's `energy` shot | The director has a key `debug`, and the shot sets it; the map stays open | The flows panel shows in debug mode only; the film's window of 1920x1080 has room for it beside the map |
| The ring of the shared `draw_ring` | Closed pieces, and optionally from the top clockwise | The old one left notches at this size; the other users keep their start and direction |
| Touch buttons under the sheet | Only the part above the sheet has a card | They answered for the numbers drawn over them |

Left out of the sketch: "one founder and" before the births, because a world can start with more founders or get rescued ones.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The numbers are the world's | Bar, rings, generation and icons against a world with a different count in every field, in the desktop and the phone form | dev |
| What moved | Seed, UPS and Running are absent from the picture; debug mode shows them and the other exact counts | dev |
| Lives add up | At every tick the lives are the founders, births, rescued and hunters released by hand: with resident hunters, through three nights with a pack, and with both | dev |
| By night | Energy ring and debug means of the family alone; a family the night took shows dashes and "Nobody lives"; a world saved by night with released hunters beside the pack opens with the same picture | dev |
| The curve | With released hunters and a pack every second shows its own count; on a phone a late short boom touches the top | dev |
| The bar's widths and the rift | Order, width by share, one life among a million; the rift's hits and "Open" | dev |
| Icons only where they belong | Worlds with and without settling, tools, a rift, regions | dev |
| Empty and extreme | No death yet, one cause, nobody left, no life at all, counts of 1000 and of a million, a loaded world, no settling, hunters by night and by day | dev |
| Nothing overlaps or leaves the sheet | Every text, icon, ring, part and curve point pairwise, at 18 sizes from 320x568 to 2560x1440, in PLAY and LAB; 12 more short windows, with and without debug mode | dev |
| Windows too low | Seven sizes from 640x280 down to 480x80, two worlds, PLAY and LAB, with and without debug mode: every place finite, no letter under scale 0.8, nothing drawn without room | dev |
| Low landscape phones in LAB | Nine sizes from 568x320 to 844x390, two worlds: the generation and the births always show | dev |
| Debug mode | Nine windows, two worlds, PLAY and LAB, map open and folded, with and without a chosen creature: the panels miss the map, each other and the brain panel where it is really drawn | dev |
| The energy ring with bodies of two sizes | The mean share of what each can hold | dev |
| The film's `energy` shot | Its keys and the director's, and the flows panel in a window of the film's size, with debug mode and not without | dev |
| Lower third | 1280x720 and 390x844 | dev |
| Cards | Each shown number opens its own card, with the pointer and under a finger | dev |
| What is drawn | Colors of the bar, start and direction of the rings, lit and dim icons, from the window's pixels at both sizes | graphics |

## What and why

Closes #1071

STATS now opens a picture: every life so far as one bar, cut by how each ended, with those alive in gold. Under it stand how many lived over time, the energy and diligence of the living, the generation, and what the family has built. PLAY and LAB share it. Simulation, saved data and records do not change. With #1438 it shares only `labs/evo/include/evo/world.h`, in other lines, and the two merge without a conflict.

## Release video

- **Title card**: STATS: a family in one bar
- **Plain narration**: Open STATS and you see every life of this family at once. Grey starved, blue grew old, red was caught, and gold is still here. Below it the family builds: icons light up as the first camp, fire and hut appear.
- **Programmer narration**: Film the one-line world with seed 42, `STATS` open, from the first second to minute ten at high speed: the bar starts as one gold block and splits, the curve shows a boom and a crash, and the village icons light up from left to right.

## Verification

Risk level: Full (verify_impact.py)

Base is a train, so CI runs its light checks only and these local results are the build evidence. All ran on the tree of the pushed commit, with `--base origin/integration/evo-next`.

Last run on the pushed head cfc83ffc934392e515c8c24ee30d7d746643a76d, after the review's fixes:

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo_explain_tests kinetra_evo_control_tests kinetra_evo_record_tests kinetra_evo_bench_adapter_tests kinetra_evo_world_check kinetra_bench kinetra_evo` | built, 0 warnings |
| `ctest --preset dev -j3 -R '(^kinetra_evo\|^kinetra_bench_standard:evo)\|(^kinetra_evo_explain:)'` | 894 of 894 passed |
| `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests` | built, 0 warnings |
| `ctest --preset graphics -j2 -L graphics -R '(kinetra_evo_graphics\|kinetra_smoke:evo)\|(^kinetra_graphics:(settings pause toggle\|SCENARIOS in demo))'` | 78 of 78 passed |
| `cmake --build --preset dev --target kinetra_capture_tests kinetra_capture kinetra_evo`, `ctest --preset dev -j4 -R '^kinetra_capture'` | built, 0 warnings; 51 of 51 passed |
| `python3 -B -m unittest test_release_shots test_tour_tools` | 28 passed, 2 skipped without `KINETRA_EVO`; both run as release-shot tests in the row above |
| Capture's graphics suites (smoke, flash, motion) | not run; optional locally |
| `cmake --preset tidy`, `tools/tidy/tidy_changed.py --base origin/integration/evo-next` | 10 runs clean |
| clang-format 23.1.5 `--dry-run --Werror` on the changed files | clean |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `make_cards.py --check` | clean, nothing new on an allowlist |

Looked at by eye, in engine screenshots beside the sketch: 1280x720 and 390x844 with a run of ten minutes, a first second, a dead family, four-digit counts, tools and a rift, hunters by day and a loaded world; by night with a pack present and after the night took the family; also LAB, debug mode, 1920x1080, 844x390, 640x480, 480x900 and 320x568. After the review also LAB by touch at 640x200, 640x240, 640x280, 568x320, 640x360, 667x375 and 812x375, and debug mode with a chosen creature at 1280x800, 800x800 and 640x480; plain PLAY at 1280x720 and 390x844 is pixel for pixel the same as before these fixes. Not tried on a real phone.

## Review notes

- Start with `statistics_picture()` in `labs/evo/src/presentation/statistics.cpp`: it lays out everything as plain data, which the tests read; `draw_statistics_picture()` only draws it.
- `presentation.cpp` lost more than it gained: the panels are now placed once, in `statistics_sheet()`, and drawing and cards both read them from there.
- **The film cannot be shot yet, apart from this change.** `tools/capture/releases/v0_2_0/director.patch` no longer applies to `main.cpp` and `recording.cpp`, also on `main`, and its director uses `Application::light_fires`, which is gone. The `energy` shot asks for the right panel now, but the patch needs its own repair before the v0.3.0 film. The panel was checked in the shot's own world (`--ecology flow`, seed 1, 480 seconds) at 1920x1080, through the layout only.
- No committed screenshot or clip was refreshed.

### For the next worker

- The sheet's layout is data: a new number needs a text or an icon, a card, and a line in the expected values of "the statistics show the world's own numbers".
- `World` keeps no count of night hunters that left, so any total over all creatures must leave them out: `World::night_hunter()` is public for that, a pure read, and `census(world, Counted::residents)` does it. The census panel of debug mode still counts them, in its own row of hunters.
- On touch, explain mode shows a card while a finger rests on the thing, not after a tap.

Sessions: [worker](https://claude.ai/code/session_01PNJvEo38MX1e8M7fJJr45X) · [tester](https://claude.ai/code/session_01PNJvEoMfLFYVxRGd7oYqUS) · [manager](https://claude.ai/code/session_01PNJvEpQ5Te8Kmz3vFNDu7o) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
