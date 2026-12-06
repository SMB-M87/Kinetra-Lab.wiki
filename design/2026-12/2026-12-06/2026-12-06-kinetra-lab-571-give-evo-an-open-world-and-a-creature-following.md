# Give Evo an open world and a creature-following camera

*Pull request [SMB-M87/Kinetra-Lab#571](https://github.com/SMB-M87/Kinetra-Lab/pull/571), merged 2026-12-06 from `feat/evo-open-world`.*

## Problem

The Rift leads from one enclosed area to another. Evo needs a habitat that continues as the camera moves, along with automatic creature following and independent debug layers. Part of #263.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Habitat | Add OPEN WORLD to the launcher and `--habitat open` to the CLI. Generate seeded terrain in squares visited by the camera or the creatures. | The camera can explore in any direction while the population keeps moving in world coordinates. |
| Resources | Replenish food, wood and stone around the population. Reuse resources far from every creature if their caps are full. Enable settling in the launcher entry. | Creatures can keep eating and building as they spread beyond their starting area. Camera exploration does not consume simulation randomness. |
| Camera | A creature click opens its brain and locks the camera. The panel button toggles the lock. Manual pan releases it and keeps the selected brain open. | The existing brain panel is the place to see and control the follow state. At 1280 × 800 and 1280 × 720, the panel consumes clicks over the right-hand world view. |
| Debug layers | Add separate velocity, sight, goal and terrain switches to Evo's LAYERS section. | Each visual layer can be inspected on its own. |

## Test plan

| Scenario | Check |
| --- | --- |
| Explore in any direction | Pan while paused, draw newly disclosed terrain, compare tiles revealed in a different order and compare simulation with and without camera exploration. |
| Move beyond the start | Run a creature across the starting area, check open rock collision and check food and materials growing beyond it. |
| Follow and debug | Track a moving creature, release and reacquire it, test removal on death, click the rendered brain control, and draw terrain outlines with the debug layer enabled. |
| Launch | Pick OPEN WORLD from the resized launcher and start each configuration with its registered settings. |

## What and why

The open habitat adds camera-driven expansion alongside Evo's existing habitat choices. Camera following and the debug layers are available throughout Evo.

## Verification

The dev build passed for Evo, the launcher and their test binaries. The affected Evo and launcher cases passed across CTest and the direct suites. The two launcher graphics cases skipped during a concurrent relink passed after the build finished. The final focused run covered the open habitat, camera independence, following, the brain control, the terrain layer and the launcher. A standalone open settling run at seed 7 gathered 51 pieces, delivered 19 and founded six camps in 60 simulated seconds. Documentation, whitespace, formatting, clang-tidy and the Lab math guard passed locally. The required GitHub gate passed on Ubuntu and both Windows toolchains. [CI run](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/47622768023)

## Review notes

Each terrain square has a seed derived from its coordinates. Terrain generation and resource placement have separate random streams. The launcher enables settling and starts without hunters in OPEN WORLD. The starter bounds still determine initial zoom.
