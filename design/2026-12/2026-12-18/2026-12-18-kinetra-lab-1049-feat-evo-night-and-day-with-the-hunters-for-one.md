# feat(evo): night and day with the hunters for one line

*Pull request [SMB-M87/Kinetra-Lab#1049](https://github.com/SMB-M87/Kinetra-Lab/pull/1049), merged 2026-12-18 from `feat/1048-evo-night-day`.*

## Problem

Evo's direction D ([redesign](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/evo/docs/redesign.md#minute-four-the-first-night), "Minute four") has a first night at minute four in which hunters wait at the edge of the fire's light. Ada's line today has no night and no hunters: the one-line world (`--graduates --settle --one-founder`, ADA'S LINE in the launcher) founds `hunters = 0`, and its founders are grazer graduates only, so no hunter ever comes. The epic gives no rules for night and day beyond that page. This pull request proposes them, measures them headless over ten seeds and ten minutes first, and draws them only once the numbers are judged fair to a newcomer.

What Evo already has, and this builds on:

- **Hunters** (`Role::hunter`, `WorldSettings::hunters`, `prey_energy`): a hunter's attractor is the nearest grazer it smells; a catch kills the grazer.
- **Shelter** (`World::sheltered`): within `fire_glow` (6) of a burning fire, or `hut_shelter` (1.5) of a hut, no hunter smells or catches a grazer.
- **A star** (`star_at`, `FlowSettings::day_seconds` 240): only for `--ecology flow`, whose plants it lights; the window already dims a flow world's floor by night (`night_share` 0.45). Ada's line uses pieces, not flow, so this clock does not reach it.
- **A stored hunter**: `stored_open_world_hunter()` (#910), the schooled hunter the release's open world keeps; no school runs to make it.

**The engine needs no change.** A night is a clock of whole ticks and a few comparisons, and the hunters reuse the world's own rules; no new mathematics, so `check_math.py` holds.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The clock | A day of 240 s of light and a night of 60 s: nights at 240–300 s and 540–600 s, so ten minutes hold two nights. Counted in whole ticks from tick 0, like `star_at` | The page's first night at minute four; the second night ends exactly at the ten minutes a newcomer watches. *Alternatives:* the flow star's 240 s day, half dark (first night at 120 s, before FIRE on 2 of 10 seeds in the sparse-meadow table); a 180/60 cycle (first night at minute three) |
| Who turns it on | A `NightSettings night` in `WorldSettings`, off by default; `found_one_line()` turns it on, so `--one-founder` and ADA'S LINE get the same night (not with `--hunters` or `--ecology flow`); `kinetra_evo --night on\|unsheltered\|off [--night-pack N]` for measuring | **The user, 2026-12-18 (form, 19:26 UTC, which replaces the 19:16 answers):** no objection to the rules as proposed, only in this world, a line without a fire may die out. Every other world, save and fingerprint stays as it is (pitfall #718: `one_line_settings`, `found_one_line` are the only founders) |
| Hunters at nightfall | **A pack drawn for the family:** at each nightfall every living grazer draws a hunter with a chance of one in six, at least one, at most eight (`NightSettings::pack_share`, `pack_limit`; `pack` above zero or `--night-pack N` fixes it). The hunters are mutated copies of `stored_open_world_hunter()`, each at a free point within one `fire_glow` of the world's edge | The user (form, 19:26 UTC): *"Random naar verluidt van de populatie"*; the orchestrator's reading: random per night, scaled with the population, deterministic for the seed. My details: one in six keeps the first night near the measured pack of 3 for a family of about ten and lets a big family meet up to eight; the draws come from the placement stream at nightfall only, so nothing before the first night changes |
| Hunters at dawn | Tonight's pack leaves at dawn: removed, counted as `left`, not as died. A hunter of the pack neither starves nor has children; a hunter the hand releases lives by the day's rules and stays (the tester's finding, f2a6adeb). A world the hand touched stores the pack on its line `hand` by night | The night's danger is the pack and the 60 s alone, drawn anew each night and not grown by feasts, so a newcomer learns that fire and huts are what count; with today's costs a founder hunter starves in about 33 s, and a feast would multiply them |
| Keeping them off | Today's shelter, unchanged: the light of a burning fire (`fire_glow`) and a hut's `hut_shelter` | Already the rule and already tested; the page's "kept off only by the light of a fire" holds, huts being D's next rung |
| The pre-night part | Founding with the night changes nothing before 240 s: no random draw until nightfall, `hunter_rescue_below` 0 in a world of one line | The first four minutes of every seed stay those of [a sparse meadow for one line](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/evo/findings.md#a-sparse-meadow-for-one-line); a test checks it |
| What the run writes | `run.json` keeps `night`, `day_seconds`, `night_seconds`, `night_pack`, `night_shelter`; a hunter that leaves at dawn is a death of cause `left` in `lineage.jsonl`; the tally counts `nights` and `night_hunters` | `night.py` reads the nights from the run and the catches from the lineage, at their tick; no new file, and the chronicle (which the window tells) is untouched until the look is chosen |
| The measurement | A sibling of `pace.py`, `tools/evo_observe/night.py`, over the same output: per seed and night, a fire burning at nightfall, grazers before, caught and after, and whether the line lived; with `pace.py`'s FIRE and HUT. Ten seeds, 600 s, with the night and with `--night unsheltered` (the hunters ignore light and huts) for "without a fire" | The issue's questions; with a fire before the night on nearly every seed, the line *without* a fire is only seen by a run in which the fire does not shelter |
| Fair to a newcomer | No line dies out; FIRE before the first night on ≥ 9 seeds; HUT by 600 s on ≥ 9 (today's 9); with a fire, the first night takes at most a third of the family on most seeds | The pace the sparse meadow met, kept through the nights. Ranges are this plan's reading, for the orchestrator to judge |
| If it is not fair | Tune in this order: `pack_share` (1/6), `pack_limit` (8), the night (60 s); never the ladder or the first minute (#1034) | Out of scope says so |
| The look | **Nights alternate between moonlit (mockup A) and dark (B)**, the first by the seed (`NightClock::moonlit`: night *n* is moonlit when *n* + seed is even), for the eye only. Moonlit: floor at 70 % with a 30 % silver cast, outside the light at 50 %; dark: floor at 30 %, outside the light at 22 %. **Cosier fire:** its light 1.4 times brighter by night with two warmer rings toward the hearth that flicker with its flame (steady under calm mode). Hunters keep their colors with a red rim; the small amber clock under the ladder (`NIGHT 1  DAWN IN 0:43`), with its card; no large clock | The user (form, 19:26 UTC): *"Afwissellend tussen A en B en iets meer coziness/vibeness"*; the orchestrator's reading: alternate deterministically per seed, the fire's warm glow counting for more, C out. My details: strict alternation rather than a random moon, so every run shows both looks within ten minutes; the silver cast because a dimmed floor alone barely differs on Evo's dark ground (stills below) |
| A line with no fire at nightfall | The hunters catch anywhere outside a hut; unsheltered, the drawn pack spares the first night but three lines die in the second (seeds 2, 6, 7). The chronicle says why: at nightfall *Meadow kept a fire as night fell* or *Meadow had no fire as night fell: hunters come*, and when the last grazer is caught by night *Meadow died out in the night: no fire kept the hunters off*, each with its card (`night_lit`, `night_dark`, `died_in_night`, new `EventKind`s that `events.jsonl` names too) | The user must be able to see why a line died (orchestrator, 2026-12-18); the chronicle is where Ada's line already tells its fire and its end |
| The name of whom you follow | Unchanged here; the night's texts name no founder: the chronicle says the tribe (*Meadow*), the clock's card says *a line* | The user's third answer (*"De naam van wie je volgt is altijd anders en random gebonden aan de seed"*) becomes its own issue, filed by the orchestrator after this one |

## The numbers

Ten seeds, 600 s, Release, `--graduates --settle --one-founder` ([findings](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1048-evo-night-day/labs/evo/findings.md#night-and-day-for-one-line)). Before the first night every seed is the same world as without the night.

| Rules | FIRE before night 1 | HUT by 600 s | Lines lost | Night 1 caught (median, max) | Night 2 caught (median, max) |
| --- | --- | --- | --- | --- | --- |
| No night (today) | — | 9 of 10 | 0 | — | — |
| Pack of 3 (proposed first) | 10 of 10 | 8 of 10 | 0 | 6 %, 24 % | 10 %, 21 % |
| **Drawn, 1 in 6 per grazer (chosen)** | 10 of 10 | 9 of 10 | 0 | 3 %, 12 % | 9 %, 29 % |
| Pack of 2 | 10 of 10 | 9 of 10 | 0 | 9 %, 19 % | 8 %, 14 % |
| Pack of 3, no shelter (no fire) | 10 of 10 | 9 of 10 | 1 (seed 5, 272 s) | 36 %, 82 % | 29 %, 34 % |

Caught: the hunters' share of every grazer that lived that night, its births counted. The drawn pack was 1 to 3 on the first night (1 on six seeds) and 2 to 8 on the second. Unsheltered with the drawn pack: no line dies in the first night, three in the second. Seeds 11 to 30: pack of 3 and pack of 2 each lose only seed 25, at 223 s, before the night (as without it), HUT on 18 of 20; without shelter three lines die (11, 25, 28) and HUT on 17.

## The window

Seed 1: the first night, moonlit, at 256 s, and the second, dark, at 556 s, as drawn on 079f603d:

| Moonlit | Dark |
| --- | --- |
| ![moonlit](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1048-evo-night-day/docs/media/2026-12-18-evo-night-moonlit.png?raw=true) | ![dark](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1048-evo-night-day/docs/media/2026-12-18-evo-night-dark.png?raw=true) |

## Open questions for the version's text

- Should the moon ever change a rule (say, hunters see farther by moonlight), or stay for the eye?
- Is one hunter in six grazers the right threat for a big family's second night (seed 4 lost 14 of 43)?

## Mockups

Seed 1 at 256 s, 16 s into the first night, a pack of three at the camp's light (drawn from a patch that is not in this pull request):

| A: moonlight | B: deep night, red-rimmed hunters, small clock | C: blue night, large clock |
| --- | --- | --- |
| ![A](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1048-evo-night-day/docs/media/2026-12-18-evo-night-a.png?raw=true) | ![B](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1048-evo-night-day/docs/media/2026-12-18-evo-night-b.png?raw=true) | ![C](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1048-evo-night-day/docs/media/2026-12-18-evo-night-c.png?raw=true) |
| The meadow outside the fire's light at half brightness, the light brighter; no clock: the dark is the clock | Outside the light almost black, hunters keep their colors with a red rim; *NIGHT 1 DAWN IN 0:43* under the ladder | A blue cast outside the light; the clock large under the ladder |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The clock: night at 240–300 s and 540–600 s, in whole ticks | Unit test of the night's phase at the ticks around each edge | Targeted |
| Nothing changes before the first night | A world of one line with and without the night: the same creatures, food and camps at 239 s on seeds 1 to 3 | Targeted |
| Worlds without the night are unchanged | The existing fingerprint and settling tests pass unchanged | Full |
| A pack comes at nightfall at the edge and leaves at dawn; set, drawn for the family, or capped | `night_tests.cpp`: count at nightfall and dawn, positions within the edge, deaths `left`; pack 3, share 1, limit 2, the same seed the same pack | Targeted |
| The hand's hunters are no pack: they pay energy, breed and stay at dawn, stored and restored by night, an empty pack too | `night_tests.cpp` (the tester's and two of mine) | Targeted |
| Night hunters neither starve nor breed | World test over one night | Targeted |
| No grazer in a fire's light or by a hut is caught by night; `unsheltered` catches there | World test with a grazer held in the light | Targeted |
| The launcher's ADA'S LINE founds the same night as `--one-founder` | The existing `launcher/tests/runtime_tests.cpp` parity test, unchanged: it compares ADA'S LINE with `one_line_settings()`, which now holds the night | Targeted |
| `night.py` reads the events and counts per night | `tools/evo_observe/tests/test_night.py` on a small fixture | Docs |
| The numbers | Ten seeds, 600 s, Release, with and unsheltered; `labs/evo/findings.md` "Night and day for one line"; posted on #1048 | — |
| Ada's line has the night; worlds with hunters or flow do not | `ladder_tests.cpp` (ADA'S LINE settings), `--one-founder --hunters`/`--ecology flow` keep validating | Targeted |
| The chronicle tells each nightfall and a line the night took | `night_tests.cpp` (seed 1 lit, seed 5 unsheltered dies once), `presentation_tests.cpp` (words and cards), `explain_tests.cpp` (cards in the docs) | Targeted |
| The clock: whole seconds from ticks, its text | `night_tests.cpp`, `presentation_tests.cpp` | Targeted |
| The window's times match the measurement for seed 1 | `ladder_tests.cpp`: CHILD to HUT as before, FIELD 311 s (gen 13) with the drawn pack | Targeted |
| The pace of one founder with the night | `one_founder_pace.cmake`: FIRE before 240 s and HUT by 600 s on 9 or more of 10, as before the night: the drawn pack meets it, so a tuning that costs a seed its hut fails there | Full |
| The look | Graphics build and tests; a still of seed 1 at 256 s against mockup B | Full |

## What and why

Part of #945.

Closes #1048

Night and day for Ada's line: the night's rules in the World, measured headless first (`tools/evo_observe/night.py`, the findings, numbers on #1048), then, after the user chose rules and look (nights alternating between mockups A and B, a cosier fire, a pack that grows with the family), drawn and turned on for ADA'S LINE and `--one-founder`. The chronicle tells each nightfall and a line the night took.

## Release video

- **Title card** The first night
- **Plain narration** After four minutes the meadow goes dark, under a moon one night and without the next. Hunters walk in from the edge, ringed in red, more of them as the family grows. Ada's family sleeps in the light of its fire, and the hunters stop where the light ends. A family without a fire would not see the morning.
- **Programmer narration** Night is a clock of whole ticks: 240 s of day, 60 s of night. At nightfall each grazer draws a hunter with a chance of one in six, and that pack of copies of a stored hunter enters at the world's edge; inside a burning fire's radius no hunter smells or catches a grazer, the rule Evo already had. Measured headless on ten seeds first: with a fire, the first night takes a median of 3 percent and no line dies.
- **Shot** ADA'S LINE, seed 1, from 3:50 to 4:30 (the moonlit first night) and 8:50 to 9:30 (the dark second) at normal speed: the clock turning to NIGHT, the dark falling, the hunters reaching the edge of the camp's warm light.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

On 6e5cab03, local: `ctest --preset dev` (all, build warning-free): 1725 pass; `kinetra_evo_arguments:one-founder-pace` (Release): 9 of 10 on pace, 7 of 10 in range; clang-format, `tidy_changed.py` (16 clean), `check_math.py` (nothing new): clean. Tester (54fa2f37, 3 tests, 1 finding fixed in f2a6adeb) and reviewer (2 should-fix and a nit, fixed in 6e5cab03 and this description).

Earlier, on 079f603d, local:
- dev: `kinetra_capture_tests kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests` warning-free; `ctest --preset dev -R '(^kinetra_capture:)|(^kinetra_evo)|(^kinetra_evo_explain:)|(^kinetra_evo_(arguments:|generations$))|(^kinetra_evo_observe_seeds$)'`: 554 pass.
- graphics: `kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests`; `ctest --preset graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:)'`: 69 pass.
- `tools/evo_observe/tests`: pass. clang-format, `tidy_changed.py` (16 clean), `check_math.py` (nothing new), `check_docs.py`, `check_copies.py`, `make_cards.py --check`: clean.
- The window at seed 1, 256 s and 556 s, checked by eye (stills above).

## Review notes

### For the next worker

- The mockup patch (look A, B, C by `EVO_NIGHT_LOOK`) was not committed; its idea: `by_night(world, point, color)` dims what lies outside `World::lit()` by night, the glow floor brightens, the clock goes at the top of `draw_ladder`.
- A run takes 0.4 s in Release: ten seeds are seconds, so measure alternatives freely.
- `launcher/tests/runtime_tests.cpp` checks ADA'S LINE against `one_line_settings()`: turning the night on in `found_one_line()` keeps them equal.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoMhZPofQSpF5nFSdq) · [tester](https://claude.ai/code/session_01PNJvEmduatL33Yrcx3G6dk) · [reviewer](https://claude.ai/code/session_01PNJvEpQ5xhvqwCh2Urw7x3) · [orchestrator](https://claude.ai/code/session_01PNJvEpVb771fafXmLjqFoX)

Effort: 189.1k tokens written (≈ 291 pages) · 71.4M read · $21.45 at 2026-12 prices, 21:29 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoMhZPofQSpF5nFSdq","role":"worker","written":189093,"read":71402525,"usd":21.4471612,"model":"opus","at":"2026-12-18T21:29:47Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
