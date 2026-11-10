# Playtest Learnings


## Lessons

- Prefer hard-to-reach branches; this pass: province development over turns.
- `forge_playtest` cannot drive this turn-based map; use a drive.
- **Per-turn passes belong to rules state, not the view:** `visibility_by_region` is truth; `play.visibility` only repaints.
- **Loss fields name the side that lost:** `defender_lost` is damage inflicted, `attacker_lost` the actor's cost.
- **A Quick Battle report's `plan` is the attacker's**; a defender's is `defender_plan`.
- **A plate covers the court:** a despatch raised under a battle plate expires unread; hold it.
- **The rules mint armies the layer never saw** (a reformed garrison); a prune-only layer leaves it untappable.
- **A share spent is not a share shown:** a clear-on-use field must survive the repaint.
- A dossier promises only what the standing buys.
- A drive ending a real turn must answer the consent decisions it raises.
- **A crown link is live state, not setup data:** `road_paths` is setup-only; read `LandConnectivity.province_link`.
- **Measure the gap, not the verdict:** "no road to the crown" says nothing at nine tiles.
- Advanced starts give every court one tech list; a spy share needs a rival ledger.
- Hover hints are invisible on touch: an opening tap needs a toast.
- Phone budget ~411 points; compact pages; pin action rows — a ScrollContainer misses button drags.
- Android back reaches every node: defer swaps a frame.

## Harness inventory

- `tests/playtest_new_world.gd` — New World loop
- `tests/playtest_quick_battle.gd` — attack, siege, defend
- `tests/playtest_combat_chain.gd` — chain, capture, AI-turn and two-attacker defence
- `tests/playtest_espionage.gd` — turn-100 spy
- `tests/playtest_province_dev.gd` — multi-turn estate, road link, mine, town
- `test_mobile_layout.gd`, `map_fixture.gd`, `civilian_fixture.gd` — geometry, worlds

## Coverage gaps / next targets

- Mid-game treasury edges; save/load into advanced states
- AI spycraft against the human
- Allied defence: a call to arms in a battle the player did not start
- Tablet portrait menus
