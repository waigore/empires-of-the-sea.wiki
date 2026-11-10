# Turn-Time Mapping

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Purpose

Scale game turns to a historical calendar so players experience the colonial era (1500–1850) as a recognizable timeline. Used for Turn Summary, HUD, and the [Gazette](the-gazette) (calendar stamps on each sheet).

---

## Default Formula (GDD 01)

Reference: GDD 01 Time Progression, Imperialism II 01-game-fundamentals.

| Years | Turn duration | Turns |
|-------|---------------|-------|
| 1500–1700 | 2 years per turn | 1–100 |
| 1700+ | 1 year per turn | 101+ |

- **Start year:** 1500 (turn 1).
- **Cutoff:** The 100 two-year turns after 1500 end the pacing at turn 101, year 1700; thereafter 1 year per turn.
- **Total game length:** Typically 150–200 turns (GDD 01); a `gdd01` campaign is exactly **201 turns** long.

### Mapping (authoritative values)

| Turn | 1 | 100 | 101 | 200 | 201 |
|------|---|-----|-----|-----|-----|
| Year | 1500 | 1698 | 1700 | 1799 | 1800 |

Turns 1–101 advance 2 years each (`yearAtTurn(t) = 1500 + 2 × (t − 1)` for `t ≤ 101`), turns 102+ advance 1 year each (`yearAtTurn(t) = 1700 + (t − 101)`). Turn **101**, not 100, is the first turn that starts in 1700, because the final two-year turn lands exactly on the cutoff year; turn **201** is the first that starts in 1800. The formula is the source of truth for the campaign cap below; see [DR-20261108-05](dr-20261108-05).

---

## Configurable Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `startYear` | 1500 | Year for turn 1. |
| `cutoffYear` | 1700 | Year at which pacing changes. |
| `yearsPerTurnBeforeCutoff` | 2 | Years per turn from start to cutoff. |
| `yearsPerTurnAfterCutoff` | 1 | Years per turn after cutoff. |

Turns before cutoff = `(cutoffYear - startYear) / yearsPerTurnBeforeCutoff` (e.g. 100).

---

## Configuration Layers

- **Base:** Default values (GDD 01). Single source for current product.
- **current product:** Default only; turn-time mapping is not read from the ruleset at game creation. Game setup uses `TurnTimeMapping.gdd01`. See game-setup-pipeline _(CT program spec; out of wiki scope)_ step 7e and ruleset-config _(CT program spec; out of wiki scope)_.
- **Scenario:** May override (later). Scenarios not in current product scope.
- **Immutability:** Formula fixed at game creation; cannot change during play.

## Edge cases

- **Turn 1:** Maps to `startYear` (1500 default).
- **Turn 0 or negative:** Not defined by GDD; implementation may yield values outside the intended calendar range. Callers should use turn ≥ 1 for display or narrative.

---

## Consumers

- **UI:** Turn Summary, HUD (e.g. "Turn 47 (1702)").
- **Gazette:** [The Gazette](the-gazette) stamps each sheet `Year Y (Turn N)` from this mapping ([DR-20261110-14](dr-20261110-14)).
- **Era display:** Tech tree and theming by year/era.

---

## Derivation

Calendar year is derived from `WorldState.turnState.turnNumber` using the game's `turnTimeMapping`. Turn resolution also applies a **campaign calendar cap** so full turns do not continue past the last turn whose start year equals the normative stop year; see § Campaign calendar cap below and turn-resolution-phase-details _(CT program spec; out of wiki scope)_ § End-of-turn.

---

## Campaign calendar cap

- **Normative stop year (current product):** **1800** — the last full turn that may be resolved is the turn number `T` where `yearAtTurn(T) == 1800` under the game's `turnTimeMapping` (for default `gdd01`, **`T = 201`**). When that turn's end-of-turn processing completes without military victory the campaign is **halted**: `Game.calendarCampaignHalted = true`, `Game.victory` stays null, `turnNumber` stays at the cap turn, orders and further turns are refused, and the **campaign-complete plate** mounts per [victory](victory) § Victory Screen.
- **Halt is not a victory:** `Game.calendarCampaignHalted` is a distinct flag; it never creates a `VictoryState` and never clears one already set.
- **The crown chooses the campaign's length ([DR-20261111-02](dr-20261111-02)):** setup offers exactly two lengths, fixed at creation.
  - **Historical** (default) closes the calendar at the cap above: the halted campaign mounts the campaign-complete plate and declares the strongest crown.
  - **Endless** leaves the calendar open at every turn: there is **no** halt, **no** campaign-complete plate and **no** declared winner. The military victory check still runs each end of turn, human defeat still ends the session, and the calendar keeps counting (turn 202 is year 1801).
- **Military victory first:** If `Game.victory` is set on or before this turn, military completion rules take precedence; the calendar cap does not clear victory, and a decided campaign needs no calendar in either length.
- **Persistence:** the length is stored as `infiniteMode` (Historical = `false`, Endless = `true`; a legacy save without the key is Historical) and never changes on load. A halted campaign reloads halted with its plate re-mounted and the end-turn seal shut, and an Endless campaign reloads without a calendar; see [campaign-persistence](campaign-persistence).
- **Observer / CLI sessions are Endless by default**; the observer's `--historical` flag opts a whole-game session into the cap ([ai-architecture](ai-architecture)).
- **Custom mappings:** this product ships only the `gdd01` mapping, so a Historical campaign always has its cap at turn 201. A future mapping with pacing gaps must publish its own stop rule before it ships.
- **Declared winner (halted campaigns and summaries):** the Great Power with the **strictly highest** `greatPowerPowerScore` among `Game.players`; on a tie or empty result, declare **no-one**. The score's strength term is the GP's public order-of-battle strength (see [victory](victory) § Calendar campaign end). The same rule names the campaign-complete plate's standing.

---

## Acceptance criteria (calendar cap)

- Given default `TurnTimeMapping.gdd01` and `Game.victory == null`  
  When the System evaluates `turnNumberForStartCalendarYear(1800)`  
  Then the System returns turn **201**, `yearAtTurn(201) == 1800`, and `yearAtTurn(101) == 1700`.

- Given default `TurnTimeMapping.gdd01`  
  When the System evaluates `turnNumberForStartCalendarYear(1699)`  
  Then the System returns **null** (no turn starts in that calendar year under the two-segment pacing).

- Given a game whose `WorldState.turnState.turnNumber` is **201**, `Game.victory == null`, and `turnTimeMapping` is null or `gdd01`  
  When the System runs the end-of-turn phase after all prior phases for that turn  
  Then the System sets `Game.calendarCampaignHalted` to **true**, leaves `turnNumber` at **201**, sets phase to **Orders**, leaves `Game.victory` null, and mounts the campaign-complete plate.

- Given `Game.calendarCampaignHalted == true`  
  When the System invokes full turn resolution again on that game  
  Then the System returns a completed result without advancing the turn number or mutating prior world state fields beyond idempotent news-digest bookkeeping.

- Given `Game.calendarCampaignHalted == true`, when the player saves the campaign and later loads that slot, then the loaded campaign resumes halted on the same turn with the campaign-complete plate mounted and the end-turn seal shut.

- Given a human Historical campaign (`infiniteMode == false`), when end-of-turn processing completes at turn **202**, then no such turn is ever resolved: the halt at turn 201 already shut the calendar.

- Given a human Endless campaign (`infiniteMode == true`) whose turn is **201**, `Game.victory == null` and no defeat  
  When the System runs the end-of-turn phase after all prior phases for that turn  
  Then the System leaves `Game.calendarCampaignHalted` **false**, advances `turnNumber` to **202**, reports year **1801**, mounts **no** campaign-complete plate, and keeps orders and end-turn available.

- Given a save whose campaign state carries `infiniteMode == true`  
  When the System loads that slot  
  Then the loaded campaign is Endless on the same turn (the cap cannot halt it), and a save made from a Human campaign with no `infiniteMode` key loads Historical.

---

## References

- GDD 01 Time Progression (Obsidian).
- Imperialism II 01-game-fundamentals (Obsidian).
- [world-model](world-model) — Game holds optional turnTimeMapping.
- ruleset-config _(CT program spec; out of wiki scope)_ — turnTimeMapping in config contract.

---

## Acceptance Criteria

- Given a `TurnTimeMapping` configuration with `startYear = 1500`, `cutoffYear = 1700`, `yearsPerTurnBeforeCutoff = 2`, and `yearsPerTurnAfterCutoff = 1`  
  When the System maps turn numbers to calendar years for display  
  Then the System maps turn 1 to year 1500, maps turn 100 to year 1700, uses 2 years per turn for turns 1–100 inclusive, and uses 1 year per turn for all turns greater than 100.

- Given a `TurnTimeMapping` object with integer fields `startYear`, `cutoffYear`, `yearsPerTurnBeforeCutoff`, and `yearsPerTurnAfterCutoff` that satisfy the constraints implied by the table in this doc  
  When the System serializes a Game that includes this `turnTimeMapping` and later reloads it from storage  
  Then the System restores the same mapping values and continues to derive calendar years from `WorldState.turnState.turnNumber` using the restored mapping without recalculating or changing the parameters mid-campaign.

- Given a caller passes a turn number less than 1 to the calendar-year mapping function  
  When the System applies the `TurnTimeMapping` formula  
  Then the System may return a year outside the intended 1500–1850 range but does not throw an error or mutate game state, and callers that need meaningful years for narrative or UI only invoke the mapping with turn numbers greater than or equal to 1.
