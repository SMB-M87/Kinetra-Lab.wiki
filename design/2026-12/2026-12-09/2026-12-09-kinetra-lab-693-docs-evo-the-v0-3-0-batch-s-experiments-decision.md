# docs(evo): the v0.3.0 batch's experiments, decisions and findings (#644)

*Pull request [SMB-M87/Kinetra-Lab#693](https://github.com/SMB-M87/Kinetra-Lab/pull/693), merged 2026-12-09 from `evo/644-batch`.*

## Status (2026-12-09): done

Results so far are posted on #644 ([A](https://github.com/SMB-M87/Kinetra-Lab/issues/644#issuecomment-7562458799), [B](https://github.com/SMB-M87/Kinetra-Lab/issues/644#issuecomment-7562911995), [B follow-up](https://github.com/SMB-M87/Kinetra-Lab/issues/644#issuecomment-7563248370), [exams + B5](https://github.com/SMB-M87/Kinetra-Lab/issues/644#issuecomment-7563644005), W6 below them). Each result and its decision:

| Row | Result | Decision |
| --- | --- | --- |
| A1 `--school-cells` | head-to-head fails (Dotio 3/16, i4sim 7/16); exam +3% Demo, +5.4% i4sim | **off** (settled) |
| A2 `--school-boids` | head-to-head 2–14; exam +2.4% Demo | **off** (settled) |
| A3 curriculum by subject | graduates eat less on only 2/8 class seeds (threshold changed to graduate meals, orchestrator-approved) | **kept** (settled) |
| B1 mind/reflex | converted graduates: grazers g −0.71; schooled minds (B1′): g −0.59, with reward −0.45 | **reflex stays default**, mind an option → #651 step 4 holds with reflex |
| B2 reward rate | 0.03 best (grazers g +1.03 against 0; meals 4/8, short of 5/8) | **no reward** in the release world (moot with reflex) |
| B3 body/glide | grazers −3%, duels 22/2/0 against 24/0/0 | **body becomes default**, decided with the user on 2026-12-09 |
| B4 flow/pieces | grazers −6%, crafts equal; know-fire 8% against 75%; hunters catch −74%; fruit ≥ −18% of target; efficiency grazers 0.41%, hunters 0.13% | **pieces stays default, flow an option**, decided with the user on 2026-12-09; calibrating flow is v0.4.0 |
| B5 drifts | size → 0.56 (floor), population ×3, mutation strength → 0.22; wall 3.2× | **off** by the letter (cost), and a world of floor-sized bodies |
| W6 combination | [body ± flow ± hunters](https://github.com/SMB-M87/Kinetra-Lab/issues/644#issuecomment-7563819590): no failure, grazers fine; hunters catch −37% (body) and −84% (body+flow) | the flips live together; the hunters pay |

**Done on this branch:** the experiment files (07c96e5), the decision rows at the end of `labs/evo/decisions.md` (1ffd2e8), and the batch's findings (ef61867): a new section "The v0.3.0 batch" in `labs/evo/findings.md` with Minds, Bodies, Flow, Genes and School, each with its numbers from the table above and its reproducer under `tools/evo_observe/examples/v0_3_0/`. The old rows 92, 135, 149, 154, 163, 164, 167 and 170 now point to the batch's rows and findings; row 169 says the batch did not try a smaller weight. PR #698 (S0) merged as aa3f3d9.

**Next (not this PR):** #713 / #651 step 4 holds the schools with **reflex**, flips the default movement to **body**, keeps **pieces**, records the fingerprints again and founds the release world anew. Then shard C (its own PR) on the held world.

## Problem

Every step of v0.3.0 put its eight-seed measurement off until "the #644 batch". Several defaults depend on those measurements: the brain kind, movement, ecology, the reward rate, the gene drifts in the release world, and the school options `--school-cells`, `--school-boids` and `--school-debug-layers`. The findings of the release text also come from them. This PR is the batch's plan only. It holds no code. On "go" it can carry the experiment files and later the decision rows.

Sources: #644's body and comments (10:26 decision, #681 body vs glide, the `stream` re-pick, #653 2b settling), the `decisions.md` rows that wait for #644 (lines 92, 121, 135, 149, 154, 163, 164, 166–167, 169, 170 at d42233a; "row N" below means that line), and the "deferred to #644" lists of #662, #669–#672, #675, #676, #678, #681–#683, #685, #687–#689, #691 and #692.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Seeds | Worlds on **1–8**; duels on **11–18**; exams of the pupils of 1–8 on the unseen **101–108** | Extends the 1–3 / 11–13 / 101–103 of the steps, so their numbers are the first three of eight |
| Length | **7200 s** (two simulated hours) for every world row, not 1800 | Release timing below: two hours cost 18–135 s of wall time per seed, so the long length costs minutes, and #653 2b says settling needs it |
| Control | Today's release world: `--graduates --habitat open --settle`, reflex, glide, pieces, drifts off. A second control adds `--hunters demo` | `tools/evo_observe/examples/release.json`; with hunters because brains, reward, boldness and catches are asked "with hunters" |
| One option at a time, then the combination | Each row flips one option against the control. After the rows decide, one **combination row (W6)** runs every chosen flip together against the control | A full 2×2×2×2 factorial would cost 16× the control for interactions nobody asked about. W6 catches a combination that breaks (flow × body × mind were never run together: #687, #689, #692) |
| Order | **Schools held after the batch, final findings after the holding**: A and B decide → decision PR → #651 step 4 holds the schools, flips the defaults and founds the release world anew → C measures the final world and re-picks the scenes | Row 121: hold once, after everything that changes the school. The 10:26 decision says the findings must describe the rules the version ships with, so the long study (#634) runs on the held schools |
| Default flips | The batch **decides** them in `decisions.md`. **#651 step 4** changes the defaults in code and records the fingerprints again | Rows 135, 154: "the re-recording happens once, together with #651's holding". The batch PRs then hold no fingerprint change |
| Instruments | A small tools PR, **S0**, comes first: gene means per tribe in `tribes.jsonl` (size, elongation, boldness, curiosity, sociability, the mean τ of minds), meals and fires per tribe, `experiments.py` quantities for them, and a `--school-exam SEEDS` mode that prints each lab's exam error of a pupil | Several of the questions cannot be answered from today's files. `tribes.jsonl` has no size or temperament columns (noted in #670); `lineage.jsonl` has `eaten` but no genes. Exam errors came from throwaway programs in #682, #683, #688 and #691. S0 starts only after #653 step 3, which also changes `observatory.cpp` (`ledger.jsonl`) |
| Where results go | Shards post their tables as a **comment on #644** and change no files in the repository (decisions.md conflicts, see the pitfalls). **This PR** (`evo/644-batch`) then adds the experiment files, the decision rows and `findings.md`. A second PR, **C**, holds the final findings, the stored-world seed and the scenes | Parallel shards stay free of conflicts. One PR decides; one describes the released world |

## The measurements

Shorthand: `R` is `--graduates --habitat open --settle --seconds 7200`, run as `experiments.py --program build-release/kinetra_evo` (or `observe_seeds.py ... -- R …`). "g" is Hedges' g from `experiments.py`. A seed "wins" when its value beats the control's on the same seed.

### Shard A: the school (on the current binary; head-to-head duels by founder codes)

| # | Question → decision row | Command(s) | Seeds, length | Metric → threshold that flips the decision |
| --- | --- | --- | --- | --- |
| A1 | Does the matrix of variations help? → row 167 (`--school-cells`, off) | `--school-exam 101-108 --school all --seed N [--school-cells 3]` (S0); `--hold-school F --habitat H --seed 11 --classes 8 [--school-cells 3]` for all four habitats; head-to-head: `--school demo --seed N --seconds 1 --code [--school-cells 3]`, then `--duel A B --seed S --seconds 120 [--movement body]`, both ways round | pupils 1–8, exams 101–108; classes 11–18; duels 11–18 × glide and body | **On** only if the mean exam error does not get worse in any lab (≤ +1%), falls by ≥ 3% in at least one lab, the holding wins are ≥ the wins with it off, and head-to-head ≥ 9/16 under glide. Otherwise it stays off (the expected result after #683) |
| A2 | Do Reynolds' flocks help Demo's school? → row 170 (`--school-boids`, off) | As A1 with `--school-boids` (Demo only) | as A1 | **On** only if Demo's exam error is ≤ the error without it, the holding wins are ≥ the wins without it, and head-to-head ≥ 9/16 (it was 3–15) |
| A3 | Do we keep the curriculum weighted by subject (#682), whose pupil is worse on the old five showcases? → row 166 | A1's exam and head-to-head commands, run with a Release build of `main` before #682's merge (its first parent) against today's, from founder codes (`EVO2-`), which both builds read | as A1 | **Kept** unless today's graduates lose head-to-head (≤ 6/16) **and** the holding's wins fall. Exams cannot be compared across the two curricula, so only duels decide |

### Shard B: the world (current schools, converted where a row needs minds)

| # | Question → decision row | Command(s) | Seeds, length | Metric → threshold |
| --- | --- | --- | --- | --- |
| B1 | Mind or reflex as the default kind? → rows 114, 124 (#675, #676) | `R`, `R --brain-kind mind`, each also with `--hunters demo` | 1–8, 7200 s | `tribes_alive`, `grazers`, meals, `caught`, crafts. **Mind becomes the default** if its grazers are not lower (g > −0.5), its meals are ≥ reflex on ≥ 5/8 seeds, and no seed loses all its tribes that reflex keeps. Also reported: mean τ per tribe at 2 h (S0), "do slow units evolve" (a τ mean > 1.5 decisions counts as yes) |
| B2 | Reward rate → row 149 / 119 (`--reward`, a run option) | sweep with `R --brain-kind mind --hunters demo` as base, `--reward` ∈ {0, 0.01, 0.03, 0.1, 0.3} | 1–8, 7200 s | Rank by meals, as the rate of imitation was chosen. The release world gets the best rate **only if** it beats 0 on ≥ 5/8 seeds with g ≥ 0.3; otherwise the release world runs without reward. Fires and children reported beside |
| B3 | Body or glide as the default movement? → row 135 (#652, #681 comment) | census: `R --movement body` against `R`; duels: graduate against the unschooled ancestor, `--graduates --seed N --seconds 1 --code` against `--unschooled --seed N --seconds 1 --code`, `--duel G U --seed S --seconds 120 [--movement body]` | 1–8; pairs 1–8 × duel seeds 11–13 (24 duels per movement) | **Body becomes the default** if its grazers are within ±15% of glide, tribes alive are not lower by more than 0.5, and the graduates keep ≥ 2/3 of glide's duel wins (the school must still pay under bodies). Both duel tallies go to the findings, whatever the decision |
| B4 | Flow or pieces as the default ecology? → rows 154, 163, 164 (#653) | `R --ecology flow` against `R`; also `--ecology flow --hunters demo` against the hunters control | 1–8, 7200 s | grazers, hunters, meals/s, fires lit, fields, kilns, crafts, trophic efficiency per level (`ledger.jsonl`), meadow fruit energy per second over the day against `food_per_second * food_energy` (row 164: within 20%). **Flow becomes the default** if grazers are within ±15%, tribes alive are not lower by more than 0.5, crafts reached are ≥ pieces − 0.5 rung (the 2b gap: fires 1–3 against 17–30 at 10 min), and the fruit stays within the 20% of row 164. Otherwise flow stays an option, and the findings say why (settling) |
| B5 | Turn the new genes' drift on in the release world? → row 92 (#669–#672) | `R --body-drift 0.2 --temperament-drift 0.1 --evolve-mutation` against `R`, each with and without `--hunters demo` | 1–8, 7200 s | **On** in the release world if tribes alive are not lower by more than 0.5, grazers g > −0.5, and a two-hour run costs at most 2× the wall time of the control (sizes that grow to 2 cost 1.6–1.8×, #670). Reported (S0 columns): sizes per tribe (does one split, sd > 0.3 inside a tribe), where boldness, curiosity and sociability go, boldness with against without hunters, the mutation factors at 2 h with and without hunters ("is evolvability selected": the mean log factor ≠ 0 beyond its 95% CI) |
| W6 | Do the chosen flips live together? | `R` + every flip chosen in B1–B5 (+ `--hunters demo`) against `R` | 1–8, 7200 s | No seed fails or times out; grazers g > −0.8 against the control. If it fails, the flip with the largest single g is dropped and W6 runs again. Runs after A and B, by whoever writes the decision PR |

### Shard C: the released world (after #651 step 4 has held the schools and flipped the defaults)

| # | Question → output | Command(s) | Seeds, length | Metric |
| --- | --- | --- | --- | --- |
| C1 | #634's first long study: which tribes last, and why → `findings.md` "The world of the release" | `observe_seeds.py --seeds 1-8 --seconds 7200` (default world = the new defaults), and again `-- … --hunters demo` | 1–8, 7200 s | `summary.md`: per tribe, the seeds it lives on to the end, its mean living, `gone_at`, crafts; the "why" from starved/aged/caught and the gene columns |
| C2 | Trophic efficiency → row 163 | the `ledger.jsonl` of C1 if flow is the default, else of B4's flow runs | 1–8 | intake of the next level ÷ a level's intake, per level, mean and CI (Lindeman ~10% is a finding, not a goal) |
| C3 | The settling census at two hours → `findings.md` "The crafts" | C1's `camps.jsonl` | 1–8 | fires, fields, kilns, the highest rung per seed |
| C4 | The release world's seed → the stored `worlds/open.world` that step 4 founds | `R --seed N --seconds 1800` (with `--observe`) | 1–12 | As in 2026-12-06: the seed on which all four tribes live together longest. Step 4 stores it; C names it |
| C5 | The release scenes → `tools/capture/releases/v0_3_0/shoot.sh` | `stream`: grow seeds under the final defaults to 60–120 s and look for a group past a rock (`at`); then `ctest --preset dev -R kinetra_capture_release_stream` (slow, ≥ 5 creatures moving past the rock at the first frame). Also #653 step 3's energy scene, picked again the same way | the chosen seed | the slow check passes. No footage is shot (#644 step 4) |
| C6 | Speed → `findings.md#speed` | `kinetra_evo --speed-table [--brain-kind …] [--movement …] [--ecology …]` with the new defaults, against the old, best of five, run alternately | — | ticks per second at 100–3,000 creatures |

## Cost (Release build, this cloud machine, 4 cores, one seed timed per kind, `main` at d42233a)

| Run (1 seed) | Wall |
| --- | --- |
| `R` (control), seed 1 / seed 4 | 18 s / 70 s |
| `R --hunters demo` | 25 s |
| `R --movement body` | 37 s |
| `R --brain-kind mind --reward 0.03` | 104 s |
| `R` + the three drifts | 131 s |
| everything together + hunters | 135 s |
| `observe_seeds.py`, seed 1, 7200 s | 15 s |
| `--ecology flow` | not timed (needs #692); #692 measured +1.5–7% over pieces |
| `--hold-school maze --classes 3` | 79 s, so about 210 s for 8 classes, about 14 core-min for all four habitats |
| start of a school (`--school all --seconds 1`), 1 / 3 cells | 5.6 s / 7.7 s |
| a 120 s duel | 0.5 s |

For the estimate I take 5 min per heavy seed-run as the upper bound, since seeds vary about fourfold (seed 4 against seed 1).

| Shard | Runs | Estimate (wall, 4 cores) |
| --- | --- | --- |
| S0 instruments (code PR) | — | one session, about 2–3 h including review |
| A (A1–A3) | 3 × (4 holdings × 8 classes) + exams + ~200 duels + one extra Release build (pre-#682) | ~1 h runs + 15 min build |
| B (B1–B5) | ~100 seed-runs of 7200 s | ~1 h |
| W6 + decision PR | 16 seed-runs | 15 min runs, plus writing |
| #651 step 4 (not the batch) | the holding ~8–15 min | its own session |
| C (C1–C6) | ~40 seed-runs + 12 seed picks + scenes + speed table | ~1.5 h |
| **Total compute** | | **~4 h of wall time**, most of it A's holdings and C's scenes; the critical path is S0 → (A ∥ B) → decision PR → #651 step 4 → C |

**Shards:** **A** (school) and **B** (world) run in parallel, after S0 merges, in separate sessions. Neither writes repository files, and their outputs go to comments on #644. Only after them: W6 and the decision PR (this branch), then #651 step 4, then **C** (its own PR, `evo/644-final`). So there are two parallel shards and two sequential ones. B could split further (B1+B2 minds; B3+B4+B5 world), but it costs about an hour, so splitting it saves little.

## Outputs

| Output | Changed by | Rows |
| --- | --- | --- |
| `tools/evo_observe/examples/v0_3_0/*.json` (one experiment file per row, so every finding names its reproducer) | this PR on "go" | — |
| `labs/evo/decisions.md` | this PR: rows 92, 135, 149, 154, 163, 164, 166, 167, 169, 170 get their measured outcome ("stays off: …" / "default from v0.3.0: …") | A1–A3, B1–B5, W6 |
| `labs/evo/findings.md`: School, Hunters, The world of the release, The crafts, Speed, and new sections Bodies, Genes, Minds, Flow | this PR (A, B) and C | all |
| Defaults in code, stored schools `labs/evo/schools/*.school`, `worlds/open.world`, every fingerprint | **#651 step 4**, not the batch | from B1, B3, B4, B5 and C4 |
| `tools/capture/releases/v0_3_0/shoot.sh` (`stream` seed, time, `at`; the energy scene) | C | C5 |

Tables the release text (#644 step 4) will quote: (1) the defaults chosen, with the one-line reason for each (B1, B3, B4, B5, B2); (2) the school's options, which stay off (A1, A2) with their numbers; (3) which tribes last at two hours (C1), with and without hunters; (4) glide against body duels (B3); (5) flow against pieces, settling and trophic efficiency (B4, C2, C3); (6) the genes after two hours: sizes, temperament, evolvability (B5, C1); (7) the speed table (C6).

## Not measured, and why

- **`--school-debug-layers` at a smaller weight** (row 169): the weight is a constant, with no option. At 0.5 it lost 16 of 18 head-to-head, and a knob plus a sweep is a feature, not a measurement. It stays off; a v0.4.0 issue if wanted.
- **The matrix's two other forms** (a longer own cell, no 1.25 extremes; row 167): neither exists as an option. If A1 comes within 1% of on, the forms become a v0.4.0 issue. Otherwise the matrix stays off.
- **A mind without attention** (#676): no option removes attention. B1 compares mind (with attention) against reflex, which decides the default.
- **"Time to a patch after losing it"** (#675): no event records it. B1 reports meals, and with `--patches`, if S0 has room, meals under patches.
- **"Big bodies in lean worlds"** (#670): there is no lean-world option. B5 reports size against meals per tribe, and the lean-world question goes to v0.4.0.
- **Duels of mind against reflex**: row 114 holds one kind per world.
- **Eight-seed timing of `--ecology flow` before #692 merges**: flow refuses the open world on `main`.

## What and why

Refs #644 (step 2, the measurement batch). The plan below, its experiment files, the decision rows it led to, and the findings that explain them to a reader. No code, no default and no fingerprint changes: those are #713 (#651 step 4). This PR does not close #644, which still has shard C and the release text.

## Release video

None. The findings feed #644's release text; bodies against glide could be filmed later from the released world, but shard C picks those scenes.

## Verification

Timings above, Release build of `main` (d42233a) on this machine, one seed each, run four at once. The results come from the #644 comments linked in the status. Docs checks on ef61867: `python3 external/Kinetra/tools/check_docs.py` (all links resolve) and `python3 external/Kinetra/tools/check_copies.py --base origin/main` (0 places).

## Review notes

- To look at: the thresholds (each one decides a default), whether S0 belongs in the batch or in a separate issue, and the order (schools held after the decisions, final findings after the holding).
- For the next worker: everything per world is cheap (two hours in 18–135 s), and the school's holdings cost the most. `observe_seeds.py --program` needs an absolute path (a relative one fails with `FileNotFoundError: kinetra_evo`). `/usr/bin/time` is not installed; time with `date +%s.%N`. `--hold-school` refuses `--brain-kind`, `--movement` and `--ecology`, so school rows under body use founder-code duels.

- For the next worker (#713): the decisions are the status table: reflex, body, pieces, no reward, drifts off, cells and boids off. `--hold-school` refuses `--movement`, so a school held for a body world is taught as today and only the world runs under bodies; the B3 duels show the school still pays there (22/2/0). With bodies the hunters catch a third less (517 against 819), worth a line in the release text. The findings page already says "the change of code and fingerprints is #651's last step"; update that sentence once it merges.

Sessions: https://claude.ai/code/session_01X7aQDGdzRXaJeGQUqFtJsg, https://claude.ai/code/session_01X7aQDFa9E91GudWYN5DEor


_Effort (a token is about ¾ of a word; a page about 650 tokens): this worker session 10.0k written (≈ 15 pages), 2.8M read, $1.24 at 2026-12 prices, as measured at 22:49 UTC, counted by the orchestrator at the merge_
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFa9E91GudWYN5DEor","role":"worker","written":10027,"read":2783370,"usd":1.2357,"at":"2026-12-09T22:49:17Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
