# Playtest Learnings

Durable summary, rewritten each run; diary holds history.

## Lessons

- Prefer hard-to-reach branches; this pass: espionage at turn 100.
- GameForge `forge_playtest` cannot drive this turn-based map; it injects `addons/gameforge/` and `playtests/` — delete them.
- **Per-turn passes belong to rules state, not the view:** `visibility_by_region` is truth; `play.visibility` only repaints fog.
- **Loss fields name the side that lost:** `defender_lost` is damage inflicted, `attacker_lost` the actor's cost.
- **A Quick Battle report's `plan` is the attacker's**; a defending player's stance is `defender_plan`.
- **A share spent is not a share shown.** A clear-on-use field (`research_boost`) must survive the repaint that displays it, or the ledger names work the panel cannot show.
- A dossier may promise only what the standing buys: no screen without the order, no minor-court share.
- A drive ending a real turn must answer the consent decisions it raises, or the calendar never moves.
- Advanced starts give every court one tech list; a spy share needs a seeded rival ledger.
- Hover hints are invisible on touch: a tap that opens nothing needs a toast.
- Phone budget ~411 points; pages compact, never scroll. A ScrollContainer never sees a drag starting on a button — pin action rows.
- Android back reaches every node: defer page swaps one idle frame.

## Harness inventory

- `tests/playtest_new_world.gd` — New World loop
- `tests/playtest_quick_battle.gd` — attack, siege, defend
- `tests/playtest_combat_chain.gd` — land combat chain
- `tests/playtest_espionage.gd` — turn-100 spy: despatch, presence, share, reports, screen
- `tests/test_mobile_layout.gd` — phone geometry; `map_fixture.gd`, `civilian_fixture.gd` — worlds

## Coverage gaps / next targets

- Mid-game economy / treasury edges; save/load into advanced states
- Player-defends over a full AI turn; multi-attacker recovery
- AI spycraft against the human: toasts, defection ownership
- Tablet portrait menus
