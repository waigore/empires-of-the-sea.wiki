# Evidence — issue #476

- Issue: https://github.com/waigore/empires-of-the-sea/issues/476
- PRs: https://github.com/waigore/empires-of-the-sea/pull/560 (merged 2026-11-14, `90bd659`)
- Platform(s) exercised: Linux headless, Godot 4.7.2 — `tools/ai_vs_ai.gd --ai=full`,
  200 resolved turns, seed 1500, Standard map

## Expected

(from the issue)

- A court with a run of Great Power peace has a voyage in progress **in the turn
  trace** and ends with ≥1 New World province.
- A colonisation order appears within 10 turns of the court's last Great Power
  war ending.

## Proof

### Before: the voyage was applied but never traced

200 turns on `main` at 6fa6946 (seed 1500, Standard, `--ai=full`): Portugal and
the United Provinces end with **4** and **3** New World provinces, yet every
crown's `last.actions` holds **0** `voyage` rows for all 200 turns — the
colonisation pass discarded its trace, so the acceptance could not be read off
the log at all.

```text
Spain              peace=  4 war=196 … voyage_orders=0 colony_landings=0 new@t201=0
England            peace=  3 war=197 … voyage_orders=0 colony_landings=0 new@t201=0
France             peace=  3 war=197 … voyage_orders=0 colony_landings=0 new@t201=0
Portugal           peace=200 war=  0 … voyage_orders=0 colony_landings=0 new@t201=4
United Provinces   peace=200 war=  0 … voyage_orders=0 colony_landings=0 new@t201=3
Sweden             peace=  3 war=197 … voyage_orders=0 colony_landings=0 new@t201=0
```

### After: every step is an order, every landing an event

Same run on the PR tree:

```text
Spain              peace=  4 war=196 voyage_orders=6 colony_landings=1 new@t201=0
England            peace=  3 war=197 voyage_orders=5 colony_landings=1 new@t201=0
France             peace=  3 war=197 voyage_orders=4 colony_landings=1 new@t201=0
Portugal           peace=200 war=  0 voyage_orders=10 colony_landings=1 new@t201=4
United Provinces   peace=200 war=  0 voyage_orders=9  colony_landings=1 new@t201=3
Sweden             peace=  3 war=197 voyage_orders=0 colony_landings=0 new@t201=0
```

Events carried into the recent-orders feed:

```text
t3  Portugal          Portugal's Explorer boards at Lisboa.
t3  Spain             Spain's Explorer boards at Madrid.
t3  England           England's Explorer boards at London.
t3  United Provinces  United Provinces's Explorer boards at Ámsterdam.
t4  France            France's Explorer boards at París.
t5  Spain             Spain's voyage crosses the Passage.
t6  England           England's Explorer lands at Cumaná.
t6  France            France's Explorer lands at Tulum.
t6  Spain             Spain's Explorer lands at Acoma.
t7  Portugal          Portugal's Explorer lands at Cusco.
t7  United Provinces  United Provinces's Explorer lands at Cumaná.
```

Per-crown headline and standing around the first voyage (Portugal):

```text
t3  work orders ×2 · … · voyage orders ×1
t6  work orders ×3 · … · voyage orders ×1
t7  peace ×1 · … · voyage orders ×1 · colony landings ×1        new=0
t16 work orders ×1 · … · landings ×1 · voyage orders ×1          new=1
t24 …                                                            new=2
t32 …                                                            new=3
t40 …                                                            new=4
```

### Acceptance mapping

| Acceptance | Evidence |
|------------|----------|
| A peaceful court has a voyage in progress in the trace and ends with ≥1 New World province | Portugal: peace on 200/200 turns, voyage orders on t3–t8 and t16/24/32/40, `colony landings` on t7, **4** New World provinces at t201. United Provinces: peace 200/200, voyage on t3–t8 and t16/24/32, **3** at t201. |
| A colonisation order within 10 turns of the last Great Power war ending | Portugal and the United Provinces fight no Great Power in the campaign, so their last Great Power war ended before the run; their first voyage order lands on **t3**, far inside ten turns. The three courts that go to war on t5 (Spain, England, France) board on t3–t4, while still at peace. |

### Commands

```bash
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
  --turns=200 --seed=1500 --size=1 --runs=1 --ai=full --out=user://e476_after
gd-tools test tests/test_ai_campaign_rules.gd tests/test_ai_observer.gd \
  tests/test_ai_planner_rules.gd tests/test_ai_rules.gd
```

## Notes

- The landing side already worked on `main` (the voyage comes home and the
  Explorer prospects, #536/#549); what was missing was the trace. This PR is the
  trace half: `voyage` / `colony` orders plus the boarding, crossing and landing
  events, so a 200-turn log answers the issue's acceptance directly.
- The war-footing gate (DR-20261113-15) still holds the courts that never leave
  a Great Power war — Spain, England and France in this run — exactly as
  published; their one landing each is on a Tribe's coast, and founding a
  province from it is the Tribe-contact/deed work that #525 already owns.
- `docs/ai.md` and the wiki already advertise colonisation as live; only the wiki
  `turn-trace-interpretation` page needed a line saying a voyage now shows as
  `voyage` / `colony` rows (updated with this evidence).
