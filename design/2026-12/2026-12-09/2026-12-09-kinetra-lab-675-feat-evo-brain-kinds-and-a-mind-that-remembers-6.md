# feat(evo): brain kinds and a mind that remembers (#651 step 1)

*Pull request [SMB-M87/Kinetra-Lab#675](https://github.com/SMB-M87/Kinetra-Lab/pull/675), merged 2026-12-09 from `evo/651-kinds`.*

## Problem

#651 step 1 (plan in #674): a brain decides only from what it senses now. This step gives Evo a second kind of brain, a **mind** whose hidden units carry a state from one decision to the next (Beer's continuous-time recurrent network), beside today's **reflex** brain, without changing anything a reflex world, code or file does.

What must hold: every recorded fingerprint, the stored open world, the stored schools and every `EVO1-`/`EVO2-` code exactly as before; a reflex brain converted to a mind decides bit for bit as it did; a world of minds is the same on three compilers.

## Decisions

The plan's decisions (#674, `labs/evo/decisions.md`) hold. Decided in this step, also in `labs/evo/decisions.md`:

| Decision | Choice | Why |
| --- | --- | --- |
| Gene layout | A mind's genome is the reflex genome as it is (435), then per unit 4 temperament weights, 12 recurrent weights, its time constant: 639 genes | Conversion appends zeros and ones; the first 435 genes mean the same for both kinds (school gradient, panel). Step 2 appends attention's genes |
| Founders and the school | A world of minds converts every founder (stored graduates, live pupils, codes, generations, `--unschooled`); the schools keep teaching reflex brains | Teaching a converted mind at `a = 1` is exactly teaching its reflex brain (a test holds every bit), so the school needs no mind. Evolution moves time constants and recurrent weights from the first mutation |
| Time constant gene | `tau = 1 + 63 * min(g^2, 1)` decisions; a converted gene is 0 (exactly `tau = 1`, `a = 1`) | A raw `tau` clamped at 1 would need hundreds of mutations at strength 0.12 and half its steps would stick at `a = 1`; the even square slows a unit on every step away from 0 (one step: about 1.9), so slow units are within tens of generations. Products only |
| Learning in a life | One-step gradient from the state the creature holds now, on sense, temperament and output weights; time constants and recurrent weights untouched | Imitation: the pupil's own state; experience: one decision later than the one decided from, a truncation the gradient makes anyway. Keeping a second state per creature costs more than that step is worth |
| One world, one kind | A mind founds only a world of minds; a code or generation of minds picks `mind` without the option; a duel of a mind against a reflex code is one of minds; `--brain-kind mind` with `--load-world`/`--open-world` converts a stored reflex world at rest | A reflex brain becomes a mind that decides as it did, the other way there is none; the release's world can live on as minds without new schools |
| `EVO3-` | Kind, 4 layout bytes (senses, hidden, outputs, slots = 0), role, 3 scales (weights / recurrent / time constants), 639 gene bytes, the count of genes beside the brain **always** (0 when default) and the genes, checksum: about 885 characters | A new code needs no count-less form; one scale per group keeps a time constant's precision |
| World 6, generation 5 | World: a `brain mind 32 12 3 0` line in place of `senses 32 12 3`, mind genes, after each creature's learned brain its state (a word, appendable, short = at rest). Generation: the same `brain` line, mind genes, no state | As planned; written only for minds, so reflex files keep their versions byte for byte |
| Panel | A mind's unit square shows the state it holds; a small square to its right what it leaks toward now; a unit with a time constant ≥ 2 decisions is framed in green with its time constant | Below 2 a unit takes more than half its input per decision and reads as a reflex |
| `--speed-table --brain-kind mind` | The speed table takes the kind | So the table below is the program's own |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Reflex unchanged | Every recorded fingerprint, stored open world, stored schools, `EVO1-`/`EVO2-` codes (existing cases, untouched values) | `kinetra_evo:` |
| Conversion exact | 8 random brains × 500 random senses with state carried, bit for bit; a world of converted minds without births, with imitation and experience, lives exactly as the reflex world (positions, velocities, energy, actions, senses, food, learned genes) | `kinetra_evo:` |
| School unchanged | Teaching a converted mind 300 lessons = converting the taught reflex brain | `kinetra_evo:` |
| Leak, temperament, recurrence, learning, mutation | Hand-built minds: `y` steps 1/64, 127/4096 at gene 1 (τ = 64); τ = 1 at gene 0, 16.75 at ±0.5, 64 at ±1 and beyond, > 1.9 at 0.12; boldness and a recurrent weight reach a unit; learning leaves τ and recurrent weights; one draw per gene | `kinetra_evo:` |
| Food out of sight | A chaser with τ ≈ 9.9 (gene 0.375) on its left unit keeps turning > 10 decisions after the food is gone; the reflex chaser stops at once | `kinetra_evo:` |
| Formats | World 6 mid-life restores tick for tick (600 + 600 ticks, file byte for byte); short mind state reads at rest, long one refused; reflex world lives on as minds under the rule; generation 5 round trip; `EVO3-` round trip, per-group precision, body genes, checksum | `kinetra_evo:` |
| Three compilers | A seeded world of minds with births: recorded fingerprint (98 creatures) | `kinetra_evo:` + CI |
| Program | `--brain-kind mind` run, unknown kind, refused with `--hold-school` / `--tournament` | `kinetra_evo_arguments:` |
| What is drawn | The panel frames a slow unit in green, not a fast one | `kinetra_evo_graphics:` |

## What and why

Refs #651 (step 1 of 4; step 4 closes it). Brain kinds, the mind with leaky units, recurrent weights, time constants as genes and temperament inputs, its exact conversion, `--brain-kind`, `EVO3-`, world 6, generation 5, and the brain panel's slow units.

## Release video

- **Title card** Creatures that remember
- **Plain narration** These creatures now have a memory. In the brain panel, a framed unit is slow: it keeps glowing after the food it smelled is out of sight, so the creature keeps heading back toward it.
- **Programmer narration** `--brain-kind mind` turns every brain into a continuous-time recurrent network: each hidden unit leaks toward its input as `(1 - a) y + a I` with an evolved time constant. Today's brains convert bit for bit, so the old schools found the new world.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j4`: 277 of 277 passed.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 23 of 23 passed (headless).
- clang-format 23.1.5 on the changed files: clean. `tools/tidy/tidy_changed.py --base origin/main`: one finding (optional conversion in `main.cpp`), fixed; clang-tidy on the changed files then clean. Clang `-fsyntax-only -Werror` on every changed source: clean.
- `check_math.py --base origin/main`: nothing new (no `exp`, `pow` or `sqrt`; the mind uses `+ - * /` and the squash). `check_docs.py`, `check_copies.py`: clean.
- Speed, Release, one thread, best of five alternated runs, `--speed-table` (20 s per row), ticks per second:

| World | Creatures | main | reflex (this branch) | mind | reflex / main | mind / reflex |
| --- | --- | --- | --- | --- | --- | --- |
| meadow | 100 | 19126 | 19724 | 16841 | 1.03 | 0.85 |
| meadow | 300 | 5495 | 5341 | 4786 | 0.97 | 0.90 |
| meadow | 1000 | 1407 | 1467 | 1412 | 1.04 | 0.96 |
| meadow | 3000 | 396 | 417 | 392 | 1.05 | 0.94 |
| open | 100 | 21429 | 21701 | 20206 | 1.01 | 0.93 |
| open | 300 | 5837 | 5895 | 5814 | 1.01 | 0.99 |
| open | 1000 | 1485 | 1474 | 1474 | 0.99 | 1.00 |
| open | 3000 | 377 | 396 | 391 | 1.05 | 0.99 |

  Reflex: within the machine's ±10 %. Mind: 0 to 15 % slower per tick.
- **Deferred to #644** (eight seeds): mind against reflex (census, food eaten, time to a patch after losing it), and whether slow units evolve at all.

## Review notes

- To look at: `brain.cpp` (`mind_step`: sense terms first in today's order, then temperament, then recurrent; `(1 - a) * y + a * I`), `Brain::as()`, `World::kind_of_world()`, the three formats (`code.cpp`, `world_state.cpp`, `archive.cpp`), and the decision to keep the school on reflex brains.
- `Brain::genome()` is now a `std::vector<float>` (`evo::Genome` stays the reflex array, `Brain(const Genome &)` a reflex brain). Reflex speed is unchanged within noise.
- The time constant's mapping (`1 + 63 min(g^2, 1)`) was settled after the plan review, so that ordinary mutation reaches slow units; the mind fingerprint was recorded with it.
- For the next worker:
  - A mind's genome = reflex 435 genes, then `mind::temperament` (12×4, `h * 4 + t`), `mind::recurrent` (12×12, `h * 12 + j`), `mind::times` (12 genes `g`, read as `tau = 1 + 63 min(g^2, 1)`, 0 when converted). Step 2 appends attention after these and must bump `mind::attention_slots`, which the formats already write (`brain mind 32 12 3 0`, `EVO3-` byte 4).
  - Add new terms to a unit's sum only after the existing ones, or the conversion tests (bit for bit) fail.
  - A world's kind is `WorldSettings::brain_kind`; founders are converted in the `World` constructor and `make_founder_creature()`. `World::restored()` converts a reflex file when the rules ask for minds.
  - `MindState` is on `Creature` (`mind`); the world file writes it with `Row::reals` after the learned brain; append to `MindState`'s list for step 3 (critic, traces) and extend `mind_of()` in `world_state.cpp`.
  - A stored world does not hold the rules: a mid-life restore test must pass the same settings (imitation etc.) as rules, or it diverges.
  - To keep a world without births: `breed_energy = energy_limit = 1e9f` (`population_limit` alone lets a birth through after a death).
  - The mind fingerprint (`mind_tests.cpp`) changes in step 2 by design (layout grows).

Sessions: https://claude.ai/code/session_01X7aQDGUxi4A8QyDSBdrkjA

https://claude.ai/code/session_01X7aQDGUxi4A8QyDSBdrkjA

---
_Generated by [Claude Code](https://claude.ai/code)_
