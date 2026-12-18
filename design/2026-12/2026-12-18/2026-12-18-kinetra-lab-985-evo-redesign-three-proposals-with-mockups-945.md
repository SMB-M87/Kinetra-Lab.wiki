# Evo redesign: three proposals with mockups (#945)

*Pull request [SMB-M87/Kinetra-Lab#985](https://github.com/SMB-M87/Kinetra-Lab/pull/985), merged 2026-12-18 from `docs/945-evo-mockups`.*

## Problem

The user does not understand Evo: "ik vraag me af wtf dit lab is. Ik snap er niks van. Het is super onduidelijk wat het doet, wat het doel is, ik zie dingen bewegen en kan wat doen, daar zit wel een core van intrigue in [...] AT SCHOOL loading founders are at school? [...] dit moet helemaal op de schop. Dingen moeten in beeld gebeuren, laat het idee zitten dat je agents traint" (discussion #930). Today a start sends pupils to school behind AT SCHOOL, the world is a meadow with panels of numbers, and nothing says what to aim for.

Constraints from the user (issue #945): everything happens on screen; no AT SCHOOL or loading phase that explains nothing; training agents dropped as the idea, or shown so it lands; keep the core of intrigue: things move, and you can act on them.

### Mockups

Three proposals, each a page with what you see, what you do and what the goal is, in the first minute and after ten, how a run ends, what stays of today's Evo, the cost and a first buildable step. The images are drawn in Evo's look (`labs/evo/docs/redesign-mockups/evo.html` at 65bcf5f, rendered with Playwright; removed before the merge), not captured: none of this exists yet. The pale box in each image is the mockup's note, not game UI. All three start at once from founders compiled in, as the release's open world does today: no school at a start.

**A: Lineage** ([page](https://github.com/SMB-M87/Kinetra-Lab/blob/65bcf5fd66503aeef53c21db439cd5794273995f/labs/evo/docs/redesign-a-lineage.md)). One creature is yours, and you keep its family alive: feed it, shelter it, watch its children differ a little, and see in the family tree which branches last, until your line holds the meadow. Evolution as family.

| First minute | After ten minutes |
| --- | --- |
| ![A, first minute](https://github.com/SMB-M87/Kinetra-Lab/blob/8f5bcc7905ce29bddcbcc4660616ceb4a94ceb76/docs/media/2026-12-18-evo-a-first-minute.png?raw=true) | ![A, after ten minutes](https://github.com/SMB-M87/Kinetra-Lab/blob/8f5bcc7905ce29bddcbcc4660616ceb4a94ceb76/docs/media/2026-12-18-evo-a-ten-minutes.png?raw=true) |

**B: Village** ([page](https://github.com/SMB-M87/Kinetra-Lab/blob/65bcf5fd66503aeef53c21db439cd5794273995f/labs/evo/docs/redesign-b-village.md)). A band walks onto an empty meadow and you help it climb the ladder of crafts that Evo already has, shown at the top as the goal: the first fire before the first night, then huts, a field, a cart, up to a mine. At night the hunters come, and only the fire's light keeps them off. Evolution stays under the surface.

| First minute | After ten minutes |
| --- | --- |
| ![B, first minute](https://github.com/SMB-M87/Kinetra-Lab/blob/8f5bcc7905ce29bddcbcc4660616ceb4a94ceb76/docs/media/2026-12-18-evo-b-first-minute.png?raw=true) | ![B, after ten minutes](https://github.com/SMB-M87/Kinetra-Lab/blob/8f5bcc7905ce29bddcbcc4660616ceb4a94ceb76/docs/media/2026-12-18-evo-b-ten-minutes.png?raw=true) |

**C: Proving ground** ([page](https://github.com/SMB-M87/Kinetra-Lab/blob/65bcf5fd66503aeef53c21db439cd5794273995f/labs/evo/docs/redesign-c-proving-ground.md)). Evolution as a puzzle: each season a dozen creatures try to cross a stream to food, and only those that eat have children. Season 1 wanders; season 18 runs straight for the safe ford. You place rocks and hunters between seasons and watch them adapt. Training shown so it lands.

| First minute | After ten minutes |
| --- | --- |
| ![C, first minute](https://github.com/SMB-M87/Kinetra-Lab/blob/8f5bcc7905ce29bddcbcc4660616ceb4a94ceb76/docs/media/2026-12-18-evo-c-first-minute.png?raw=true) | ![C, after ten minutes](https://github.com/SMB-M87/Kinetra-Lab/blob/8f5bcc7905ce29bddcbcc4660616ceb4a94ceb76/docs/media/2026-12-18-evo-c-ten-minutes.png?raw=true) |

| | A: Lineage | B: Village | C: Proving ground |
| --- | --- | --- | --- |
| You are | the guardian of one family | the helper of one tribe | the one who sets the course |
| Evolution | seen as a family tree | hidden; know-how at the fire | the thing you watch |
| Of today's Evo it keeps | the world's rules, hunters, the hand | settling and the crafts in full | brains, mutation, hunters |
| Cost | medium | medium | large, and a measurement first |

### The combination: D

The user's answer of 2026-12-18 (in the orchestrator's form): none of A, B or C alone, "Ik denk dat een combinatie van alle opties heel goed kan zijn". **D: one line, from a creature to a village** ([page](https://github.com/SMB-M87/Kinetra-Lab/blob/65bcf5fd66503aeef53c21db439cd5794273995f/labs/evo/docs/redesign-d-combined.md)). You start with Ada alone (A); her family founds a camp, lights its first fire before the first night and climbs the crafts (B); and THEN AND NOW draws generation 1's trails beside the latest's on the way to the stone across the river (C). One map, one ladder: CHILD, CAMP, FIRE, HUT, FIELD, ACROSS, CART, then kiln and engine to the MINE.

| First minute | Minute four, the first night | After ten minutes |
| --- | --- | --- |
| ![D, first minute](https://github.com/SMB-M87/Kinetra-Lab/blob/65bcf5fd66503aeef53c21db439cd5794273995f/docs/media/2026-12-18-evo-d-first-minute.png?raw=true) | ![D, minute four](https://github.com/SMB-M87/Kinetra-Lab/blob/65bcf5fd66503aeef53c21db439cd5794273995f/docs/media/2026-12-18-evo-d-minute-four.png?raw=true) | ![D, after ten minutes](https://github.com/SMB-M87/Kinetra-Lab/blob/65bcf5fd66503aeef53c21db439cd5794273995f/docs/media/2026-12-18-evo-d-ten-minutes.png?raw=true) |

| From | It gives | It leaves behind |
| --- | --- | --- |
| A: Lineage | Ada, yours from the first second; the split into a child; the family strip and tree; the end when the line dies out | Holding the whole meadow as the goal; SHELTER; hunters set on a rival |
| B: Village | Camps, fire and the crafts as the ladder; night and the fire's light; WOOD and STONE for the hand; firsts as labels in the world | A band that walks in grown: the tribe is Ada's family |
| C: Proving ground | The river with fords and stone on the far bank; ACROSS as a step; THEN AND NOW; the steps as challenges | Seasons and children per meal (no score, life stays continuous); placing rocks and hunters; the challenge list |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Direction | **D**, one line from a creature to a village: A's creature and family, B's camps, crafts and night, C's river and THEN AND NOW; without A's goal of the whole meadow, B's grown band and C's seasons | The user asked for a combination of A, B and C, and confirmed D in a form on 2026-12-18 (08:34 UTC) |
| First buildable step | A headless measurement of D's pace from one grazer founder without rescues: time and generation of CHILD, CAMP, FIRE, HUT and FIELD over ten seeds, into the findings | D's largest risk is the pace (today's world finds no hut in ten minutes); nothing is drawn before it is measured |
| Where the design lives | `labs/evo/docs/redesign.md`, D's page, linked from Evo's README; A, B, C, their images and the drawing source leave the tree and stay in this pull request | One current page in the tree; the alternatives are the record of the choice |
| A start | Founders compiled in, no school, in every proposal | The user's constraint; the release's open world already starts this way |
| Mockups | Drawn in Evo's look, not captured from Kinetra | Nothing of the three exists; capturing would mean building it |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The user can choose a direction from the proposals | Each page and image opens from this description; the user picks one in a form | Docs (by hand) |
| The pages stay linked | `check_docs.py`: every link and anchor resolves | Docs (CI) |
| The chosen direction is buildable | Its first buildable step becomes an issue with its own test plan; for B and C a headless measurement of the pace comes first | Follow-up |

## What and why

Closes #945

Evo's redesign, chosen by the user: D, the combination of the three proposals, kept as [`labs/evo/docs/redesign.md`](https://github.com/SMB-M87/Kinetra-Lab/blob/docs/945-evo-mockups/labs/evo/docs/redesign.md). Its [first buildable step](https://github.com/SMB-M87/Kinetra-Lab/blob/docs/945-evo-mockups/labs/evo/docs/redesign.md#first-buildable-step) is a headless measurement of the pace; the orchestrator writes it as an issue and judges the paused Evo issues against D.

## Verification

Docs: `python3 -B external/Kinetra/tools/check_docs.py` (all links resolve) and `python3 external/Kinetra/tools/check_copies.py --base origin/main`, both clean.

## Review notes

### Resume notes

Done: the user confirmed D on 2026-12-18; D's page is Evo's redesign page, the other proposals and the drawing source are removed (their pages and images stay reachable at 65bcf5f). What is left: CI green, then the docs-only merge.

### For the next worker

The user's words are in discussion #930, which is reachable with `gh api repos/SMB-M87/Kinetra-Lab/discussions/930/comments` (GraphQL is refused). The pace of B's crafts and C's seasons are measured claims to make before any drawing: the release's world found no hut in ten minutes.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpXDqFk7UhttQ4TTSQ) · [orchestrator](https://claude.ai/code/session_01PNJvEoQD8QGK8ZJttZ7pgn)

Effort: 79.7k tokens written (≈ 123 pages) · 21.6M read · $7.42 at 2026-12 prices, 08:45 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpXDqFk7UhttQ4TTSQ","role":"worker","written":79694,"read":21614724,"usd":7.42330794,"at":"2026-12-18T08:45:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
