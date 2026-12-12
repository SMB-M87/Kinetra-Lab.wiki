# feat(labs): sound in the labs (#828)

*Pull request [SMB-M87/Kinetra-Lab#888](https://github.com/SMB-M87/Kinetra-Lab/pull/888), merged 2026-12-12 from `feat/828-sound-in-the-labs`.*

## Problem

Kinetra has procedural sound effects since SMB-M87/Kinetra#352 (`Runtime::audio()`, the palette `kinetra::sounds::`, `SoundSettings`, `sound_row()`), but no lab plays one. The labs need their moments mapped to effects, one `SoundSettings` per run with the user's defaults (sound on, volume 0.3), and a SOUND row in each settings panel, without the simulation ever knowing about sound.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Tests see a session's sounds | `kinetra_lab::Session::sounds()`, the cues queued since the last render(), empty by default; each lab returns its `SoundCues::pending()`. | A test checks a click or a moment through the session, as it reads `status()` and `debug_rows()`. |
| Where a sound starts | A shared `kinetra_lab::SoundCues` per session (`labs/shared/include/kinetra_lab/sound.h`): `advance()` queues an effect (`play()`, `click_if()`), `render(Runtime &)` hands the queue to `runtime.audio()` with `flush()` and applies the run's settings when they changed. | `Session::advance()` has no `Runtime`; `render()` has. The queue is bounded (16 cues, `kinetra::SoundMixer::max_voices`) and readable (`pending()`), so a test checks which moment queued which effect without a sound device. |
| How a game moment is seen | Dotio's session reads its application after the ticks of a frame and compares with the frame before (`dotio::SoundMoments` in `labs/dotio/include/dotio/presentation/sound.h`). It reads, never writes. | Sound from presentation code only, as the issue and Kinetra's `audio.h` ask; no event list in the simulation, so its fingerprints and hashes stay as they are. |
| The run's one setting | `GuideMemory::sound`, a `std::shared_ptr<kinetra::SoundSettings>` next to `accessibility`, with `sound_of(memory)`; the launcher puts one value in every lab's memory. | Same path as CALM MODE (#718's lesson: one place founds the setting for the launcher, alone, the tour and captures). |
| The SOUND row | `settings_rows()` takes the `SoundSettings &` and adds `kinetra::sound_row()` right after CALM MODE; its card `<lab>.settings.sound` in each lab's `docs/cards.md`. | Every lab's panel shows it in the same place; `with_cards()` names the card. |
| UI click | `click()` on a frame where the pointer pressed, a click or a touch tap (`kinetra_lab::pointer_pressed()`, the UI kit's `Actions::point.started`), and the lab's interface took the press: the guide (`?`, hints, tour card: pressed in `pointer` but not in the guide's `input`), the settings toolbar or panel (`modal`), or the debug menu (`captured`). One line per lab in `advance()`; i4sim has two, because its guide and panels are read in two functions. | Every lab computes these three already; one rule, no per-button code, small hooks in Dotio's and Evo's presentation while #883 and `integration/694-hand-tools` are open. |
| Launcher menu clicks | Out of scope here: the menu is Kinetra's `run_launcher()`, filed as SMB-M87/Kinetra#391 for a separate worker. Lab's launcher shares the run's one `SoundSettings` with every lab, and the labs' `flush()` leaves it applied on `runtime.audio()` for the menu. | Engine mechanism goes to Kinetra; decided by the orchestrator, 2026-12-12. |
| Captures | The capture tool sets `SDL_AUDIODRIVER=dummy` next to its `SDL_VIDEODRIVER=offscreen` (`tools/capture/src/main.cpp`). The SOUND row shows ON in captured panels, as for a player. | Out of scope: sound in captures. A capture on a machine with speakers stays silent; settings stay the player's defaults. |

### Moments → effects

Decided by the orchestrator, 2026-12-12, as advised. Gains are per cue, on top of the effect's own volume and the master volume 0.3.

**Every lab (Demo, Dotio, i4sim, Evo)**

| Moment | Effect | Gain | Advice |
| --- | --- | --- | --- |
| A click the interface takes: settings toolbar (SETTINGS, DEBUG, time controls), an open settings panel, the debug menu, the guide's `?`, a hint, the tour's card | `click()` | 1.0 | Yes. |
| Ctrl opens or closes the settings panel (a key, not a click) | none | – | No: keys have no sound in the issue; easy to add later. |

**Dotio**

| Moment | Seen as (presentation reads the application after the frame's ticks) | Effect | Gain | Advice |
| --- | --- | --- | --- | --- |
| The player is hit (an arrow takes 10, a kamikaze 30) | `player.health` fell since the last frame, with no reset in between | `hit()` | 1.0 | Yes; at most one per frame. |
| Something gained: an enemy caught by contact (+20 mana, +40 from a recovering one) | `player.mana` is more than 5 above what the frame's ticks regenerate (0.1 per tick, up to the full bar) | `pickup()` | 0.8 | Yes. Dotio has no gifts; the catch is its "gift". A full mana bar hides a catch: accepted. |
| A bolt kills an enemy | `player.kills` rose | none | – | No: with HOLD CLICK SHOOT it fires often and would drown the rest; `pickup()` at 0.5 is the alternative. |
| Death (#476) | `simulation().reset_count()` rose | `death()` | 1.0 | Yes. When #476 lands its death moment, it calls the same cue there. |
| The hunter's warning: an enemy turns kamikaze | the number of active enemies in the Kamikaze state rose, frozen ones included (one coming back into the active area is no new hunter) | `warning()` | 0.8 | Yes, with a cooldown of 2 s of frame time so a swarm does not beep on. |
| Paused, or a tick by T | moments come only from ticks, so none while paused | – | – | – |

**Demo, i4sim, Evo**

| Moment | Effect | Advice |
| --- | --- | --- |
| UI clicks (above) | `click()` | Yes. |
| i4sim: a product delivered; Evo: a birth or a death; Demo: a contact | none | No: these happen many times a second in a full world and would be noise; each fits a later issue with a sound that sums them. |

**Launcher**

| Moment | Effect | Advice |
| --- | --- | --- |
| A click on a menu row or a footer button (DEMO, a configuration, BACK, EXIT) | `click()` | Out of scope: SMB-M87/Kinetra#391. |
| Evo's school wait page (`launcher/src/school_wait.cpp`, Lab's own) | none | It has no button (Escape leaves), so nothing to click. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Sound does not touch the simulation | Dotio: two sessions with the same seed and scripted input (move, turn and shoot for 20 s of game time, with a hit every 2 s alike in each), one with sound on and one off (and one never rendered); a hash of the player (position, health, mana, kills), the resets and every simulated enemy's position and state is equal every second | graphics (`dotio_presentation_tests`) |
| One setting for the run | `GuideMemory::sound` is never null; `sound_of()` returns the memory's value or a fresh default (on, 0.3); the launcher's memories share one value | dev (`shared_tests`, `guide_tests`, launcher tests) |
| SOUND row | `settings_rows()` has SOUND after CALM MODE, over `settings.on`; `settings_row("SOUND")` finds it; each lab's card `<lab>.settings.sound` exists (the explain tests fail on a row without a card) | dev (`lab_tests`, each lab's explain tests) |
| A toggle applies | `SoundCues::flush()` applies changed settings to `runtime.audio()` (`settings()` reads them back) | graphics (`lab_guide_graphics_tests`) |
| Moments queue their effect | Dotio: a set health drop queues `hit()`, a mana jump `pickup()` at 0.8, a reset `death()` alone, a new kamikaze `warning()`, none again within 2 s, and none for a frozen kamikaze that unfreezes; at 50 and 1000 ticks a frame regeneration alone plays nothing and an arrow still hits | graphics (`dotio_presentation_tests`) |
| UI clicks in every lab | Demo, Dotio, i4sim, Evo: a click on the SETTINGS toolbar cell queues one `click()`, a click on the world nothing; Dotio: a tap on the panel's RESUME clicks, a tap on the world not, render() empties the queue; i4sim: a click on the guide's `?` clicks (its other line) | graphics (each lab's `presentation_tests`) |
| The queue is bounded | more cues than the mixer's 16 voices in a frame keep the last 16 | dev (`lab_tests`) |
| Captures and tests silent | capture sets `SDL_AUDIODRIVER=dummy` unless set; the `software-gl` test presets (graphics, ci) set it too; the capture smoke and flash tests still pass | review, graphics |

## What and why

Closes #828

Plays Kinetra's sound effects in the labs, from presentation code only, with one SOUND setting for the run.

- `labs/shared`: `kinetra_lab/sound.h` (`SoundCues`), `GuideMemory::sound` and `sound_of()`, the SOUND row in `settings_rows()`, `Session::sounds()`.
- Every lab: one `click_if(pointer_pressed(...))` line in `advance()` and `flush()` in `render()`; Dotio's `SoundMoments` (`dotio/presentation/sound.h`) for hit, catch, death and hunter.
- The launcher shares one `SoundSettings` with every lab; the capture tool and the graphics test presets use SDL's dummy audio driver.
- Docs: labs/README.md "Sound", Dotio's README "Sound", the SOUND row in docs/launcher-overlays.md, a `<lab>.settings.sound` card per lab (cards.h regenerated).

Out of scope: the launcher menu's click (SMB-M87/Kinetra#391), a volume row (Kinetra follow-up), sound in captures and the release video.

## Release video

- **Title card** The labs make sound.
- **Plain narration** Dotio now sounds when you are hit, catch an enemy, die, or when an enemy turns into a hunter; every button clicks. One SOUND switch in the settings turns it off in every lab.
- **Programmer narration** Sound is presentation only: the session watches what the frame changed and plays Kinetra's procedural effects in render(), so a run with sound hashes the same as one without.
- Film: Dotio at MEDIUM; walk into a group until a kamikaze beeps, get hit, catch one, die; then open SETTINGS and switch SOUND off. Recorded with sound (the capture tool is silent, so a screen recorder).

## Verification

Lab block, after the review fixes (f351b852, on `origin/main` fb285cf8); CI green on b0117a7e, approved in round 2:

- `cmake --build --preset dev` on the targets of `verify_impact.py`; `ctest --preset dev-fast` on its regex: 157 tests passed.
- `cmake --build --preset graphics` on its targets; `ctest --preset graphics -L graphics` on its regex: 114 tests passed (the new Dotio, Demo, i4sim and Evo cases, the shared flush case, the capture smoke and the calm-mode flash check among them).
- clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean. `tidy_changed.py --base origin/main`: 22 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py`: clean.

## Review notes

- `settings_rows()` gained a parameter: every mirror of the panel (Dotio's and i4sim's presentation tests, the capture stage and tour, the launcher's runtime tests) passes a `SoundSettings` too. Only the graphics build compiles `launcher/tests/runtime_tests.cpp`.
- i4sim's blueprint screen and the inspectors' own clicks play nothing: the rule is the guide, the settings toolbar or panel and the debug menu.
- Evo's hook is one line in `session.cpp` plus the `make_settings()` parameter, so `integration/694-hand-tools` should merge cleanly; its new toolbar buttons can call `sound_.click_if()` when they want a click.

### For the next worker

- A new settings row needs a card in each lab's `docs/cards.md` and the four `src/cards.h` regenerated with `make_cards.py` (labs/README.md, "Explain cards"); the explain tests fail otherwise.
- `make_cards.py` does not wrap: a card's `what`, `why` or `try` line longer than about 95 characters makes `src/cards.h` exceed clang-format's 110 columns, and CI's format step fails on the generated header (b0117a7e).
- `SoundMoments` reads the world after the ticks; #476's death moment can call `death()` there instead of watching `reset_count()`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnpzcTWCXSsnSq8WHS) · [orchestrator](https://claude.ai/code/session_01PNJvEntYg1ioAvdVD73sMD)

Effort: 104.9k tokens written (≈ 161 pages) · 50.1M read · $14.07 at 2026-12 prices, 02:47 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnpzcTWCXSsnSq8WHS","role":"worker","written":104888,"read":50146861,"usd":14.07244442,"at":"2026-12-12T02:47:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
