# Stockpiles & Production

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

## Overview
Centralized commodity storage and multi-phase production flow per player. Province identity and lookup (e.g. owned provinces, extraction locations) follow [world-model-identity](world-model-identity).

## Rules

### Stockpiles
Each player holds one **stockpile** — a map of commodity → quantity. There is no per-province storage. All extraction, production, trade, and consumption flows through the player's central stockpile.

Per Imperialism II: "commodities produced in these terrain tiles move to your warehouse" — that line is **narrative consolidation** only: the game still uses a single central aggregate, not simulated warehouse buildings or depots.

### Strategic abstraction (not warehouse logistics)

The stockpile is an **in-game abstraction** of a nation’s **strategic resource pool** — what the economy can draw on for production, trade, consumption, and military upkeep. **Warehouse logistics** (storage buildings, per-site capacity, inland distribution of bulk goods, spoilage in silos, etc.) are **not modeled** and are intentionally out of scope. Unbounded quantities reflect this abstraction, not a claim about infinite physical sheds.

### Production Flow
1. **Extraction:** Terrain tiles in owned provinces produce resources per improvement level, and a Great Power's ration estates — grain and meat — yield double per level ([extraction-and-improvements](extraction-and-improvements) § Ration estates; [DR-20261116-10](dr-20261116-10)). Resources are transported (auto-transport) to the player's stockpile.
2. **Riches-to-treasury:** Riches (e.g. gold) in the stockpile convert to treasury at base price and are removed from the stockpile. Phase order: Extraction → Riches-to-treasury → **Consumption → Production** (see economy-models _(CT program spec; out of wiki scope)_ and turn-resolution-phases _(CT program spec; out of wiki scope)_).
3. **Consumption:** Workers, military, and navy consume food (and worker luxuries per tier); a hospital's staff eats **2 food per level** last, whole, seat first ([combat](combat) § Regiment condition — the ward's ration is the mouth the larder must cover before another ward is raised, [DR-20261116-10](dr-20261116-10)). Strike rules: [workers-and-population](workers-and-population).
4. **Production:** Industry consumes commodities (inputs) from the **post-Consumption** stockpile and uses **idle labour** (`WorkerIdleCounts`) to produce materials. Outputs are added to stockpile. Labour is **not** removed from the WorkerPool by production itself; each turn’s production is capped by **assigned labour** and by idle labour for that turn (per workers-and-population.md and economy-models _(CT program spec; out of wiki scope)_). A multi-turn run pays its inputs and labour when it starts and lands its output after its turns are served; the unfinished batch is carried between turns and in the save ([production-recipes](production-recipes) § Turns per unit; [DR-20261112-11](dr-20261112-11)).

For UI preview of upcoming stockpile changes in the production panel, the same four-phase order above is used by a dry-run projection API; preview must not use allocation-only recipe arithmetic.

**Current product — the one press (DR-20261116-08).** A crown sets its runs on
the PRODUCTION tab's per-row steppers, each capped by the allowance the rules
report from the post-Consumption store and idle labour. The tab carries one
press under its MANUFACTURED heading: **Queue all ready (n)** sets **one run on
every ready row**, in the page's own order, each capped by the allowance the
rows before it leave — a row at its ceiling, or one whose hand or town's works
is missing, is skipped rather than offered. It arms on the first tap and files
on the second, is filed as one order, and prints one receipt. One run per row,
never a fill to the ceiling: the press cannot spend the labour or the inputs the
crown meant to keep. **The line under it prices the walk before the crown signs
([DR-20261118-24](dr-20261118-24)):** `3 runs · 6 labour · 2 Wool · 2 Timber ·
1 Iron · 1 Coal — the phase keeps 14 of its 20 idle labour` — the idle labour the
runs take, the store they spend in the catalogue's own labels and order, and what
the phase leaves — and, when the walk leaves ready rows out, their count
(`1 row waits on a ceiling, a hand, a town's works or the labour and store
left`). A page with nothing to file prints neither press nor line.

**The court's own plan ([DR-20261121-07](dr-20261121-07)).** The tab prints, in
gold under the press's priced line, the runs the court's own economy pass would
book this phase — `The court would run Lumber ×2 and Cast Iron ×1 this phase.` —
and tints the title of every row it names. The reading is the published plan's
own (`production_orders`), asked with the crown's ledger, its best town and the
material rows its muster and its yard claim, so it is the plan the same court
would book on the same turn and never a second opinion. When the plan books
nothing the line names which gate left the rows out: `its stores already meet the
reserve it keeps`, `too few hands stand idle in the fields`, or `its stores and
benches hold every row back`. Outputs come in the catalogue's own order, and
beyond four the clause counts the rest. Nothing is set, no input or hand is
spent, and the crown still presses her own steppers.

### Capacity
By design, the central stockpile is **permanently unbounded**: no per-commodity cap, no aggregate cap, and no ruleset-defined storage limits. Only per-turn **cargo** limits apply to **overseas delivery** (throughput), not to how much can be held once delivered (auto-transport _(CT program spec; out of wiki scope)_). This matches the strategic-abstraction model above: there is no warehouse simulation to cap the aggregate.

### Relations
- **Player** → **Stockpile** (commodity quantities).
- Extraction in provinces → owning player's stockpile (via transport network). Province and tile identity (owned provinces, extraction locations) follow [world-model-identity](world-model-identity) for province id format and region-scoped lookup.
- Production: stockpile inputs (commodities) + WorkerPool labour capacity (via per-turn assignments and effective labour) → stockpile outputs; WorkerPool population is not decremented by running production.

---

## Acceptance Criteria

- Given a player owns one or more provinces and has at least one extractable resource tile connected to the capital as described in [extraction-and-improvements](extraction-and-improvements)  
  When the System runs the Extraction phase of turn resolution  
  Then the System sums the effective yields from all connected tiles for that player by commodity id and increases the player’s central stockpile quantities by exactly those sums without storing any additional per-province stockpile values.

- Given a player has a non-negative integer quantity of each commodity in the central stockpile and central stockpile storage is unbounded by design (no warehouse maximum)  
  When any phase (Extraction, Riches-to-treasury, Production, or Consumption) adjusts stockpile quantities during a turn  
  Then the System allows stockpile quantities to grow without applying any storage caps, storage-related discards, or automatic market sales triggered by a full warehouse, and ensures all adjustments preserve non-negative integer quantities for each commodity within engine integer limits.

- Given a player has enough input commodities and **idle labour** after Consumption to run one or more production recipes defined in [production-recipes](production-recipes)  
  When the System executes the Production phase for that player  
  Then the System consumes the required input quantities from the stockpile, uses assigned labour (capped by **WorkerIdleCounts** / idle labour for that turn) to limit the number of recipe runs **without decrementing the WorkerPool headcounts**, adds the recipe outputs to the same central stockpile, and records which recipes ran so that a subsequent inspection can verify that input and output quantities satisfy each recipe’s definitions.

- Given a player has workers and other consumers (such as army and navy) that require food and materials as described in [workers-and-population](workers-and-population)  
  When the System executes the Consumption phase  
  Then the System deducts required food and materials from the player’s central stockpile in the specified order, applies food and luxury strike rules **without removing workers** for missing food, and does not attempt to deduct from any non-existent per-province storage.

- Given a Great Power’s current `Game` state, map topology and tile maps as used for turn resolution, and that player’s production assignment derived from the production panel’s desired-output sliders  
  When the UI layer requests a per-commodity stockpile delta preview for that player before the player ends the turn  
  Then the System computes the delta as the difference in that player’s central stockpile after and before applying **only** the phases Extraction → Riches-to-treasury → Consumption → Production in order, using the same rules as live turn resolution (including combined land/overseas extraction delivery, riches removal from the stockpile, consumption, then production with post-consumption idle labour), and returns **no entry** for commodities whose net change is zero.

---

## Interactions
- [commodity-catalog](commodity-catalog) — commodity definitions
- [production-recipes](production-recipes) — recipe inputs/outputs
- [extraction-and-improvements](extraction-and-improvements) — extraction yields
- [workers-and-population](workers-and-population) — labour and consumption
- [world-model](world-model) — province ownership, transport
- [world-model-identity](world-model-identity) — province id format and lookup
- Program: economy-models _(CT program spec; out of wiki scope)_ — data structures
- Program: turn-resolution-phases _(CT program spec; out of wiki scope)_ — phase order
