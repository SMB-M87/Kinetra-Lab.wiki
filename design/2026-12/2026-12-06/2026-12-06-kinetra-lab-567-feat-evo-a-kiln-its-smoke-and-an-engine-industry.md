# feat(evo): a kiln, its smoke and an engine: industry after the wheel

*Pull request [SMB-M87/Kinetra-Lab#567](https://github.com/SMB-M87/Kinetra-Lab/pull/567), merged 2026-12-06 from `ccr-6821ee78-sc1qfp`.*

## Problem

On 2026-12-05 the user asked that Evo's world can build: structures, vehicles, materials, fire and **industrialization** (#263). Camps, fire, huts, fields and carts are on `main` (#562, #563). After the wheel the ladder of crafts ended, stone had no use once a camp's huts stood, and nothing a camp built cost the meadow anything.

Goals:

1. Two more crafts after the wheel: one that makes a new material, and one that uses it to do work no grazer does.
2. Industry has a price that shows in the picture and in the count.
3. A control: the same world without the two crafts, so what they are worth can be measured.
4. A run without `--settle` is unchanged, and `--settle --crafts 4` is the village of #563 and #564.
5. An answer, across seeds, to what industry is worth.

Non-goals: a tour scene, a clip and the release text for it (the version's pull request follows this one), stores and roads, a growing world, portals, something that makes work pay the worker.

## Decisions

Made by the agent, as the issue leaves them to it.

| Decision | Choice | Why |
| --- | --- | --- |
| The two crafts | **Smelting** builds a kiln, one per camp, on a site of its own. The **engine** is made of metal and stands by the camp's field | A kiln gives stone a use and makes the lab's first made material; an engine is the first thing in the world that works without a creature |
| What a kiln does | While the fire burns it makes a piece of metal every 6 s from one stone and one piece of wood beyond the fire's reserve, until the camp holds 4 | It works on what grazers deliver, so industry rests on work, and the reserve keeps it from putting out the fire, the fault of #563 |
| The price | A kiln that works **smokes**: within 8 units of it no food grows, except on a field. The lost pieces are counted | A price in food is one a census can show, and the smoke is drawn, so a viewer sees why |
| What an engine does | While the fire burns and the camp holds metal it sows the field every 3 s without a grazer, and seeds ripen twice as fast. Every fourth sowing wears out a piece of metal | The first design only sowed, every 6 s: it fed no more grazers and the smoke cost food (120 against 125 grazers; 96 against 101 with hunters). With faster ripening the field gives back what the smoke takes |
| When a camp wants a kiln's stones | Once a cart was made there | Wanted from the first hearth, they changed every world from its start. This way a world is the same with and without the two crafts until its first cart, and the launcher's meadow finds the wheel at 437.9 s as before |
| Default | The whole ladder; `--crafts 4` is the village as it was | The user asked for a world that builds, and each craft keeps its control |
| Randomness | No new stream. A piece of food that smoke smothers still draws its place | The stream of food stays in step, so smoke changes only what it covers |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A kiln is built on a free site, takes its material, and makes metal from stone and wood up to the limit, only by a burning fire | `kinetra_evo:by its fire a camp builds a kiln on a site of its own, which makes metal from stone and wood` (4 seeds) | Targeted |
| No food grows in the smoke of a working kiln, a field's food does, and the lost pieces are counted | `kinetra_evo:in the smoke of a kiln that works no food grows, except on a field` (3 seeds) | Targeted |
| An engine takes metal and wood, sows without a grazer, wears metal out and stops without metal | `kinetra_evo:an engine is made of metal and sows the field without a grazer, wearing metal out` (4 seeds) | Targeted |
| `--crafts 4` is the village of before; the whole ladder is the same on every platform | the three fingerprints recorded in #562, #563 and #564 unchanged, and a fourth for the whole ladder, in `kinetra_evo:a settling world is the same from the same seed, and the recorded one on every platform` | Targeted, then CI's three compilers |
| A run without `--settle` is unchanged | the recorded fingerprints of `world_tests.cpp` unchanged | Targeted |
| Bad settings for the kiln and the engine are refused | `kinetra_evo:invalid settling settings are refused` | Targeted |
| The window draws a kiln, its smoke and an engine | `kinetra_evo:a camp with industry shows its kiln, the smoke of its work and the engine by its field` | Targeted (graphics) |
| The program reports industry: its counts and each tribe's first kiln and engine | `kinetra_evo_arguments:settle`, which runs the whole ladder as the default is | Full (`main.cpp`) |
| The tour's Evo part still plays in the new world | a trial render of the part | Full (the tour itself) |
| What industry is worth | Measured, reported below and in the README; not asserted | — |

## What and why

`kinetra_evo --settle` climbs two more rungs: `fire → building → farming → the wheel → smelting → the engine`.

- **A kiln** stands on a site of the camp, drawn as a brick box with a flame in its mouth while it works. Metal lies as bars above the pile.
- **Smoke.** A working kiln darkens the ground around it and puffs; no food grows there except on a field.
- **An engine** stands by the field, with a flywheel and a puff while it runs.
- The window's lines and the program's summary count kilns, engines, metal, the engines' sowings and the food lost to smoke, and the chronicle keeps each tribe's first kiln and engine.

Measured on 2026-12-05, seeds 1 to 8, counted every second. Grazers are the mean of the eight seeds with the lowest and highest:

| World | Knowing from the start, 15 min: without hunters | With `--hunters demo` | Finding it themselves, 30 min: without hunters | With `--hunters demo` |
| --- | --- | --- | --- | --- |
| `--crafts 4`: up to the wheel | 125 (114 to 135) | 101 (79 to 119) | 133 (114 to 153) | 85 (74 to 113) |
| `--crafts 5`: and a kiln | 122 (108 to 134) | 102 (79 to 118) | not measured | not measured |
| All six | 127 (108 to 141) | 107 (90 to 122) | 133 (118 to 150) | 93 (77 to 120) |

- **Industry moves food from the meadow to the fields.** Fields ripened 1,901 pieces in a run where they ripened 1,133 without engines, and smoke cost the meadow 1,266.
- **It feeds no more grazers than a census can tell.** The means rise by two and by five grazers, inside the spread between seeds.
- **With hunters it may help**: 93 against 85 when lines find the crafts themselves, more on six of the eight seeds, with fewer caught. Eight seeds do not settle it.
- **The whole ladder is climbed in every one of the 16 runs**: smelting after 259 to 1,247 s, the engine after 373 to 1,600 s. In the launcher's meadow (seed 42) the first kiln stands after 660 s and the first engine after 1,130 s.
- **Diligence fell further** without hunters: every run ended at 0.06 to 0.14. An engine sows for all, so the commons of #564 grows.

Part of #263.

## Verification

Local, Ubuntu 24.04 with GCC 13:

- `ctest --preset dev -R '^kinetra_evo'` (Debug, warnings as errors): 135 of 135 passed. The same in the `headless` preset: 135 of 135.
- `graphics` preset with offscreen SDL and software Mesa: `ctest --preset graphics -R 'kinetra_evo|kinetra_smoke:evo|kinetra_runtime|kinetra_menu|launcher|kinetra_capture'`: 222 of 222 passed.
- Trial render of the tour's Evo part in the new world (`kinetra_capture --tour - evo` into ffmpeg): 14,582 frames, 243 s, no guard stopped it. At its last line the meadow has 7 fires, 21 huts, 7 fields, 3 carts and 2 kilns, both smoking; the frame was looked at.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 8 runs clean. Pinned clang-format 23.1.5, `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main`, `git diff --check`: clean.
- Pending: the pull request's CI gate on Ubuntu and both Windows toolchains, which also holds the new fingerprint to three compilers.

Measurements: 80 runs with a scratch program that links the lab's libraries, kept out of the repository; the program's commands for the same worlds are in the README.

## Review notes

Own review of the diff against `main`:

- `use_camp()` took a craft's cost from a chain of conditionals; it is now `cost_of()`, which the README's how-to names. The costs of the first four crafts are the same, and the three recorded fingerprints that stand are the proof.
- The measurements of #563 and #564 in the README were made with a ladder of four. Their text now says `--crafts 4`, and the numbers stand because that world does.
- `evo-camps-clip.gif` and the tour's chapter were made in the world of #566. Both worlds are the same until the first cart; the version's pull request refreshes the clip and gives the chapter a line on the kiln.
- The industry fingerprint uses seed 12: in seed 11's world one tribe's camp lies among rocks with no free site for a kiln, so it never smelts.
- Not covered by a test: the window's lines.

Limits, in the README's open points: metal has one use; a camp works only at a delivery, so a camp with full piles and a fire that takes no wood would stand still (a burning fire prevents it); a camp among rocks can go without a kiln.

Sessions: https://claude.ai/code/session_01PNJvEkK3jvn9cMCEmooDPi

---
_Generated by [Claude Code](https://claude.ai/code)_
