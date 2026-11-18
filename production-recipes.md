# Production Recipes

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Recipe Structure

Each **production recipe** has:

- **Output:** One commodity, quantity per run (e.g. 1).
- **Inputs:** Map of commodity id → quantity consumed per output unit.
- **Labour:** Labour points required per output unit (e.g. 2 timber → 1 lumber = 2 labour). Production consumes labour from the player's WorkerPool.
- **Turns per unit:** Optional; default 1 turn per output unit. A run pays its
  inputs and labour when it starts and lands its output after that many
  Production phases, the phase it started in counting as the first. The
  unfinished batch is carried between turns and in the save
  ([DR-20261112-11](dr-20261112-11)). A multi-turn batch then lands **one unit a
  Production phase** until it is spent, so a batch of three started in turn 1
  delivers its last unit in turn 4 ([DR-20261113-02](dr-20261113-02)).

Industry consumes inputs and labour from stockpile and WorkerPool; produces output into stockpile. When available inputs or labour do not allow all theoretically possible runs for a recipe, the System executes the recipe as many whole times as possible (maximum complete runs) and scales inputs and outputs accordingly; production-phase ordering and stockpile updates follow [stockpiles-and-production](stockpiles-and-production) and economy-models _(CT program spec; out of wiki scope)_.

---

## Recipe Catalog

The following recipes are defined for current product:

| Recipe | Output | Inputs | Labour | Turns | Hand | Works |
|--------|--------|--------|--------|-------|------|-------|
| Lumber | lumber (1) | timber ×2 | 2 | 1 | any | any |
| Fabric (wool) | fabric (1) | wool ×2 | 2 | 1 | any | any |
| Fabric (cotton) | fabric (1) | cotton ×2 | 2 | 1 | any | any |
| Cast Iron | castIron (1) | iron ×2 | 2 | 1 | any | any |
| Refined Sugar | refinedSugar (1) | sugarCane ×2 | 2 | 1 | any | any |
| Cigars | cigars (1) | tobacco ×2 | 2 | 2 | apprentice | any |
| Fur Hats | furHats (1) | furs ×2 | 2 | 2 | journeyman | any |
| Steel | steel (1) | iron ×1, coal ×1 | 2 | 2 | any | any |
| Paper | paper (1) | timber ×2 | 2 | 1 | any | any |
| Bronze | bronze (1) | copper ×1, tin ×1 | 3 | 2 | any | any |
| Garments | garments (1) | fabric ×2 | 2 | 2 | any | town 2 |
| Rum | rum (1) | refinedSugar ×2 | 2 | 2 | any | town 4 |

The two alloy rows take two turns because each combines two inputs, and the two
luxury rows because a cigar ages and a fur hat cures — slow craft, not a quick
run ([DR-20261114-10](dr-20261114-10)). The workshop holds the batch while it
serves; every other row lands its output in the phase it runs. A batch on the
anvil gives up **one unit a Production phase**, so three steel ordered in one
turn deliver in the three turns after it
([DR-20261113-02](dr-20261113-02)).

---

## Technology-gated recipes

Most recipes are always available. A recipe MAY declare a **required technology id**; such a recipe is **available per player** only when that player has the technology in its `techUnlocked` set. Gating is per player and deterministic.

- **Fabric (cotton)** (`fabric_from_cotton`) requires `cotton_weaving` ([tech-tree-new-world](tech-tree-new-world)). Until the player researches `cotton_weaving`, that player cannot produce fabric from cotton.
- **Fabric (wool)** (`fabric_from_wool`) is **always available** (no technology gate).
- A recipe with no required technology id is always available to every player.

The gate is enforced wherever recipe availability is evaluated for a player: production assignment/feasibility, order projections and suggestions, and the AI economy planner's recipe candidate selection. A player that has not unlocked the required technology never has a tech-gated recipe assigned, suggested, or scored. The recipe definition stays in the program-level catalog; availability is computed from the player's `techUnlocked` set, not by removing the recipe from the catalog.

---

## Worker-tier gates

A recipe MAY also declare the **lowest worker tier whose presence opens it**
(`min_tier`). The gate is a **presence test, not a headcount**: one worker at
that tier **or above** opens the row for the whole workshop, and a court that
holds no worker of the tier cannot run the row at all
([DR-20261114-07](dr-20261114-07)).

- **Cigars** (`cigars`) need an **apprentice** — any trained hand.
- **Fur Hats** (`furHats`) need a **journeyman** — a master satisfies it.
- **Refined Sugar** stays open to any hand: it is the apprentice's own luxury,
  and gating it on the tier that eats it would have the pool eat its own tail.
- **Every other row** declares no gate and runs on inputs and labour alone
  ([DR-20261112-11](dr-20261112-11)).

The gate is enforced wherever a row is offered or run — the Production phase,
the ledger's per-row ceiling and the AI's candidates — so no caller can start a
row the court has no hand for. A **batch already on the anvil still lands**: its
inputs and labour were paid when it started, and losing the last trained hand
only stops new runs ([DR-20261112-11](dr-20261112-11)). The PRODUCTION ledger
names the hand a gated row waits for **on the row itself**, not only in a hover
hint (touch parity, `REQ-P5-07`).

---

## Town-works gates

A recipe MAY also declare the **lowest town level whose works open it**
(`min_town`). The town is this game's manufactory: a developed town already
turns its own raw into manufactures ([extraction-and-improvements](extraction-and-improvements)
§ Town manufacturing bonus), so a row that finishes a good the town's own works
must beat out waits on that works rather than on a separate building
([DR-20261116-04](dr-20261116-04)).

- **Garments** (`garments`) need a **town at level 2** — the level at which a
  town first pays manufactures at all.
- **Rum** (`rum`) needs a **town at level 4** — the finest works a town reaches.
- **Every other row** declares no gate and runs on inputs and labour alone.

The gate is a **presence test, not a headcount**: one town at that level in any
province the crown owns, on any chart, opens the row for the whole workshop, and
a court that holds no such town cannot run the row at all. It is read exactly
where the hand gate is read — the Production phase, the ledger's per-row ceiling
and the AI's candidates — so no caller can start a row the court's works do not
support. A **batch already on the anvil still lands**: its inputs and labour were
paid when it started ([DR-20261112-11](dr-20261112-11)). The PRODUCTION ledger
names the works a gated row waits for **on the row itself** (`needs a level-2
town`), so a phone player reads it without a hover hint (`REQ-P5-07`).

Both rows are **second-stage** work — they spend a manufactured good, not a raw
one — so they are never part of a town's Extraction bonus, and each is the
catalogue's second two-turn craft after the alloy and luxury four.

---

## Workshop queue

A row that takes more than one turn holds at most **three pieces** on the anvil
at once (`ProductionWorkshop.QUEUE_CAP`). A fourth run of the same row waits for
a landing: a multi-turn run pays all its inputs and labour when it starts
([DR-20261112-11](dr-20261112-11)), so without the cap a court could lock ten
turns of iron and coal into a trickle no faster than drip-feeding it
([DR-20261114-12](dr-20261114-12)).

- **The cap is the row's.** Three cigars ageing do not stop a steel run, because
  the bench is the row's own craft.
- **A one-turn row is never capped:** it never waits, so it never holds a place.
- **The room is read after the phase's landings.** A unit that leaves the bench
  this phase frees its place for the run the court set now, so a row left set
  still starts a batch every phase and lands as many as it has batches.
- **A paid batch keeps its place.** A save that already holds more than three
  units keeps serving; only new runs wait.
- **The cap is enforced wherever a row is offered or run** — `plan` starts no
  more than the room left, and `allowance` reports the same room to the ledger's
  "+", so no caller is offered a run the phase would refuse.
- **The row says so on itself:** a full bench's tag reads `3/3→2t` (three of
  three, next landing) and the "+" says why no run starts, on desktop and touch
  alike.
- **The rival's plan reads the same room:** `AiEconomyPlanner` spends each run
  against the room left, and the bench's filler court draws only from rows that
  can start, so no court plans a run the phase refuses
  ([DR-20261115-02](dr-20261115-02)).

---

## Examples

- Iron ×2 → Cast Iron (labour per unit from constants).
- Wool or Cotton ×2 → Fabric.
- Sugar Cane ×2 → Refined Sugar.

Worker tiers supply labour: Peasant 1, Apprentice 4, Journeyman 6, Master 8 per turn. One labour per resource input consumed. **Bronze** is a pre-existing catalogue exception (2 inputs, labour 3); out of scope for input-quantity normalization issues unless a separate GDD change updates that row.

---

## Where Stored

**Production recipes** are program-level constants defined in config (list or map of recipe definitions). Program-level config only; no JSON rulesets in current product.

---

## Scope (current product vs deferred)

- **current product:** one or more turns per output unit; a row that omits
  turns-per-unit defaults to 1. The unfinished batch rides the save
  ([DR-20261112-11](dr-20261112-11)) and lands one unit a Production phase
  ([DR-20261113-02](dr-20261113-02)). Cigars and fur hats are gated on a trained
  hand ([DR-20261114-07](dr-20261114-07)) and take two turns
  ([DR-20261114-10](dr-20261114-10)); a slow row holds at most three pieces on
  the anvil ([DR-20261114-12](dr-20261114-12)). Garments and rum are gated on
  the town's works and take two turns each ([DR-20261116-04](dr-20261116-04)).
  Each Production phase records the recipes it ran and the units each turned out
  (`productionByRecipe`); the record rides the save, and the PRODUCTION ledger
  names a row's last output ("made 3") and totals the workshop's phase on the
  MANUFACTURED heading.
- **current product, the rival's appetite:** a rival plans garments and rum
  itself once the inputs stand in store and its best town stands at the row's
  works level (the same plan the crown's ledger prices); what no court could
  reach was the **raw**, and its colonist now lands on the charted coast its
  workshop can turn ([DR-20261119-05](dr-20261119-05)). No appetite is deferred.

---

## Acceptance Criteria

Testable conditions for "done": recipe structure (output commodity + quantity, inputs map, labour per output, optional turns per unit default 1); recipes stored as program-level constants (no JSON rulesets in current product); Production phase consumes inputs and labour and adds output to stockpile; insufficient inputs or labour for even a single run → recipe does not run; if inputs or labour limit the number of runs, the System executes an integer number of complete runs (no fractional runs) bounded by available inputs and labour; recipe-run results recorded (e.g. productionByRecipe) for inspection and order projections. Implementation: [stockpiles-and-production](stockpiles-and-production), economy-models _(CT program spec; out of wiki scope)_, order-projections _(CT program spec; out of wiki scope)_.

- Given the program-level config defines a list or map of production recipes where each recipe has a non-empty output commodity id, a non-negative integer output quantity, a map of input commodity ids to non-negative integer quantities, a non-negative integer labour requirement, and optionally a positive integer turns per unit (default 1 when omitted)  
  When the System loads the economy configuration at game start  
  Then the System builds an in-memory recipe catalog that contains exactly those recipes, rejects any configuration that refers to an unknown commodity id in inputs or outputs with an error code such as `unknown_commodity_id_in_recipe`, and makes the loaded recipes available to the Production phase.

- Given a player has a central stockpile and WorkerPool state as described in [stockpiles-and-production](stockpiles-and-production) and [workers-and-population](workers-and-population), and there exists a recipe whose input commodity quantities and labour requirement are fully satisfied by the current stockpile and WorkerPool  
  When the System executes the Production phase for that player  
  Then the System may run that recipe one or more times, consuming the required inputs and labour per run, adding the specified output quantity per run to the stockpile, and never allowing any input commodity or labour count to drop below zero.

- Given a player has insufficient input commodities or insufficient available labour to satisfy the full input and labour requirements of a recipe for even a single run  
  When the System evaluates which recipes to execute during the Production phase  
  Then the System does not execute that recipe (i.e. it produces zero units of the recipe’s output for that phase) and does not partially consume inputs in a way that leaves the recipe half-complete.

- Given a player has a central stockpile and WorkerPool state as described in [stockpiles-and-production](stockpiles-and-production) and [workers-and-population](workers-and-population), and there exists a recipe where the current stockpile and WorkerPool allow at least one complete run but not an unbounded number of runs (because one or more required input commodities or available labour would reach zero)  
  When the System executes the Production phase for that player  
  Then the System computes the maximum integer number of complete runs that do not cause any required input commodity or labour count to drop below zero, runs the recipe exactly that many times, consumes the corresponding inputs and labour, and adds the corresponding total output quantity to the stockpile.

- Given the System has executed the Production phase for a player and at least one recipe ran  
  When the phase completes  
  Then the System records which recipes ran and the quantity produced per recipe (e.g. productionByRecipe: recipe id → quantity produced) so that order projections and inspection can use it; see order-projections _(CT program spec; out of wiki scope)_ (§ productionByRecipe) and economy-models _(CT program spec; out of wiki scope)_.

- Given a recipe declares no required technology id  
  When the System evaluates whether that recipe is available to any player  
  Then the System reports the recipe as available regardless of the player's `techUnlocked` set.

- Given the `fabric_from_cotton` recipe declares required technology id `cotton_weaving`, and a player whose `techUnlocked` set does not contain `cotton_weaving` mapped to `true`  
  When the System evaluates recipe availability for that player (production assignment, feasibility, order suggestion, or AI economy planning)  
  Then the System reports `fabric_from_cotton` as not available to that player while `fabric_from_wool` remains available.

- Given the `fabric_from_cotton` recipe declares required technology id `cotton_weaving`, and a player whose `techUnlocked` set maps `cotton_weaving` to `true`  
  When the System evaluates recipe availability for that player  
  Then the System reports `fabric_from_cotton` as available to that player.

- Given an AI-controlled player whose `techUnlocked` set does not contain `cotton_weaving` mapped to `true`  
  When the AI economy planner scores and allocates production recipes for that player  
  Then the AI economy planner does not score, assign labour to, or suggest `fabric_from_cotton`.

- Given a recipe declares `turns` greater than 1 and a player's stockpile and idle labour allow at least one complete run  
  When the System executes the Production phase for that player  
  Then the System consumes the run's inputs and labour in that phase, adds no output to the stockpile in that phase, and records the batch with the turns it still has to serve.

- Given a batch of a multi-turn recipe is serving its turns  
  When the System executes the next Production phase for that player  
  Then the System decrements the batch's remaining turns without consuming further inputs or labour, and adds **one unit** of the batch's output to the stockpile in the phase its remaining turns reach zero, keeping the rest of the batch for the phases that follow ([DR-20261113-02](dr-20261113-02)).

- Given a batch of a multi-turn recipe is serving its turns and the player clears that recipe's assignment  
  When the System executes the next Production phase  
  Then the System starts no new run of that recipe and still lands the batch already paid for.

- Given a player's economy is saved while a multi-turn batch is serving its turns  
  When the System loads that save  
  Then the batch's units and remaining turns are restored, and a batch naming an unknown recipe or holding no units is dropped.

- Given a player's economy holds a multi-turn batch that lands this turn  
  When the UI requests the per-commodity stockpile delta preview  
  Then the preview includes the batch's output, computed by the same routine as live turn resolution.

- Given a player's economy holds a multi-turn batch of N whole units on the anvil, its inputs and labour already paid  
  When the System executes the Production phase  
  Then exactly one output unit lands in the stockpile and the batch keeps N−1 units for the phases that follow, and this repeats once a phase until the batch is spent  
  And a one-turn row that never waited still lands every unit in the phase it runs.

- Given a player orders N units of a multi-turn recipe in one phase and another player orders the same N runs one phase apart  
  When the runs' turns are served  
  Then both economies hold the same output and have spent the same inputs by the phase the batch's last unit lands.

- Given a multi-turn row's workshop holds three units that are still serving their turns  
  When the System executes the Production phase with that row set  
  Then the System starts no new run of that row and consumes none of its inputs or labour, and the ledger's ceiling for the row reports zero.

- Given a multi-turn row's workshop holds three units and one of them lands this phase  
  When the System executes the Production phase  
  Then the row may start one new run in the same phase, and the ledger's ceiling reports that room before the phase runs.

- Given a save holds more than three units of a multi-turn row  
  When the System loads it and executes the Production phase  
  Then the batches keep serving and landing, and no new run of that row starts until the workshop holds fewer than three.

- Given a one-turn row  
  When the System evaluates its ceiling  
  Then the workshop queue cap does not limit it, because a one-turn run never waits on the anvil.

- Given a recipe declares `min_town` 2 and a court holds no town at level 2 or above  
  When the System executes the Production phase with that row set  
  Then the System starts no run of that row, consumes none of its inputs or labour, reports a zero ceiling for it in the PRODUCTION ledger, and the row itself reads `needs a level-2 town` ([DR-20261116-04](dr-20261116-04)).

- Given a recipe declares `min_town` 4 and the court holds exactly one level-4 town in a province it owns  
  When the System executes the Production phase with that row set  
  Then the row runs, because the gate is a presence test on the crown's best town, not a count of towns.

- Given a court holds a town at the required level in another chart  
  When the System evaluates a gated row  
  Then the row is open: the reading is the crown's best town in any province on any chart, and a rival's town never opens it.

- Given a gated row is set and the court's best town falls below the gate before the next phase  
  When the System executes the Production phase  
  Then no new run of that row starts, and a batch already on the anvil still lands its paid units ([DR-20261112-11](dr-20261112-11)).

- Given the two second-stage rows  
  When the System evaluates a town's Extraction bonus  
  Then neither row is part of it, because every input of a bonus row must be a raw commodity (wiki: § Town manufacturing bonus).
