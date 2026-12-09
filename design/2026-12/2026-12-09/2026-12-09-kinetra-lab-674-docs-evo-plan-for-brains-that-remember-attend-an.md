# docs(evo): plan for brains that remember, attend and learn from reward (#651)

*Pull request [SMB-M87/Kinetra-Lab#674](https://github.com/SMB-M87/Kinetra-Lab/pull/674), merged 2026-12-09 from `evo/651-brains`.*

## Problem

A brain is a fixed feed-forward network (`evo/brain.h`): 32 senses, 12 hidden units, 3 outputs, 435 weights. It decides from what it senses now and remembers nothing; it senses the world only in eight fixed sectors; and what it learns in a life comes from imitation (#527) and one lesson after a lucky exploratory move (#552). #651 asks for a brain that carries a state from one decision to the next (memory), chooses what to attend to (attention), and learns in its life from what turned out well (reward), with networks from neuroscience and machine learning. #650 deferred the temperament's genes as brain inputs to this change, so that the schools are held once (#633).

What must hold: every stored school, the stored open world and every code shared so far decide exactly as before; every recorded fingerprint holds with today's brain; results are the same on three compilers.

The plan below is for review before any code. This pull request holds only the plan and the decision rows that set rules for later changes (`labs/evo/decisions.md`); each step is a pull request of its own, from `main` after the step before merges.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Two brains side by side | A brain has a **kind** and a **layout**: `reflex` (today's network) and `mind` (the new one). Codes, stored worlds and generations record the kind with the layout; a reflex world, code or file is written in the format and version it was written in before. `--brain-kind reflex\|mind` chooses (`--brain` already opens the panel); the default stays `reflex` until the version decides (step 4). One world has one kind | Old files decide as before, and their bytes are the test; a fixed layout per kind keeps brains comparable gene by gene. A duel between kinds is a later question |
| Shape in code | `Brain` keeps its interface (`decide`, `think`, `learn`, `mutated`) and holds its kind; its genes are a list sized by its layout, and the reflex kind keeps today's gene order and draws (one uniform per gene in order). A mind's state in a life (`MindState`: units, critic, traces) lives on the `Creature`, beside `learned` | Callers (world, school, codes, trials, panel) change little; mutation of a reflex brain draws exactly as now, so every fingerprint holds |
| Conversion | A reflex brain converts to a mind that decides as it does: every time constant one decision (`a = 1`), every recurrent, temperament and attention weight zero. A hidden unit's sum starts at its bias and adds today's 32 sense terms in today's order (as `hidden_values()` does now), and only then the new terms (temperament, attended value, recurrent), each with a weight of zero; the outputs likewise | A world of minds starts from today's graduates (`--brain-kind mind` with stored schools), so no step needs the schools held in between. Floating-point sums depend on their order: zeros added after today's terms leave today's sum exactly, a reordered dot product would not |
| Memory | Beer's CTRNN: each hidden unit `y` steps once per decision as `y = (1 - a) * y + a * (bias + W_in . inputs + W_rec . squash(y_prev))`, `a = dt / tau`, its hidden value `squash(y)`; `tau` is a gene per unit in decisions, clamped to [1, 64] when read (0.1 s to 6.4 s at the default `decision_ticks` 6) | The form `(1 - a) * y + a * I` gives `I` exactly at `a = 1` (conversion bit for bit); no `exp`, only a division, products and sums, correctly rounded everywhere; the same squash |
| How the school teaches a recurrent brain | One-step gradient descent on the feed-forward and attention weights with every unit at `a = 1` and recurrent weights zero; evolution alone sets the time constants and recurrent weights. Learning in a life uses the same one-step gradient with the earlier state as a constant input (truncation at one decision) | The teachers (Demo's agents, i4sim's movers, Dotio's enemies) react to what they sense: a lesson holds no memory to imitate. Truncated BPTT over k decisions would need lessons as per-agent sequences (today they are independent draws) and cost a school about k times its minute at start and k times its eight minutes of holding. If the #644 batch finds that no slow units evolve, teaching through sequences is a follow-up issue |
| Temperament as inputs | Boldness, curiosity, sociability and diligence enter the mind as four inputs of their distance from the default (for diligence the world's default) | At school and after conversion they are zero, so the school teaches nothing about genes no teacher has; evolution gives their weights a meaning. The reflex brain keeps its 32 senses |
| Attention | `sense()` also fills **four object slots**: the nearest objects within sense range, each `forward, left, nearness, closing speed` and five kind flags (food, kin, stranger, hunter, fire), nine numbers; a teacher's neighbors and attractor fill them too. Query `q = Wq . senses + bq`, keys `k_j = Wk . x_j + bk`, both four long; weight `w_j = (1 + squash(q . k_j))^2 / sum`, an empty slot zero; the attended value `sum w_j x_j` (nine numbers) is an input of the hidden units. With every slot empty the attended value is zero, without a division (the sum would be 0 / 0). The slots are taken from the neighbour lists that `sense()` already walks (`senses_near()` over `kinetra::PointIndex`, #649) and from the food it already smells, not from a search of their own | One `Sensor` for creatures and teachers (decisions), so the school teaches attention too; no exponential, the same result on three compilers; an empty slot weighs zero, and a creature with nothing near gets a defined input instead of a NaN. Reusing the lists keeps the cost a few comparisons per neighbour. Values are the objects' own numbers (no value matrix): fewer genes, and the panel can say what has attention |
| Reward | A neuromodulator after dopamine: reward per decision from food eaten, a child born and warmth by a fire (bonds wait for #638); a critic `V = c . squash(y) + c0` learned in the life from zero; TD error `delta = r + 0.9 * V - V_prev`; the output weights change by `rate * delta * e`, with an eligibility trace `e = 0.8 * e + post * pre`; the critic by `rate * delta * squash(y_prev)`. Only the learned brain changes; the rate is a run option `--reward X`, off by default | As imitation now (#527): not inherited, not a gene, so learning and evolution stay apart and can be compared; with it off the world is the world without it. Output weights only (39 numbers) keep it cheap and stable |
| Formats | One new version each for the mind: `EVO3-` codes (kind byte and the layout: senses, hidden, outputs, slots; a scale per group of genes, so a time constant does not cost the weights their precision), stored world 6 (a `brain` line with kind and layout, and per creature its `MindState` as a list that later steps append to, filled with a mind at rest when shorter), generation 5. Every older version reads as before; a reflex world is written as it was. A school record stays version 1 (it holds codes) | One bump per format for all of #651, as #650 did for the genes; a generation and a code hold no state, since founders and children start at rest |
| Layout of the mind | 32 senses + 4 temperament + 9 attended = 45 inputs, 12 hidden units (as now), 3 outputs, 4 slots: 12 x 46 + 144 recurrent + 12 time constants + 3 x 13 + attention 4 x 33 + 4 x 10 = 919 genes | 12 units keep the cost of a decision about twice today's, not more; the layout bytes allow more units later without a new version. An `EVO3-` code of a mind holds 6 layout and role bytes, 3 scales of 4 bytes, 919 genes of a byte, the gene list beside the brain (0 to 37 bytes) and a 4-byte checksum: 941 to 978 bytes, about 1,260 to 1,310 characters, twice today's 600. Still one line of text to paste or mail (wrapping is already ignored); fewer bits per gene would make a decoded mind decide less like the original |
| NEAT (a brain that grows) | Out of v0.3.0: #673, backlog, part of #263 | The largest step and the least connected to the version's video; a layout per creature would change every format and the school a second time |
| Schools | Held once, in step 4, after everything that changes the school or the brain's inputs and outputs: steps 1 to 3, then #652 (its boids teacher is a course, and its turn-rate physics may change what an output means), #633 (the curriculum, without holding), #653 (if it adds senses), the #644 batch, step 4, the tag | Every step before runs minds converted from the stored reflex graduates, or minds taught live by the labs' schools; schools held before a change of the school or of the brain's inputs would have to be held again |
| Mathematics | Only `+ - * /` and the squash; no `exp`, `pow` or `sqrt` in the mind; nothing new on the allowlist | Correct rounding on every compiler; `check_math.py` stays clean |

The decision rows that set rules for later changes are in `labs/evo/decisions.md` (this pull request's commits).

## Steps, one pull request each

**1. Brain kinds, and memory.** `BrainKind`, the layout and the conversion; the mind with leaky units, recurrent weights, time constants as genes and the temperament inputs (attention's inputs not yet: the layout grows to its final 45 inputs in step 2, so step 1's mind has 36 inputs; the formats store the layout, and step 2 reads a 36-input mind with zero attention weights). `--brain-kind mind`; the live labs' schools teach minds (one-step, `a = 1`); stored graduates convert. `EVO3-`, world 6, generation 5. The brain panel draws a unit's state with its time constant (slow units marked) and how it trails what is sensed.
- Check: every recorded fingerprint, the stored open world, the stored schools and `EVO1-`/`EVO2-` codes unchanged (reflex default); the mind's sums add today's terms in today's order first and the new zero-weighted terms after, so a converted mind decides exactly as its reflex brain over many random senses, and a world of converted minds without births gives the reflex world's fingerprint; a scenario: food passes out of sight and a mind with a slow unit keeps heading there for longer than a reflex brain; round trips of `EVO3-`, world 6 (with a mind's state mid-life: a restored world goes on tick for tick) and generation 5; a fingerprint of a mind world with births, recorded and held by CI on three compilers; a graphics case reads the panel's slow unit.
- A viewer sees: in the brain panel, slow units that keep glowing after the patch is out of sight, and a creature that comes back to it.
- Speed: the speed table for reflex (unchanged) and mind.
- Deferred to #644: mind against reflex on eight seeds (census, food eaten, time to a patch after losing it), and whether slow units evolve.

**2. Attention.** The object slots in `sense()` (for teachers too), keys and queries, the attended value as inputs; conversion and school extended (attention is taught at school). The brain panel draws a line to the object with most attention, its width the weight, and lists the four slots with their weights.
- Check: fingerprints, old files and the converted-mind check as in step 1 (a reflex brain ignores the slots); the slots are filled the same for a creature and a teacher in the same scene, from the lists `sense()` already walks; weights are positive, sum to one, and an empty slot weighs zero; with every slot empty the attended value is zero and finite; a scenario: a mind whose query favours the hunter flag turns its attention from food to a hunter that comes behind it; step 1's mind fingerprint recorded again (the layout grows from 36 to 45 inputs, so a mind draws more genes at birth and decides with more inputs: its world differs from step 1's by design), on three compilers; a graphics case reads the attention line.
- A viewer sees: the video's shot, attention jumping from the food it smells to the hunter behind it.
- Speed: the speed table. The slots add no search: the nearest four come from the lists `sense()` already walks (#649).
- Deferred to #644: mind with attention against mind without and reflex, with hunters, eight seeds.

**3. Reward.** `--reward X`: reward from food, a child and a fire's warmth; the critic, the TD error and the traced Hebbian change of the learned output weights; the state appended to `MindState` (world 6 stays). The panel shows the TD error as a flash (green for better than expected, red for worse).
- Check: off by default, every fingerprint holds; on, the learned brain changes and the born one does not, and a child starts from its parent's born brain; a scenario: a mind repeatedly rewarded for turning left at a patch turns left more after a few meals; a world restored mid-life goes on tick for tick with the critic and traces; a fingerprint with `--reward`, three compilers.
- A viewer sees: the flash of surprise when a creature first finds a patch, and its route getting straighter during its life.
- Speed: the speed table with `--reward`.
- Deferred to #644: the rate (as imitation's was chosen), and reward against no reward, eight seeds.

**4. The mind held: schools, the default and the release world.** The version's order: steps 1 to 3 → #652 → #633 (without holding) → #653 → the #644 batch → step 4 → the tag. Step 4 comes after everything that changes the school or the brain's inputs and outputs, and after the batch has compared the kinds: the stored schools are held with the mind (`kinetra_evo_hold_schools`, about eight minutes in Release, more with #633's courses), the default kind becomes what the batch decided, and the release's open world is founded anew from the held schools. If the batch finds the mind worse, the schools are held with the reflex brain under #633's curriculum and the mind stays an option, which the version's text says.
- Check: the stored schools read and found the open world; `--brain-kind reflex` with an `EVO1-` code and an old world still decides as before; every fingerprint recorded with the stored schools is recorded again, on three compilers, with the reason in the PR; the findings' school tables replaced.
- A viewer sees: the release world opening on minds.
- This step closes #651.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Today's brain unchanged | Every recorded fingerprint, each step | `kinetra_evo:` |
| Old files decide as before | Stored open world, stored schools, `EVO1-` and `EVO2-` codes byte for byte (steps 1 to 3) | `kinetra_evo:`, `kinetra_evo_arguments:` |
| Conversion exact | A converted mind against its reflex brain on many senses; a world of converted minds without births | `kinetra_evo:` |
| Memory, attention, reward do what they say | The scenario per step above | `kinetra_evo:` |
| A world goes on after a restore | A world of minds stored mid-life restores tick for tick (steps 1, 3) | `kinetra_evo:` |
| What is drawn | The panel's slow unit, attention line and reward flash from a drawn frame | `kinetra_evo_graphics:` |
| No object near | Every slot empty: the attended value is zero and finite (step 2) | `kinetra_evo:` |
| Same on three compilers | A mind fingerprint per step (step 2 records step 1's again, as its layout grows), recorded on Linux and held by CI on both Windows builds | CI |
| Cost | The speed table per step, reflex and mind (the brain is about 7% of a tick today) | By hand, in the PR |
| Better than the old brain | Eight seeds per step, named above | #644 |

## What and why

Refs #651. The plan only; no code. Step 4 closes it.

## Verification

- `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
- No C++ or CMake changed; nothing to build.
- The plan review (orchestrator) is folded in: an empty attention, the order of the sums, the version's order up to step 4, step 2's fingerprint, the code length, the neighbour lists.

## Review notes

- To look at: the choice of one-step teaching and evolution for the time constants (instead of BPTT), the attention's weighting, the reward's restriction to output weights, step 4's dependence on #633 and #644, and moving NEAT to #673.
- #672 (#650 step 4, the mutation factors) is still open; step 1 builds on whatever main holds then: a mind mutates by the line's factors as a reflex brain does.
- For the next worker: the version's order is steps 1–3 → #652 → #633 → #653 → #644 batch → step 4 → tag; nothing before step 4 holds the schools. In the mind's sums add today's terms in today's order first and the new ones after, or the conversion is no longer bit for bit. Attention with no object is a zero value, never a division. Step 2 records step 1's mind fingerprint again. `--brain` is taken (it opens the brain panel in a film), hence `--brain-kind`. Mutation of a reflex brain must keep drawing one uniform per gene in today's order, or every fingerprint changes. Leaky units must use `(1 - a) * y + a * I`, not `y + a * (I - y)`, for the conversion to be exact. The world file's layout line is `senses 32 12 3` (`world_state.cpp`); version 6 keeps reading it for reflex worlds. `evo/genes.h`'s gene list beside the brain is separate from the mind's genes, which all belong to the brain.

Sessions: https://claude.ai/code/session_01X7aQDFuGAHnnuET9VwozxF

https://claude.ai/code/session_01X7aQDFuGAHnnuET9VwozxF

---
_Generated by [Claude Code](https://claude.ai/code)_
