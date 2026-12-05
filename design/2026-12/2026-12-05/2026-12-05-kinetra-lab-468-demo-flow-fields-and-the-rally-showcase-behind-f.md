# Demo: flow fields and the Rally showcase behind flowFields (#247 step 11)

*Pull request [SMB-M87/Kinetra-Lab#468](https://github.com/SMB-M87/Kinetra-Lab/pull/468), merged 2026-12-05 from `feat/demo-flow-fields`.*

Step 11 of #247 ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-paths-smoothing#flow-fields-for-crowds)): flow fields for Demo's crowds and the Rally showcase, behind the `flowFields` switch, off by default, so the recordings stay bit for bit. No re-recording (that is step 13). Uses SMB-M87/Kinetra#212 (a `DistanceField` from several goals, merged); the pointer records Kinetra main at 67ad575.

## Decisions (settled with the coordinator and the user, 2026-12-04 and 05)

| Decision | Choice | Why |
| --- | --- | --- |
| Groups | Around anchors: the first traveller without a field anchors a group of every later goal within `flowFieldRadius` (4 units by default) of its own. Not transitive. 0 = the design's D7, a field per equal goal | Every goal of a group lies within the radius of its anchor. Rally's forty slots and Bottleneck's sixteen mirrored homes have no equal goals, so D7 alone serves neither |
| Sources | Every goal of the group (Kinetra#212) | Measured best at the default radius: Rally −14.4 % legs/min against −20 % from the anchor alone |
| Leaving the field | At the group's edge, the radius beyond its goal farthest from the anchor; there each agent plans its own route. A safety net plans one at once at a source | The agents spread over the ways in, instead of all crowding the nearest slots |
| Lifetime | A kept field keeps its group, so it is not built again at each arrival. It goes when its crowd has arrived, and is built anew with the navigation | 181 → 30 builds per Rally run |
| Bottleneck | Its mirrored homes form one group; no new waypoint behaviour | Coordinator, option 1a |
| Planning measure | `route_plans_per_min` (deterministic) is the gate; `field_builds` and the wall time are reported | Wall time cannot be a compared column of `runs.csv` |
| Rally's gate | Rally missed the throughput rule (legs/min within 5 %, interval above −5 %). So: tier 1 and contact episodes *not worse*, `route_plans_per_min` *better* beyond 10 %, legs/min reported with its cause | The user's rule for the last attempt |

## What and why

- **`FlowFields`** (`labs/demo/include/demo/world/flow_fields.h`): the raster is a `WeightedGrid` with one cell per grid point of the `Navigation`, blocked where the clearance envelope covers its point; on it go the groups, one multi-source field per group, and the guides.
- **Agent:** `Agent::advance_navigation(…, const FlowGuide *)` steers along the descent with a route's look-ahead, and plans its own route at the group's edge or at a source. `TerrainStreamer` gives the navigation's area and revision.
- **Switches:** `Tuning::paths.flow_fields`, `flow_field_agents` (2) and `flow_field_radius` (4), set by the bench variant `paths.flowFields`, `flowFieldAgents` and `flowFieldRadius`.
- **Counts:** `Simulation::route_plans()` and `field_builds()`, and the `runs.csv` columns `route_plans_per_min` and `field_builds`.
- **Rally** (`Scenario::rally`, `--scenario rally`): forty agents cross between six pillars to a block of slots and back home. It is the twelfth scenario in the launcher menu.
- **Experiments:** `flow-fields-rally.json` and `flow-fields-bottleneck.json`.
- **Docs:** Demo's README *Flow fields*, scenario lists, the launcher README.

Refs #247

## Results (2026-12-05, Linux, GCC, Release, 30 seeds of 60 s)

| | Rally | Bottleneck |
| --- | --- | --- |
| Tier 1 | 0 against 0 | 0 against 0 |
| Contact episodes | 8.53 → 0.03, −99.6 % | 8.07 → 0, −100 % |
| Legs per minute | 203 → 174, **−14.9 %** [−19.1, −10.7] (reported) | 68.0 → 78.8, +16.0 % [+12.2, +19.6] |
| Routes planned per minute | 998 → 329, −67 % | 409 → 184, −55 % |
| Fields built per run | 30 | 21 |
| Wall time per tick, `--jobs 1`, median | 123 → 133 µs, +8 % | 29.5 → 33.3 µs, +13 % |

Both experiments exit 0, *every gate passes*.

Rally's other attempts, legs per minute against routes:

| Variant | Legs per minute |
| --- | --- |
| One field to the middle goal | −15 % |
| Multi-source fields leaving at the own goal | −19 % |
| Anchor alone, radius 2 | −7.4 % [−10.6, −4.3] |
| Anchor alone, radius 8 | −21 % |

**Why Rally is slower:** one field leads the crowd through fewer of the pillar gaps than forty routes. **Why ticks cost more:** each field's march and each agent's bilinear descent per tick cost more than the routes they replace in arenas this small. The wall time is reported, never a gate (D12).

## Verification

- `ctest --preset dev -R '^kinetra_demo|^kinetra_lab:|^kinetra_launcher|^kinetra_capture|^kinetra_bench' -LE 'soak|slow'`: 309/309 passed. This includes Demo's characterizations and the standard recording, so the switch off is bit for bit.
- New tests:
  - `FlowFields`: anchors, not chains; a field round a wall; reach and bottom; a field kept while its crowd arrives and dropped after; rebuilt with the navigation; D7 at radius 0; invalid input.
  - The `flowFields` variant and its faults.
  - Off has the default's fingerprint; on, Rally builds fields with fewer route plans.
  - Twelve scenarios.
- `flow-fields-rally.json` and `flow-fields-bottleneck.json` in Release, as above; `--compare` reproduces Rally's output.
- Tidy is clean (one integer division in Rally's layout removed), `check_math.py` finds nothing new, `check_test_input.py` and `check_docs.py` are clean.

## Review notes

- The Kinetra pointer moves to main 67ad575, which also carries #213 (alpha-beta search, another session's); nothing here uses it.
- Rally's throughput loss is a property of shared fields in a pillar funnel. A follow-up could split a group's crowd over several fields, or weight the gaps.

---
_Generated by [Claude Code](https://claude.ai/code)_
