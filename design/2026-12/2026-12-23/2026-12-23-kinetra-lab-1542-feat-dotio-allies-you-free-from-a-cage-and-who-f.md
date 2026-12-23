# feat(dotio): allies you free from a cage and who fight along

*Pull request [SMB-M87/Kinetra-Lab#1542](https://github.com/SMB-M87/Kinetra-Lab/pull/1542), merged 2026-12-23 from `feat/480-allies`.*

## Problem

Two of three dead ends hold nothing, and the player fights alone from the first second to the last. This is step 4 of the plan in #1429: a creature held in a remote place becomes your ally.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the cages stand | In every dead end the seed left without a gift (`dead_end_at`), so every dead end is worth the walk | The plan. One scan of the loaded maze lays the gifts and the cages |
| Opening | The player's touch (cage 38 + player 20 units). A cage blocks nobody; an opened one stays empty until the next round | As a taken gift |
| One ally at a time | While one stands, another cage stays closed and says `ONE ALLY AT A TIME` above it, as long as the player touches it and a second longer | The text of a pickup already stands above its place; no new control |
| Its states | `HELD`, `FOLLOW`, `FIGHT`, `FALL` in `ai/ally_state`, with `kinetra::StateMachine`. It fights while it sees an enemy and keeps following meanwhile. `FALL` lasts half a second, then the next cage opens | The enemies' pattern. An ally that stops to fight would be left behind |
| No new tick system | It decides in DECIDE and moves in MOVE ENEMIES | The fingerprint holds the switch of every system: one more changes every recording |
| Keeping up | It walks 1.15 times as fast as the player's top speed, straight when the way is clear and else by the enemies' route finding | A player who only walks cannot outrun it |
| A player who does outrun it | More than 12 cells away, or no route: it stands where the player stands, which is always open floor | It is never lost and never in a wall. Tested over window shifts and with walls around it |
| Its shot | At the nearest enemy within 8 cells that it sees, at where the enemy is now, once in 180 ticks; one hit | The plan measured that 1.5 s makes HARD easy. No lead: it misses runners, so the player still does the work |
| Its kills | Count as the player's: the kill, the bullet speed and the chance of a gift. No health and no mana back | The bonus rewards the player's own aim. Health from someone else's shot would pay a player who only hides. Measured: the same bonus changes 4 of 128 HARD rounds, because the ally rarely lands the last hit |
| Arrows | One that meets the ally first is stopped and takes one of its ten hits. After the player's death it still stops arrows and is not hurt | The world goes on behind the end screen |
| How many arrows fell it | Ten, not the five of the plan | On 128 HARD rounds (seeds 2001–2128) the median is 45.7 s without an ally, 48.5 s with five arrows and 55.5 s with ten: five helps too little to measure. Decided by the orchestrator on the user's delegation, recorded in #1429 |
| A kamikaze or an elite that touches it | Passes through, no harm to either | Enemies aim at the player only, and their touch is a rule of theirs with the player. The simplest of the choices |
| Crates | Its bolts push a cracked crate and never break it; it walks through crates, and its bolt passes the crate it starts in | It would open the player's crates; a crate in a corridor would hold it. An ally that rests in a crate would else lose every shot. The player's bolts and the arrows keep their rule |
| Its gifts | While it follows, once in 45 s, 50%: mana or health by the kill's draw, for 15 s | At most one in 45 s; nothing in a fight, so it comes in the quiet moments |
| Random numbers | A stream of its own, `RandomStreams::allies` | The maze, spawns, enemies and gifts of a seed keep their numbers |
| Falling | `ALLY DOWN` in the upper third, the ring of a kill in its color, and the body shrinks | The place of the other short texts; `ROUND OVER` goes first |
| The look | Option A of the sketch: a gray round cage with five bars, the creature in a dim green inside; the ally light green with a black arrow head and a ring for its health. The green is a little bluer than in the sketch: under deuteranopia the sketch's was too close to the yellow of a pursuing enemy (0.059, the check asks 0.07; now 0.099). The creature is a dim solid, not a see-through one | A see-through solid can hide what is drawn after it |
| The map | Marks the ally as it marks the enemies, on the screen only. No cages | Finding them is the game |
| A branch of the look-ahead | Carries the cages, the ally in its state, its hits, waits, bolts and draws; the ally in a branch acts in that branch | `Simulation::copy()` joins the ally to the new world, as it joins the enemies |
| `observe` | `ally` (place, `state`, `health`, `max_health`, or null) and `cages` within 8 cells with `empty`. The agent does not read them | The plan |
| Crates in the fingerprint | The hits of a struck crate and the list of broken ones, only when there are any | A replay that breaks another crate now diverges on that tick |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Cages: where, touch, one at a time, empty until the next round, none after death | `allies_tests.cpp` in `kinetra_dotio_tests` | Targeted |
| States, corridors, window shifts, an outrun ally, shots, kills, arrows, crates, gifts | the same | Targeted |
| With no cage opened every older recording holds; an ally's draws change no other number | the recorded runs in `dotio_tests.cpp`, unchanged, and `allies_tests.cpp` | Targeted |
| Snapshot, fingerprint, killcam, replay and ghost with an ally and an opened cage | `kinetra_dotio_snapshot_tests`, `kinetra_dotio_replay_tests` | Targeted |
| A copy of a run and a branch of the look-ahead hold the ally, its bolts, the opened cages and the next draws, play on as the run does, and leave the run alone | `kinetra_dotio_snapshot_tests`, `kinetra_dotio_control_tests` | Targeted |
| Texts and rings | `kinetra_dotio_feedback_tests` | Targeted |
| Cage, ally, health ring, arrow head, bolts, text, a body behind the cage and an ally behind a gift, at 1280×720 in every view and at 390×844; the map's mark | `kinetra_dotio_presentation_tests` | Full |
| The colors under every color vision | `kinetra_lab_palette_tests` | Targeted |
| The cards | `kinetra_dotio_explain_tests` | Targeted |
| `observe` | `kinetra_dotio_control_tests` | Targeted |

## What and why

Closes #480

The train e7a8ec95 (steps 1, 2, 3 and 6, Lab `main` b42b6db4 and Evo's school exam) is merged in, so the changed files here are this step's own. It records Kinetra 3228e312, the commit the train records.

Dead ends without a gift now hold a cage. Walk up to it and the creature inside joins you: it follows, shoots at what it sees once in three seconds, stops arrows and leaves a gift now and then. The tenth arrow fells it, and then the next cage can be opened.

**The look-ahead needed a fix.** `Simulation::copy()` copies every member, but the ally keeps a pointer to its world, and in a branch that was still the run the branch came from. Its shots and gifts went into that run, a cage touched in a branch was looked up at the other player, and once the run was gone the branch crashed. `copy()` now joins the ally to the new world. Three cases keep it: the control test on a branch, the snapshot test on a copy (fighting and falling), and one that frees an ally in a copy only. Without the fix they fail.

`replay_version` and the versions of the snapshot stay those of step 1: they are not on `main` yet.

**Recorded again, and why**

| File | Why | What changed |
| --- | --- | --- |
| `labs/dotio/experiments/standard.recording.csv` | The experiment's player walks at random and touches a cage in one of its runs | 1 of 48 runs, MEDIUM seed 6: 44 kills instead of 45 (46 before the review: the ally no longer stands still with a used-up route). With cages that never open, every run equals the train's recording |

Every other recording holds without a change: the hashes in `dotio_tests.cpp`, the kept replay, `hard-11.run` and the 17 episodes of `check.jsonl`, the round of the look-ahead among them. They were recorded before there were cages, and pass as they are. With cages that never open in the code, `kinetra_dotio_agent_check` writes the train's `check.jsonl` byte for byte. Ten arrows instead of five changes no recording either.

**The agent** (rules policy, seeds 2001–2032, cap 600 s, LEGENDARY 1200 s; median / 10th percentile / rounds that reached the cap)

| | EASY | MEDIUM | HARD | LEGENDARY |
| --- | --- | --- | --- | --- |
| Before | 600 / 600 / 32 | 600 / 228.9 / 25 | 50.9 / 31.0 / 1 | 18.6 / 13.7 / 0 |
| With this change | 600 / 600 / 32 | 600 / 228.9 / 25 | 50.9 / 31.0 / 1 | 18.6 / 13.7 / 0 |
| Upper bound: an ally from the first tick of each round, falling after five arrows (not committed) | 600 / 600 / 32 | 600 / 541.5 / 27 | 44.2 / 26.1 / 0 | 18.4 / 13.9 / 0 |

These rows are from before the look-ahead agent (#1392). On EASY, MEDIUM and HARD they still hold; LEGENDARY got new weights there.

This head as it plays by itself, seeds 2001–2128, cap 600 s:

| | HARD | MEDIUM |
| --- | --- | --- |
| The train without elites, e468becb | 52.0 / 30.2 / 5 | 600 / 600 / 118 |
| Step 3, elites, 630101d3 | 45.7 / 27.5 / 2 | 600 / 392.1 / 111 |
| With allies, edf19c35 | 45.7 / 27.5 / 2 | 600 / 392.1 / 111 |
| After the review, 13027c10 | 45.7 / 27.5 / 2 | not run again |

Per seed against step 3, HARD plays 127 rounds as long and one longer (seed 2105, 79.4 s instead of 57.7 s); every MEDIUM round lasts as long as before. After the review every HARD round lasts as long as on edf19c35.

The agent does not look for cages and reads nothing of them, and median, 10th percentile, mean and longest round equal those before the change on every difficulty.

**Does the ally help?** The upper bound on HARD looked worse than no ally. On 128 rounds (seeds 2001–2128, cap 600 s) that was chance. Each round is compared with the round of the same seed without an ally.

| | HARD | Longer / shorter | Median difference | MEDIUM | Longer / shorter |
| --- | --- | --- | --- | --- | --- |
| No ally | 45.7 / 27.5 / 2 | | | 600 / 392.1 / 111 | |
| Ally from tick 1, falls after five arrows | 48.5 / 25.9 / 1 | 62 / 66 | −0.8 s | 600 / 564.4 / 114 | 17 / 13 |
| Five arrows, its kills give the player's bonus | 48.5 / 25.9 / 1 | 62 / 66 | −1.2 s | 600 / 564.4 / 114 | 17 / 13 |
| Ally from tick 1, falls after ten arrows | 55.5 / 29.2 / 4 | 74 / 53 | +6.1 s | 600 / 589.4 / 115 | 17 / 12 |
| The same after the review: it walks on round a corner, and shoots out of a crate | 55.5 / 29.2 / 4 | 74 / 53 | +6.1 s | not run again | |

With five arrows it costs the player nothing and helps too little to measure. It stands beside the player, in the way of the arrows aimed at the player, and on HARD falls after a median of 10 s (32 rounds: 101 shots, 89 hits and 12 kills, against 435 kills by the player). It does shield: in the first 10 s 1.4 arrows hit the player instead of 2.1. The bonus is not built in, because it changes nothing. Ten arrows is the only variant that seems to help (74 against 53 rounds is a strong hint, not proof), and it stays within 20% of the aim of 50.2 s, so ten is built in. The two fixes of the review change 3 of these 128 HARD rounds.

## Release video

- **Title card** Free an ally
- **Plain narration** Somewhere in a dead end stands a cage. Open it, and the creature inside fights beside you until the arrows get it.
- **Programmer narration** The ally draws from a random stream of its own and runs inside the enemies' ticks, so a round without it is the same round, bit for bit.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/dotio-features`). A train step gets only CI's light checks, so this is its build evidence.

On this head, `13027c107a19fb1fadda61a11f114154ec89d420`, with the train e7a8ec95 merged in, against Kinetra 3228e312:

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `--preset graphics`, the targets of `verify_impact.py` | no warnings |
| `ctest --preset dev`, its list | 1338 of 1338 pass; after that one card's wording and one test's arithmetic changed, and the snapshot and explain suites ran again: 95 of 95 |
| `ctest --preset dev`, Evo's school (`^kinetra_evo_arguments:school`, `^kinetra_evo:.*(school\|Dotio\|pupil\|teacher)`), which plays Dotio's world | 41 of 41 pass |
| `ctest --preset graphics -L graphics`, its list | 195 of 195 pass |
| `ctest --test-dir build-graphics -R '^kinetra_dotio_bench_(soak\|standard)$'` (Release) | 2 of 2 pass; every run equals the new recording |
| `kinetra_dotio_agent_check --write` (Release) | equals `check.jsonl` |
| With cages that never open | the standard experiment and `check.jsonl` equal the train's |
| `tidy_changed.py --base origin/integration/dotio-features` | 29 runs, clean |
| clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `make_cards.py --check` | clean |
| A rule taken out or changed, 13 times: the used-up route, the crate a bolt starts in (two ways), gift chance, speed, lead, whom enemies aim at, the random stream (two ways), the route in a snapshot, both waits in the fingerprint, both debug layers at once | the matching case fails each time |

I looked at pictures of COLLISION SHAPES and VELOCITY with the ally at 1280×720 in 2D, 2.5D and 3D, and at 390×844.

Before the review, on `edf19c358769a8daac4cd3272af93d2f915ebf18`, with the train c6ba3574 merged in, against Kinetra 69a6189c:

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `--preset graphics`, the targets of `verify_impact.py` | no warnings |
| `ctest --preset dev`, its list | 1247 of 1247 pass |
| `ctest --test-dir build-graphics -R '^kinetra_dotio_bench_(soak\|standard)$'` (Release) | 2 of 2 pass; every run equals the recording |
| `kinetra_dotio_agent_check --write` (Release) | equals `check.jsonl` |
| `tidy_changed.py --base origin/integration/dotio-features` | 33 changed files in 25 runs, clean |
| clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `make_cards.py --check` | clean |
| `ctest --preset graphics -L graphics`, its list, on `2e3d47b5`, before the pursuit search's repair was merged in | 194 of 194 pass |
| The fix of `copy()` taken out | the control case fails and the snapshot case fails and crashes |

Earlier, on `b702e3f7`, built against Kinetra 154bdabc77741e69958b5b936c7f7e213f5dd41a.

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `--preset graphics`, the targets of `verify_impact.py` | no warnings |
| `ctest --preset dev`, the list of `verify_impact.py` | 1076 of 1076 pass |
| `ctest --preset graphics -L graphics`, the list of `verify_impact.py` | 186 of 186 pass |
| `kinetra_bench run labs/dotio/experiments/standard.json --events --recorded …` (Release) | every run equals the new recording |
| `tidy_changed.py` | 25 files clean |
| clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `make_cards.py --check` | clean |
| A rule taken out or changed, 46 times: cages, touch, states, following, sight, shots, kills, arrows, gifts, random stream, snapshot, fingerprint, drawing, texts, map, cards, `observe`, whom enemies aim at and touch, the player's bolts | a test fails each time. Three went unnoticed at first (the ally's speed, the nearest enemy, a wall in between) and have a test now |

I looked at the drawn game at 1280×720 in 2D, 2.5D and 3D, and at 390×844.

Ten arrows instead of five, on `14d4799c`, same Kinetra commit:

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `--preset graphics`, Dotio's targets | no warnings |
| `ctest --preset dev`, Dotio's suites, the palette and `kinetra_verify_impact` | 641 of 643 pass; `kinetra_dotio_bench_soak` and `kinetra_dotio_bench_standard` ran into their limit of 600 s in Debug. `verify_impact.py` leaves both out of its list |
| the same two in Release (`build-graphics`) | 2 of 2 pass; every run equals the recording |
| `ctest --preset dev -R '^kinetra_capture:'` | 44 of 44 pass |
| `ctest --preset graphics -L graphics`, the list of `verify_impact.py` | 186 of 186 pass |
| clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_copies.py`, `make_cards.py --check` | clean |

The health ring shows the share left, so its drawing code is the same; each arrow now takes a tenth of it. I looked at all ten steps at 1280×720 in 2D, 2.5D and 3D and at 390×844: each step can be told from the next, and the last tenth is still visible.

CI (`checks (train step)`): green on `13027c10`.

Not run: Kinetra's own suites, `ci`, `headless`, the sanitizers, the web and Windows.

## Review notes

- The ally may stand on the player for a moment: when it is freed in the cage the player touches, and when it rejoins.
- No sound was added: freeing, a hit on the ally and its fall are silent.
- The hits of a struck crate are 1 whenever it still stands, because the second one breaks it. The fingerprint holds the number for a crate that would take more.
- The ally's bolt passes a crate it is inside at the start of a tick, so also one that is pushed over it in flight.
- A cage is no obstacle for enemies, arrows or bolts either.
- For the wiki, after the train: the cages and the ally on Dotio's playing page, and `ally` and `cages` in `observe`.

### For the next worker

- A member that points into its world must be joined again in `Simulation::copy()`; a hunter outside the enemy pool needs its own line there and its own checks in the branch and copy tests.
- `Projectiles::update_arrows` takes the ally; what an arrow meets first counts: the ally, a crate, a wall or the player.
- `update_bolts` flies the player's and the ally's bolts with one lambda, `fly(bolt, own)`. A hunter that takes hits needs nothing for the ally's bolts.
- `Ally::nearest_enemy` goes over the enemy pool. A hunter outside that pool is not seen by the ally until it is added there.
- `Ghost::sample` reads the last 20 of `moving_objects` as the player's bolts: put new bodies before them (`frame/snapshots.cpp`).
- A new tick system changes every recording, because the fingerprint holds each system's switch. The ally runs in DECIDE and MOVE ENEMIES for that reason.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1), step built by a subagent · [tester](https://claude.ai/code/session_01PNJvEmtywo3QCErSXitfda) · [reviewer](https://claude.ai/code/session_01PNJvEkLnAbXtzoqwXhVsGu) · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo) · [manager 2](https://claude.ai/code/session_01PNJvEonvcro82aWiA7sjkG)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
