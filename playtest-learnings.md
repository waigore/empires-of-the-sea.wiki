# Playtest Learnings


## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Per-turn passes belong to rules state, not the view:** `visibility_by_region` is truth; `play.visibility` only repaints.
- **Loss fields name the side that lost:** `defender_lost` is damage done, `attacker_lost` the actor's cost.
- **A Quick Battle report's `plan` is the attacker's**; a defender's is `defender_plan`.
- **A plate covers the court:** a despatch raised under it expires unread; hold it.
- **The rules mint armies the layer never saw;** a prune-only layer leaves it untappable.
- **A share spent is not a share shown:** a clear-on-use field must survive repainting.
- **A crown link is live state, not setup data:** `road_paths` is setup-only; read `LandConnectivity.province_link`.
- **Measure the gap, not the verdict:** "no road" says nothing at nine tiles.
- **A suspended calendar must name its price:** a call to arms carries both costs (−50 ally, −10 the rest but the aggressor), two at a time.
- A dossier promises only what the standing buys.
- Advanced starts give a tech list per court; a spy share needs a rival ledger.
- Hover hints are invisible on touch: an opening tap needs a toast.
- Phone budget ~411 points; compact pages; pin action rows — a ScrollContainer misses drags.
- Android back reaches every node: defer swaps a frame.

## Harness inventory

- `tests/playtest_new_world.gd` — New World loop
- `tests/playtest_quick_battle.gd` — attack, siege, defend
- `tests/playtest_combat_chain.gd` — chain, capture, AI-turn, defence
- `tests/playtest_espionage.gd` — turn-100 spy
- `tests/playtest_province_dev.gd` — estate, road, mine, town
- `tests/playtest_allied_defence.gd` — call to arms, join, a battle it did not start
- `test_mobile_layout.gd`, `map_fixture.gd`, `civilian_fixture.gd` — geometry, worlds

## Coverage gaps / next targets

- Mid-game treasury edges; save/load into advanced states
- AI spycraft against the human
- Tablet portrait menus
