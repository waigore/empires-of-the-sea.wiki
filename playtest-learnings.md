# Playtest Learnings


## Lessons

- Prefer hard-to-reach branches; this pass: defending an AI turn.
- `forge_playtest` cannot drive this turn-based map; delete what it injects.
- **Per-turn passes belong to rules state, not the view:** `visibility_by_region` is truth; `play.visibility` only repaints fog.
- **Loss fields name the side that lost:** `defender_lost` is damage inflicted, `attacker_lost` the actor's cost.
- **A Quick Battle report's `plan` is the attacker's**; a defending player's stance is `defender_plan`.
- **A plate covers the court:** a despatch raised under a battle plate expires unread; hold it until the last plate closes.
- **The rules mint armies the layer never saw** (a reformed garrison): a layer that only prunes standards leaves it invisible and untappable.
- **A share spent is not a share shown:** a clear-on-use field must survive the display repaint.
- A dossier promises only what the standing buys.
- A drive ending a real turn must answer the consent decisions it raises, or the calendar stops.
- Advanced starts give every court one tech list; a spy share needs a seeded rival ledger.
- Hover hints are invisible on touch: a tap that opens nothing needs a toast.
- Phone budget ~411 points; pages compact, never scroll; pin action rows — a ScrollContainer misses drags on buttons.
- Android back reaches every node: defer page swaps a frame.

## Harness inventory

- `tests/playtest_new_world.gd` — New World loop
- `tests/playtest_quick_battle.gd` — attack, siege, defend
- `tests/playtest_combat_chain.gd` — chain, capture, AI-turn and two-attacker defence
- `tests/playtest_espionage.gd` — turn-100 spy
- `tests/test_mobile_layout.gd`, `map_fixture.gd`, `civilian_fixture.gd` — geometry, worlds

## Coverage gaps / next targets

- Mid-game treasury edges; save/load into advanced states
- AI spycraft against the human
- Allied defence: a call to arms in a battle the player did not start
- Tablet portrait menus
