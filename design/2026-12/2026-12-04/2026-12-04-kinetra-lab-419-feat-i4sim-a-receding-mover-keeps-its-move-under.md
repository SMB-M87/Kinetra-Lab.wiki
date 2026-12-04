# feat(i4sim): a receding mover keeps its move under the pair time of impact (#244)

*Pull request [SMB-M87/Kinetra-Lab#419](https://github.com/SMB-M87/Kinetra-Lab/pull/419), merged 2026-12-04 from `feat/receding-keeps-move`.*

Part of *Optimization 2: the numerical foundation* (#244), point (4) of the coordinator's round of 2026-12-04: the RVO experiment got worse with `pairTimeOfImpact` (+31 % cut ticks, #411). Can that be fixed? Yes. The cause is D6's rule that a faster follower also brakes its leader. A new switch, `NumericsSettings::receding_keeps_move` (`recedingKeepsMove`, off by default), takes that back without giving up the guarantee. D6 stays the default until the user decides.

## Problem

Under D6 both movers of a pair are cut to their shared time of impact. A leader moving away from a faster follower is braked too. RVO movers drive in convoys along walls. A scratch count on `4320x2400` (RVO, 250 s, cut ticks above the negligible length) shows this is where the extra cuts come from:

| Seed | No pair cut | Pair cut (D6) | of which a receding mover | Prototype of this change |
| --- | --- | --- | --- | --- |
| 11 | 11,038 | 37,832 | 16,713 | 8,463 |
| 12 | 3,145 | 34,605 | 13,734 | 3,269 |

No run had a contact. #411's count named a wall as the blocker of most of these cuts. A mover sliding along a wall steers a hair into it, and the wall was the last obstacle to shorten anything. That attribution is fixed here too.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Rule | A mover whose component on the axis of impact points away from its partner keeps its move. The partner closing in is cut against the box where the receding one ends the step (`box_pair_time_of_impact` with the other move zero). Both closing, or both receding: the pair cut as before | Along the axis of impact the relative position is linear in the step. So the follower that clears the leader's end is never closer on that axis during the step |
| The guarantee | First rounds under this rule until no move changes. Then rounds that cut every pair whole, as without the switch, until no move changes | The whole-pair rounds end at the fixed point of `box_pair_time_of_impact`, so every pair ends clear. They also catch a 2-D corner, where the endpoint sweep is not exact |
| Order | Every round reads only the last round's moves | No mover order decides, with or without the switch |
| D6 | Not changed: the switch is off by default | D6 was settled with the user; this offers the measured alternative |
| The blocker of an event | What cut the axis the move lost the most on | A wall a sliding mover steers a hair into is no blocker |

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| A leader keeps its move | `simulation_tests.cpp`: a follower 3 mm/step behind a leader at 1 mm/step, 1 mm apart. With the switch the leader moves 1 mm and the follower 1.95 mm, ending at the gap. Without it both stop at the shared time of impact (0.475 and 1.425 mm) | Targeted |
| Order-free, also with the switch | The closing column of five movers in both orders, bit for bit, with and without the switch. The column's speeds now exceed the 2 mm/step top speed's old cap (top speed raised in the helper), so every pair does close. It still fails on the round bug of #411 (9 assertions) | Targeted |
| Power-of-two scaling | Every pressure scenario under every profile, and `3840x2400` with every policy, with and without relative guards, bit for bit scaled | Targeted |
| The switch is read | `bench_adapter_tests.cpp` | Targeted |
| Off changes nothing | The standard recording | Release, by hand |

## What and why

- `NumericsSettings::receding_keeps_move` and the adapter's `recedingKeepsMove`.
- `PairCuts` in [safety_stop.cpp](labs/i4sim/src/simulation/safety_stop.cpp): the receding rule as a flag, which `plan()` sets for its first rounds. Each axis keeps the id of what cut it last, and the event's blocker is the axis that lost the most.
- **Docs:** i4sim's README (SAFETY STOP), its test guide and the bench README.

Part of #244. Does not close it.

## Verification

### Pair cut with the switch against without

Seeds 11–40, five standard floors, 250 s, 150 pairs per variant. No run has a contact or an invariant violation.

| Variant | Tier 1 (cuts, contacts) | Products per hour | Waiting | Verdict |
| --- | --- | --- | --- | --- |
| rvo | −25.2 % [−28.2, −22.4], better | +1.3 % [+0.2, +2.6] | −6.3 % [−7.6, −5.2], better | **better** |
| original | −6.6 % [−13.8, −0.6], better | 0.0 %, equivalent | −0.2 %, equivalent | **better** |
| reciprocal | −36.5 % [−69.2, −11.5], better | +0.1 %, equivalent | −0.5 %, equivalent | **better** |
| reciprocal-relief | −41.4 % [−103.4, −6.9], better | 0.0 %, equivalent | −0.5 %, equivalent | **better** |
| reciprocal-traffic | −8.3 % [−50.0, +33.3] | −0.1 %, equivalent | +0.6 %, equivalent | inconclusive |
| improved | −30.9 % [−90.7, +12.6] | +0.3 %, equivalent | +1.9 % | inconclusive |
| improved-passing | −5.2 % [−33.5, +21.7] | 0.0 %, equivalent | −2.0 % | inconclusive |

With the switch, RVO's tier 1 is back where it was without the pair cut: 20,049 cut mover-ticks per run, against 20,416 without the pair cut and 26,797 with it (#411).

### Improved's convergence with S1+S3 and the switch

`convergence.json` with `exactRelaxation`, `pairTimeOfImpact` and `recedingKeepsMove` on every variant. Tier 1 is also judged by the user's rule *not worse*: the interval's upper end within max(0.05 mover-s per run, 10 % of the baseline).

| Step | Cuts, mover-s per run (vs 6.51 at 1600) | Tier 1 *not worse* | Products per hour (1 %) | Waiting (20 %) |
| --- | --- | --- | --- | --- |
| 200 | 5.62, −13.7 % [−81.0, +41.3] | no (upper end +2.69 > 0.65) | −2.0 % [−5.0, −0.6], worse | +232 % [+180, +282], worse |
| 400 | 3.20, −50.9 % [−116.6, −2.1] | yes | +0.3 % [0.0, +0.6], equivalent | −33.9 % [−65.6, −9.3] |
| 800 | 4.02, −38.2 % [−112.2, +26.0] | no (upper end +1.69) | +0.1 % [−0.2, +0.4], equivalent | −23.9 % [−55.0, +4.1] |

Improved's gap at 200 remains, as expected: it is the avoidance's chatter in Kinetra's `steer()` (#411), which this switch does not touch. Its fix is a Kinetra change the coordinator has scheduled; `edgeAvoidance` (SMB-M87/Kinetra#185) was measured and dropped. Wall time 968 s.

### Tests and checks

- **Switch off:** the standard experiment ends with *Every run equals the recording*, at the head after merging `main`, which records Kinetra `c9d7f26` (SMB-M87/Kinetra#186 adds only `translate` functions for a floating origin). The comparisons above ran at Kinetra `29b3359`.
- **Release suites:** after merging `main` (#417): `kinetra_i4sim_tests` 165 of 165, `kinetra_i4sim_pressure_tests` 26 of 26, `kinetra_i4sim_metamorphic_tests` 24 of 24, `kinetra_i4sim_bench_adapter_tests` 13 of 13.
- **Linters:** `check_math.py --base origin/main`, `check_docs.py`, and clang-format on the changed sources: clean.
- **CI:** see the checks.

## Review notes

- **Not changed:** D6 stays the default.
- **For the user:** with the switch, RVO, Original and the Reciprocal variants are *better* on tier 1 than D6, and no variant is worse. Turning it on is the user's call, since it departs from D6.

https://claude.ai/code/session_01PNJvEnT7xuhvgTnFUpqAL2

---
_Generated by [Claude Code](https://claude.ai/code)_
