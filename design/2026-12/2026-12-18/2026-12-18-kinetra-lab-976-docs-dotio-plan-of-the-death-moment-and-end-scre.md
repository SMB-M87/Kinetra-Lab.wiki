# docs(dotio): plan of the death moment and end screen (#476)

*Pull request [SMB-M87/Kinetra-Lab#976](https://github.com/SMB-M87/Kinetra-Lab/pull/976), merged 2026-12-18 from `docs/476-end-screen-plan`.*

## Problem

Dying in Dotio goes unnoticed. At health 0 the code calls `Simulation::reset()` in the middle of a tick (`labs/dotio/src/entities/enemy.cpp`, `Enemy::player_bumped_into_enemy()` for a kamikaze; `Simulation::update_arrows()` in `labs/dotio/src/simulation.cpp` for an arrow), which puts the player on a new cell with full health and `kills = 1`. There is no game-over state, no end screen and no record on screen. The user wants a moment in which you realize you are dead, then the numbers of the run, and a new round only after a key or a tap (decided 2026-12-05 and 2026-12-09, see #476).

What is already there:

- `dotio::RecordBook` (best round per difficulty, `offer(numbers, counts, date)`) and its file `dotio/record.json` in a Lab store (`labs/dotio/include/dotio/record.h`, `labs/dotio/include/dotio/presentation/record_file.h`), from #475 step 1 (#895); the store at every composition root and in browser storage (#898, #900); `iso_date()`, `write_within()` and `budgets` in `labs/shared/include/kinetra_lab/storage.h` (#972).
- Kinetra's UI kit (#701): `ui::Frame`, `panel`, `button`, `named_bar`, `tag`, `Theme` with `Motion` and calm mode (`kinetra/runtime/ui/`, `kinetra/view/ui/`); `TimeControl` and `RunClock` for the run's rate (`kinetra/view/time_control.h`).
- `Player::kills` is kills plus one, capped at 101, because it drives the bolt speed (`labs/dotio/src/entities/projectiles.cpp:122`, `labs/dotio/src/entities/player.cpp:40`): it is not the round's kill count.
- Every place that plays rounds without a person counts deaths through `Simulation::reset_count()`: the bench adapter (`labs/dotio/tests/bench_adapter.cpp`), the captures and the tour (`tools/capture/src/dotio_player.cpp`, `stage.cpp`, `tour/tour_script.cpp`), Evo's Dotio teacher (`labs/evo/src/school/dotio_teacher.cpp`), the sound moments (`labs/dotio/include/dotio/presentation/sound.h`) and the explored map (`labs/dotio/src/application.cpp`).

## Decisions

**D1. The game over lives in the logic, with two modes; today's behaviour stays the default.** `Simulation` gets `AfterDeath { restart, wait }` (names are step 1's to settle). At health 0 the simulation calls one `end_round(cause)` instead of `reset()`: it records the round's end (D3) and, in `restart`, calls `reset()` at once, at the same point of the tick as today, drawing no random number; in `wait` it marks the round over. `restart` is the default, so the bench, Evo's teacher, the captures, the tour and every fingerprint keep their results bit for bit and play rounds without a key; only Dotio's interactive session (`dotio::create_session`, used by the program, the launcher and the web build) sets `wait`. `continue_round()` then calls `reset()`, so `reset_count()` keeps meaning "rounds ended". *Why:* the issue's "automatic continue" for the bench and capture scripts is free when it is today's code path, and a fingerprint test proves nothing else changed.
  - Places that found a Dotio world, to check that each one picks the mode it means (pitfalls, #718): `grep -rn 'create_session\|dotio::Simulation\|dotio::Application' labs tools launcher` (the list above). All keep `restart` except the session; the new capture scene of D9 sets `wait`.

**D2. After the death in `wait`, the world runs on and the player is inert: "the dying ticks".** No input (move, shoot), no damage, no regeneration, no kamikaze bump; enemies, arrows and bolts move on; `survival_seconds()` stops. The presentation slows the run down to a stop (D4), so the picture shows the hit and the world settling, then freezes; after the freeze no tick runs until the continue. *Why:* a logic that froze at the death tick would leave nothing to slow down; a few dying ticks show the arrow land or the kamikaze burst.

**D3. What the round's end records** (`RoundEnd`, step 1): the `RoundNumbers` of `record.h` (difficulty, simulated seconds survived, kills, highest bolt speed); the cause (`arrow` or `kamikaze`) and the direction it came from (from the player toward the arrow's origin, the reverse of its velocity; toward the kamikaze's center); the health of the last 5 simulated seconds at 10 samples per second as a share of the maximum (50 samples, the last at the death); and what the logic knows of whether the round counts (D6). Kills is a new counter of enemies killed in the round, not `Player::kills`. The highest bolt speed is the speed of the fastest bolt shot in the round, in the HUD's unit.

**D4. The slow-down: the run's rate falls from full to zero over L seconds of real time, then a freeze of 0.3 s, then the screen fades in.** The rate follows `(1 - t/L)^2`, so about L/3 simulated seconds pass. L is 1.0 s, the user's choice from the mockups (below). In calm mode (`Accessibility`, reduced motion) there is no slow-down and no fade: the picture freezes at the death. A headless `Slowdown` (rate factor at a real time, done or not) goes into Kinetra's view next to `TimeControl`, because a rate ramp is an engine mechanism without a game rule ([architecture boundaries](https://github.com/SMB-M87/Kinetra/blob/main/.agents/README.md#architecture-boundaries)); Dotio passes L and the hold.

**D5. One end-screen component on Kinetra's UI kit, shared with i4sim's end report (#494).** `ui::end_screen()` in `kinetra/runtime/ui/end_screen.h`: a description (title, a subtitle line, an optional badge such as NEW RECORD, a list of sections, the action's label and hint) and one immediate-mode call that draws it in a rectangle, picks the action and returns whether it was taken. Sections: figures (label, value, an optional comparison line marked better or worse), a series graph (label, samples, range) and text lines (for notes such as "not counted", and #494's stalls). Dotio fills it in step 2b, i4sim in #494. The layout is A, the user's choice: a centered card; the component takes the area to draw in and stacks the figures two by two when the card is narrow. *Why Kinetra:* the kit's widgets live there and a second lab uses it.

**D6. What counts for the record** (open question of #476): a round counts when, from its start to its death, INVULNERABLE was never on, the balance stayed its difficulty's preset (no debug tuning, no edited balance scene of #502), and time ran at full speed (no slower speed, no single step; pausing is allowed). The logic knows the first two; the session adds the third. The end screen says why a round did not count.

**D7. The record is kept per difficulty** (open question of #476, the agent's advice): `RecordBook` already does, and the screen compares a round only with its own difficulty's record.

**D8. The continue: a fresh press of Space or Enter, or a click or tap on the screen outside other widgets, after an input lock of 0.5 s from when the screen shows.** A key or button already held at the death (the shoot key, a movement key) does not count. Escape still opens the settings. *Why:* a player who dies while firing would otherwise skip the screen without seeing it.

**D9. A capture scene of the moment for the release video** (step 2b): `dotio-end-screen`, a seed and scripted input that die to an arrow, in `wait`, filmed through the slow-down, the freeze and the screen.

### Decided on 2026-12-18

D1 to D9 accepted as written by the orchestrator; D6, D7 and D8 are decided by the orchestrator.

**Decided by the user on 2026-12-18 (form, 07:48 UTC):** layout **A**, the centered card over the dimmed maze (not the advised B); slow-down **L = 1.0 s**. So the end screen is one card centered in the window over the frozen maze dimmed to about 45 %, with the title and an optional badge on one row, the cause line, the figures in one row of four (two by two when the card is narrower than about 480 px, as on a phone in portrait), the health trace, the notes and the continue action centered at the bottom. No marker of the hit's side in the picture: the card covers the player, so the side is in the cause line.

### For the user: look and feel (mockups)

[Mockups](https://claude.ai/artifact/T8haAX6B7HwxBmgbQz428b): a Dotio scene that plays the death; switch the layout and the slow-down length, and mark a new record or an INVULNERABLE round.

- **Layout:** A, a centered card over the dimmed maze; B, a side panel with the frozen maze bright beside it and a marker of where the hit came from (the agent's advice: the moment stays visible while you read); C, a band across the bottom, like a scoreboard.
- **Slow-down:** 0.5 s (a hit-stop), 1.0 s (the agent's advice) or 1.8 s (dramatic, long once deaths are frequent).

Chosen on 2026-12-18: A and 1.0 s.

## Test plan

| # | Step | Test | Where |
| --- | --- | --- | --- |
| T1 | 1 | `wait`: an arrow brings health to 0; the round is over, `reset_count()` unchanged, the player stays where it died; further ticks do no damage, move the player not, shoot no bolt, and stop `survival_seconds()`; `continue_round()` starts a new round with full health and `reset_count()` one higher | `labs/dotio/tests/dotio_tests.cpp` (headless) |
| T2 | 1 | The same for a kamikaze; the cause and its direction match the hit for arrows from four sides | same |
| T3 | 1 | `restart` is bit-identical to main: every fingerprint test passes unchanged, and a long seeded run with deaths hashes the same state as before (state hash per tick, before and after the step's commits) | `dotio_tests.cpp`, `metamorphic_tests.cpp` |
| T4 | 1 | The round's numbers: kills counts past 100; the highest bolt speed is the fastest bolt shot; seconds survived equals `survival_seconds()` at the death; the health trace has 50 samples ending at 0 | `dotio_tests.cpp` |
| T5 | 1 | What counts: INVULNERABLE on at any tick, or a changed balance, marks the round as not counting | `dotio_tests.cpp` |
| T6 | 1 | The bench adapter, the captures and Evo's teacher still play rounds without a key (their suites, plus a bench run with deaths) | existing suites |
| T7 | 2a | `Slowdown`: rate 1 at the start, falling, 0 at L, done after L plus the hold; L = 0 freezes at once | Kinetra `tests/view/` (headless) |
| T8 | 2a | `end_screen()` window-free: every section's rectangle inside the area at a desktop and a phone size, the action picked by a press on it, nothing picked during the lock | Kinetra `tests/runtime/` (headless frame) |
| T9 | 2b | Dotio's session: a death in `wait` slows down, freezes, shows the screen; Space after the lock starts a new round; a shoot key held from before the death does not; a tap does; calm mode freezes at once | `labs/dotio/tests/presentation_tests.cpp` (graphics, headless) |
| T10 | 2b | The capture scene `dotio-end-screen` renders | `tools/capture/tests` (graphics) |
| T11 | 3 | A counted round that beats the record is saved and shown as NEW RECORD; a new session on the same store (a restart) shows it as the record; a round with INVULNERABLE shows the note and leaves the book; per difficulty | `labs/dotio/tests/record_tests.cpp`, `presentation_tests.cpp` (MemoryStore and FolderStore) |
| T12 | 3 | The record survives a reload on the web, as #475 step 3 checked browser storage | the web build's storage test |

## What and why

Closes #476

The plan of #476 in four pull requests (the issue's three steps, with step 2 split because its component lives in Kinetra); this pull request holds the plan and merges last, with the documentation of the finished feature (`labs/dotio/README.md`, its cards). Each step's section below stands on its own.

## Merge train

The manager (this session) starts each step as its own session and merges it to `main`, one by one, with no integration branch.

- **Step 1** (go given 2026-12-18) waits for #974 (Dotio's map and pause handling, open), which changes `application.cpp` and the session: it builds on `main` after #974 merges.
- **Step 2a** is a Kinetra pull request; started on 2026-12-18 after the user chose A and 1.0 s.
- **Step 2b** needs step 1 and step 2a, and moves `external/Kinetra` onto 2a's merge commit itself (the lab-pointer workflow waits for it).
- **Step 3** needs step 2b.

```mermaid
flowchart LR
    M["#974 merged"] --> S1["1 game over<br/>in the logic"]
    U["user picks layout<br/>and length"] --> S2a["2a Kinetra:<br/>end_screen, Slowdown"]
    S1 --> S2b["2b Dotio's<br/>end screen"]
    S2a --> S2b
    S2b --> S3["3 the record"]
    S3 --> P["this plan<br/>merges last"]
```

*Takeaway:* step 2a can start as soon as the user has chosen; step 1 as soon as #974 has merged.

### Progress

| Step | Pull request | Merged (UTC) | Merge commit |
| --- | --- | --- | --- |
| 1 Game over in the logic | #977 | 2026-12-18 04:46 | 3181815 |
| 2a Kinetra: end screen and slow-down | SMB-M87/Kinetra#418 | 2026-12-18 10:18 | Kinetra 9102673 |
| 2b Dotio's end screen | #998 | 2026-12-18 11:50 | 8011fc3 |
| 3 The record | #1008 | 2026-12-18 12:17 | 5c4a378 |

## Steps

### Step 1: the game over in the logic

- **Context:** D1, D2, D3 and D6 (the logic's part). Nothing is drawn yet; the session keeps `restart` until step 2b, so the program behaves as today after this step.
- **Build:** in `labs/dotio/include/dotio/simulation.h` and `src/simulation.cpp`: `AfterDeath`, `end_round(cause)`, `round_over()` (the `RoundEnd`, or nothing while playing), `continue_round()`; the round's kill counter, highest bolt speed, the 50-sample health trace and the counts flags. `RoundEnd` and the cause in a new `labs/dotio/include/dotio/round.h`, using `RoundNumbers` from `record.h`. Replace the two `reset()` calls at death (`enemy.cpp`, `Simulation::update_arrows`) with `end_round(...)`. The inert player of D2 in the tick's systems (`labs/dotio/include/dotio/frame/tick.h` and its source): no move, no shot, no damage, no regeneration, no bump while the round is over. Keep every random draw where it is (pitfalls: one draw per statement, no new draws).
- **Tests:** T1 to T6. Hash the state per tick over a seeded run with deaths before the first commit and after the last, in `restart`.
- **Docs:** `labs/dotio/README.md` (the round's end and the two modes), `///` contracts on every new public name; a card for the game over in `labs/dotio/docs/cards.md` only if something new is drawn (not in this step).
- **Where it meets open work:** #974 changes `application.cpp` and the session's pause handling: start from `main` after it merges.
- **Verification:** `lab`; Clang syntax check of the changed files; every Dotio fingerprint test.
- **The next step must know:** the names of `AfterDeath`, `round_over()`, `continue_round()` and `RoundEnd`; that the session must set `wait` itself; what the dying ticks do.

### Step 2a (Kinetra): the end-screen component and the slow-down

- **Context:** D4, D5 and D8's lock, as general mechanisms: no Dotio names, the durations and labels are parameters. i4sim's end report (#494) is the second user; keep its sections in mind (a series graph, text lines). The layout is A, the centered card the user chose (see "Decided by the user on 2026-12-18"), and the slow-down length Dotio will pass is 1.0 s.
- **Build:** `include/kinetra/view/slowdown.h` and its source (headless: `Slowdown{length, hold}`, `start()`, `rate_factor(elapsed)`, `done(elapsed)`); `include/kinetra/runtime/ui/end_screen.h` and `src/runtime/ui/end_screen.cpp` (the description of D5, `end_screen(Frame &, Rect, const EndScreen &, EndScreenState &) -> bool`, with the lock and fresh-press rule of D8 in `EndScreenState`). Draw only through the kit (`draw_frame`, text by role, `tag`, `button`, `named_bar` or a small series drawing in the kit's style).
- **Tests:** T7 and T8; each new test target in its rows of `tools/verify/impact.md`.
- **Docs:** `src/runtime/README.md` (the kit's table), `///` contracts; Kinetra's architecture page if a target changes.
- **Session:** a step session with source `https://github.com/SMB-M87/Kinetra` (a Lab session cannot push to Kinetra); its reviewer with source Kinetra-Lab, as always.
- **Verification:** `code` (Kinetra).
- **The next step must know:** the description's fields and the call; how calm mode changes the slow-down; the merge commit in Kinetra that step 2b points `external/Kinetra` at.

### Step 2b: Dotio's end screen

- **Context:** D2, D4, D8, D9 and the user's layout and length. Builds on steps 1 and 2a.
- **From step 2a (SMB-M87/Kinetra#418, merged at Kinetra 9102673):** point `external/Kinetra` at 9102673 or later (if a lab-pointer pull request has already moved it there, build on that). Use `Slowdown slow{1.0, 0.3}` (calm mode: `{0.0, 0.3}` and `EndScreenState{.lock = 0.5, .fade = 0}`); each frame `slow.advance(dt)`, then `if (slow.frozen()) mode = RunMode::paused; else clock.follow_rate(base * slow.rate_factor());`; once `slow.done()`, show the screen with a fresh `EndScreenState` and `state.advance(dt)` each frame. Fill `EndScreen` from `RoundEnd`: the cause line with its side as `subtitle`, four `EndFigure`s in one `EndFigures` (leave `comparison` empty until step 3), the health trace as `EndSeries`, the "not counted" reasons as `EndNotes`. Pass the whole window as `area`; the component darkens it. While the screen shows, call Dotio's HUD widgets (pause, settings, touch controls) after `end_screen()` or not at all: a press in `area` belongs to the screen unless a widget called after it takes it. A reviewer's nit left for later in Kinetra: the drawn title is not clipped to `layout.title` under a badge (step 3 shows the badge; check a long title there).
- **From step 1 (#977):** `dotio::create_session` must call `simulation().set_after_death(AfterDeath::wait)`; nothing sets it yet. After the screen, call `continue_round()`. While `round_over()` is set the tick still runs the world with only the player inert, so the slow-down is what stops the picture.
- **Build:** move `external/Kinetra` to step 2a's merge commit. In the session (`labs/dotio/src/presentation/session.cpp`, `presentation.h`): set `wait`; at `round_over()` start the `Slowdown` and feed its factor into the run's rate (`RunClock::follow_rate`), stop ticks after the freeze, fill `ui::end_screen()` from `RoundEnd` (figures: time survived, kills, highest bolt speed, difficulty; the cause line with its side; the health trace; the "not counted" note with its reasons, including the session's own: a slower speed or a single step), the maze dimmed behind the card (layout A), and the continue (`continue_round()`) on D8's input, on the desktop and the web. Record comparisons are left empty until step 3. The capture scene `dotio-end-screen` (D9) in `tools/capture/`.
- **Tests:** T9 and T10.
- **Docs:** `labs/dotio/README.md`, a card for the end screen in `labs/dotio/docs/cards.md` (Kinetra's `make_cards.py` compiles it), the capture in the media guide's list.
- **Verification:** `lab`, with the graphics preset; the web build (CI's web job) for the tap.
- **The next step must know:** where the session finishes a round (one function), so step 3 offers the record there; the end screen's comparison and badge fields that step 3 fills.

### Step 3: the record

- **Context:** D6, D7; the store of #475 (`load_records`, `save_records` in `labs/dotio/include/dotio/presentation/record_file.h`, the run's store at every composition root). Builds on step 2b.
- **Build:** the session loads the book from the run's store when it starts; where the round finishes (step 2b's one function), it keeps the record as it was, calls `RecordBook::offer(numbers, counts, iso_date(now))` and, when it changed, `save_records(store, book)`; the end screen shows each figure's comparison with the record as it was (`39 s short of 4:21`, `record 61`, or `+11 s`) and the NEW RECORD badge; the reasons a round did not count. A failed save (no room, a newer build's book) shows a short note, never a crash.
- **From step 2b (#998):** fill the comparison (`EndFigure::comparison`) and the badge (`EndScreen::badge`) in `end_screen_of()`, called from `follow_round_end()`; offer the record there when the card is built (not in `DotioSession::continue_round()`), so it happens once per round. `RoundTime` holds the session's own reasons a round does not count. `dotio::Session::end_screen()` returns the card while it shows: use it in tests. A test that plays several seconds without dodging can die (hard at 10 s): set `AfterDeath::restart` when the test is not about the end. Kinetra's nit (the title is not clipped under a badge) shows only once this step sets a badge: check NEW RECORD next to the title at a phone width. Check `mergeable_state` before taking CI as green: a conflicted head runs only CodeQL.
- **For #477** (its notes and #972's): #477 pins the best replay of each difficulty with `kinetra_lab::write_within(store, kinetra_lab::budgets::dotio_replays(web, best_names), "dotio/replays/" + time_stamp(now) + ..., bytes)`. Keep the offer in that one function so #477 can save the round's replay there and, when the record changed, store the replay's name with the record (a version 2 of `dotio.record`, with a migration, is #477's).
- **Tests:** T11 and T12.
- **Docs:** `labs/dotio/README.md` (the record on the screen, what counts), the card of the end screen.
- **Verification:** `lab`, with the graphics preset.

## Verification

Docs only: the plan lives in this description and the pull request changes no file. Each step ran its own verification block: `lab` for #977, #998 and #1008 (with the graphics preset and CI's web job for T12's browser half), `code` for SMB-M87/Kinetra#418. Each step documented itself: `labs/dotio/README.md` (the round's end, the end screen, the record), the cards and the capture `dotio-end-screen-clip`, so nothing is left for this pull request.

## Review notes

### For the next worker

- `Player::kills` is not a kill count: it is kills plus one, capped at 101, for the bolt speed.
- Every unattended player of rounds counts deaths with `reset_count()`; keep `restart` the default and they need no change.

Sessions: [manager](https://claude.ai/code/session_01PNJvEn7gRvZdbmDPNQoUMQ) · [orchestrator](https://claude.ai/code/session_01PNJvEkofghqkiVNxw8cjFr) · [orchestrator, from 06:16 UTC](https://claude.ai/code/session_01PNJvEoQD8QGK8ZJttZ7pgn) · [orchestrator, from 08:22 UTC](https://claude.ai/code/session_01PNJvEp3gs2wsDwF95L3XCB) · [orchestrator, from 09:04 UTC](https://claude.ai/code/session_01PNJvEnpKuxLbDMdUgbsStR) · [orchestrator, from 11:22 UTC](https://claude.ai/code/session_01PNJvEkrtQD1so5tizTV2js) · [orchestrator, from 12:13 UTC](https://claude.ai/code/session_01PNJvEnf8HMCoiZcNMKGgLg)

Effort: 66.7k tokens written (≈ 103 pages) · 28.4M read · $10.59 at 2026-12 prices, 12:19 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn7gRvZdbmDPNQoUMQ","role":"worker","written":66670,"read":28398455,"usd":10.58768362,"at":"2026-12-18T12:19:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
