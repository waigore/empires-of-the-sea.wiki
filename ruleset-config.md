# Ruleset & Config

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

## Overview
Data-driven game parameters organized in categories and layers, fixed at game creation.

## Rules

### Categories
Parameters are grouped into: **units** (movement, strength, caps, costs), **map** (terrain costs, adjacency, starting provinces), **economy** (price modifiers, capacity, credit limits, turn timers), **combat** (FPN, FPM, RNG, DEF, MVR; terrain/fort/difficulty modifiers; initiative weights; medal multipliers; leader bonus table — current product: not in ruleset, see [leader-bonuses](leader-bonuses) § Where defined (current product)), **victory** (thresholds, score weights, custom win conditions), **AI** (difficulty resource modifiers, personality weights), **scenario** (starting units, treasury, relations, powers enabled), **game/setup** (Great Power count, continent count, Minor Nation count, Tribe count, minimum provinces per Minor Nation, Old World/New World province counts).

**Map:** Adjacency from topology graph ([world-model](world-model), [map-topology](map-topology)). Terrain, resources, and improvements may come from tile map or config overlays.

### Layers
- **Base:** Default balance; single source for all parameters.
- **Difficulty:** Introductory | Normal | Hard | Impossible. Overrides AI resource modifiers and combat difficulty bonuses (current product: see § Difficulty; advisor/tutorial toggles belong to a program with an advisor system and are not modelled here).
- **Scenario:** Optional (e.g. tutorial, Search for El Dorado). Overrides starting setup, victory condition, map/objectives, unit caps, scenario-specific modifiers.

**Order:** Base → Difficulty → Scenario. Later layers override earlier for specified keys only.

### Difficulty (current product)

The current product resolves **Base → Difficulty** only (no scenario layer, no JSON merge). The level is chosen in new-game setup, fixed at creation like the rest of the ruleset, and stored with the campaign; a campaign saved without a level reads as `normal`.

| Level | Rival opening stores | Rival strength vs the human crown (field and sea) |
|-------|----------------------|----------------------------------------|
| `introductory` | 60 % | 85 % |
| `normal` | 100 % (published row) | 100 % (published maths) |
| `hard` | 140 % | 115 % |
| `impossible` | 180 % | 130 % |

- **Normal is the published game.** It overrides nothing, so § Starting stockpiles stays symmetric and every combat table reads as published. It is the default and the fallback for an unknown or missing id.
- **Opening stores.** A rival Great Power's ledger is founded from the published starting row and scaled once — treasury and every stockpile commodity, rounded to the nearest unit, floored at zero. Peasants, techs and production assignments are not scaled. The human crown's ledger is never scaled, so it holds the published row at every level.
- **Land strength.** A rival side's strength is multiplied by the level's percentage when it meets the human crown, folded into the side multiplier after medals, feeding and leader and before terrain and fort terms. Auto-resolve, Quick Battle and the battle report read the same value.
- **Sea strength.** A rival side's aggregated naval strength is multiplied by the level's same percentage when it meets the human crown, applied after the squadron's rations and before the zone share is struck. The fleet dossier's zone odds and the naval despatch's strength note read the same value ([DR-20261111-25](dr-20261111-25)).
- **Victory bar.** The human crown's military-victory bar is the published 31 Old World provinces scaled by the level's same percentage, rounded onto whole provinces: **26** at `introductory`, **31** at `normal`, **36** at `hard`, **40** at `impossible`. Every rival keeps the published 31 at every level, so a rival-versus-rival race and the full-AI observer play the published age. The bar is printed in the setup screen's difficulty row and in the crown's charge ([DR-20261111-28](dr-20261111-28), [victory](victory) § Military victory).
- **AI courts play each other on the published maths.** Every rival shares one multiplier and the human is excluded, so a rival-versus-rival ratio is unchanged; a campaign with no human court (the full-AI observer) therefore also stays on the published rows.
- **Outside this layer.** Per-turn AI income and advisor/tutorial toggles are not difficulty modifiers in this product.
- **Named where the layer is read.** After setup the level is stated wherever the player meets it again ([DR-20261111-23](dr-20261111-23)): the slot row that offers a one-way load prints **`Rivals at strength`** (`normal`) or **`<Level> rivals`**, read from the save's own `difficulty` under the legacy default, and the crown's charge at the opening of the campaign prints **`Difficulty <Level>: <effect>`** in the setup screen's own words.

**Conflicts resolved:** § Starting stockpile symmetry applies when no difficulty layer overrides it (i.e. at `normal`); at the other levels the rival courts deliberately diverge from the human crown. The layer changes *starting resources* and *combat strength only* — in the field and at sea; it never changes an AI's decision algorithm ([ai-architecture](ai-architecture), [ai-personalities](ai-personalities)). Decision records: [DR-20261110-12](dr-20261110-12), [DR-20261111-25](dr-20261111-25).

### Overridable Parameter Contract
This spec defines the exact keys each layer may override, per category. Do not add overridable keys without updating this contract.

### Immutability
Ruleset is fixed at game creation and cannot be changed during play except via a debug facility (see ruleset-config _(CT program spec; out of wiki scope)_).

### Naming
The ruleset includes a **naming** section for historically inspired names:

- **Great Powers:** Keyed by semantic id (e.g. england, france, spain). Each entry: id, country name, adjective, capital city name, leader variants (id, name, leader key, optional province name pool). Default variant is first; setup config chooses which variant.
- **Minor Nations:** Default 6 entries with display names and province name pools (5 names each). Capital province receives first name in pool.
- **Tribes:** Default 10 entries with display names and province name pools (5 names each). Capital receives first name; others randomized (seed-based).
- **Fallback:** Empty pool or missing entry → deterministic procedural name (see [naming](naming)).

Setup names all provinces owned by each faction at creation. Provinces acquired during play retain existing display name. Scenarios may override naming while keeping the same structure.

### Turn-time mapping

The resolved ruleset includes a **turn-time mapping** section that defines how turn numbers map to calendar years for narrative and UI; see [turn-time-mapping](turn-time-mapping) for structure and defaults (`startYear`, `cutoffYear`, `yearsPerTurnBeforeCutoff`, `yearsPerTurnAfterCutoff`).

- **current product default:** When the resolved ruleset does not supply turn-time mapping, game setup uses the default GDD 01 mapping (`TurnTimeMapping.gdd01`) when initializing `Game.turnTimeMapping`. See [turn-time-mapping](turn-time-mapping) and game-setup-pipeline _(CT program spec; out of wiki scope)_ step 7e.

### Starting stockpiles

For the current product ruleset, each Great Power starts the game with a small, symmetric national stockpile defined by the ruleset:

- **Base starting stockpile (per Great Power):**
  - `grain = initialPeasants × initialGrainTurns` (food bootstrap per [stockpiles-and-production](stockpiles-and-production) and [workers-and-population](workers-and-population)).
  - `lumber = initialImprovementSlots`
  - `castIron = initialImprovementSlots`
  - `fabric = 12` — the opening muster and crew training (a regiment's raise needs cloth).
  - `bronze = 12`, `steel = 8` — the opening civilian works (the first fort, port and roads).
  - `wool = 4`
  - `paper = 8` (commodity id `paper`; the opening civilian hires per [civilian-units](civilian-units) — an Explorer, Engineer or Builder costs 2 paper, a Spy, Merchant or Rail Builder 4). The opening is sized for the surveys and crews a crown hires before an estate yields, not for one hire.
  - `treasury = 20,000` ducats — the seed capital of the income chain: the
    college, the explorers' surveys and the builders' first roads are all paid
    before an estate yields ([DR-20261115-16](dr-20261115-16)). The difficulty
    layer still scales rival stores by percentage, so the published symmetry
    holds per level.

The concrete integers `initialPeasants`, `initialGrainTurns`, `initialImprovementSlots`, the wool quantity, and the paper quantity are exposed via the ruleset/config layer (current product: program-level `StartingResourcesConfig` in `game data package`; later: Base → Difficulty → Scenario merge per this document). Scenario layers MAY override any of these starting stockpile quantities on a per-commodity basis; when a scenario overrides a commodity, its value fully replaces the base-layer value for that scenario (no implicit addition).

**Starting forces and capital bonus:** `initialMilitaryRegiments`, `initialNavalShips`, and `capitalTileGrainBonusPerTurn` use the same current product config type; scenarios may override them alongside stockpile keys where the loader supports it.

## Configurable Values

| Parameter | Default | Layer |
|-----------|---------|-------|
| Great Power count | 6 | Base, Scenario |
| Minor Nation count | 3 | Base, Scenario |
| Tribe count | 10 | Base, Scenario |
| Min provinces per Minor | 3 | Base, Scenario |
| Old World provinces | ≈60 | Base, Scenario |
| New World provinces | ≈80 | Base, Scenario |
| Continent count | 3–4 | Base, Scenario |

Starting stockpile quantities are part of the economic starting-conditions profile and are configured via the ruleset’s economy/setup sections (current product: constants in `StartingResourcesConfig` mirrored into the resolved ruleset when a loader is introduced). For the default current product ruleset, every Great Power’s starting stockpile uses the same values: `peasants = 6`, `grain = 120` (6 × 20), `lumber = 40`, `castIron = 40`, `fabric = 12`, `bronze = 12`, `steel = 8`, `wool = 4`, `paper = 8` and 20,000 ducats from turn 0.

Turn-time mapping parameters are part of the resolved ruleset but documented in [turn-time-mapping](turn-time-mapping). Scenarios or future ruleset layers may override the mapping as a whole; when no mapping is present in the resolved ruleset, the System uses the default described there.

## Interactions
- [world-model](world-model), [map-topology](map-topology) — adjacency, terrain
- [game-setup](game-setup) — setup counts
- [naming](naming) — fallback naming
- Program: ruleset-config _(CT program spec; out of wiki scope)_ — loading, merge, data model


## Acceptance Criteria

- **Immutability:** Given a resolved ruleset at game creation, when the game is in progress, then the ruleset parameters are fixed and cannot be changed except through a documented debug facility.

- **Merge order:** Given ruleset layers (Base, Difficulty, Scenario) in the resolved ruleset, when the System loads the ruleset, then later layers override only the keys they specify, following the order Base → Difficulty → Scenario.

- **Naming structure:** Given a resolved ruleset with a naming section, when the System uses names for Great Powers, Minor Nations, and Tribes, then it uses the structure defined in this GDD (id, display name, name pools) and applies the fallback per [naming](naming) when entries or pools are missing.

- **Configurable Values table:** Given the Configurable Values table in this GDD, when the System initializes game parameters, then it uses these as the default source of values; scenario or difficulty layers may override per the overridable parameter contract.

- **Starting stockpile symmetry:** Given a new game is started with the default current product ruleset and no scenario or difficulty layer overrides for starting stockpile quantities, when the System completes game setup step 7f (Starting resources and units), then for every Great Power player the central stockpile contains:
  - `grain` equal to `initialPeasants × initialGrainTurns` from the active starting-resources config,
  - `lumber` equal to `initialImprovementSlots`,
  - `castIron` equal to `initialImprovementSlots`,
  - `fabric` equal to 12, `bronze` equal to 12 and `steel` equal to 8 — the opening muster, the first wall and the first port,
  - `wool` equal to 4,
  - and `paper` equal to 8,
  and these quantities are identical across all Great Powers.

- **Starting stockpile overrides:** Given a scenario or difficulty layer in the resolved ruleset overrides the starting stockpile quantity for `wool` with a non-negative integer value `W_override`, and a new game is started using that ruleset, when the System completes game setup step 7f, then for every Great Power player the central stockpile contains `wool = W_override` and not the base value 4.

- **Starting stockpile paper override:** Given a scenario or difficulty layer overrides the starting stockpile quantity for `paper` with a non-negative integer value `P_override`, and a new game is started using that ruleset, when the System completes game setup step 7f, then for every Great Power player the central stockpile contains `paper = P_override` and not the base value 8.

- **Province naming at setup:** Given a game in the setup phase, when the System names provinces owned by each faction, then it uses the resolved naming section from the ruleset. Provinces acquired during play retain their existing display name.

- **Difficulty opening stores:** Given a new game is started on difficulty `hard` with the default current product ruleset, when the System completes game setup step 7f for a rival Great Power, then that court's treasury and every stockpile commodity equal 140 % of the published starting row (rounded to the nearest unit, floored at zero), and the human crown's ledger still equals the published row exactly. At difficulty `introductory` the rival row is 60 %, at `impossible` 180 %.

- **Difficulty land strength:** Given difficulty `hard` and a rival Great Power army meeting the human crown's army in a land battle, when the side strengths are compared for the ratio band, then the rival side's strength is multiplied by 1.15 (0.85 at `introductory`, 1.30 at `impossible`) and the human side is not multiplied; when two rival Great Powers meet, neither side is scaled.

- **Difficulty is fixed at creation:** Given a campaign started on difficulty `impossible`, when the game is saved and loaded, then the loaded campaign still plays on `impossible` and rival ledgers return with their scaled opening stores rather than being re-scaled or reset to the published row.
- **Difficulty named on the load row and in the charge:** Given a readable save whose `difficulty` is `impossible`, when the browser prints its row, then the row names the level (`Impossible rivals`) beside the campaign length on desktop, tablet and phone, and a save without the key prints the published-rules wording (`Rivals at strength`); given a campaign started on `hard`, when its crown's charge prints, then it adds one line naming `Hard` and its published effect, and no other line, rule or outcome changes.
- **No level changes an AI decision:** Given any difficulty level and a rival court, when its planners, scores and tie-breaks run, then none reads the level: every rival side is scaled in battle by that level's single factor and the human side by none, and two rivals meeting each other are scaled by the same factor, so their ratio is the published one.
- **Difficulty victory bar:** Given a campaign started on `hard`, when the human crown's end-of-turn check counts its Old World provinces, then the crown's bar is 36 (26 at `introductory`, 31 at `normal`, 40 at `impossible`) while every rival's bar stays the published 31; given the same campaign, when the setup screen's difficulty row and the crown's charge print the win condition, then both name the crown's bar, and at `normal` both keep the published sentence ([DR-20261111-28](dr-20261111-28)).
