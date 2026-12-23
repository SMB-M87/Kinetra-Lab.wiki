# feat(dotio): the agent plays by its economy, dodges arrows and looks ahead

*Pull request [SMB-M87/Kinetra-Lab#1392](https://github.com/SMB-M87/Kinetra-Lab/pull/1392), merged 2026-12-23 from `feat/1221-dotio-agent-levers`.*

**The agent that plays Dotio looks ahead, and lives about eight times as long on LEGENDARY as the rules player (medians on seeds 2001–2014).** This lands levers 1, 2 and 4 of #1221. The bar is not shown yet: the final training is a pull request of its own.

## Where it stands

**The table** (LEGENDARY, seconds survived, cap 1200 s; median / 10th percentile / best). The first row and lever 2's were played again on `main` at 45f4ea1b, with the same result to the tenth:

| Player | Seeds 2001–2032 (compare) | Seeds 1001–1032 (the bar) | Kept |
| --- | --- | --- | --- |
| Before (#1218) | 17.0 / 13.2 / 39.3 | 18.3 / 13.2 / 26.7 | |
| 1. The economy | 20.0 / 12.3 / 51.8 | 21.5 / 15.9 / 31.9 | yes, median +17% |
| 2. Arrow paths, on top of 1 | **39.5 / 27.8 / 103.1** | **33.8 / 25.1 / 67.2** | yes, median +98% |
| 3. More training, from 2 | 34.8 / 21.1 / 92.1 | not played | no, median −12% |
| 4. Looking ahead (`--policy lookahead`), its own player | in #1221's last step. Seeds 2001–2014 only: median 331.7, best **1200 (the cap, seed 2005)**, worst 62.0; lever 2 on the same 14: median 41.8, best 103.1 | in #1221's last step | yes, as its own row |

- **The engine half,** SMB-M87/Kinetra#821, is on Kinetra's `main` with SMB-M87/Kinetra#835. The pointer names that merge commit, 69a6189c, and CI is green on 9f4879af.
- **Left for #1221,** which stays open: the final training on all four difficulties and both full rows of lever 4, in a pull request of their own. They wait for #1429 and step 8b of #1430, which change what the agent plays against.
- **Weights:** `labs/dotio/agent/weights-legendary.json` holds lever 2's (run 51105278406).

## Problem

The bar the user set on 2026-12-20: on LEGENDARY, the best of evaluation seeds 1001–1032 reaches the 1200 s cap. #1189 stopped at a best of 26.7 s and a median of 18.3 s, so the gap is a factor of 45. #1221 names three levers that were not tried. Before ordering them I read Dotio's rules and ran short probes with throwaway code, which is not in this branch.

**What the rules say** (`player.cpp`, `projectiles.cpp`, `enemy.cpp`):

| Fact | Consequence |
| --- | --- |
| A shot costs 10 mana, mana returns at 6 a second, an enemy on LEGENDARY takes 4 hits | Firing nonstop empties the player in about 4 s. After that it affords 0.6 shots a second |
| A kill heals 10, a kill of a `KAMIKAZE` enemy 20 (and 20 mana), of a `RECOVER` enemy 40 (and 40 mana). An enemy with one hit left often turns `KAMIKAZE` | Finishing a wounded enemy pays for itself. Spreading shots over healthy ones does not |
| An arrow costs 10 health, a `KAMIKAZE` touch 30, health returns at 0.6 a second | Without kills, about ten arrows end the round |
| An enemy shoots only when it sees the player | Standing out of sight stops the damage |

The rules player knows none of this. `observe` does not show mana, the cooldown, an enemy's hits left or whether a wall is in between, so it fires at whatever it could hit soonest, also through walls.

**What the probes say** (LEGENDARY, seconds survived; small samples, so directions and not results):

| Probe | Seeds | Result |
| --- | --- | --- |
| Committed weights | 1–32 | median 23.1, best 37.2 |
| Same, deciding every tick instead of every 6 | 1–32 | median 26.4, best 43.4 |
| Same, drawn towards enemies instead of away (9 settings) | 1–32 | median 16.2–23.5: no gain |
| Committed weights | 1001–1004 | 26.6, 18.2, 26.7, 15.2 |
| Looks 1 s ahead in a copy of the game, 9 directions, always fires at a visible enemy | 1001, 1002 | 25, 31 |
| Same, and also chooses *whether* to fire (counting hits) and may head for the nearest enemy | 1001–1004 | 36, 43, 25, 49 |

The last row is the strongest player tried, and it is flattered: its copy of the game rolls the same dice as the real one. It still dies within 50 s, with less than 30 mana and up to 24 active enemies.

**What that means for the bar.** No probe comes near 1200 s, and I do not expect the first three levers to reach it. The most promising sign is the economy: choosing when to fire helped more than looking ahead alone. Whether a player can live on kills indefinitely is not known.

## Decisions

**This lands before the final training,** as `Part of #1221` (decided by the orchestrator on 2026-12-23, on the user's delegation). The code stands on its own, and waiting would only collect conflicts with Dotio's feature train. Nothing it ships as a default rests on the training that is still to come: `kinetra_dotio_agent` plays the `rules` player unless told otherwise, with weights that are trained and measured in the table (LEGENDARY) or play as before (EASY, MEDIUM and HARD). The player that looks ahead is asked for with `--policy lookahead`, uses those same weights, and its other settings are chosen by hand (below).

### The levers, in the order I would try them

| # | Lever | Why here | Cost to build | Cost to measure |
| --- | --- | --- | --- | --- |
| 1 | **The economy.** `observe` gains mana, cooldown, and per enemy its hits left and whether it is in sight. The rules player gains weights for: fire only at what it sees, prefer the wounded, keep mana for a finishing shot, step out of sight when low | The probes point here; the rules cannot learn what they do not see. This is the "longer `observe`" of #1221, aimed at what kills the player | Lab only | One training on LEGENDARY: about 4 min on 4 cores with today's settings, longer as rounds last longer |
| 2 | **Arrow paths and open directions.** The player weighs each direction by which arrows would hit it there and how far it can run | The other half of "a longer `observe`". On seeds 1–32 an arrow ends 31 of 32 rounds | Lab, on Kinetra's `first_contact` (`avoidance.h`) where it fits. A missing function becomes a Kinetra issue and pull request first | As 1 |
| 3 | **More training.** Seeds 1–64, a decision every 1–3 ticks, more generations | Multiplies what 1 and 2 give, and is wasted before them: weights alone moved LEGENDARY from 17.0 to 18.3 s | An option in the trainer | 4× the seeds and 2–6× the decisions: estimate 0.5–2 runner-hours |
| — | **Checkpoint:** report the table, wait for the choice on 4 and 5 | | | |
| 4 | **Looking ahead.** Each decision tries moves in a copy of the game and takes the best, with the dice in the copy rolled anew | The highest score in the probes, but slow, and it changes what "the agent" is (answered: yes, as its own row) | Kinetra: an episode that can branch (the gap G4 of #1191), its own issue and pull request. Lab: the copy and how a position is valued | 1.7 core-seconds per second played at the start of a round, more in a crowd: 1200 s is 35 min or more per seed on one core. The 32 seeds are split over jobs |
| 5 | **The learned policy** (b) of #1189 | Last: most expensive, least certain, and it needs the inputs of 1 and 2 anyway | Kinetra: a small network and an evolution strategy for about 500 weights (gap G5). Lab: the policy | 10–20 runner-hours (#1191's estimate, not measured) |

### How it is judged

| Decision | Choice | Why |
| --- | --- | --- |
| The bar | Unchanged: the best of seeds 1001–1032 on LEGENDARY reaches 1200 s | The user's word; only the user changes it |
| Choosing between versions | Median on seeds 2001–2032, capped at 1200 s. Today: median 17.0, 10th percentile 13.2, best 39.3 | The best of 32 is mostly luck: today's weights score 26.7 on one set and 39.3 on the other. Seeds 1001–1032 are played once per kept lever, for the table. The probes above already used 1001–1004, so those are not entirely unseen |
| Keeping a lever | It stays when the median on 2001–2032 rises by 10% or more; otherwise its code is taken out. Lever 4 is the exception: it is kept on 14 of the 32 seeds (331.7 against 41.8), and the full set follows in #1221's last step | No dead weights in the search |
| **Stop rule** | One build and at most two training rounds per lever. Levers 1–3: at most 10 runner-hours together, then the checkpoint. Levers 4 and 5: only on a go, at most 20 runner-hours each. Stop at once when the bar is reached | Bounds the cost of a goal that may be out of reach |
| Other difficulties | Retrained once, in #1221's last step, and never committed when worse than today | They share the player; EASY and MEDIUM already reach the cap |
| Where measuring runs | The *Dotio agent* workflow with artifacts | Not hours in a container |
| What the player of Dotio sees | Nothing changes: no rule, difficulty, screen or control. `observe` only gains fields | Anything visible would first go to the user as a sketch |
| Pull requests | Levers 1, 2 and 4 in this one, with SMB-M87/Kinetra#821 before it. The final training is #1221's last step, in its own pull request, which closes the issue | The training waits for other work, the code does not; Kinetra before Lab |

### Lever 4, as built

| Decision | Choice | Why |
| --- | --- | --- |
| The dice of the copy | Rolled anew for every decision, from the player's own seed | The player knows Dotio's rules and not the future; the same seed still plays the same round |
| What it tries | The rules player's turn, standing still, eight directions, holding fire, and shots at the two enemies it can hit soonest | Moves and shots the rules player would not think of |
| What follows a tried move | The rules player plays on | Trying sequences of moves gained nothing (70–85 s per death against 104–133) |
| How far and how often | One second ahead, a decision every tenth of a second | The best setting tried: see below |
| How a position is valued | By hand: health, mana, kills, and a heavy price for dying | A value learned from rounds was worse (50–89 s per death) |
| The copy | In memory, 0.04 ms | A copy through the text snapshot takes about 10 ms |

Settings compared with a throwaway prototype on seeds 2001–2016, by seconds played per death, because rounds were cut off to save time. The prototype rolled other dice than the player here, so its rounds are not this player's. These are directions, not results:

| Looks ahead | Holds the tried move | Decides every | Seconds per death |
| --- | --- | --- | --- |
| 3 s | 0.2 s | 0.1 s | 133 |
| 2 s | 0.1 s | 0.05 s | 123 |
| **1 s** | **0.1 s** | **0.1 s** | **917 (2 deaths in 1834 s)** |
| 0.67 s | 0.1 s | 0.1 s | 396 |
| 0.75 s | 0.05 s | 0.05 s | 104 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| `observe` shows mana, cooldown, hits left and sight correctly | `control_tests.cpp`: a world with a wall between the player and one enemy, an enemy hit once, a player that just fired | Full |
| The player holds fire behind a wall, prefers the wounded enemy, saves mana | `agent_tests.cpp`: one observation per rule, each failing without it | Full |
| The player leaves an arrow's path towards the open side | `agent_tests.cpp`: a hand-made corridor and arrow | Full |
| Dotio itself plays as before | Existing fingerprint and replay tests unchanged | Full |
| Linux, Windows and the web play the same rounds | `kinetra_dotio_agent_check` against the re-recorded `check.jsonl` | Full |
| A copy goes on exactly as the round, outlives it, leaves it alone, and plays another future with other dice | `snapshot_tests.cpp` | Full |
| The look-ahead player tries its moves and shots, prefers living, replays by seed and thread count, and refuses wrong settings | `agent_tests.cpp` | Full |
| The bar | The table on 1001–1032, in #1221's last step | Workflow |

## What and why

Part of #1221

The rules player survives about twice as long on LEGENDARY, and a new player that looks ahead about eight times as long as that. The bar is not reached yet, because the look-ahead player has not played its seeds (1001–1032).

- **`observe` answers more:** the player's mana, cooldown, top speed and how fast it settles; an enemy's hits left and whether it is in sight; and how many enemies watch each open spot around the player.
- **The rules player uses it,** with nine new weights: it fires at what it sees, prefers the wounded, saves mana for a finishing shot, steps towards cover, goes to a `RECOVER` enemy when hurt, and leaves the paths of the arrows (Kinetra's `segment_circle`).
- **A second player looks ahead** (`--policy lookahead`): ten times a second it tries about a dozen moves in a copy of the round, with dice of its own, and plays the best.
- **The *Dotio agent* workflow** has the inputs `evaluation_seeds` (default 1001–1032, as before) and `player`; the look-ahead player's seeds are split over eight jobs. It answers scores and weights as notices.
- **Crates cost less time:** a crate that cannot have changed is not worked through again. Rounds stay the same, byte for byte, on seeds 1001–1032 and 2001–2032.

Dotio itself is unchanged: no rule, difficulty, screen or control.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: a workflow changed).

- Locally, on Kinetra c0fb61f1 with Lab's `main` at f8096b68:
  - `kinetra_dotio_(agent|snapshot|control)*` with `dev-fast`, the agent check and the tester's 12 tests among them: 125 of 125.
  - `graphics` preset, `^kinetra_dotio:`: 141 of 141.
  - `check_math.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `check_logic_io.py` and clang-format: clean.
- Before the last merge of the engine train, on Kinetra d070715c: all of Dotio's suites with `dev-fast`, 453 of 453 plus 47 of 47 of the explain suite, and clang-tidy over the branch: two findings, both fixed; only `lookahead.cpp` was looked at again.
- On 8e05bcd8, with Lab's `main` at eba51778 and the engine train at 9a1d68a2, which has the same files as the final pointer: the impact table's Lab targets build in `dev` and its tests pass, 599 of 599; all of `^kinetra_skatepark` with `dev-fast`, 321 of 321; the static checks are clean; the look-ahead plays seeds 2006 and 2007 as before. The impact table's engine commands were not run here: the train's own pull request, SMB-M87/Kinetra#835, runs them. On 8439bc06: `graphics`, `^kinetra_dotio:`, 141 of 141, and clang-tidy over the changed files is clean.
- The committed rules player plays the same rounds, byte for byte, as before lever 4 (seeds 2001–2032).
- The tester found one fault, fixed: a copy of the round forgot settings a program had changed.
- The reviewer found that `--decision-ticks` did not reach the look-ahead's copy: fixed. The workflow's look-ahead job had never run either: [run 51212608999](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51212608999) on ed38b3e9 played seeds 2001–2008, all eight jobs green in 26 minutes. Seeds 2006–2008 were also played in the container, with the same result and fingerprint.
- Lever 4's 14 seeds stand on this build: the workflow played 2001–2008, and the reviewer played 2009–2014 again on 8439bc06 with the results of the container.
- CI is green on 9f4879af: Linux, Windows with GCC and Clang, the web build and clang-tidy. It was red once, on 8439bc06: a long test of the control suite lacked its label. After that fix, CI's `headless` workflow also passed in the container, 2376 of 2376.

## Review notes

### For the next worker

- Every number of the committed player is reproducible with `kinetra_dotio_agent --seeds A-B --decision-ticks N`; one LEGENDARY evaluation takes 1 s. `--weights` accepts negative values, which the trainer cannot reach.

- **Before the final training,** three small points of the rules player from the review. They change how it plays, but not its score with today's weights (seeds 3001–3256): `safest` scores a diagonal at full speed, where the player reaches 0.87 of it; it scores the wanted direction as if no wall stood there; and `danger_of` lets an arrow's path go on through walls.
- The look-ahead player takes about one core-second per second played, so 32 seeds at the cap take hours on one machine; the workflow splits them.
- `ask("observe")` through JSON text doubled the time of the look-ahead. Use `query`.

Sessions: [worker, levers 1–3](https://claude.ai/code/session_01PNJvEohsWVi9hhD5QTBApu) · [worker, lever 4](https://claude.ai/code/session_01PNJvEm688acjCMHAunZF1J) · [tester](https://claude.ai/code/session_01PNJvEkMhyQ5CUpsrN7T3jo) · [reviewer](https://claude.ai/code/session_01PNJvEov3VK27ZoQTm7jBmr) · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo)

Effort: 205.3k tokens written (≈ 316 pages) · 63.9M read · $21.88 at 2026-12 prices, 03:37 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm688acjCMHAunZF1J","role":"worker","written":205303,"read":63924327,"usd":21.88,"model":"opus","at":"2026-12-23T03:37:10Z"} -->

https://claude.ai/code/session_01PNJvEm688acjCMHAunZF1J

---
_Generated by [Claude Code](https://claude.ai/code)_
