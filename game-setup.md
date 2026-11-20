# Game Setup

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

## Overview

Pre-game phases that configure, generate, and populate the game world before turn 0. Covers config loading, procedural map generation, province/capital assignment for Great Powers, Minor Nations, and Tribes, and initial state creation.

## Rules

**Phase order:** Config → World Generation → **Old World ownership (Great Powers + Minor Nations; locked assigner when the locked full-init profile and OW partition/role gates pass, otherwise BFS growth per pipeline)** → **New World tribe assignment (locked assigner on NW remainders; map+setup retries on documented topology failures)** → Faction & Initial State → Capital-Choice Phase.

**Human/AI slot assignment:** Which Great Power slots are human vs AI is configurable at creation via `GameSetupConfig.humanGreatPowerSlotIndices` (`Set<int>`, default `{0}` = slot 0 / `gp1` human, the rest AI). An empty set creates a fully-AI game (used by the full-AI observer). A player mid-campaign may instead hand **their own** seat to the AI for a while without leaving the live campaign: [Auto mode](auto-mode) — saving, fog, calendar and defeat all intact, unlike the observer. The observer's drive loop, campaign bound and metrics are fixed by [DR-20261109-21](dr-20261109-21). Slot indices are validated against `new-game-leader-selection-dialog.md`. Mechanics live in [game-setup-pipeline _(CT program spec; out of wiki scope)_ § Human/AI slot assignment.

**Tuned AI profiles (Refs #3444):** `GameSetupConfig.aiProfileByGpId` maps AI Great Power id → blessed profile name (`null` or absent entry = normal hardcoded personality). Chosen per AI slot at creation and fixed for the run. **Current product ([DR-20261120-08](dr-20261120-08)):** the new-game screen's **RIVAL TEMPERAMENTS** block binds one blessed profile to each rival — one row per AI crown, its effect printed under any row that is not **Normal**, the picks named again in the ready summary before SET SAIL; the choice is stored as `ai_profiles` beside the leaders, saved with the campaign, and read by every planner pass (`AiProfile.config`). A rival left alone keeps **Normal**. The crown's own seat is no AI slot and always plans neutral. Only personality parameter categories apply at runtime (not `victory_config`).

**Config:** Great Power count, continent count, Minor Nation count, Tribe count, minimum provinces per Minor Nation, target province counts per region, and map seed semantics are authoritative for a run once resolved into `GameSetupConfig` (game data package). **current product:** There is no Base → Difficulty → Scenario JSON merge yet; values come from **program defaults** (`GameSetupConfig` fields) plus **CLI/API overrides** (see init-game-tool _(CT program spec; out of wiki scope)_ JSON keys). One exception is the **difficulty** choice: the new-game screen offers Introductory / Normal / Hard / Impossible, the level is fixed at creation, stored with the campaign, and scales rival opening stores and rival land strength per [ruleset-config](ruleset-config) § Difficulty; the crown's charge that opens the campaign prints the chosen level and its effect, and the load row prints it again ([DR-20261111-23](dr-20261111-23)). Full ruleset-backed resolution is specified in [ruleset-config](ruleset-config) and tracked with ruleset-loader work (e.g. #57 / #58). Province painting follows locked-province-assigner _(CT program spec; out of wiki scope)_ and game-setup-pipeline _(CT program spec; out of wiki scope)_: **locked** growth where the profile and topology gates apply; **`assignTerritoriesByBfsGrowth`** remains for non-gated Old World landmasses and tests/tools that inject a custom map generator. There is **no** optional “fair assignment” flag and **no** GP Old World connectivity repair pass after assignment.

**World Generation:** Generate procedural maps for Old World and New World (one per region). Procedural **continent count** shapes land layout; it does not override GP assignment rules below. When continent count is less than Great Power count, multiple GPs **share** one continent (same P–P component) for their starting territory. Map seed: if configured seed is non-zero, use it directly; if zero or missing, derive from current time in milliseconds.

**GP Assignment:** Assign Old World provinces to Great Powers with a **fair split** (same or similar province count per GP), using only OW provinces not reserved for Minor Nations, via the locked assigner on each OW P–P landmass.

**One P–P component per faction on its landmass:** **Continent** = P–P connected land component in [map-topology](map-topology). The locked assigner grows each faction’s territory so that, on completion, each Great Power’s and each Minor Nation’s assigned provinces on a landmass form **one** P–P connected set (and fair-ish province budgets come from `computeFairTargets` + growth order, not from a separate repair pass).

- **Multiple GPs per continent:** If GP count exceeds OW continent count, several GPs share a continent; each GP still has **one** continent only.
- **Seeds:** Each GP gets ≥1 **sea-bound** province (P–S) **on that continent** for assigner seeds and capital auto-choice.
- **Feasibility:** If targets, minor reservation, and sea-bound slots cannot be satisfied without violating the rule, setup **fails** with a clear error (no cross-continent GP fallback).

**Minor Nation Assignment:** Minor nations are painted on Old World landmasses by the same locked assigner as Great Powers (growth order and targets per program TDD). Per-minor count from even split of remaining OW total (within ±1); every minor receives at least one province. Capital assigned at setup (any owned province; sea-bound not required).

**Tribe Assignment:** Assign New World provinces to Tribes using the locked assigner on NW landmasses. Per-tribe count from even split of NW total (within ±1). Capital assigned at setup (any owned province; sea-bound not required). **Sea-bound ownership (locked full-init profile):** every Tribe must **own at least one sea-bound (P–S) province** so that every Tribe is discoverable by fleet entry (parallel to the GP seed rule above). When the produced ownership leaves any Tribe with zero sea-bound provinces under the locked full-init profile, setup treats the tile-map pair as infeasible and regenerates it (retry per game-setup-pipeline _(CT program spec; out of wiki scope)_ regen-until-pass) rather than producing a Tribe with no sea-bound province. The Tribe **capital** stays "sea-bound not required" — only **ownership** of ≥1 sea-bound province is required.

**Faction & Initial State:** Create faction records (GPs, Minor Nations, Tribes). Set province ownership. Run capital auto-choice for each faction (see [capital-choice-phase](capital-choice-phase)). Apply province and capital naming from ruleset (see [naming](naming)). Create initial WorldState and Game. Province and capital ids use the prefixed format and lookup rules in [world-model-identity](world-model-identity).

**Capital-Choice Phase:** Runs **during** setup (after province assignment): each GP's capital is **auto-chosen** (sea-bound province + tile) per [capital-choice-phase](capital-choice-phase), and the human crown then **confirms or overrides** it on the capital chart before turn 1 ([DR-20261110-01](dr-20261110-01), § Player choice there). Minor Nations and Tribes do not participate; their capitals are assigned at setup.

**Advanced start (optional):** When `GameSetupConfig.advancedStart` is not `none`, the setup pipeline runs `applyAdvancedStartBootstrap` after standard turn-0 state creation. Presets, tier tables, and tech lists: [advanced-starts](advanced-starts). UI: new-game-leader-selection-dialog _(CT UI spec; out of wiki scope)_.

**Campaign length:** the crown chooses once at setup ([DR-20261111-02](dr-20261111-02)): **Historical** (default) closes the age at the **calendar cap** (turn 201, year 1800 under the default pacing; see [turn-time-mapping](turn-time-mapping) § Campaign calendar cap), while **Endless** has no calendar cap and ends only by military victory (or human defeat). The choice is fixed at creation, stored as `infiniteMode` (`false` Historical / `true` Endless) and saved with the campaign. The choice names each length's ending in its own label ("closes in 1800" / "military victory only") and the ready summary repeats the chosen length before SET SAIL; an observer / CLI session is Endless by default. See [victory](victory) § Endless campaign.

## Configurable Values

| Parameter | Default | Source |
|---|---|---|
| Great Power count | 6 | current product: `GameSetupConfig` / CLI; future: ruleset merge |
| Continent count | 3–4 | current product: `GameSetupConfig` / CLI; future: ruleset merge |
| Minor Nation count | 3 | current product: `GameSetupConfig` / CLI; future: ruleset merge |
| Campaign length | Historical (cap 1800) | current product: setup choice; stored as `infiniteMode` ([DR-20261111-02](dr-20261111-02)) |
| Tribe count | ~10 | current product: `GameSetupConfig` / CLI; future: ruleset merge |
| Min provinces per Minor Nation | 3 | current product: `GameSetupConfig`; future: ruleset merge |
| Old World province count | ~60 | current product: `GameSetupConfig` / CLI; future: ruleset merge |
| New World province count | ~80 | current product: `GameSetupConfig` / CLI; future: ruleset merge |
| Map seed | 0 (= time-based) | current product: `GameSetupConfig` / CLI `--seed`; future: ruleset merge |

## Interactions

- Province identity and lookup: [world-model-identity](world-model-identity)
- World model and topology: [world-model](world-model)
- Capital auto-choice and capital-choice phase: [capital-choice-phase](capital-choice-phase)
- Ruleset configuration: [ruleset-config](ruleset-config)
- Province naming: [naming](naming)
- CLI / JSON setup overrides (current product): init-game-tool _(CT program spec; out of wiki scope)_

---

## Acceptance Criteria

- Given the setup run uses only current product configuration (a `GameSetupConfig` built from program defaults and optional CLI/API JSON per init-game-tool _(CT program spec; out of wiki scope)_, with no ruleset JSON merge)  
  When the System runs the Config phase of game setup  
  Then the System treats that `GameSetupConfig` as authoritative for Great Power count, continent count, Minor Nation count, Tribe count, minimum provinces per Minor Nation, target province counts per region, and map seed, validates non-negative integers and sensible bounds where applicable, and either proceeds with world generation or surfaces a clear configuration error if validation fails.

- Given a future implementation supplies Base → Difficulty → Scenario merge per [ruleset-config](ruleset-config)  
  When the System runs the Config phase of game setup  
  Then the System populates `GameSetupConfig` (or equivalent) from that merge and applies the same validation rules as in the current product case above.

- Given the human crown selects a campaign length at setup  
  When the System creates the campaign  
  Then the config records `infiniteMode` (`false` Historical / `true` Endless), the choice named that length's ending and the ready summary repeated it, the choice is never offered again in-game, and the choice survives save and load unchanged.

- Given setup reaches the Capital-Choice Phase for Great Powers  
  When the System assigns each Great Power capital  
  Then the System performs **auto-choice** per [capital-choice-phase](capital-choice-phase) and, for the human crown, presents the **capital chart** to confirm or override that seat before turn 1 ([DR-20261110-01](dr-20261110-01))

- Given Old World and New World province counts and continent count are loaded and the tile-map generation and topology specs in [tile-map-and-generation](tile-map-and-generation) and [map-topology](map-topology) are implemented  
  When the System runs the World Generation phase  
  Then the System generates exactly one tile map per region with the requested total province counts (within tolerances), infers topology from those grids, and produces contiguous landmasses and province graphs suitable for GP, Minor, and Tribe assignment.

- Given world generation has completed successfully and Great Power, Minor Nation, and Tribe counts are known  
  When the System runs the GP Assignment, Minor Nation Assignment, Tribe Assignment, and Faction & Initial State phases  
  Then the System assigns contiguous clusters of Old World provinces to Great Powers and Minor Nations and New World provinces to Tribes as described in this document, ensures that each Great Power has at least one sea-bound province, sets up faction records and ownership, invokes the capital-choice phase per [capital-choice-phase](capital-choice-phase), applies naming per [naming](naming), and creates an initial `Game` and `WorldState` that satisfy all invariants in [world-model](world-model) and [world-model-identity](world-model-identity).

- Given GP Assignment has completed for the Old World  
  When ownership is checked against P–P continents per [map-topology](map-topology)  
  Then each Great Power’s provinces occupy **one** continent only; if GP count exceeds continent count, multiple GPs may share a continent but no GP spans two.

- Given fair targets, minor reservation, and sea-bound seeds cannot all be satisfied per the one-continent-per-GP rule  
  When the System runs GP Assignment  
  Then setup **fails** with an explicit error (no silent cross-continent assignment).

- Given a new game is generated under the **locked full-init profile** and Tribe Assignment completes  
  When the System checks New World ownership  
  Then **every** Tribe owns at least one sea-bound (P–S) province (a province with at least one province→sea-zone edge in the New World topology).

- Given Tribe Assignment under the locked full-init profile produces a tile-map pair in which at least one Tribe owns zero sea-bound provinces  
  When the System validates New World ownership  
  Then the System raises a retriable topology error with stable code `tribe_missing_sea_bound_province` and the `runInitGame` regen-until-pass path regenerates the tile-map pair with a bumped seed and retries, rather than producing a Tribe with no sea-bound province.

