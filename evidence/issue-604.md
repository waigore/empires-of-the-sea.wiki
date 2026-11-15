# Evidence — issue #604

- Issue: https://github.com/waigore/empires-of-the-sea/issues/604
  (Container 2 — memory and endgame push; prerequisite "#603's escalation
  policy to land" met: #616 merged, the low-water stall #765 merged)
- PRs: https://github.com/waigore/empires-of-the-sea/pull/631 (the victory
  press reaches the war aim, merged), https://github.com/waigore/empires-of-the-sea/pull/696
  (the order-level proof, merged); the refusal leg shipped with the peace
  cooldown (DR-20261115-01, merged main)
- Platform(s) exercised: headless Godot 4.7.2, `tools/ai_vs_ai.gd --ai=full`,
  seed 1500 / Standard / 200 turns (2026-11-16 tree).

## Expected (the container's gate)

- No court spends dozens of turns on identical refused offers.
- A court at `near`/`at_bar` with a rival holding the provinces it needs
  scores a war aim above 0 and declares — or the ledger records why.
- Success metric: at least one campaign resolves a winner on seed 1500 /
  Standard / 200 turns.

## Proof

- **Sub-issue #601** — closed `resolved`; its own evidence page records the
  planner-level proof (the press turns a 25 desire into a 55 declaration) and
  the ledger reading ([evidence/issue-601](issue-601)).
- **Sub-issue #581** — closed; the refused-offer leg is the escalating peace
  wait: every refusal doubles the next interval up to the registry's cap
  (DR-20261115-01, `AiDiplomacyPlanner._peace_cooldown`), so an identical
  refused offer is re-asked at 1, 2, 4, 8… turns, not every cooldown turn.
- **Fresh full-AI measurement (2026-11-16, current main):** the campaign
  resolves a winner — *France wins a military victory on turn 199* — with
  75 peace offers across five courts over 200 turns (~12 per court, no
  dozens-of-identical-refusals loop) and the `war.declare` rows riding the
  press (war window t2..t199).

## Notes

- The container order's named dependency ("#603's escalation policy to land")
  is met; Container 1's own gate clause (the reinforce rows) stays open on the
  food/income decision [#766](https://github.com/waigore/empires-of-the-sea/issues/766).
- Awaiting verification per the review flow.
