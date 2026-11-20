# Evidence — issue #1143

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1143
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1171 (squashed into
  main as 3c1db9ca, report commit 27411d1c)
- Platform(s) exercised: Linux, headless full-AI observer

## Expected

A full-AI 60-turn run shows a court under its target at war raising line
regiments on most turns while it holds `army.min_treasury` and its peasants;
`army.muster` aim reading moves from ranked 185 / funded 10 to mostly funded
on the same seed.

## Before

England sat at one regiment for 41 turns and Spain at two for 30, both with
thousands of gold and their peasant floor intact:

```text
England: 8 regiments t5 → 3 t14 → 1 from t16, never above 2 after t20
  (33 of the last 42 turns at exactly 1). Purse 402–14,190.
Spain: 6 → 4 (t10) → 2 at t19, 2 for 30 turns to t48. Purse up to 7,160.
Coverage: army.muster ranked 185, funded 10 (5%)
```

In the turns the court banked for a hull chest the row disappeared entirely:
England's `muster.line` was absent t48–t54, while `navy.build` deferred
against a 5,500 hull chest. The aim's cost priced the pattern's whole material
row beside the purse, so a store short of cloth deferred the whole line for
want of cloth a banked court cannot buy (the market holds feedstock bids
behind the chest).

## Proof

- The muster's cloth need leaves the ledger aim's cost: the row stays on
  `reserve.muster` — the ranked claim the market keeps stocked — and the
  muster's own gate still refuses a raise the stores cannot pay (#474's
  planner-side check is untouched), so a funded aim is never a false 'raised'
  reading.
- A court standing under its target whose muster row is closed by the muster's
  own gate now prints the aim, blocked with the gate's words (`muster_gate`
  read by `AiArmyReinforce.absent_reason`: the labour floor, or no line
  pattern its techs open), instead of vanishing beside the navy chest. At
  target the row is genuinely quiet.

Tests (`tests/test_ai_rules.gd`):

- `test_the_muster_aim_funds_on_a_full_purse_without_cloth` — the aim funds on
  a full purse; the cloth row is reserve.muster's claim.
- `test_a_gated_muster_row_names_its_gate` — a gated row stays printed with
  its gate; at target the muster is quiet.

All 762 ai-rules cases pass; arch-lint green. Signed hills report green on the
merged tree: `funded_pct` moved 50.075 → 50.15 and score 3304.53 ≥ baseline
3095.01, provinces 29 ≥ 27.

## Notes

- Container: #1145, batch 2. Hard dependency #1126 (the dead hull chest) was
  closed first by #1146; #1135 sequenced after this one (the bank waits on the
  line it rebuilds).
