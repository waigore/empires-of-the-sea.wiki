# Evidence — issue #474

- Issue: https://github.com/waigore/empires-of-the-sea/issues/474
- PRs: https://github.com/waigore/empires-of-the-sea/pull/535 (merged)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

- A court whose seat moves keeps mustering: the Home Army follows the capital.
- A court at war and under target keeps the material row of the line it can pay.
- `reinforce` traces stay non-zero after the opening war.

## Proof

- `AiArmyReinforce.recall_target(home_province, capital)` — the pure decision,
  -1 when the garrison already stands at its seat.
- `MapPlayArmyAi._recall` — the Home Army is the seat's garrison and the rules
  never let it march (`ArmyMovement.can_move` refuses it), so a moved seat
  **re-forms** it at the new capital, clears `moved`, traces `kind: "recall"`
  with the old province, and the muster prices its regiment the same turn.
  Before: `if home == null or home.province != capital: return false` froze the
  court for the rest of the campaign (France, 160 turns).
- Material row: `AiArmyReinforce.saving_type` / `muster_reserve` hold the inputs
  of the pattern the court is saving for, so 0 fabric no longer blocks England.
- Tests: `test_a_moved_seat_recalls_the_home_army`,
  `test_the_recall_marches_the_home_army_to_the_new_seat`; 242 impacted tests,
  patch coverage 81 %, ai-bench 3808.69 unchanged.

## Not closed by this PR

The purse deadlock — a court holding ~300 ducats against a 2,400 muster with no
income while it saves — is #489; see `evidence/issue-489`.
