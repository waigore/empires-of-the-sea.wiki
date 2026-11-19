# Empires of the Sea — Design Wiki

> **Language support: English only.**  
> The shipped game — UI, court dialogue, consent prompts, and despatch copy — is English. Other locales are out of scope ([DR-20261113-12](dr-20261113-12)).

Seed design docs for Empires of the Sea (colonization / Imperialism II–style), adapted from Colonize This v3.

## How to read this wiki

- **Game rules** — player-facing features and mechanics (what the game *is*).
- **AI → Behavior** — how AI nations feel: personality, agendas, dialogue, intel dossier.
- **AI → Architecture** — how full-AI decisions are structured: planners, phases, profiles, traces.
- **Design decisions** — clarifications of unclear rules/AI; see [Design Records](design-records) and [Design Changelog](design-changelog).

AI pages use explicit **Design intent** vs **Architecture / implementation** sections. Implementation notes are compressed; CT package/issue detail is mostly omitted.

---

# Game rules (features)

### World & setup

- [Game Setup](game-setup)
- [Advanced Starts](advanced-starts)
- [World Model](world-model)
- [World Model Identity](world-model-identity)
- [Map Topology](map-topology)
- [Tile Map and Generation](tile-map-and-generation)
- [Resource, Terrain, and Region Rules](resource-terrain-region-rules)
- [Fog and Exploration](fog-and-exploration)
- [Capital Choice Phase](capital-choice-phase)
- [Capital and Connectivity](capital-and-connectivity)
- [Naming and Historical Flavor](naming)
- [Ruleset and Config](ruleset-config)
- [Turn Time Mapping](turn-time-mapping)
- [The Gazette](the-gazette)
- [HUD Toasts](hud-toasts)
- [Campaign Persistence (Save and Load)](campaign-persistence)
- [Auto Mode](auto-mode)

### Factions & leaders

- [Factions](factions)
- [Leader Bonuses](leader-bonuses)

### Economy & development

- [Workers and Population](workers-and-population)
- [Civilian Units](civilian-units)
- [Extraction and Improvements](extraction-and-improvements)
- [Stockpiles and Production](stockpiles-and-production)
- [Commodity Catalog](commodity-catalog)
- [Production Recipes](production-recipes)
- [World Market](world-market)
- [World Market — First Right of Refusal](world-market-first-right-of-refusal)

### Military & combat

- [Military Units](military-units)
- [Military Armies](military-armies)
- [Military Generals](military-generals)
- [Combat](combat)
- [Siege Mechanics](siege-mechanics)
- [Quick Battle](quick-battle)

### Naval

- [Ships and Naval](ships-and-naval)

### Diplomacy

- [Diplomacy](diplomacy)

### Technology

- [Tech Tree](tech-tree)
- [Tech Tree — Gathering](tech-tree-gathering)
- [Tech Tree — Labour and Economy](tech-tree-labour-economy)
- [Tech Tree — Military](tech-tree-military)
- [Tech Tree — Naval](tech-tree-naval)
- [Tech Tree — New World](tech-tree-new-world)
- [Tech Tree — Transport](tech-tree-transport)
- [Tech Tree — Diplomacy and Civilian](tech-tree-diplomacy-civilian)
- [Tech and Extraction Cap](tech-and-extraction-cap)
- [Research State](research-state)

### Victory

- [Victory](victory)

---

# AI

## Behavior

- [AI Personalities](ai-personalities)
- [Hidden Agendas](hidden-agendas)
- [AI Dossier](ai-dossier)
- [Dialogue and Mood](dialogue-and-mood)
- [Dialogue Management](dialogue-management)
- [Dialogue Content and Yarn](dialogue-content-and-yarn)

## Architecture

- [AI Architecture](ai-architecture)
- [AI Parameter Registry](ai-parameter-registry)
- [AI Profile Overrides](ai-profile-overrides)
- [Phase Planner Architecture](phase-planner-architecture)
- [Phase Planner Dispatch](phase-planner-dispatch)
- [Economy Planner](economy-planner)
- [Treasury Planner](treasury-planner)
- [Diplomacy Planner](diplomacy-planner)
- [Growth Stage Planner](growth-stage-planner)
- [Civilian Build Planner](civilian-build-planner)
- [Civilian Work Planner](civilian-work-planner)
- [Turn Trace Interpretation](turn-trace-interpretation)

---

# Design decisions

Clarifications of ambiguous, contradictory, or underspecified Game rules / AI wiki text. Each decision has a chronological ID (`DR-YYYYMMDD-NN`).

- [Design Records](design-records) — full records (change, reasoning, impact)
- [Design Changelog](design-changelog) — newest-first index of IDs

---

# Playtesting

Agent free-playtest notes (not Game rules SoT).

- [Playtest Learnings](playtest-learnings) — ≤300-word durable summary (read first)
- [Playtest Diary](playtest-diary) — compact session log

## Tooling

Agent-facing tools (not Game rules).

- [Agent Debug Bridge](Agent-debug-bridge) — query-only localhost WebSocket into a live session (`dump` / `observer` / `get`; desktop + Android `adb forward`)

---

## Conventions

- Filenames stay kebab-case; link with markdown `[Title](page-slug)`.
- Prefer editing **Design intent** for product decisions; keep **Architecture / implementation** for structure and determinism contracts.
- Game rules remain the source of truth for player mechanics; AI pages must not silently redefine them.
