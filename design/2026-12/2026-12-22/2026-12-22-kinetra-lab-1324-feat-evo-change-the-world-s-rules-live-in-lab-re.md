# feat(evo): change the world's rules live in LAB, recorded so a run replays

*Pull request [SMB-M87/Kinetra-Lab#1324](https://github.com/SMB-M87/Kinetra-Lab/pull/1324), merged 2026-12-22 from `feat/1203-evo-live-rules`.*

## Problem

Evo's rules are fixed when a world begins: to see what more food, more mutation or a bigger night pack does, one had to start another world from the command line. A run of Evo could not be steered or repeated from outside either, as the other labs' runs can (#993). The plan is in [#1203](https://github.com/SMB-M87/Kinetra-Lab/issues/1203#issuecomment-7931305662).

## Decisions

From the plan:

| Decision | Choice | Why |
| --- | --- | --- |
| Where a live rule lives | In `World`, beside the settings the world began with; it counts from the next tick | The world must resume and replay with it |
| Food | A share of the world's own growth, 0 to 2.5; it scales the wild plants of a world with energy flows; a drought still scales what is left | One rule for both ecologies |
| Mutation | The chance per weight, 0 to 25%; a creature's inherited factor still multiplies it | The inherited trait keeps its meaning |
| Hunters at night | AUTO (the draw of today) or 0 to 8, from the next nightfall; the pack at work stays | No creature vanishes |
| Speed | x1/8 to x8, the clock's; recorded, outside the fingerprint and the snapshot | It changes when ticks run, not what they do |
| Saving | A changed rule is stored and counts in the fingerprint; an unchanged world stores and hashes as before | Old snapshots and pinned fingerprints stay |
| RESTART and RESET | RESTART keeps the changed rules, RESET puts them back | See *Questions for the version* |
| Recording | Kinetra's run record with `rule`, `hand` and the systems' rows | No second format |

Decided while building:

| Decision | Choice | Why |
| --- | --- | --- |
| Snapshot version | `evo-world 10`, written only when a rule is changed or a system is off, with one `rules` line; it holds the switched-off systems too | A run with a system off must also resume the same |
| Pack by day | Version 10 may hold a night pack by day; older versions still refuse it | TURN NIGHT switched off in the night leaves the pack there by day |
| Wild growth | `Plants::set_wild_growth` takes up to 2.5 (was 1) | The food share goes above 1 |
| `--record` | With `--control-port` or `--replay` it writes a run record; without them it films a GIF as before | Every lab records with the same flag |
| What a record holds | The command-line words that founded the world, one `config argument WORD` line each; the replay parses them again | Evo has over twenty founding options, and one parser stays one |
| Speeds above x1 | A factor of `Application` beside Kinetra's `TimeControl`, which stops at x1; slowing down with V or the time controls ends it | Only Evo needs it now, and no change in Kinetra was needed |
| Refusals | A command is refused before it changes anything; an accepted touch is recorded even if it finds no place for a piece | The attempt may already have moved the random stream |
| Hidden systems | PREPARE TICK and ADVANCE CLOCK have no row in SYSTEMS, and a stored world that switches one off is refused | Without them the world stands still or reads old data |
| Observing a run | `Application::watch` with a begin, a tick and an end; the program wires the observatory to it | RESTART needs the old world's end and the new one's begin; closing the window ends it too |
| RESTART while observing | Goes on in the first free of `DIR-2`, `DIR-3`, …; a RESTART whose folder cannot be opened is refused and changes nothing | One run per folder, nothing measured is lost |
| A changed rule in the files | `events.jsonl` gets a `rule_changed` line per rule, RESET one per rule put back; `run.json` names the rules only when they differ from the start | A reader can explain a jump; files of an unchanged rule set are byte for byte as before |
| Lines on disk | Each line is written whole and flushed | Another program can read during the run |
| Bench | All eleven worlds, founded anew per seed from the stored graduates; variants set rules and founding settings; compared only under gates, as Dotio | No schooling, so short; a population has no natural better or worse |
| Slider | Evo's own drawing over Kinetra's `ui::slider_value()` | Kinetra's has no mark, dim state, own text or colour |
| Sheet or panel | The bottom sheet where the creature's panel is a sheet, else the panel top left (in the open world beside or under the map) | Both always take the same form |
| Open at the start | The panel in LAB on a desktop, not the sheet on a phone | A sheet would cover the world unasked |
| No room for both | STATS and the creature's panel win; RULES closes whichever is in the way | One rule for every window |
| Keys | TAB picks a slider, Q and E move it a step | Evo has no arrow or letter movement since #1075; nothing else used these keys |
| Holding a slider | The finger or mouse on it is taken out of the input before anything else reads it; a press on the track jumps there, on the knob it only takes hold | Nothing below can pan, place or press |
| The window | Logs each touch and rule as `evo.command` with the same command line; it does not write a run record | Records belong to controlled runs, as in the other labs |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The pipeline keeps the tick's order | Pinned fingerprints of `kinetra_evo`; seven worlds stored by the program before and after are byte for byte equal | Targeted |
| Each system switches by its name, a switched one does nothing | `systems_tests.cpp` | Targeted |
| Each rule changes what it says, from the next tick or nightfall | `rules_tests.cpp` | Targeted |
| A snapshot after a change resumes with it; an unchanged one is as before; a wrong one is refused with its reason | `rules_tests.cpp` | Targeted |
| A run with every tool and every rule replays frame by frame, on a new world and on the stored open world | `control_tests.cpp`, `kinetra_evo_control_record_session` (3 sessions over the socket) | Targeted, Full |
| Every bad command is refused with its reason and changes nothing | `control_tests.cpp` | Targeted |
| The window logs touches and rules as commands | `explain_tests.cpp` | Targeted |
| Seed 1 of Evo's standard experiment equals its recording in every CI build; all 60 runs were compared once by hand, with GCC and Clang | `kinetra_bench_standard:evo`, `kinetra_evo_bench_adapter:*`, `kinetra_evo_bench_smoke` | Targeted |
| Files read during a run hold whole lines; a replay writes the same files as the session; RESTART starts a new folder | `observatory_tests.cpp`, `kinetra_evo_control_observed`, `kinetra_smoke:evo-observe` | Targeted, Full |
| A drag by mouse or finger changes the rule while the world runs, one command per step, and pans, places and presses nothing below | `explain_tests.cpp`, five sizes | Targeted |
| Track press, 44 px grips, two fingers, wheel, TAB, Q and E, RESET, the mark, dim HUNTERS with its reason | `explain_tests.cpp` | Targeted |
| Rules, STATS and the creature's sheet replace one another; no overlap and a card for each element; PLAY has no RULES | `explain_tests.cpp`, five sizes | Targeted |
| Knob, mark, dim knob and dim RESET are drawn | `presentation_tests.cpp` | Full |

## What and why

Closes #1203
Closes #993

Step 5 of epic #1198. It merges into `main` alone, a train of one; `integration/evo-1198` restarts from `main` after it.

- LAB gets a RULES button beside STATS with four sliders: FOOD GROWS, MUTATION, HUNTERS AT NIGHT and SPEED, each with a mark at the world's own value, and RESET.
- `kinetra_bench` runs, compares and tunes Evo's experiments (`labs/evo/experiments`).
- `kinetra_evo --observe DIR` also works beside a window, a controlled run and a replay.
- `World::tick()` runs a `kinetra::Pipeline` of thirteen named systems in the order it had; the debug menu gets a SYSTEMS section.
- `evo/rules.h` holds the four rules, their ranges, steps and words; `World::set_rules()` changes them; `Application` offers them to a window or a command.
- `kinetra_evo --control-port N [--record FILE]` and `--replay FILE [--to TICK]`, with the commands `rule <food|mutation|hunters|speed> <value>`, `rule reset` and `hand <tool> <x> <y>`.

## Release video

- **Title card** THE RULES, LIVE
- **Plain narration** Turn up the food while the family lives, and watch it grow. Turn it down, and see who is left.
- **Programmer narration** ONE LINE, seed 42, LAB, 1280 × 800: FOOD GROWS from 2 to 5 a second at day 1, then to 0.4. Each change is one recorded command, so the same run plays back frame by frame.

## Verification

Risk level: Full (`verify_impact.py`). On 5a3fac37, which holds `main` at 7c40b813, against `origin/main`; Linux, four shared cores.

- `ctest --preset dev -j3 -R '^kinetra_evo|^kinetra_bench_standard:evo|^kinetra_lab_record:|^kinetra_lab_storage:|^kinetra_bench:|^kinetra_verify_impact'`: 831 of 831 pass, the tester's 11 cases included.
- `xvfb-run -a ctest --preset graphics -j2 -R 'kinetra_evo_graphics|kinetra_smoke:evo'` and two `kinetra_graphics` cases: 63 of 63 pass. The wider selection with `^kinetra_graphics:` and `kinetra_capture`, 151 of 151, ran on b9a29d96; no drawing changed since.
- `clang++ -fsyntax-only` with `-Wshadow -Wconversion -Wsign-conversion -Werror` on the 26 changed `.cpp` files: clean. CI was green on c894e067 in every job, both Windows builds and web included.
- `tidy_changed.py --base origin/main`: 28 runs, clean.
- `check_math.py`, `check_comments.py`, `check_docs.py`, `check_logic_io.py`, clang-format: clean. `check_copies.py` names one place, the impact table's own row, which is still right. `make_cards.py --check` (215 cards) was clean on b9a29d96.
- On cf5d2066, before the merge of the sliders: `^kinetra_bench` with the other labs' standard slices and adapters, 471 of 471, without the `guarantee_mutation` gates; the full standard experiment of Evo, 60 runs, recorded with GCC in dev and equal in a Clang release build.
- Files of `--observe` on three worlds, and seven stored worlds, are byte for byte those of the program before.
- Looked at: LAB with RULES open at 1280 × 800, 390 × 844 and 844 × 390, and the open world at five sizes.
- Not run here: the web and Windows builds (CI), a real phone.

## Review notes

Three sketches were drawn for the sliders ([mockups](https://claude.ai/artifact/MJU4TBPY8P1VxoyLmWGKjM)): A, a RULES button with its own sheet; B, a fourth tab on the creature's sheet; C, a strip on top with one open slider. **A was built.** It differs from the sketch by a few pixels, and in landscape beside the open world's map its columns are narrower.

In the open world at 800 × 600 and 640 × 480 the desktop panel covers the window's middle; choosing a creature replaces it with the creature's panel. The five-size overlap check skips two pairs: STATS over the open world's map in windows at most 600 px high, which is older, and FRAME TIMES over the rules panel. After Escape to the launcher's menu, a newly started Evo session is not observed.

### For the user's review

- LAB → RULES on the desktop and on a phone: drag the four sliders while the world runs, then RESET.
- Should RESTART keep the changed rules (built so), or start with the world's own?
- Is x8 fast enough?
- Are TAB, Q and E the right keys for the sliders?
- Should the panel stay open by default in small windows with a map?

### For the next worker

- `--to TICK` stops at the end of a frame, so above x1 it stops at the first frame at or past the tick (304 for 300 at x8).
- The rows of a debug section exist only while it is open: send `do evo.sections.systems` before `set evo.systems.grow_food off`.
- `World::fingerprint()` hashes the stored world, about 20 ms on the open world in the dev build, and a record takes one each frame. Keep recorded test runs short.
- A new Evo command goes into `evo/control.h`; if the window can do it too, it calls `Application::executed` with the same line.
- A change to Evo's world, its random draws or its observatory lines breaks `kinetra_bench_standard:evo` until `labs/evo/experiments/standard.recording.csv` is recorded again (`kinetra_bench run`).

Sessions: [first manager](https://claude.ai/code/session_01PNJvEkpQLUdTTMUvyyZXFh) · [manager](https://claude.ai/code/session_01PNJvEpFexaf4jpHrFb4Na1), [its successor](https://claude.ai/code/session_01PNJvEnwo93jaLBqdUq1xR3) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd), [its successor](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2) · [tester](https://claude.ai/code/session_01PNJvEouTWxHU7FnbuUBb2F) · [reviewer](https://claude.ai/code/session_01PNJvEnCFm4VHwHzkmdynWC)
Effort: 151.7k tokens written (≈ 233 pages) · 44.3M read · $18.99 at 2026-12 prices, 05:15 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnwo93jaLBqdUq1xR3","role":"manager","written":151669,"read":44317601,"usd":18.99,"model":"opus","at":"2026-12-22T05:15:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
