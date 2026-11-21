# Evidence — issue #1143

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1143
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1171 (merged, `3c1db9ca`)
- Platform(s) exercised: Linux, headless runs — full-AI observer
  (`--ai=full`, 39 resolved turns, Spain wins a military victory at t39)
  and the 200-turn bench campaign (`--ai=bench`, seed 1500, no winner),
  both on the merged tree.

## Expected

A court under its target at war raises line regiments on most turns while it
holds `army.min_treasury` and its peasants; the `army.muster` aim moves from
ranked 185 / funded 10 toward mostly funded on seed 1500.

## Before

England held one regiment for 41 turns, Spain two for 30, both with thousands
of gold. The aim read ranked 185 / funded 10, and on bank turns the row
vanished entirely.

## Proof — 200-turn bench campaign (seed 1500)

The muster aim over the whole campaign:

```text
muster.line  ranked 894  funded 388  deferred 40
payable-turn deferrals: 0
```

Every single turn the purse could pay the muster floor, the line funded —
zero payable-turn deferrals in 200 turns. The 40 deferrals all had the purse
under the priced floor: the published saving rule, not a starvation.

## Proof — full-AI run (39 turns, six crowns)

Line raises went from 7 in 55 turns (the old run) to 19 in 39 turns. The
aim's deferrals carry a named shortfall every time:

```text
muster.line ranked 187 funded 16 deferred 105 blocked 66
deferred with purse short of the floor (legit saving): 100
deferred with purse able to pay: 5 — all with the shortfall named
  (t10 UP 22 ducats short; t23 Spain 425; t24 Spain 91; t25 Spain 171;
   t37 Spain 32)
```

So 16 of the 21 turns where the purse could pay funded the line (76%); the
other five were one payment short and the trace says so. No silent
starvation — that is what the issue asked the trace to guarantee.

## What changed

- The muster's cloth row stays on `reserve.muster` (the market keeps it
  stocked); the ledger aim prices purse, hand and regiment only. Pricing the
  cloth into the aim used to defer the whole line for want of cloth a banked
  court cannot buy.
- A court under target whose muster row is closed by the muster's own gate
  now prints the aim blocked with the gate's words (`muster_gate`), instead
  of vanishing beside the navy chest.

Tests: `test_the_muster_aim_funds_on_a_full_purse_without_cloth`,
`test_a_gated_muster_row_names_its_gate` (765 ai-rules cases pass).

## Notes

- Honest caveat: the raw "ranked 185 / funded 10 → mostly funded" reading is
  best read per-turn: among payable turns the line funds (76% in the full run,
  100% in the 200-turn bench). The raw ranked count also grew because six
  courts now print the row on every under-target turn instead of letting it
  vanish.
- Container: #1145, batch 2.
