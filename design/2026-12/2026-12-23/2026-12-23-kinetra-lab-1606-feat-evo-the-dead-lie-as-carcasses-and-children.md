# feat(evo): the dead lie as carcasses and children grow, off by default (#637, step 1)

*Pull request [SMB-M87/Kinetra-Lab#1606](https://github.com/SMB-M87/Kinetra-Lab/pull/1606), merged 2026-12-23 from `feat/637-carcasses`.*

## Problem

Step 1 of the plan in #1577. A dead creature is gone within the tick and what it held goes with it, and a child is born at full size. This step gives the world the rules, without anything on screen: a body that lies for a minute, is eaten from and returns to the ground, and a child that grows.

**Answer.** Both rules work and are off by default. Carcasses keep about three more creatures alive on average; growth **alone** costs families. Both together cost no families that 256 of them can show, but gain little without the ground. So the advice for step 2 is carcasses alone first, both together only with the ground on, and never growth alone.

## Decisions

The plan's table holds. Settled while building:

| Decision | Choice | Why |
| --- | --- | --- |
| A body eaten empty | Still lies until its minute is over | Every death stays visible in step 2 |
| Flesh of a child | 0.6 × mass × the square of its size share | The plan gives flesh by mass, and mass follows size squared. A hunter gains the same amount from it |
| One meal per second | Per creature, over all bodies it touches, on the whole seconds of the world | Two bodies on one spot give no double meal |
| How far a child senses | By its own small size, as the size gene already does | Everything that reads a living body's size follows growth; the energy to breed, the cost of living and the length of life follow the genes |
| `fertility` | Stays as a setting, 1 | 4 has an effect (below), so by the orchestrator's rule it stays, and only as a setting. It has no command-line option, like the numbers of the ground |
| Hunters of the night | Leave carcasses alone; a catch gives them the same as with carcasses off. This narrows the plan, which lets every hunter with room eat | They spend no energy, so on carcasses they filled up, stayed full and stopped hunting: in 12 seeds of the open world 206 of 384 were full at dawn against 22 without carcasses. Now it is 32, and the night catches as many grazers as before (676 against 628) |
| `DECAY CARCASSES` | A system of the tick that cannot be switched off, as `WEAR GROUND` | Without it bodies would lie for ever |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Off changes nothing | The recorded worlds of `world_check` are unchanged; two runs give the same stored world, byte for byte, as a build of the base (open world 600 s; large world with ground and seasons 300 s) | Unit, by hand |
| Gone after 60 s, energy balances, each cause, who may eat and how much, hunters of the night eat nothing, the ground gets richer, stored worlds, watching changes nothing | `carcass_tests.cpp` | Unit |
| A child's size, speed and energy limit; who arrives grown; a growing body never enters a wall, and stays in the middle where it has no room | `growth_tests.cpp`, `births_deaths_tests.cpp` | Unit |
| The same on every compiler | A recorded world with both on in `world_check`, equal with GCC and Clang | Unit |
| The options | `world.cmake`, `mode_options.cmake`, argument checks | CLI |

## What and why

Part of #637

- `--carcasses on|off` and `--growth on|off`, for a new world and a stored one. A stored world that has one keeps it. `--ecology flow` refuses both; schools, exams and tournaments do not take them.
- `World::carcasses()` gives step 2 what lies where, of whom and why; `body_radius`, `scale_of` and `most_energy` of a creature give its size as it is now.
- `carcasses.jsonl` in the observatory: each minute how many lie there by cause, and where their energy went.
- `tools/evo_observe/examples/carcasses/`: twenty sweep files, for the open world and the four starts, with and without the ground, each option alone and both.

**What a reader must learn:** what a carcass holds, who eats from it, how it feeds the ground, what youth costs, and that both are off.

### The bar

2400 simulated seconds a run. Died out and reached the goal, of 8 families, from meadow · maze · rift · river; the goals and the bar are those of #1584.

| Setting | Died, 1–8 | Goal, 1–8 | Bar | Died, 9–16 | Goal, 9–16 | Bar |
| --- | --- | --- | --- | --- | --- | --- |
| Both off (control) | 1 · 0 · 0 · 2 | 7 · 8 · 8 · 5 | | 3 · 0 · 0 · 1 | 6 · 8 · 8 · 7 | |
| Carcasses | 1 · 0 · 0 · 0 | 7 · 8 · 7 · 6 | **yes** | 2 · 0 · 0 · 0 | 6 · 7 · 8 · 8 | **yes** |
| Growth | 2 · 0 · 0 · 1 | 7 · 8 · 7 · 7 | **yes** | 5 · 0 · 2 · 2 | 2 · 7 · 6 · 5 | no |
| Both | 0 · 0 · 2 · 2 | 7 · 8 · 6 · 7 | no | 4 · 0 · 0 · 2 | 5 · 8 · 7 · 7 | **yes** |
| Ground on (control for the rows below) | 4 · 1 · 1 · 4 | 4 · 8 · 7 · 5 | | 4 · 2 · 2 · 3 | 5 · 7 · 6 · 7 | |
| Carcasses, fertility 1 | 2 · 1 · 0 · 0 | 5 · 7 · 7 · 5 | **yes** | 3 · 1 · 1 · 2 | 5 · 7 · 6 · 7 | **yes** |
| Carcasses, fertility 4 | 3 · 2 · 0 · 2 | 5 · 8 · 8 · 6 | **yes** | 3 · 0 · 1 · 2 | 6 · 7 · 7 · 8 | **yes** |
| Growth | 5 · 2 · 0 · 4 | 6 · 7 · 8 · 3 | no | 5 · 0 · 1 · 7 | 2 · 6 · 7 · 5 | no |
| Both, fertility 1 | 7 · 0 · 0 · 3 | 5 · 8 · 8 · 5 | no | 1 · 1 · 0 · 3 | 6 · 6 · 7 · 7 | **yes** |
| Both, fertility 4 | 5 · 0 · 0 · 5 | 7 · 8 · 8 · 6 | **yes** | 2 · 0 · 1 · 1 | 7 · 6 · 7 · 7 | **yes** |

#1584 found that eight seeds fail this bar by chance in 58% of draws, so I also ran seeds 1–64: 256 families a setting. In brackets the 95% interval, against the control of the same block:

| Setting | Died out | Points more | Goal, points more | Living on average, more |
| --- | --- | --- | --- | --- |
| Both off | 12% | | | (20.8) |
| Carcasses | 9% | −3 [−8, +2] | +3 [−2, +9] | **+2.9** [+1.9, +4.1] |
| Growth | 20% | **+7** [+1, +13] | −4 [−10, +2] | **−2.1** [−3.2, −0.9] |
| Both | 11% | −2 [−7, +4] | +1 [−5, +7] | +1.0 [−0.2, +2.2] |
| Ground on | 33% | | | (13.9) |
| Carcasses, fertility 1 | 28% | −5 [−13, +2] | +6 [0, +13] | **+1.8** [+0.8, +2.9] |
| Carcasses, fertility 4 | 21% | **−12** [−18, −5] | **+9** [+4, +15] | **+3.4** [+2.4, +4.3] |
| Growth | 45% | **+12** [+4, +19] | **−8** [−15, −1] | **−2.2** [−3.2, −1.2] |
| Both, fertility 1 | 23% | **−10** [−18, −3] | **+8** [+1, +15] | **+1.7** [+0.7, +2.7] |
| Both, fertility 4 | 21% | **−13** [−20, −6] | **+9** [+2, +15] | **+3.1** [+2.1, +4.0] |

- **Carcasses keep more creatures alive:** 2.9 more on average without the ground, 1.8 and 3.4 more with it. That fewer families die is shown on the ground only: with fertility 4, or when children grow too.
- **Growth alone costs families, with and without the ground.** It meets the bar once, on seeds 1–8 without the ground, but over 64 seeds more families die out. With carcasses added fewer die than with growth alone: −9 points [−14, −3], and −22 [−29, −15] with the ground.
- **Both together cost no families that 64 seeds can show, but carcasses alone do better without the ground:** with both, 1.9 fewer creatures live on average [−3.1, −0.8]. Without the ground, both together miss the bar on seeds 1–8: in the rift two families die out, against none. With the ground and fertility 1, the default, they miss it there too: from the meadow 7 die out, against 4. So "both together only with the ground on" rests on the 64 seeds, and by the plan's rule, which keeps off what misses the bar, both together stay off until that is decided.
- **Fertility 4 is felt:** cells richer than ordinary go from 3 to 13 or 14 at a time and the soil under grazers from 0.90 to 0.96. More creatures live than with 1: +1.5 [+0.6, +2.5] with carcasses alone, +1.4 [+0.6, +2.3] when children grow too. That fewer families die than with 1 is not shown: −6 points [−13, 0] and −2 [−9, +4].
- **Carcasses make the ground less deadly, not harmless:** 21–28% dies out with the ground and carcasses, against 33% with the ground alone and 12% without a ground. With fertility 1 and no growth the gain is within chance. That does not change #1584's advice.
- **Most of a body returns to the ground:** 77–85%. Grazers eat 14–22%. Hunters eat nothing: the only hunters in these worlds are those of the night, and they do not feed on bodies.
- **Open world** (eight seeds): about 100 bodies lie beside about 125 creatures. Fertility 1 or 4 makes no difference to the soil there (0.995), as the plan calculated.

## Verification

- Off costs 0.8% more instructions than the base (`--open-world --seconds 60`, callgrind). Both on cost 16.3% more than off, with 15.7% more creatures alive: about 0.5% extra per living creature. **The plan's 3% holds per creature, not for the whole run.**
- On `c0062db8d`: `ctest --preset dev` over the whole selection of the impact table, 1093 of 1093 passed, the benchmark against the train's new recording included. `world_check` gives the same 27 results with GCC and Clang.
- After the tester's findings: with growth off, 24 worlds (6 habitats, 120 s) equal the code before the fix, byte for byte, and no recorded world changed. The deepest a growing body sits in a maze wall went from 0.045 to 0.00023, which is one tick of growth (seeds 4, 5 and 6).
- The Evo targets build without a warning under the `graphics` options of #1603.
- CI builds no C++ on a pull request against the train, so the runs above are the proof.
- `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 94 passed.
- clang-tidy on the changed files, clang-format, `check_math`, `check_docs`, `check_copies`, `check_comments` and `check_logic_io`: clean.
- The seed runs came from a script outside this branch, because it needs a second build for fertility 4; the sweep files give the rows with fertility 1. One of the twenty was run as a file. The rows with growth were measured again after a growing body could leave a wall, and the rows with carcasses at `c0062db8d`, after hunters of the night stopped eating from them. Each time the settings that the change does not touch gave the same runs as before (80 and 64 control runs), so those rows stand.

Risk level: Full (`verify_impact.py`, `main.cpp`)

## Review notes

- **With `--growth on` in a window a child is still drawn and picked at full size.** The drawing is step 2; nothing in play switches growth on.
- The refusal of a line `layers` without any layer now reads "names no layer of the world", since there are four.

### Questions for the version's text

1. Is a minute the right time for a body, or does the open world get too full of them?
2. Grazers eat from their own dead when they are hungry. Does that fit Evo, or should only hunters do it?
3. A body gives the ground back only what grazing took, so in the full open world you hardly see it. Should bodies feed the ground more than that? With four times as much, a few more creatures stay alive; fewer deaths are not shown.

### For the next worker

- Draw a body from `World::carcasses()->lying()`: `grown` is its size share at death, `left / laid` how much is there, `tick` when it died. A creature's own size is `body_radius(creature, settings)`, no longer `creature_radius * body.size`: `world_drawing.cpp`, `presentation.cpp`, `picking.cpp` and `application.cpp` still use the latter.
- Switch on carcasses alone first; both together only with the ground on; never growth alone. Two rounds of 64 seeds still differ by about 5 points in families that die out, so do not weigh a smaller difference.
- 64 seeds from four starts take about half a minute a seed for ten settings on four cores; the open world takes several times that.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmzcWvnGxp86kAJpBD) · [tester](https://claude.ai/code/session_01PNJvEogfaVn9j21ujNkzoX) · [reviewer](https://claude.ai/code/session_01PNJvEo74zQzK98erXXTthM) · [orchestrator](https://claude.ai/code/session_01PNJvEmMAko9mvfZzh5Tqse)

Effort: 200.8k tokens written (≈ 309 pages) · 37.6M read · $25.60 at 2026-12 prices, 14:28 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmzcWvnGxp86kAJpBD","role":"worker","written":200770,"read":37607647,"usd":25.6,"model":"opus","at":"2026-12-23T14:28:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
