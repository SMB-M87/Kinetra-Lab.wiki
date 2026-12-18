# feat(dotio): end screen after a death, with the slow-down (#476 step 2b)

*Pull request [SMB-M87/Kinetra-Lab#998](https://github.com/SMB-M87/Kinetra-Lab/pull/998), merged 2026-12-18 from `feat/476-step-2b-end-screen`.*

## What and why

Part of #476: step 2b of the plan in #976, Dotio's end screen. A death in Dotio no longer starts the next round at once: the world slows to a stop, freezes, and a card says how the round ended. The player continues with Space, Enter, a click or a tap.

- **`external/Kinetra` → 9102673** (Kinetra#418): `kinetra::Slowdown` and `ui::end_screen()`.
- **The session** (`labs/dotio/src/presentation/session.cpp`): `create_session` sets `AfterDeath::wait`. At `round_over()` it starts `end_slowdown()`, which runs 1.0 s and then holds 0.3 s; in calm mode it freezes at once. Once the slow-down is done, the session shows `ui::end_screen()` over the whole window (layout A: a centered card, the maze dimmed to about 45 %). When the action is taken, `continue_round()` runs.
- **The slow-down scales the time, not the rate.** `Application::run_factor` multiplies the elapsed time that `advance()` runs the world for (0 is a pause). Step 2a suggested `clock.follow_rate(base * slow.rate_factor())`. That does not work, because `TickClock::rate()` drops the fraction of a tick accumulated so far. At 60 FPS and 60 UPS a factor below 1 then never reaches a whole tick, and the world would freeze at the death.
- **The card** (`dotio/presentation/end_screen.h`, headless): `end_screen_of(RoundEnd, RoundTime)` builds the card:
  - the cause line with its side ("An arrow from the left took your last health.")
  - SURVIVED, KILLS, TOP BULLET SPEED and DIFFICULTY, with no comparisons yet
  - the health trace
  - "Not counted for the record:" with its reasons. On top of the logic's two, the session adds its own: time ran slower than real time (speed below 1, or UPS below 60), or was stepped. Pausing is allowed.
- **The continue:** D8 is held by Kinetra's `EndScreenState`. There is a 0.5 s lock, and a key or button held since the death does not count. While the card shows it is the frame's only widget before `?`, so the minimap, the time keys and explain mode's HUD registration wait. Escape and the settings toolbar still work; while they are open, the slow-down and the lock stand still.
- **Sound:** `death()` now plays when `round_over()` turns on. Before, it played at the reset, which in `wait` would come only at the continue. The continue is silent.
- **Kept on `restart`:** the launcher's Dotio previews (`applications.cpp`), and the capture tool's `Stage::start` and `start_dotio`, so the stills, the tour and the existing clips behave as before.
- **Capture scene (D9):** `dotio-end-screen-clip`, in the `style` gallery: rendered only by name, with no docs/media file. Lab's rule is that clip names end in `-clip`, so it is not called `dotio-end-screen` as in D9.
- **Docs:** Dotio's README (a new section "The end screen", the controls, the sound table), the `dotio.hud.end_screen` card, the test guide and the capture README.

## Release video

- **Scene:** `kinetra_capture <out> dotio-end-screen-clip` (seed 42, MEDIUM, 960×540, 15 fps, about 5.5 s). The player walks its square and shoots as in `dotio-clip`. After the warm-up its health is capped at 10, one arrow's worth, and the next arrow ends the round. The clip starts 1.5 s before the death. Then the world runs on for a second while it slows down (the arrows and the enemies drift to a stop), freezes for 0.3 s, and the card fades in over the dimmed maze. The scene plays the run once to find the death, then records a second, identical run.
- **Title card:** A death you can see
- **Plain narration:** When you die in Dotio, the game no longer jumps straight to a new round. The world slows to a stop, so you see the arrow that got you, and a card shows how long you lasted, your kills and your last five seconds of health. Press Space or tap to play again.
- **Programmer narration:** The logic ends the round and keeps the world running with the player inert. The session then feeds a slow-down curve into the time the world runs for, (1 − t)² over one second, so about a third of a second of the world plays before it freezes. Kinetra's end-screen component draws the card from the round's record, and an input lock keeps the fire button you were holding from skipping it.

## Verification

Block `lab`:
- `verify_impact.py` targets, dev: build exit 0; `ctest --preset dev-fast` on its regex: 329 tests. The first run had 2 failures, both fixed and rerun green: `kinetra_dotio_explain` (HARD died within its 600 frames, so only the card showed; the test now keeps `restart`, because it checks the HUD) and the capture test's list of style scenes.
- Graphics: build exit 0; `ctest --preset graphics -L graphics` on the impact regex, plus `^kinetra_capture:`: 51/51 passed, including `kinetra_capture_smoke` and `kinetra_smoke:dotio`. After the last test changes: `kinetra_dotio_graphics` 35/35.
- T9: five cases in `presentation_tests.cpp`:
  - death → slow-down: 17 to 22 ticks in the first second, more in its first half than in its second; then frozen during the hold; the screen shows within 5 frames after
  - Space during the lock does nothing; Space after it starts the next round, with full health and one more `reset_count()`
  - a held fire button and a held key do nothing; a tap continues
  - calm mode: frozen in the next frame, and the screen after 16 to 20 frames
  - a slowed round carries the note and the next one does not
  - the card's texts and figures
  - the death sound plays once at the death and not at the continue
- T10: `dotio-end-screen-clip` rendered. The frame hashes show motion until about 1 s after the death, 4 identical frames (the hold), the fade, then a still card, with the backdrop at 45 % (wall pixel 51,110,82 → 23,50,37).
- clang-format 23.1.5 `--dry-run --Werror` on the changed C++ files: clean. `tidy_changed.py --base origin/main`: 11 runs clean. A Clang `-fsyntax-only -Werror` (all warnings) on the six changed sources: clean.
- `check_math.py`, `check_docs.py`, `check_copies.py`: clean.
- CI on c10636fa (after merging main): linux, windows (CLANG64), web, clang-tidy and checks green. Tester commit 91996b8 adds 14 cases (`kinetra_dotio_end_screen_tests` and presentation cases); 578f1d76 fixes the review's input finding.

## Review notes

- `Application::run_factor` is public state that the session sets every frame, like `tick_limit`. It is clamped to [0, 1], and NaN reads as 1.
- When the run is frozen, a single step that is already queued waits for the next round: `time_.mode()` is not read while the factor is 0.
- The committed launcher stills (`launcher/previews/`) come from `Stage::start`, which keeps `restart`, so they do not change.
- The health graph is drawn by Kinetra's component; its range is 0 to 1.

### For the next worker

- Step 3 offers the record in `DotioSession::continue_round()` for the round being left, or better when the card is built in `follow_round_end()`, where `end_screen_of()` is called: that is where the comparison and the badge (`EndFigure::comparison`, `EndScreen::badge`) are filled. `RoundTime` holds the session's own reasons a round does not count.
- `dotio::Session::end_screen()` returns the card while it shows: use it in tests instead of the explain registry.
- A test that plays a session for several seconds without dodging can die (HARD at 10 s). Set `AfterDeath::restart` when the test is not about the end.
- Kinetra's nit (the title is not clipped under a badge) shows only once step 3 sets a badge.
- Check `mergeable_state` before you take CI as green: a conflicted head runs only CodeQL, not the build. This PR was dirty after main's HUD grips landed in `session.cpp`, and two review rounds passed before anyone noticed.
- While the card shows, the end screen gets only the pointer's place behind an open panel, and `?` is covered (`end_screen_input()`). Step 3's badge and comparisons go through `end_screen_of()`, called from `follow_round_end()`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnyngjWrBG2HxxSYM4) · [tester](https://claude.ai/code/session_01PNJvEmQWRiPRGDJUAAXUZK) · [reviewer](https://claude.ai/code/session_01PNJvEpAyArVe2bi7TuCDZv) · [manager](https://claude.ai/code/session_01PNJvEn7gRvZdbmDPNQoUMQ) · [orchestrator](https://claude.ai/code/session_01PNJvEnpKuxLbDMdUgbsStR)

Effort: 95.1k tokens written (≈ 146 pages) · 52.5M read · $14.53 at 2026-12 prices, 11:48 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnyngjWrBG2HxxSYM4","role":"worker","written":95075,"read":52525366,"usd":14.5311461,"at":"2026-12-18T11:48:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
