# Civilian Build Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Decides how Full AI **recruits and replaces civilians** (Explorer, Builder, Engineer, Spy, Merchant, Rail Builder) under tech gates and economy pressure—so the map gets explored, improved, and spied on in character.

## Architecture / implementation

**Flow:** suggestion layer enumerates legal build candidates → score by personality, shortages (explorers for fog, builders for feedstock, spies for rivalry), and growth stage → spend from a **shared paper budget** with other build domains.

**Tech prioritization:** civilian unlocks can be queued when planners mark capability gaps.

**Enablement:** live economy wiring flags prevent building civilians the treasury/labour model cannot support.

**Archetype weights (live, [DR-20261117-04](dr-20261117-04)):** each leader's archetype carries a relative weight per civilian type — missing reads the published order (1); a type weighted **3** is the court's own crew, **one more** than the region's own work asks. Defaults follow the archetypes: the explorer and navigator courts keep an extra Explorer, the fortifier and defender an extra Engineer, the industrial trader an extra Builder, the merchant an extra Merchant (only while a deed door is open — a merchant with nowhere to walk is no appetite), the tactician an extra Spy. Once its first Builder and Engineer stand, a court takes its own crew **ahead of** the published queue; before that it musters exactly as published. A weight of 2 names a lean the court does not hire for. The taste never prices, gates or pays anything the published order would not: the footing still shuts the expansion crews at war, and the turn trace names the crew it raised (`Spain musters an Explorer.`, and `(the court's taste)` when the archetype asked).

**Each raise prices what it buys.** The estates ledger prices its raise from the
Extraction formula ([DR-20261117-03](dr-20261117-03), #866), the walls, hospitals
and transport orders name the level they buy
([DR-20261117-05](dr-20261117-05)), and the crew itself is read: a crew of the
crown that waits for orders carries the work this pass would give it next, in the
crown's gold under its sheet's order status — `The court would raise the lumber
camp — L2 pays 2 timber / turn (+1).` — priced by the ledger that sells the work,
a march named the same way where no work is legal on its ground, and nothing
ordered by the line ([DR-20261117-06](dr-20261117-06)). **The pick is drawn on
the chart too** ([DR-20261117-07](dr-20261117-07)): with the survey reading open,
the ground each pick names wears a dashed gold ring with a plotted point at its
centre, one ring per ground however many crews are picked onto it, and a pick off
the crew's own tile draws a dotted step from the crew to that ground. Ground the
crown has not charted, a crew at work and a crew this chart does not hold are
never marked, and the mark orders nothing — it is the same reading the sheet
prints, baked with the reading and never per frame. **The pick carries the door
that can press it** ([DR-20261117-09](dr-20261117-09)): a work pick naming
ground away from the crew — an estate anywhere on crown land, a road ahead of
the Engineer — prints one `Follow` press beside the gold line, which frames that
ground on the chart it names and opens the surface that can press it (the
estates ledger for an estate, the province dossier for a road). The press opens,
it never orders; a pick underfoot, a march and every order the crew's own sheet
presses carry no door. **The estates ledger names the raise too**
([DR-20261121-10](dr-20261121-10)): the whole-realm card prints one gold line
above its press — `The court would raise the lumber camp at Cádiz, the mine at
Sevilla and the farm at Toledo this phase.` — the estates the same pass would
raise, in the order the card prints its rows, each the catalogue's name and the
province it stands in, beyond three counted (`… and 2 more`), and every estate
it names leads with `▸` in its row so the raise is found among a long page
([DR-20261122-04](dr-20261122-04)); with no Builder
standing idle it names that gate, and a Builder booked elsewhere (a town, a
road, a march) prints nothing, because the crew's own sheet names that work.
The seed is closed.

## Related

- [Civilian work planner](civilian-work-planner)
- [Civilian units (game)](civilian-units)
- [Economy planner](economy-planner)
- [AI personalities](ai-personalities)
