# feat(evo): Evo opens on Ada's line, with the ladder, her name and her ring (#945, step 2)

*Pull request [SMB-M87/Kinetra-Lab#1034](https://github.com/SMB-M87/Kinetra-Lab/pull/1034), merged 2026-12-18 from `feat/1032-evo-first-minute`.*

## Problem

Step 2 of Evo's direction D ([redesign](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/evo/docs/redesign.md)): put the first minute on screen. Step 1 measured the pace headless (#992, tuned in #1004): a world founded by one grazer, with sparse food and no rescue, reaches CHILD, CAMP, FIRE, HUT and FIELD in time. Nothing of it is visible yet. `--one-founder` exists only in `kinetra_evo`'s options, the launcher offers no such world, and the window draws a one-founder world like any meadow. Nobody is named or followed, energy shows only as brightness, a birth passes unseen, and nothing says what the line has reached.

**The plan came first.** The user chose look A on 2026-12-18; the code follows it. The three looks below were drawn by Evo itself on seed 1, from a prototype that was thrown away. They are taken at the first child (7 s) and after the first fire (95 s). By 95 s Ada has died of age and the camera has lost her, which is why decision 7 exists.

| | At the first child | After the first fire |
| --- | --- | --- |
| **A: chips.** The ladder as five chips that fill with their time; the name above her in large letters; a thin ring that fills clockwise | ![A at the first child](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1032-evo-first-minute/docs/media/2026-12-18-evo-d-step2-a-first-child.png?raw=true) | ![A after the first fire](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1032-evo-first-minute/docs/media/2026-12-18-evo-d-step2-a-first-fire.png?raw=true) |
| **B: steps.** The ladder as a line of five steps with time and generation under each one reached; the name in a tag with its generation; a ring of ten segments | ![B at the first child](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1032-evo-first-minute/docs/media/2026-12-18-evo-d-step2-b-first-child.png?raw=true) | ![B after the first fire](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1032-evo-first-minute/docs/media/2026-12-18-evo-d-step2-b-first-fire.png?raw=true) |
| **C: a line.** The ladder as one line: what is done, what is next, and how many of five; the name in a callout beside her, with her energy as a bar in it and no ring | ![C at the first child](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1032-evo-first-minute/docs/media/2026-12-18-evo-d-step2-c-first-child.png?raw=true) | ![C after the first fire](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/1032-evo-first-minute/docs/media/2026-12-18-evo-d-step2-c-first-fire.png?raw=true) |

The worker's pick is **A**. Its chips read at a glance and need no legend. The large name says "yours" without a box. A continuous ring reads as "fills up, then splits". B carries more (the generation per step), but its two rows take twice the height, and its segments suggest steps that the energy does not take. C's callout covers her child at the moment of the birth. A mix is just as cheap: for example A's chips with B's generation under each time.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| 1. The world | A new configuration `one_line`, labelled `ADA'S LINE`, the first card on Evo's page. It is a settling meadow without hunters, founded by one graduate of the stored schools, with no rescue and the sparse food of #999. The one-founder settings move from `main.cpp` into Evo's logic (`evo::one_line()`), so the program and the launcher found the same world. It uses the launcher's seed | Graduates are compiled in, so there is no AT SCHOOL wait and no PREPARING EVO on the web. One place for the settings keeps the window's run identical to the measured one |
| 2. Its name in the window | `configuration_of()` reads a settling meadow with one founder and no rescue as `ADA'S LINE`, so `kinetra_evo --graduates --settle --one-founder` shows the same world, ladder included | The measurement's command and the window then agree |
| 3. The hand | No hunter founder goes to school for this world, so HUNTERS is dimmed. FOOD, FIRE, STONE and DROUGHT stay as they are | A hunter pupil would bring the school wait back. The redesign drops HUNTERS from the hand anyway; changing the toolbar is a later step |
| 4. The ladder's source | A logic type `evo::Ladder` (`evo/ladder.h`), updated once a tick from the world. CHILD is the line's first birth; CAMP is the first `camp_founded`; FIRE the first `fire_lit`; HUT the first `built` of `building`; FIELD the first `built` of `farming`. Each step keeps its tick and the line's highest generation then. Times are rounded to whole seconds, as `pace.py` prints them | The same events and rule as `tools/evo_observe/pace.py`, so the window gives the measurement's times per seed. Logic, so it is tested headless |
| 5. The look | **A**: the ladder as five chips, the name above her in large letters, a thin ring that fills clockwise. Chosen by the user in a form on 2026-12-18 at 15:02 UTC | The user's choice, from the three looks above |
| 6. Names and the camera | The founder is named ADA and her first child BO, automatically. The camera follows ADA from the first frame, zoomed in to about 44 pixels per unit | The redesign's first minute: one creature that is yours, at once |
| 7. When the followed creature dies | The camera passes to the oldest living grazer of the line, which gets the next name of a short fixed list (TOLA, then others) if it has none. Confirmed by the user in the same form on 2026-12-18 at 15:02 UTC | In the 95 s mockup Ada has died of age and the camera stands still. Without a hand-over, the first minute ends with nobody to follow |
| 8. The birth | When the first child is born, a ring widens from where it appears and FIRST CHILD rises above it for 2.5 seconds. Later births are not marked | The split is the first thing to see; marking every birth would flood the screen at 30 births a minute |
| 9. The brain panel | In ADA'S LINE the automatic follow opens neither the brain panel nor the sense circles; a click on a creature still opens both | The redesign keeps the brain "behind a click"; the mockups show how much quieter the meadow is without them |
| 10. Bug #1007 | `print_settling` names each built craft by its own name; a craft it does not know is printed as that craft, never as a hut | The ladder would show the same confusion. The ladder itself counts only `building` as HUT |
| 11. The panels | The census, the chronicle and the statistics lines stay as they are in this step | Removing them is the redesign's "Goes" column, a step of its own |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The ladder follows `pace.py`'s rule | `kinetra_evo_ladder_tests`: on a world of one founder, each step's tick equals the first matching event of the chronicle (CHILD: the first birth); steps never go back; a wheel is never HUT | Unit, headless |
| The launcher's world is the measured world | The `ADA'S LINE` row's world and the world of `--graduates --settle --one-founder` on the same seed have the same fingerprint after 30 simulated seconds | Unit, headless |
| `configuration_of` names the world | A settling meadow with one founder and no rescue is `one_line`; with a rescue or two founders it is not | Unit |
| Naming, following and the hand-over | The session follows ADA on the first frame; BO is named at the first birth; when the followed creature dies, the camera follows the oldest living grazer, named from the list | Graphics |
| Everything on screen has a card | `kinetra_evo_explain_tests` covers the ladder, the ring and the birth's mark | Graphics |
| The launcher's page | The card order, the row list and the start of the new row (`launcher` menu and runtime tests); its still in `launcher/previews` | Unit, graphics |
| #1007 | A chronicle with a wheel built before a hut prints the wheel as a wheel | Unit |
| Same times as the measurement | Seeds 1 to 3: the ladder's times, read through `--seconds 600`, against `pace.py` on the same runs, reported here | One manual run |
| The web build | The `web` job's smoke run of Evo; ADA'S LINE starts without PREPARING EVO | CI |

## What and why

Part of #945

Closes #1032

Evo now opens on **ADA'S LINE**, the first card of its page, which `kinetra --variant evo` starts directly. One stored graduate founds a sparse settling meadow, so there is no school to wait for, on the web too. The camera follows ADA and her ring fills toward the split; BO is marked FIRST CHILD as he is born. The ladder's chips at the top fill with the time each step is reached. When ADA dies, the camera passes to the oldest living grazer. A click opens the brain panel, as anywhere else. `kinetra_evo --graduates --settle --one-founder` founds the same world and prints the same ladder headless. #1007 is fixed by `evo::built_words()`: each built craft has its own words, and the ladder counts only a hut as HUT.

## Release video

- **Title card** — Evo starts with one creature: Ada's line.
- **Plain narration** — Open Evo: one creature, Ada, alone in a meadow. Her ring fills as she eats; at full she splits, and her first child, Bo, appears. The chips at the top mark what her family reaches: a camp, the first fire, a hut, a field.
- **Programmer narration** — The ladder reads the same events as the headless pace measurement, tick by tick, so the window shows the measured times: on seed 1 CHILD at 0:05, CAMP at 0:28 and FIRE at 1:27. Film `kinetra --variant evo --seed 1` from the start to the first fire (about 90 s at 1x, or 20 s at UPS x4), and the hand-over when Ada dies, around minute 1:30.

## Verification

- `python3 tools/verify/verify_impact.py`: `cmake --build --preset dev` with its targets, then `ctest --preset dev-fast` with its regex: **635 passed**. `cmake --build --preset graphics` and `ctest --preset graphics -L graphics` with the impact regex: **80 passed**, the launcher's new start of Ada's line and the smoke runs included.
- After the tester's tests and the merge of `origin/main` (head `f681b54`): `ctest --preset dev-fast`, the whole suite: **1641 passed**; `ctest --test-dir build-graphics -R 'evo|launcher|menu|capture'`: **742 passed**.
- After the review's fixes (head `17a4291`): `ctest --preset dev-fast -R 'kinetra_evo|kinetra_menu|kinetra_launcher|kinetra_graphics'`: **593 passed**; graphics `-R 'evo|launcher|menu|capture|graphics'`: **843 passed**, `kinetra_smoke:launcher-evo-school` included (4.5 s, through AT SCHOOL); clang-format on every tracked file, `tidy_changed.py` (15 runs clean), `check_math.py`, `check_docs.py`, `make_cards.py --check`. The web smoke's new `evo-school` run is left to CI's `web` job.
- After merging `origin/main` (head `9b9bee8`, one conflict in `.agents/README.md` resolved): `ctest --preset dev-fast`, the whole suite: **1658 passed**; graphics `-R 'evo|launcher|menu|capture|graphics|log'`: **888 passed**. CI green on `9b9bee8`; review round 2: ready to merge.
- Review fixes: the hidden brain panel no longer takes the pointer while the line is followed (`Application::chosen()`, a session test that fails without it); the ladder's chips narrow to fit the smallest window and the top-right lines go under the top row (an explain test at 640×480 and 1280×800); `kinetra --habitat NAME` starts any of Evo's worlds, so `launcher-evo-school` and the web smoke's `evo-school` keep the school path; the docs name ten worlds and list Ada's line's tests.
- Tester: five tests in `ladder_tests.cpp` under "The tester's cases" (the window's seed-1 ladder against findings.md on all five rungs, a click, the lock and a pan ending the follow with no hand-over, hand-overs naming TOLA then KAI); no findings.
- New tests: `ladder_tests.cpp` (rungs by pace.py's rule, restart, `configuration_of`, following ADA, BO in the tick of CHILD, the hand-over, a click handing the camera over, other worlds untouched); `explain_tests.cpp` (every piece of Ada's line has a card, the first child's mark, the brain opening on a click); `runtime_tests.cpp` (ADA'S LINE starts without a school, as the measured world); `menu_tests.cpp` (order, default and the still); `kinetra_evo_arguments:one-line-ladder` (the printed ladder on seed 1).
- Same times as the measurement: `kinetra_evo --seed N --graduates --settle --one-founder --seconds 600` prints, for seeds 1, 2 and 3, `CHILD 5 s (gen 1), CAMP 28 s (gen 2), FIRE 87 s (gen 5), HUT 167 s (gen 7), FIELD 298 s (gen 13)`; `CHILD 17 s (gen 1), CAMP 7 s (gen 0), FIRE 84 s (gen 5), HUT 283 s (gen 9), FIELD -`; and `CHILD 5 s (gen 1), CAMP 9 s (gen 1), FIRE 37 s (gen 3), HUT 68 s (gen 4), FIELD 177 s (gen 9)`. These are exactly the rows of `findings.md#a-sparse-meadow-for-one-line` that `pace.py` measured.
- clang-format 23.1.5 `--dry-run --Werror` on every tracked file; a Clang `-fsyntax-only` check of each changed source; `tools/tidy/tidy_changed.py --base origin/main`; `check_math.py` (three new Evo exceptions, with reasons), `check_docs.py`, `check_copies.py`, and `make_cards.py --check`.

## Review notes

- **The camera's own follow keeps the brain closed.** `Application::following_line()` separates "the camera follows the line" from "you chose this creature". The window and explain mode both read it, so neither the brain panel nor the senses open until a click.
- **Ten cards on Evo's page.** They make three pages (4, 4, 2). The tour and the captures find their cards by `evo_card()`, so they follow the new order. The launcher-evo screenshot in `docs/media` is now stale; it refreshes with the next media refresh.
- **The generated `cards.h` must also pass clang-format.** Card fields are kept under 96 characters, so the generator's lines fit the 110-column limit.

### For the next worker

- `cards.h` is generated and checked with `--check`: never run `clang-format -i` on it. Keep each card field under 96 characters instead, or CI's format check over all tracked files fails.
- The `graphics` preset builds without `-Werror`, but `dev` and CI's `ci` have it: build `dev` before pushing presentation code (shadowed locals in `explain_screen` were caught only there).
- Seed 2's line founds its CAMP (7 s) before its first CHILD (17 s), so a chip can fill before the one before it. The next chip is always the first one not yet reached.
- When a lab's default world changes, check which smoke runs and web runs started the old default for a path the new one skips (here the school), and keep a run on that path.
- `--seconds` takes whole seconds only; a recording films at half size (`Recording::shrink`).

Sessions: [worker](https://claude.ai/code/session_01PNJvEnAKAtGawKDXeLGrq2) · [tester](https://claude.ai/code/session_01PNJvEnTRZgV3CDuYJfG47d) · [reviewer](https://claude.ai/code/session_01PNJvEmCA2KgNTamYogv24Y) · [orchestrator](https://claude.ai/code/session_01PNJvEkTeeo7JK9yYgZbdst) · [orchestrator, after the hand-over](https://claude.ai/code/session_01PNJvEkWpAQn4cmzZQYh6Xk)

Effort: 179.4k tokens written (≈ 276 pages) · 69.9M read · $21.06 at 2026-12 prices, 17:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnAKAtGawKDXeLGrq2","role":"worker","written":179403,"read":69896010,"usd":21.06060274,"model":"opus","at":"2026-12-18T17:38:44Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
