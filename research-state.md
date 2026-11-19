# Research State

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Model (Multi-Slot)

The research system uses a **multi-slot model** where multiple technologies can be researched in parallel (one per slot):

- **researchSlots:** Number of available research slots (default 3; 4 with University tech). Each slot can hold at most one active tech.
- **researchProgressByTechId:** Map of tech id → progress (RP accumulated). Non-empty keys represent techs currently being researched across all slots. There is no single "currentResearchTechId"; instead, "currently researching" is derived from the keys of this map. Every in-progress tech is expected to occupy a slot in `researchSlotAssignments` (see below).
- **researchSlotAssignments:** Persisted map of slot index (`0..researchSlots-1`) → `{techId, funding}`. This is the durable record of which tech occupies each slot and at which `ResearchFundingLevel`, surviving turn resolution and save/load. It is **distinct** from the per-turn `Orders.researchOrdersByPlayerId` (the transient UI mutation surface): after each turn resolution the surviving slot assignments are persisted back to `Player.researchSlotAssignments`. Null/absent on legacy saves → treated as empty (no slot assignments).
- **techUnlocked:** Map of tech id → true for researched/unlocked techs. Exists on `Player`; already implemented.
- **researchableTechIds:** **Derived** list of tech ids that can be researched next (dependencies satisfied). Computed from `techUnlocked` + tech catalog prerequisites; not stored on Player.
- **Dependencies:** All technologies have dependencies per Imperialism II tech tree. A tech becomes researchable when all its dependencies are in `techUnlocked`.

## Research Slots

Per [tech-tree](tech-tree):
- Default: 3 slots
- With University tech: 4 slots
- Each slot holds at most one active tech (or is empty)
- Funding presets apply per slot (None/Low/Medium/High/Maximum)

## Slot Occupancy Persistence

An in-progress tech keeps occupying the slot it was assigned to until that tech is unlocked or the player cancels it. Slot occupancy is persisted as `Player` game state via `researchSlotAssignments` and survives turn resolution and save/load.

- **Model layer (`Player`):** `researchSlotAssignments` serializes as a JSON object keyed by the slot index (string form) → `{techId, funding}` entry, where `funding` is a `ResearchFundingLevel` name. Self-contained deserialization drops structurally invalid entries: a negative slot index, or an empty/missing `techId`. The `funding` of any entry that omits or carries an unknown level defaults to `none`.
- **Orphaned progress discard (load):** On deserialization, any `researchProgressByTechId` entry whose tech id is **not** bound to a surviving `researchSlotAssignments` entry is **discarded** (the progress is forfeited). This guarantees every retained in-progress tech occupies a slot. Legacy saves predating `researchSlotAssignments` therefore load with **no** in-progress research (all prior progress forfeited). Entries whose tech is bound to a slot are preserved verbatim. No save migration is performed.
- **Load/resolver layer (catalog-aware):** Entries whose `techId` is absent from the tech catalog, or whose slot index is `>= researchSlots`, are dropped during catalog-aware load/resolution reconciliation (defined in research-resolution _(CT program spec; out of wiki scope)_); the model layer does not depend on the catalog.
- **Progress pruning:** `researchProgressByTechId` entries are retained while the tech occupies a persisted slot; they are pruned only on tech completion (progress ≥ cost → unlock) or slot cancellation. Detailed resolution and pruning rules are in research-resolution _(CT program spec; out of wiki scope)_.
- **The planner's own row move** ([DR-20261119-12](dr-20261119-12), issue #1059): the rival planner may swap two occupied slots' rows — tech and funding preset together, progress untouched (`ResearchState.set_slot`) — so the standing study (the one preset that may dip into the court's war chest) can carry the study the court's farms are capped by. A swap that cancelled progress would forfeit the very study it lifts; the move is a row exchange, never a cancel.

## The ledger's rows (current product)

Every **AVAILABLE** row of the college ledger prints what the study opens under
its era and RP, in the catalog's fixed effect phrases
([tech-tree-gathering](tech-tree-gathering) § Acceptance criteria): the
extraction cap it lifts (`Improves: extraction cap Timber 2.`), the orders it
unlocks (`Unlocks: Lancers regiment.`), or — for an advance that only opens the
road — the advances it leads to (`Unlocks: research paths to Animal Husbandry,
Recruit Steppe Horsemen, Sheep Ranching.`). The line is `TechCatalog.payoff_text`
and is printed on the row, never only in a tooltip, so a touch crown reads it
before the press. A **KNOWN** row carries no line: it has already been paid for.
The chart's reading keeps the whole effect text, payoff and road alike
([DR-20261115-15](dr-20261115-15)).

Decision record: [DR-20261118-04](dr-20261118-04).

## Ledger goal (current product)

The college ledger's goal is the tech whose prerequisite path the AVAILABLE queue
lists first ([tech-tree](tech-tree) § Research Model — goal slot). It is
**client state**: it funds nothing, occupies no slot, never enters the research
order payload, and the Research phase's arithmetic ignores it.

- **Persisted with the campaign:** the goal rides the research snapshot beside
  `techUnlocked`, progress, slot assignments and revealed commodities, so a
  save/load reopens the queue on the same path.
- **Legacy default:** a save whose research snapshot carries no goal, or whose
  goal names a tech the catalog does not have, loads with **no goal** — the
  queue opens in catalog order, exactly as a first campaign does. No migration
  is performed.
- **One goal per crown:** the human court keeps its own; rival ledgers carry
  none (their snapshots write an empty goal).

Decision record: [DR-20261111-21](dr-20261111-21).

- **Given** a crown whose ledger goal is tech `T`, **when** the campaign is
  saved and the slot loaded, **then** the loaded ledger still orders its queue
  toward `T` and still funds nothing.
- **Given** a save whose research snapshot carries no goal (or a goal id the
  catalog does not have), **when** the campaign is loaded, **then** the ledger
  opens with no goal and the queue is in catalog order.

## Stubs (sim game)

Currently:
- `researchProgressByTechId` = empty map (no active research)
- `researchSlots` = 3 (default)
- Player tabs show `techUnlocked` only; display placeholder or empty for "currently researching" and "next paths".

## Leader funding efficiency ([DR-20261113-18](dr-20261113-18))

When the researching crown's leader is `victoria`, multiply **funding base RP** by **1.15** before spy boosts ([leader-bonuses](leader-bonuses) § Bonus Table). Other leaders use `1.0`. No extra slots or free techs.

- **Given** a `victoria` crown researching tech T at funding that yields `baseRP`, with no spy boost, **when** research resolution runs, **then** RP applied is `baseRP × 1.15`.

## Spy RP boost (Refs #3834)

During Research (after pre-Research spy-resolution), each rival GP with at least one Spy from the researching player in that GP's territory (idle or `counter_spy`) adds **+15%** RP (`spyResearchBoostPerGp`, default 0.15) to each research slot whose tech that rival has unlocked (`techUnlocked[id] == true`) and whose funding is ≥ Low. Boost stacks additively per distinct rival GP. Spies killed in the same turn's spy-resolution sub-step do not contribute. Leader funding efficiency (if any) applies to `baseRP` **before** this boost.

- **Given** a player with a Spy in rival GP A's province researching tech T which GP A has unlocked and funding ≥ Low, **when** research resolution runs, **then** RP applied for tech T is `baseRP × 1.15` (or `baseRP × 1.15 × 1.15` when that crown's leader is `victoria`).
- **Given** spies in rival GPs A and B both having tech T unlocked, **when** research resolution runs, **then** RP for tech T is `baseRP × 1.30` (or `baseRP × 1.15 × 1.30` for `victoria`).

## AI standing study ([DR-20261113-24](dr-20261113-24))

A rival court's surplus preset still reads the **money-first reserve**, but one
standing study is the bounded exception: a purse parked at the 500 cash floor never
reaches the 2,400 muster, so reading only the reserve froze every war-time court on the
opening tech set.

- The published preset steps down to what the purse carries above the reserve.
- When the reserve cannot pay the cheapest preset, the first slot that already holds a
  tech (or the first slot filled that turn) keeps one **standing study** at **Low**
  (50 gold for 100 RP); every other slot stays at `none`.
- The standing study may dip below the court's `economy.min_treasury` but never below
  **half** of it.

Presets, gold and RP rates, the research phase's own treasury floor and every player
rule are unchanged; only the AI's purse reading moves.

- **Given** a rival court at war holding 500 ducats with an empty research roster and a
  500-ducat cash floor, **when** its economy pass plans research, **then** its first slot
  is funded at `low` and the rest at `none`.
- **Given** the same court holding 300 ducats, **when** it plans research, **then** the
  standing study is paid; at 299 it is not, because the court keeps half the floor.

## Acceptance Criteria

- **State on Player:** `techUnlocked` (map tech id → true) and `researchProgressByTechId` (map tech id → progress RP) exist; `researchSlots` (int, default 3) is defined.
- **Multi-slot model:** Multiple techs can be researched in parallel (one per slot). "Currently researching" is derived from non-empty keys in `researchProgressByTechId`, not a single `currentResearchTechId`.
- **Dependencies:** A tech is researchable when all its dependencies are in `techUnlocked`; dependencies follow Imperialism II–style tech tree per [tech-tree](tech-tree).
- **researchableTechIds:** Explicitly **derived** (computed from `techUnlocked` + catalog prerequisites), not stored on Player.
- **Progress:** Research progress is tracked per tech in `researchProgressByTechId`; completion and slot clearing are defined in research-resolution _(CT program spec; out of wiki scope)_.
- **Sim game stubs:** When stubs are used, `researchProgressByTechId` is empty, `researchSlots` is 3, and UI may show placeholders for "currently researching" and "next paths".

### Slot occupancy persistence (model layer)

- **Given** a `Player` with `researchSlotAssignments = {0: {techId: T, funding: medium}}`, **when** the player is serialized to JSON and deserialized back, **then** the resulting `researchSlotAssignments[0]` equals `{techId: T, funding: medium}`.
- **Given** a legacy save whose `Player` JSON has no `researchSlotAssignments` key, **when** the player is deserialized, **then** `researchSlotAssignments` is empty (no slot assignments).
- **Given** a `Player` JSON whose `researchSlotAssignments` contains an entry with a negative slot index or an empty `techId`, **when** the player is deserialized, **then** that entry is dropped and the remaining valid entries are retained.
- **Given** a `Player` JSON whose `researchSlotAssignments` entry omits `funding`, **when** the player is deserialized, **then** that entry's `funding` defaults to `none`.
- **Given** a legacy `Player` JSON with a non-empty `researchProgressByTechId` and no `researchSlotAssignments` key, **when** the player is deserialized, **then** `researchProgressByTechId` is empty (all orphaned progress discarded) and `researchSlotAssignments` is empty.
- **Given** a `Player` JSON whose `researchProgressByTechId` contains tech `T` (progress > 0) and whose `researchSlotAssignments` binds tech `T` to some slot, **when** the player is deserialized, **then** `researchProgressByTechId[T]` is retained with its serialized value.
- **Given** a `Player` JSON whose `researchProgressByTechId` contains both a tech `T` bound to a slot in `researchSlotAssignments` and a tech `U` bound to no slot, **when** the player is deserialized, **then** `researchProgressByTechId` retains `T` and drops `U`.
