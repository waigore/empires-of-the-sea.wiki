# Tech Tree

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Eras

Each tech has an **era** (1-4). Eras are descriptive only; they do not block research or building.

| Era | Name | Character |
|-----|------|-----------|
| 1 | Renaissance | Exploration, basic tech |
| 2 | Enlightenment | Scientific revolution |
| 3 | Revolution | Political upheaval |
| 4 | Industrial | Steam power, final push |

---

## Categories

Techs are grouped by **category**: gathering, transport, labour, diplomatic, naval, military, new-world. Categories drive UI filters; they do not gate prerequisites (prereqs are explicit per tech).

---

## Prerequisites

The tree is a **DAG**. Each tech lists zero or more **prerequisite tech ids**. Prerequisites may be techs from **any category** (defined in this doc’s category sub-docs). A tech is available for research only when all prerequisites are in the player's `techUnlocked` set. A tech cannot start in the same turn its prerequisite completes.

---

## Catalog (Category Sub-Docs)

Each tech has: **id** (slug), **display name**, **era**, **category**, **prerequisite ids**, **effects**. The **name** column in each category table is the user-facing display name for UI and tools. Full tables per category:

| Category | Doc |
|----------|-----|
| Gathering and Production | [tech-tree-gathering](tech-tree-gathering) |
| Transport and Infrastructure | [tech-tree-transport](tech-tree-transport) |
| Labour and Economy | [tech-tree-labour-economy](tech-tree-labour-economy) |
| Diplomacy and Civilian | [tech-tree-diplomacy-civilian](tech-tree-diplomacy-civilian) |
| Naval (Merchant and Warships) | [tech-tree-naval](tech-tree-naval) |
| Military (Infantry, Cavalry, Artillery) | [tech-tree-military](tech-tree-military) |
| New World Resources | [tech-tree-new-world](tech-tree-new-world) |

**Regiment buildability:** A regiment is buildable iff the unlocking tech is in `techUnlocked`. **Ship buildability:** A ship type is buildable iff it has no unlocking tech, that tech is in `techUnlocked`, or the court already flies (or has flown) that type — a hull once in its yard may be replaced without its study, so a court that starts with a Sloop is never locked out of a fighting hull by losing her (issue #484). See [tech-tree-naval](tech-tree-naval), [ships-and-naval](ships-and-naval). **Extraction cap** per resource = max level from any researched tech (see [tech-and-extraction-cap](tech-and-extraction-cap)).

The global tech catalog must contain exactly **115** technologies: the Imperialism II 08-technology Technology Chart (all categories) plus the two fort advances the five-level ladder adds (`bastion_forts`, `star_forts`, issue #1314). Every tech in the catalog must be **reachable** from the set of techs with no prerequisites (the "starting" techs): there must exist a path in the prerequisite DAG from some root to every node.

### Discovery prerequisites

Techs whose prerequisite is "(Explorer finds X)" (see [tech-tree-new-world](tech-tree-new-world)) are available for research only when the player has revealed at least one tile containing the corresponding resource(s). "Revealed" means the tile is visible to that player (visibility fully visible or fogged); for prospect-required resources (gold, silver, gems, diamonds), that tile must also have been prospected by the player. See [fog-and-exploration](fog-and-exploration).

---

## Effect Types

Techs grant **effects** when researched (no separate "apply" step):

- **Extraction cap:** Max improvement level (1-4) per resource. Effective yield = min(improvement, tech cap). See [tech-and-extraction-cap](tech-and-extraction-cap).
- **Transport:** Allows building higher transport levels. See [extraction-and-improvements](extraction-and-improvements).
- **Regiment unlocks:** Tech id -> regiment id(s). No era gate. See [military-units](military-units).
- **Ship unlocks:** Tech id -> ship type id(s). Starting ships (e.g. Carrack) have no prerequisite. See [tech-tree-naval](tech-tree-naval), [ships-and-naval](ships-and-naval).
- **Civilian unit unlocks:** e.g. Merchant, Rail Builder. See [civilian-units](civilian-units).
- **Diplomatic options:** e.g. embassies, Join Empire. See [diplomacy](diplomacy).
- **Labour / economy:** Worker tiers, trade slots, fourth research slot (University).

---

## Research Model

**Slots:** 3 by default; 4 with University tech. Each slot holds at most one active tech (or is empty).

**Research point costs (per tier):** Each tech's RP `cost` is derived from its cost tier (the existing era bucket `1..4`) via `cost(tier) = 1800 + (tier - 1) * 600`. The four tiers are therefore:

| Cost tier | RP cost | Turns at Medium (300 RP/turn) |
|-----------|---------|-------------------------------|
| 1 (lowest)  | 1800 | 6  |
| 2           | 2400 | 8  |
| 3           | 3000 | 10 |
| 4 (highest) | 3600 | 12 |

These costs target one completed tech per active slot roughly every 6–12 turns at the **Medium** funding preset, rather than instant completion. Funding presets (gold/RP rates below) are unchanged; only the catalog `cost` values follow this formula. The **Industrial Funding of Research** bonus (+20% RP, floored, for military/naval techs) is applied on top of the funding RP per allocation and is unchanged. **Spy share (current product, [DR-20261110-03](dr-20261110-03)):** a Spy posted on a rival Great Power's land adds +15% for each tech that court already knows, once per shadowed court and only at funding Low or better; spy and Industrial Funding percentages **add**, then one floor applies — `rp + floor(rp × percent / 100)` — so 300 RP with one shadowed court and Industrial Funding yields 405. In-progress research saved under older cost values is **not** migrated.

**Funding presets:**

| Preset  | Gold/Turn | RP/Turn | Efficiency                     |
| ------- | --------- | ------- | ------------------------------ |
| None    | 0         | 0       | —                              |
| Low     | 50        | 100     | 2.0 RP/gold                    |
| Medium  | 150       | 300     | 2.0 RP/gold                    |
| High    | 400       | 800     | 2.0 RP/gold                    |
| Maximum | 1000      | 2500    | 2.5 RP/gold (efficiency bonus) |

**The college's one press ([DR-20261118-26](dr-20261118-26)):** the RESEARCH
ledger's slots take one preset in a single act. A `−` / `FUND ALL · <preset>` /
`+` stepper walks the preset order above (held at both ends) and the press takes
**every study under way** to the preset on its face; the per-row funding button
stays for a study the crown funds alone. The line under the press prices the act
before it is signed — `Fund 2 of 3 studies at Medium — the college then spends
450 ducats & 900 RP a turn`, and `… ; 1 of 3 waits on the purse` when the
treasury cannot reach every slot — read through the same per-slot preview the
Research phase spends by, in its own slot order, so the line and the phase never
disagree: a study that lands this turn changes the slots after it (the debt
floor it opens, the +20% it buys), and the line carries that too. A press that
would move no row reads `Every study already stands at Medium.` and stands down;
a college with no study under way draws neither press nor line. **The lines name
the studies the purse cannot pay ([DR-20261119-01](dr-20261119-01)):** the line
under the press keeps its wait when the press stands down (`Every study already
stands at Maximum — 2 of 3 wait on the purse.`), the receipt carries it
(`3 studies now stand at Medium — the college pays 450 ducats a turn; 2 of 3 wait
on the purse.`), and a college of one names its own study (`it waits on the
purse`) rather than counting `1 of 1`. No preset, rate, floor, slot count,
progress, unlock or save key moves.

**The college names when a study lands (current product,
[DR-20261124-01](dr-20261124-01)):** the cost table prices every study in turns
(6 at Medium for a tier-1 advance, and a preset only moves that pace), but a
slot row printed only the gold it spends, the points it has banked and the points
the next phase adds — so a crown divided the two to learn when the advance would
land. The row's line now carries the wait at its own preset: `+300 → 1,100 ·
4 turns left`, the points still missing over the points the next phase buys,
rounded up, so a study the coming phase completes reads `1 turn left`. The words
are the raise ledger's (`1 turn` / `4 turns`), and the line's tip names the
premise in the same figures (`… it meets the cost in 4 turns at this preset`).
**One read:** the points are `ResearchWalk`'s own preview — the per-slot price
the Research phase pays, the one press prices and the gauge draws — so the spy
share and the Industrial Funding floor ride the same figure and the row cannot
promise a pace the phase denies. **The gates keep their words:** `unpaid next
turn` and `earns nothing` stand as they read and name no wait, and an idle slot
prints none. Nothing is assigned, no preset moves, no ducat or RP is spent and
no save key changes.

**The sheet on a handset ([DR-20261119-02](dr-20261119-02)):** a phone cannot stand
the slots, the one press at its line and the two lists at their own heights, so the
queue takes a **window of whole rows** and scrolls, and the lists keep a floor under
it — a tab bar and two rows. The sheet's height is then the room it is given: at
720 × 360 with two studies it stands 298 points in a 360-point screen (bottom edge
354) with one whole slot row in its window and 95 points of lists, where it used to
run 12 points past the screen with 27 points of lists; at 914 × 411 every slot
stands whole and the lists keep their floor. A chart wide enough for every row is
unchanged. No slot, preset, rate, floor, progress, unlock or save key moves.

**The college measures the plate it stands in ([DR-20261120-03](dr-20261120-03)):**
every bar door opens a full plate (issue #692), so the room the college budgets is
the **plate's own box**, not the dossier dock's margins it read until now — on a
desktop the fit asked for 532 points of a 598-point sheet and left a band under the
last line; it now asks for the plate. A phone spends **one row on chrome, not two**:
the goal strip rides the slots heading's own row, between the spend figure and the
TECH TREE door, with its tag and icon tightened, its name clipped behind its
tooltip and its Clear press kept, and the heading prints its figure without the
`RESEARCH SLOTS · ` caption the rows under it give. The plate is never asked to be
taller than its box either: when the room cannot stand the tab strip beside the
queue's window, the **window** gives way, because it scrolls. Measured with three
studies at Maximum, a goal set and a purse that cannot pay (the worst state the
college has): the lists go 43 → 75 points at 800 × 360 and 28 → 58 at 720 × 360,
where the plate used to run 2 points past its box and now fits it (298, bottom
354), one whole slot row standing in the window. Nothing a preset pays, a floor
sets, an unlock grants or a save keeps moves.

**The college names the study it would open (current product, [DR-20261121-01](dr-20261121-01)):** an idle slot's row carries, in gold, the advance the published research policy would take in it — `The court would open Printing Press.` — read from the same ranking the rivals' colleges fill their slots by, asked on this crown's own stores, research state and door. The door speaks when it is why: `The court would open Ship of the Line — the yard's next hull needs it`, `… — the envoy chain's next stage` (a charted Tribe chain still walking), `… — the deed waits on it` (a priced deed and no Merchant Companies). The counsel rides the **first idle slot alone**, so two idle rows never repeat one sentence, and a slot at study prints its study instead. **The study wears the mark its list reads by ([DR-20261122-19](dr-20261122-19)):** the advance that sentence names leads its own title with `▸` in the AVAILABLE list — the same mark the chart sets on that advance ([DR-20261121-20](dr-20261121-20)) — and the tab's caption prints the legend `AVAILABLE (16) · ▸ court` while that row stands, so the crown presses the study the sentence named instead of hunting it among the open advances. No other row wears it, the KNOWN list marks nothing (a known advance is never a study the court would open), and a college with no counsel prints no mark and no legend. A college with every slot at study, no study left the court could take, or a session that runs no planner carries no line. The ranking skips the studies already in a slot, exactly as the planner's own walk does, so the advice never names a study the court is already reading. **A door the purse cannot pay is not named.** The policy never opens a door study a court cannot fund: under half its cash floor plus the cheapest preset it studies the next-ranked advance and keeps the yard's chest whole ([ai-architecture](ai-architecture) § Research planner, #484). The counsel takes that walk's own answer, so a broke crown reads `The court would open Improved Sea Routes.` — no door clause — rather than a hull it would not study. **A reading, not an order:** nothing is assigned, no preset moves and no ducat is spent; the crown still presses her own study.

**Goal slot:** Optional goal tech for UI sorting only; no spending. **The goal slot is UI-only and is NOT part of the research order payload**; it is purely client/UI state for sorting the research queue display. **current product:** the goal is kept with the campaign, so a load reopens the queue on the same path ([research-state](research-state) § Ledger goal, [DR-20261111-21](dr-20261111-21)). **The tree chart ([DR-20261115-15](dr-20261115-15)):** the college's TREE tab is replaced by a full-screen **TECH TREE** sheet raised from the college's own door. Every catalog advance is a node, laid out left to right by prerequisite depth (a tech's column is its longest prerequisite chain), with prerequisite edges drawn as right-angle roads and each column ordered so a chain stays near its parents. Selecting an advance lights its whole ancestor cone — nodes and edges — and the reading under the chart prints its era, branch, RP cost, where it stands for this crown, and the catalog's effect text; the same press sets or clears the goal, and a hover previews without aiming. The chart pans in both directions (drag, wheel, or two fingers), so all 115 nodes are reachable on a phone. It reads the catalog and `techUnlocked` and writes only the goal. **The ledger's rows name the payoff ([DR-20261118-04](dr-20261118-04)):** the college's AVAILABLE rows print, under each advance's era and RP, what the study opens in the catalog's own phrases — the cap it lifts, the orders it unlocks, or the advances a road-only advance leads to — while the chart's reading keeps the whole effect text, payoff and road alike. **The chart names the study the court would open (current product, [DR-20261121-20](dr-20261121-20)):** under the goal's road line and above the chart, THE TECH TREE prints in gold the advance the published research policy would open in the crown's first free slot — the college's own sentence ([DR-20261121-01](dr-20261121-01)): `The court would open Printing Press.`, or `… — the yard's next hull needs it`, `… — the envoy chain's next stage`, `… — the deed waits on it` when the door is why. The node it names wears `▸` before its own name and the legend names the mark (`▸ court`), so the advance is found on the chart rather than scanned for; the goal keeps `◆`, and a court that would open the goal itself wears both (`◆ ▸ Printing Press`). The reading is `MapPlayResearchPick` — the call the college's idle slot prints — so the two sheets can never name two studies. A college with every slot at study, one with no study left the court could take, a court that runs no planner, an observer session, a decided campaign and a session with no ledger print no line and mark no node. It is a reading: nothing is assigned, no preset moves, no ducat is spent, the goal is untouched and no save key changes. **Cancel:** Clearing a slot **loses all progress** (per Imp2). Research phase runs after Production and Consumption; see research-resolution _(CT program spec; out of wiki scope)_.

---

## Acceptance Criteria

- Given a global tech catalog constructed from this doc and its category sub-docs, where each tech has an id, category, era, prerequisites list, and effect set  
  When the System validates the catalog at startup  
  Then the System ensures that the catalog contains exactly 115 technologies (the Imperialism II 08-technology Technology Chart plus the five-level ladder's `bastion_forts` and `star_forts`), that every tech id is unique, that every prerequisite id refers to a tech present in the catalog, that the directed graph formed by prerequisite edges is acyclic (a DAG), and that every tech is reachable from the set of techs with no prerequisites; the System rejects the catalog if any of these conditions fail.

- Given the global tech catalog constructed from this doc and its category sub-docs, where each tech is classified by its **effect-or-prerequisite role** as having at least one of: a non-empty regiment unlock set, a non-empty ship unlock set, an entry in the resource extraction-cap map (per [tech-and-extraction-cap](tech-and-extraction-cap)), a non-empty discovery-resource gate, a documented runtime effect hook recorded in the audit's documented-runtime-effect set, or at least one dependent tech (it appears as a prerequisite of another catalog tech)  
  When the System audits the catalog  
  Then the System ensures that **every** catalog tech satisfies at least one of those criteria, and the System rejects the catalog (the audit fails) if any tech has no structural effect, no documented runtime effect, and no dependent — this guards against silently adding a tech with no gameplay effect and no prerequisite role.

- Given a discovery tech with prerequisite "(Explorer finds X)" per [tech-tree-new-world](tech-tree-new-world)  
  When the System computes researchable techs for a player  
  Then the System includes that tech only if the player has at least one tile that (a) has visibility fully visible or fogged for that player, (b) contains a resource that satisfies X (per the discovery-resource mapping in that doc), and (c) if that resource is prospect-required, the tile has been prospected by that player.

- Given a player has a `techUnlocked` set on the Player object as described in [research-state](research-state) and a current research slot assigned to a tech id whose prerequisites are all present in `techUnlocked`  
  When the System completes research on that tech in the Research phase  
  Then the System adds that tech id to `techUnlocked`, clears the research slot (losing any remaining progress if the slot is cancelled), and updates `researchableTechIds` to include any tech whose prerequisites are now all in `techUnlocked`.

- Given a research slot is configured with one of the funding presets defined in the table above and a tech that has not yet been unlocked  
  When the System advances the game by one turn and executes the Research phase  
  Then the System deducts the configured gold-per-turn from the player treasury for that slot unless the preset is `None`, adds the configured RP-per-turn to that tech’s research progress, and, when the accumulated RP reaches or exceeds that tech’s cost, marks the tech as completed and unlocked at the end of that phase.

- Given the global tech catalog after the cost rebalance, where each tech has a cost tier (era) in `1..4`  
  When the System evaluates a tech's `cost`  
  Then the cost equals `1800 + (tier - 1) * 600`, so tier-1 techs cost `1800` RP, tier-2 cost `2400` RP, tier-3 cost `3000` RP, and tier-4 cost `3600` RP, and the set of distinct catalog costs is exactly `{1800, 2400, 3000, 3600}`.

- Given a tier-1 tech (cost `1800` RP) assigned to one slot at **Medium** funding (300 RP/turn) with all prerequisites unlocked and treasury sufficient to fund every turn  
  When exactly 5 Research phases resolve  
  Then the tech is not yet in `techUnlocked` (progress `1500` RP `< 1800`); and when the 6th Research phase resolves, the tech is in `techUnlocked`.

- Given a tier-4 tech (cost `3600` RP) assigned to one slot at **Medium** funding (300 RP/turn) with all prerequisites unlocked and treasury sufficient to fund every turn  
  When exactly 11 Research phases resolve  
  Then the tech is not yet in `techUnlocked` (progress `3300` RP `< 3600`); and when the 12th Research phase resolves, the tech is in `techUnlocked`.

- Given a tier-2 tech (cost `2400` RP) assigned at **Low** funding (100 RP/turn) with prerequisites unlocked  
  When one Research phase resolves  
  Then the tech's research progress increases by exactly `100` RP and the tech remains not unlocked (`100 < 2400`).

- Given **Industrial Funding of Research** is unlocked and a tier-2 **military** tech (cost `2400` RP) is assigned at **Medium** funding (300 RP/turn) with prerequisites unlocked  
  When one Research phase resolves  
  Then the tech's research progress increases by exactly `floor(300 × 1.2) = 360` RP.
