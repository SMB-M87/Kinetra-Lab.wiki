# fix(skatepark): a rider who holds a thin lip between the wheels falls

*Pull request [SMB-M87/Kinetra-Lab#1475](https://github.com/SMB-M87/Kinetra-Lab/pull/1475), merged 2026-12-22 from `ext/787-lip-hangup`.*

## Problem

At a thin lip, such as a steep quarter pipe without a deck, one axle of the board can come down behind the wall while the other stays on the curve. The grip on both sides then holds the wall between the wheels, and the rider stands there, up to a meter below the lip, until the player pops or steers off. The lab's hang-up rule missed it: it counted a rider only in the air or lying on the weight, and here the wheels touch and the weight is free.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What the rider does | Falls after a second and gets up at the last safe place, as at any other hang-up | A real skater does not stay upright there either. Tipping onto the top has no place to go without a deck |
| Where | The lab's own rule; Kinetra does not change | When a rider has fallen is a game rule, and the engine already gives each wheel's contact and normal. Its helps do not hold the body: with all of them off, 254 of 276 still stood |
| How it is seen | Two wheels on surfaces that face away from each other: the dot product of their normals is below `feel::hung_up_facing`, -0.3, and the one contact lies behind the surface of the other | Every value from -0.15 to -0.7 finds the same held riders, and none in a pipe with a 1 m deck. Two walls that face each other, as in a steep ditch, have the same normals; only the place of the contacts tells them apart |

Tried and dropped, both in the engine: **no grip while the wall is held** left 36 of 1500 riders held; **a board that collides** made four to nine times as many bodies fall behind a pipe with a deck, and broke five tests. The numbers are in [the plan](https://github.com/SMB-M87/Kinetra/issues/787#issuecomment-7970328600).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A rider held at a lip falls after a second and gets up free of the wall | "A rider who holds a thin lip between the wheels falls after a second and gets up": 16 rides each into a quarter pipe without a deck, one with a deck of 0.2 m, and a steep bank; at least 4, 2 and 6 of them must be held, else it fails | Targeted |
| No fall for a rider who is not held | Outside the repository: rides with and without the change have one fingerprint (below) | Targeted |
| The same for a rider who comes down backwards; no sooner than a second | The check's test: 12 rides, at least 3 held | Targeted |
| A rider who stands on four wheels in a steep ditch stays up | The check's test: three depths, along and across | Targeted |
| Leaning on a ledge or a wall is no hang-up | The two tests that were there, unchanged | Targeted |

## What and why

Closes SMB-M87/Kinetra#787

`holds_an_edge` in `labs/skatepark/src/rider.cpp` is a third case in `Rider::notice_ground`, under the same speed and time as the other two.

Rides of 12 s at 4 to 9.5 m/s into five shapes of quarter pipe without a deck, 500 per input, measured on 952d54f1's rider with this rule:

| Input | Still held at the end, before | Now | Falls before | Now |
| --- | --- | --- | --- | --- |
| None | 54 | 0 | 140 | 194 |
| Up held (push and pump) | 69 | 0 | 98 | 168 |
| Random | 3 | 0 | 287 | 304 |

## Release video

- **Title card:** Hung up
- **Plain narration:** Come down badly on the lip of a steep pipe and you hang there for a moment, then you fall and get up again.
- **Programmer narration:** Two wheels on surfaces that face away from each other hold the wall between them; after a second the lab calls that a fall. To film: a quarter pipe of radius 2 m and height 1.6 m with a deck of 0, up held from about 7 m/s.

## Verification

Risk level: Targeted (`tools/verify/verify_impact.py --base origin/integration/262-skatepark`)

The base is a train, where CI runs only light checks, so the local run on this head, with the train at b318c8da merged in, is the evidence.

| Command | Result |
| --- | --- |
| `ctest --preset dev -R` over all of the lab's skatepark tests without a window, the slow and long ones included | 271 of 271 passed |
| The lip test on the rider without this change | Fails, on all three ramps |
| `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, clang-format 23.1.5, `tidy_changed.py` | Clean |
| `clang++ -fsyntax-only` with the warnings as errors on `rider.cpp` and `rider_tests.cpp` | Clean |
| Fingerprints of every fall in 60 rides in each of three pipes with a deck (1.35, 1.6 and 1.9 m high) and 12 in the reference park, with and without the change, on 952d54f1 | The same |
| Graphics tests, Windows, the web and the sanitizers | Not run |

## Review notes

- **Check:** Targeted, 138k tokens (Agent total), 1 finding, fixed in 38631487: the rule also let a rider fall who stood still in a steep ditch.
- **Known limit:** for the second before the fall, and while lying, the board is still seen through the wall. The cause is in the engine, where only the wheels and the weight collide: SMB-M87/Kinetra#827.
- **The issue says** that the front axle lands on top of the pipe. The bodies that stay do not stand on top: each has the wall between its axles.
- **Close by:** SMB-M87/Kinetra-Lab#1463 and SMB-M87/Kinetra-Lab#1468 also change `rider.cpp`.

### For the next worker

- A held rider is found anywhere along the wall, not only near the lip: counting only near the lip missed more than half of them.
- A test of many rides costs about ten times as much in the dev build as with `-O2`; this one went from 57 to 7 s by starting where riders are held.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGXW1K1zjMSBZnYAfA) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01X7aQDDheMrZ9vWtgGtHxFY)

Effort: 70.1k tokens written (≈ 108 pages) · 19.7M read · $7.95 at 2026-12 prices, 23:08 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGXW1K1zjMSBZnYAfA","role":"worker","written":70145,"read":19657932,"usd":7.95,"model":"opus","at":"2026-12-22T23:08:00Z"} -->

https://claude.ai/code/session_01X7aQDGXW1K1zjMSBZnYAfA

---
_Generated by [Claude Code](https://claude.ai/code)_
