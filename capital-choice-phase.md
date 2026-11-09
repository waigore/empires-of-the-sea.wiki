# Capital Choice Phase

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Overview

The capital-choice phase runs **before the game starts** as a distinct setup phase. It applies to **Great Powers only**. Minor Nations and Tribes receive their capital during game setup (see [game-setup](game-setup)).

---

## Rules

- The chosen province must be **sea-bound** (topology has at least one P–S edge).
- The player selects a **province** and a **tile** within that province.
- Port/road auto-build per [capital-and-connectivity](capital-and-connectivity) § Capital Setup.
- **Auto-choice during setup**, then the player confirms or overrides it on the
  capital chart (§ Player choice). Minor Nations and Tribes stay on auto-choice.

---

## Player choice

A Great Power's court is seated on a **capital chart** shown after game setup and
before turn 1 ([DR-20261110-01](dr-20261110-01)):

- **Preselected default:** the chart opens on the auto-chosen seat (province and
  tile from § Auto-Choice Algorithm), so confirming without touching the chart
  keeps the documented setup default.
- **Province:** any province the crown **owns** in the Old World that is
  **sea-bound** (at least one P–S edge). A foreign province or an inland one is
  refused with a visible reason; the seat does not move.
- **Tile:** any **land tile of that province**. The auto-choice Class A/B/C
  preference does not constrain a hand-picked tile — the player may seat the
  court inland within a sea-bound province.
- **Apply:** the chosen tile is converted to **plains** and its resource and
  extraction are cleared (the same select-then-convert rule as auto-choice);
  ports and harbour roads are laid out per [capital-and-connectivity](capital-and-connectivity)
  § Capital Setup; the province town moves to the seat and Great Power
  `townDevelopmentLevel` becomes **4**.
- **The old seat:** loses its capital flag, capital tile, ports and roads, and
  keeps its **town at level 1** ([capital-and-connectivity](capital-and-connectivity)
  § Town per province). Its terrain conversion is not reverted.
- **One seat:** a crown has exactly one capital province at any time.
- **Persisted:** the seat tile and the province's harbours are part of the save
  ([campaign-persistence](campaign-persistence)); a reload resumes the seat the
  player chose, not the regenerated auto-choice one.
- **Minors and Tribes** never take part; their capitals stay as assigned at setup.


---

## Auto-Choice Algorithm

When UI is deferred, capitals are set automatically during game setup. Runs once per faction (GPs, then Minors, then Tribes).

**1. Choose province:**
- **Great Powers:** From owned provinces, keep only sea-bound (P–S edge). Pick first by sorted id. If none sea-bound, setup is invalid.
- **Minor Nations / Tribes:** Prefer sea-bound; otherwise any owned province. Pick first by sorted id.

**2. Choose tile (Class A/B/C + plains):**
- **Class A:** Coastal, not adjacent to another province. **Class B:** Interior, not adjacent to another province. **Class C:** Remaining.
- **Within each class:** Prefer first **plains** tile (row-major); else first tile. Class rank beats terrain (Class A non-plains beats Class B plains).
- **Great Powers:** Class A (plains-first); else first coastal Class C (plains-first). No coastal tile → invalid.
- **Minor Nations / Tribes:** Class A, then B, then C (plains-first within each).

**3. Select-then-convert:** If the winning tile is not `TerrainType.plains`, convert it to plains and clear resource/extraction on that tile.

**4. Apply:** Set capitalProvinceId and capitalTile. Sea-bound: port/road per [capital-and-connectivity](capital-and-connectivity). Inland Minors/Tribes: skip port/road.

---

## Acceptance Criteria

- Given a Great Power owns at least one sea-bound province (P–S edge)  
  When capital auto-choice runs for that Great Power  
  Then The System selects the first sea-bound owned province by sorted id as capital province

- Given a Great Power owns no sea-bound provinces  
  When capital auto-choice runs for that Great Power  
  Then The System fails setup with code `no_sea_bound_capital_province`

- Given a Minor Nation or Tribe owns at least one sea-bound and at least one inland province  
  When capital auto-choice runs for that faction  
  Then The System prefers sea-bound owned provinces and selects the first by sorted id

- Given a Minor Nation or Tribe owns no sea-bound provinces but owns inland provinces  
  When capital auto-choice runs for that faction  
  Then The System selects the first inland owned province by sorted id

- Given a sea-bound GP capital province with at least one Class A tile  
  When The System selects the capital tile  
  Then The System picks the first plains Class A tile in row-major order if any, else the first Class A tile, then converts to plains and clears resource/extraction if the selected tile was non-plains

- Given a capital province with a Class A non-plains tile earlier than a Class B plains tile  
  When The System selects the capital tile  
  Then The System selects the Class A tile (class beats plains) and converts it to plains if needed

- Given a sea-bound GP capital province with no Class A but at least one coastal Class C tile  
  When The System selects the capital tile  
  Then The System picks the first coastal plains Class C tile if any, else the first coastal Class C tile, then converts to plains if needed

- Given a sea-bound GP capital province with no coastal Class A or Class C tiles  
  When The System selects the capital tile  
  Then The System fails setup with code `no_coastal_capital_tile_for_gp`

- Given a Minor/Tribe capital province with Class A/B/C tiles  
  When The System selects the capital tile  
  Then The System picks Class A then B then C (plains-first within class) and converts to plains if the selected tile is non-plains

- Given a sea-bound capital for any faction  
  When capital-choice completes for that faction  
  Then The System applies port/road auto-build exactly once per `capital-and-connectivity.md` § Capital Setup

- Given an inland Minor/Tribe capital  
  When capital-choice completes for that faction  
  Then The System creates no ports or sea connections for that capital

- Given a Great Power whose capital chart is open  
  When the chart is first shown  
  Then the auto-chosen province and tile are preselected and confirming seats the court there

- Given a Great Power player taps one of its own sea-bound provinces and one of that province's land tiles  
  When the player confirms  
  Then that province and tile become the capital, the tile becomes plains with its resource and extraction cleared, ports and roads are laid out per § Capital Setup, and `townDevelopmentLevel` is 4

- Given a Great Power player taps a foreign province, an inland province of its own, open sea, or a tile outside the selected province  
  When the tap resolves  
  Then the seat does not move, the refusal is stated to the player, and the model is unchanged

- Given a Great Power moves its court to another owned province  
  When the new seat is applied  
  Then the old capital province loses its capital flag, capital tile, ports and roads, and its town development is 1

- Given a campaign saved after the player seated its court by hand  
  When the save is loaded  
  Then the capital province, capital tile and its harbours are restored exactly

## Interactions

- [capital-and-connectivity](capital-and-connectivity) — capital setup rules, connectivity
- [game-setup](game-setup) — setup pipeline triggers this phase
