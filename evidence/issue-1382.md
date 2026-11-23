# Evidence — issue #1382

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1382
- PRs: [#1386](https://github.com/waigore/empires-of-the-sea/pull/1386) merged
  (`81277a97`, the landing bet + the mine's cash);
  [#1413](https://github.com/waigore/empires-of-the-sea/pull/1413) merged
  (`7e251b51`, the charted treasury read);
  [#1424](https://github.com/waigore/empires-of-the-sea/pull/1424) merged
  (`17730338`, the riches read under the workshop's appetite).
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7.2,
  macOS arm64), full-AI observer (`tools/ai_vs_ai.gd`).

## Expected

A rival court lands on and prospects mineral-bearing New World ground; at least
one court clears a riches income by turn 100; no unprospected mineral is ever
named, priced or planned on (fog rule holds); production deficits still lead
when the workshop is short.

## Proof

### The read that ships (PRs #1413 + #1424)

`AiEconomyPlanner.ground_appetite` carries a `riches` weight under
`economy.riches_route_weight` (default 100) once the court's own chart holds a
charted New World sea zone. `AiColonisationPlanner._ground_weight` puts it on
prospectable terrain (swamp, hills, peak, desert) and nowhere else — a wanted
raw's shortfall is shifted above every bet (`WANTED_SHIFT`), so the recipe the
workshop feeds still leads. Tests, from `tests/test_ai_rules.gd`:

- `test_the_landing_pass_reads_the_treasury_beside_the_workshop`: no appetite
  keeps the published walk; a short sugar cane leads the peak; with the sugar
  row gone the peak wins; a chart that never crossed the Passage carries no
  weight; the appetite names no mineral.
- `test_an_earn_crowns_explorer_lands_on_ground_worth_surveying` (DR-20261123-15)
  still passes.

### Acceptance runs — 100 turns, full AI, seeds 1500 and 1501

Harness: `godot --headless --path . --script res://tools/ai_vs_ai.gd --
--turns=100 --seed=N --size=1 --ai=full --quiet`.

- Six landings per seed, every court ashore by turn 7 on both.
- **`flow.riches` reads 0 for every court, every turn, on both seeds.** The
  acceptance's second clause is not met.

### Why the turn-100 bar is not met (measured, not guessed)

1. **Seed 1500's New World holds three riches tiles.** A census of the region at
   turn 2 (1,238 province land tiles): 362 resources, of which **353 are the
   forest guarantee** (114 furs, 239 timber) and only **9 stand on open
   ground** — 2 silver, 1 diamond, 1 tin, 1 tobacco, 1 sugar cane, 1 cotton,
   2 other. The two silver tiles sit in provinces 12 and 25, **neither coastal**,
   so no port can seed connectivity there; the diamond at (32,41) is in
   Tlaxcala's coastal province 18, which no court takes by turn 100. There is no
   riches tile a turn-100 court can ever work.
2. **No colony can yield at all.** Overseas extraction needs an owned **port**
   tile to seed the region's network (`LandConnectivity._seed_ports`;
   extraction-and-improvements § Overseas delivery). The only crew that raises a
   port is the Engineer, and the voyage never carries one — `VoyageRead.voyage_kind`
   is explorer → merchant → builder. Across 100 turns every overseas estate row
   reads `connected=false`, `transport=0`, `gain=0` on every court: France
   surveys six silver deposits in its own New World provinces and builds no
   mine, and no colony's tin, timber or crop ever reaches the stockpile.
3. **No deed is signed.** `deeds` stays 0 for all six courts across a 120-turn
   run, so no purchased mining ground either.

### The survey lottery

An Explorer surveys about one tile every two turns (walk + prospect). By turn
100 the busiest court has surveyed 40 tiles of the New World's ~200 prospectable
ones — France covers provinces 11, 12, 23, 24 and 25 but misses the silver tiles
at (53,25) and (47,23). Province-focus and a second Explorer were tried in a
scratch probe and did not reach a deposit by turn 100 on 1500.

## Notes

- What the merged PRs prove: the fog rule, the workshop's lead, and the chart
  gate.
- What blocks the acceptance: the colony chain (no overseas port/road), the New
  World's riches density on forest-heavy seeds, and the survey rate.
- Status: **in progress** — the issue stays `todo`.
