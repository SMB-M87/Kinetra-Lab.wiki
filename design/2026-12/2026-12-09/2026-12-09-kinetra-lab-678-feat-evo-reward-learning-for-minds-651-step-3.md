# feat(evo): reward learning for minds (#651 step 3)

*Pull request [SMB-M87/Kinetra-Lab#678](https://github.com/SMB-M87/Kinetra-Lab/pull/678), merged 2026-12-09 from `evo/651-reward`.*

## Problem

#651 step 3 (plan in #674): a mind learns in its life only by imitation and by one lesson after a lucky exploratory move. This step lets it learn from **reward**, a neuromodulator after dopamine: a critic learns what the mind's state is worth, and the error of its expectation changes the output weights of the brain it decides with, along a decaying trace of what it did.

What must hold: off by default, and off the world is exactly the world without it (every fingerprint, every file byte for byte); on, only the learned brain changes and a child starts from its parent's born brain; a world with reward is the same on three compilers and goes on tick for tick after a restore.

## Decisions

The plan's decisions (#674, `labs/evo/decisions.md`) hold. Decided in this step, also in `labs/evo/decisions.md`:

| Decision | Choice | Why |
| --- | --- | --- |
| Reward on a reflex world | Refused: by `WorldSettings` (`invalid_argument`) and by the program (`--reward needs --brain-kind mind`) | A reflex world's files hold no state per creature; reward on reflex output weights would need one, so a new version of the format every reflex world, school and the release's world is written in. Reward against no reward stays a comparison of minds |
| Sources | Collected in `MindState::reward` between decisions: 1 per piece eaten (a hunter: per grazer caught), 1 per child born, 0.1 per second in a burning fire's light (`lit()`, as the rest cost). Constants (`evo::rewards`); bonds wait for #638 | A meal and a child are what a line lives by; ten seconds of warmth are worth a meal, so a fire draws without outweighing food. The rate is the one knob, for #644 to measure |
| Order and rule | At each decision, after deciding, imitation, exploration and a mute's silence (`Brain::reinforce`): `V = c . squash(y) + c0` for the state before and after (critic as it is), `delta = r + 0.9 V - V_prev`; output weights += `rate * delta * e` (39); `c += rate * delta * squash(y_prev)`, `c0 += rate * delta`; then `e = 0.8 e + post * pre`, `post` the action **as taken**, `pre` the hidden value (1 for a bias) | The trace credits the move made, an explored one too, one decision before its reward; valuing both states with the current critic needs no value kept between decisions. `+ - *` and the squash only |
| State layout | `MindState` gains `critic` (13), `traces` (3 × 13), `reward`, `surprise`; world 6's mind list is units (12), seen (36), then critic, traces, reward, surprise = 102 numbers, the reward part written **only when not all zero** | A world without reward writes byte for byte as step 2 did; step 1/2 files read with a zero critic; a world with reward restores tick for tick |
| `Brain::think` | Carries the earlier state through and steps only the units | `decide()` used to replace the whole state, which would wipe critic and traces each decision |
| Panel | A frame of three pixels around the brain panel and `TD +0.83` below the actions, in `surprise_better_color` (green) or `surprise_worse_color` (red), as bright as `min(|delta|, 1)`; only with reward on | Where the viewer already looks; a first meal stands out from the small errors of every decision |
| Bound | `delta` clamped to [-1, 1]; each moved output weight and critic number to [-8, 8]; a trace bounds itself (at most 5) | Hebbian change has no bound of its own; over a long life at a high rate weights and critic could reach inf/NaN. A clamp is exact on every compiler; the stored graduates' output weights stay below 1.6 (orchestrator's review of the plan) |
| `--reward X` | Rate in [0, 1]; also with `--load-world`, `--open-world` and `--speed-table`; not with `--tournament` or `--hold-school` | Schools and tournaments keep the rules they were held under |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Off = without it | Every recorded fingerprint, stored open world, stored schools, mind fingerprint (existing cases, untouched values); a world of minds without reward stores 48 numbers per mind, as step 2, and reads back with a zero critic | `kinetra_evo:` |
| The rule | One `reinforce()` by hand: delta = reward at rest, critic bias = rate, traces = action × hidden; next step every output weight moves by `rate * delta * trace`, nothing else; traces decay by 0.8; a reflex brain untouched | `kinetra_evo:` |
| Scenario | A converted chaser at a patch straight ahead, rewarded at each meal after turning left: it turns left more after every meal (> +0.3 after six); without reward exactly as before | `kinetra_evo:` |
| Born and learned | In a seeded world with reward: a founder's learned brain differs from its born one only in output weights; a newborn is at rest with learned = born, and its output genes match its parent's born brain, never what the parent learned | `kinetra_evo:` |
| Bounded | A grown mind, 20,000 decisions at rate 1 with rewards up to ±50: every surprise within 1, output weights and critic finite and within 8, traces within 5 | `kinetra_evo:` |
| Restore | A world with reward stored mid-life (critics non-zero) restores byte for byte and goes on 600 ticks tick for tick, critic and traces included | `kinetra_evo:` |
| Refusals | Reward in a reflex world, a negative rate; `--reward` without mind, out of range, with `--hold-school`, `--tournament`; `kinetra_evo_arguments:reward` runs | `kinetra_evo:`, `kinetra_evo_arguments:` |
| Three compilers | A seeded world of minds with `--reward 0.05`: recorded fingerprint (107 creatures) | `kinetra_evo:` + CI |
| What is drawn | After a meal the panel's frame is in the better color at the surprise's brightness, none in the worse | `kinetra_evo_graphics:` |

## What and why

Refs #651 (step 3 of 4; step 4 closes it). `--reward X`: a critic, the temporal-difference error and the traced Hebbian change of the learned brain's output weights, rewarded by food, a child and a fire's warmth; the state appended to world 6; the brain panel's flash.

## Release video

- **Title card** Creatures that learn from surprise
- **Plain narration** With reward on, a creature learns in its life from what turned out well. When it first finds a patch, its brain panel flashes green: better than it expected. Meal by meal its route gets straighter. What it learned dies with it; its children start from the brain it was born with.
- **Programmer narration** `--reward X`: a critic `V = c · squash(y) + c0` learns in the life by temporal difference, `delta = r + 0.9 V - V_prev`, and the output weights move by `X · delta` along eligibility traces `e = 0.8 e + post · pre`, a dopamine-like three-factor rule. No exponential: the same on three compilers.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j8`: 296 of 296 passed (after merging main).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 25 of 25 passed (headless).
- clang-format 23.1.5 on the changed files: clean. `tools/tidy/tidy_changed.py --base origin/main`: one finding in a test (implicit widening), fixed; 8 runs clean after merging main. Clang `-fsyntax-only -Werror` on every changed source: clean.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`, `check_copies.py`, `verify_impact.py`: clean.
- Speed, Release, one thread, `--speed-table --seconds 5`, best of three alternated runs, ticks per second (main = `0fce904`, step 2 merged; reward at rate 0.05):

| World | Creatures | main reflex | reflex | main mind | mind | mind + reward | reflex / main | mind / main mind | reward / mind |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| meadow | 100 | 27593 | 28175 | 24100 | 23703 | 22712 | 1.02 | 0.98 | 0.96 |
| meadow | 300 | 7955 | 7650 | 7121 | 7017 | 6550 | 0.96 | 0.99 | 0.93 |
| meadow | 1000 | 2078 | 1956 | 1855 | 1795 | 1781 | 0.94 | 0.97 | 0.99 |
| meadow | 3000 | 629 | 633 | 587 | 564 | 555 | 1.01 | 0.96 | 0.98 |
| open | 100 | 28047 | 28783 | 24443 | 24021 | 23552 | 1.03 | 0.98 | 0.98 |
| open | 300 | 8341 | 8292 | 7037 | 7002 | 6773 | 0.99 | 1.00 | 0.97 |
| open | 1000 | 2118 | 2092 | 1902 | 1861 | 1793 | 0.99 | 0.98 | 0.96 |
| open | 3000 | 621 | 638 | 568 | 564 | 550 | 1.03 | 0.99 | 0.98 |

  Reflex and mind without reward: within the machine's noise of main (they do the same work). Reward on: 1 to 7 % slower than mind without it (one copy of the state and 13 + 39 + 39 numbers per decision).
- **Deferred to #644** (eight seeds): the rate (as imitation's was chosen), and reward against no reward in a world of minds (census, food eaten, time to a patch, fires).

## Review notes

- To look at: `Brain::reinforce()` (`brain.cpp`), the change in `Brain::think()` (the earlier state carried through), `World::decide()` (the earlier minds kept, reinforcement last) and the reward sources in `World::tick()` / `breed_and_die()`, `put_mind()`/`mind_of()` in `world_state.cpp`, the flash in `presentation.cpp`.
- `mind_fingerprint()` in the tests is unchanged (so step 2's value holds); `rewarded_fingerprint()` adds critic, traces, reward and surprise.
- For the next worker:
  - `Brain::decide()` assigns `thought.state` to the state: `think()` now copies `earlier` and steps only the units, so anything appended to `MindState` survives a decision. Without that, the critic was wiped every decision.
  - World 6's mind list is units 12, seen 36, critic 13, traces 39, reward, surprise (102); the reward part is written only when not all zero (`rewarded()`); later parts append after `surprise`, and the "longer than today's" test in `mind_tests.cpp` counts 102.
  - Reward is collected only when `reward_rate > 0` (otherwise files and fingerprints would change); `World::earlier_minds_` holds each mind before it decides.
  - The `--reward` refusal for reflex in `main.cpp` sits after the `--tournament`/`--hold-school` blocks, so their own messages win.
  - #651 step 4 (holding the schools, the default kind, the release world) waits for #652, #633, #653 and the #644 batch: nobody starts it early.
  - main brought #652's movement (world version 7) and its decision rows: `decisions.md` conflicted; both sets kept, main's first.
  - Speed: build `--preset release` in a worktree of the base and alternate runs; the dev build is far too slow for the table.

Sessions: https://claude.ai/code/session_01X7aQDEk1XTwrPPgQdNuHtu

https://claude.ai/code/session_01X7aQDEk1XTwrPPgQdNuHtu

---
_Generated by [Claude Code](https://claude.ai/code)_
