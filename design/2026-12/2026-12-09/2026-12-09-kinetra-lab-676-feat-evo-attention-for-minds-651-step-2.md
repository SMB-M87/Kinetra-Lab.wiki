# feat(evo): attention for minds (#651 step 2)

*Pull request [SMB-M87/Kinetra-Lab#676](https://github.com/SMB-M87/Kinetra-Lab/pull/676), merged 2026-12-09 from `evo/651-attention`.*

## Problem

#651 step 2 (plan in #674): a mind senses the world only in eight fixed sectors and cannot choose what to heed. This step gives it **attention**: the four objects nearest it, each weighed by a query from its senses against the object's key, and their weighted sum as nine more inputs of its hidden units.

What must hold: every reflex fingerprint, the stored open world, the stored schools and every `EVO1-`/`EVO2-` code exactly as before; a converted mind still decides bit for bit as its reflex brain (also with objects near); step 1's mind files (`EVO3-`, world 6, generation 5 with no slots) still read; a world of minds is the same on three compilers.

## Decisions

The plan's decisions (#674, `labs/evo/decisions.md`) hold. Decided in this step, also in `labs/evo/decisions.md`:

| Decision | Choice | Why |
| --- | --- | --- |
| Slot sources | `sense()` takes an optional `Objects *` and a span of fire points. Candidates, in walk order: the attractor (flag food), the neighbours it already walks (hunter if hunting, else kin of the sensor's tribe or stranger), burning camp fires; the nearest four within sense range, first of equals first. A neighbour's distance is the surface gap, the attractor's and a fire's from the sensor's center (as the attractor sense measures). An object has exactly one kind flag; a slot without one is empty | No search of its own (#649); creatures and teachers share `sense()`, so the school sees what a creature will. A reflex world passes no `Objects *` and does nothing more |
| Gene layout | After the time constants: 12 × 9 weights on the attended value, a query of 4 × (32 + 1), keys of 4 × (9 + 1): 919 genes. `EVO3-` gives the attention a fourth scale; layout slots byte/word = 4. A mind with 0 slots (step 1, 639 genes) reads with attention zero | Appending keeps step 1's genes in place; a scale of its own keeps attention's precision |
| Weighing | `w_j = (1 + squash(q . k_j))^2 / sum`, attended terms added after the recurrent ones; nothing near: nothing added, no division | As planned: no exponential, conversion stays exact |
| Schools | In a world of minds the labs' live schools teach minds, attention included, from the teachers' own objects (`Lesson::objects`); stored graduates convert with attention zero until step 4. A pupil mind draws its attention genes after the reflex ones | Attention is taught as the plan intends; with query and keys zero their gradient is zero too (a saddle), so pupils start random. Reflex schools and stored graduates are untouched |
| Learning in a life | Leaves attention genes alone; its gradient reads the objects the creature (or its model) saw at its last decision (`Creature::seen`), which world 6 stores after the mind's units | Keeps the converted world with imitation and experience bit for bit as the reflex world (step 1's test still holds); a restored world needs the objects to go on tick for tick |
| Panel | A line of `attention_color` from a selected mind to the object it heeds most, 1 + 6 × weight pixels wide; the four slots with kind and weight (number and bar) in a box below the brain panel | Where it looks at a glance, and what the others are without clutter |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Reflex unchanged | Every recorded fingerprint, stored open world, stored schools, `EVO1-`/`EVO2-` codes (existing cases, untouched values) | `kinetra_evo:` |
| Conversion exact | A converted mind against its reflex brain over 500 senses, now with 0–4 random objects; the converted world without births, imitation and experience on | `kinetra_evo:` |
| Slots | Nearest first in the sensor's frame (direction, nearness, closing speed, kind), the fifth dropped, ties to the first, the rest empty; senses unchanged | `kinetra_evo:` |
| Creature = teacher | In a world with two tribes and hunters, each creature's slots equal `sense()` on the scene as a teacher describes it; decisions through the index of places give the same | `kinetra_evo:` |
| Weights | Positive, sum to one, empty slot zero, nothing near gives a zero, finite value; attended value is the weighted sum; a converted mind weighs evenly | `kinetra_evo:` |
| School teaches attention, life does not | Each attention gene moves by rate/2 × the slope that differences of the error measure; a life leaves them; teaching over lessons lowers the error | `kinetra_evo:` |
| Hunter behind | A mind whose query favours the hunter flag: food has all its attention while the hunter is out of range, then the hunter has the most (~0.78) and keeps it | `kinetra_evo:` |
| Old minds | A world (layout 0, 639 genes, 12-number states) and a generation of step 1's minds read with attention zero; 3 slots refused | `kinetra_evo:` |
| Formats | World 6 mid-life tick for tick (with `seen`), generation 5 and `EVO3-` round trips (existing cases, new layout) | `kinetra_evo:` |
| Three compilers | Mind fingerprint recorded again (98 → 108 creatures; the layout grew) | `kinetra_evo:` + CI |
| What is drawn | The attention line halfway between a mind and its food, the list's first row in the attention color, the second not | `kinetra_evo_graphics:` |

## What and why

Refs #651 (step 2 of 4; step 4 closes it). Object slots in `sense()` for creatures and teachers, query/key attention in the mind, schools of minds that teach it, formats that read step 1's minds, and the brain panel's attention line and slot list.

## Release video

- **Title card** Creatures that look
- **Plain narration** A mind now chooses what to watch. The pink line shows what it heeds most: here the food it smells, until a hunter comes up behind it, and its attention jumps to the hunter.
- **Programmer narration** `sense()` fills four object slots from the neighbour lists it already walks; a query from the senses and a key per object weigh them by `(1 + squash(q·k))²` over their sum, no exponential, and the weighted sum feeds every hidden unit. Converted brains still decide bit for bit.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j8`: 283 of 283 passed (after merging main with step 1).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 24 of 24 passed (headless).
- clang-format 23.1.5 on the changed files: clean. `tools/tidy/tidy_changed.py --base origin/main`: 16 runs clean. Clang `-fsyntax-only -Werror` on every changed source: clean.
- `check_math.py --base origin/main`: nothing new (attention uses `+ - * /` and the squash). `check_docs.py`, `check_copies.py`, `verify_impact.py`: clean.
- Speed, Release, one thread, `--speed-table --seconds 5`, best of three alternated runs, ticks per second (main = `cf32328`, step 1 merged):

| World | Creatures | main reflex | reflex (this branch) | main mind (step 1) | mind (this branch) | reflex / main | mind / step 1 mind | mind / reflex |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| meadow | 100 | 28713 | 28126 | 27042 | 24072 | 0.98 | 0.89 | 0.86 |
| meadow | 300 | 7964 | 7783 | 7963 | 6983 | 0.98 | 0.88 | 0.90 |
| meadow | 1000 | 2015 | 1990 | 1996 | 1800 | 0.99 | 0.90 | 0.90 |
| meadow | 3000 | 568 | 562 | 576 | 483 | 0.99 | 0.84 | 0.86 |
| open | 100 | 28442 | 28053 | 26985 | 24224 | 0.99 | 0.90 | 0.86 |
| open | 300 | 8363 | 8292 | 7896 | 6738 | 0.99 | 0.85 | 0.81 |
| open | 1000 | 2098 | 2060 | 2034 | 1824 | 0.98 | 0.90 | 0.89 |
| open | 3000 | 590 | 561 | 560 | 493 | 0.95 | 0.88 | 0.88 |

  Reflex: within 5 % of main (the `Neighbor` struct carries velocity and kin for every world; no slots are filled in a reflex world). Mind with attention: 10 to 16 % slower per tick than step 1's mind, 10 to 19 % slower than reflex.
- **Deferred to #644** (eight seeds): mind with attention against mind without and reflex, with hunters (census, food eaten, catches).

## Review notes

- To look at: `brain.cpp` (`attend()`, the attended terms after the recurrent ones, `learn_attention()`), `senses.cpp` (`Nearest`), `world.cpp` (`senses_near()` asks for slots only in a world of minds), the formats (`world_state.cpp` `Held` and the mind list, `archive.cpp`, `code.cpp`), the school choice (`founders.cpp`, `lessons.cpp`, teachers).
- The mind fingerprint changes by design (more genes drawn per child, nine more inputs): 98 creatures / `6903594224151422938` → 108 / `9400566369253318565`, recorded on Linux GCC; CI holds it on both Windows builds.
- For the next worker:
  - A mind's genome: reflex 435, `mind::temperament`, `mind::recurrent`, `mind::times` (= `first_count` 639), then `mind::attended` (12×9, `h * 9 + i`), `mind::query` (4×33, bias last), `mind::keys` (4×10, bias last): 919. New genes append after `keys`; bump nothing in the layout unless the slot count changes (`mind_genes()` maps slots to gene counts).
  - The world 6 mind list is units (12), then `seen` (4×9); step 3 appends critic and traces after these and extends `mind_of()`.
  - `Brain::learn(..., objects, Teaching::school)` teaches attention; `Teaching::life` (default) leaves it. A school of minds needs non-zero query/keys (`Brain::random(random, scale, kind)`).
  - In a world-level test "just before a decision", set `decision_ticks = 1`: a tick decides only every `decision_ticks`.
  - tidy run during a merge reads conflict markers: rerun it after the merge commit.

Sessions: https://claude.ai/code/session_01X7aQDG2o68iAbYLuEk1kLa

---
_Generated by [Claude Code](https://claude.ai/code)_
