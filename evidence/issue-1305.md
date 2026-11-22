# Evidence — issue #1305

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1305
- PRs: [#1316](https://github.com/waigore/empires-of-the-sea/pull/1316) (merged 2026-11-22, squash `1434403d`), [#1322](https://github.com/waigore/empires-of-the-sea/pull/1322) (merged 2026-11-22 — the spy note and the aid refusal)
- Platform(s) exercised: macOS arm64, Godot 4.7.2 headless probe of the four
  surfaces at one 40,000-ducat purse; suites `test_generated_world_rules`,
  `test_research_rules`, `test_economy_screen`, `test_panel_parts_rules`,
  `test_civilian_turn_rules`, `test_diplomacy_rules`, `test_market_economy_rules`,
  `test_ledgers` (all green); the follow-up PR's tier-1 set green again.

## Expected

From the issue: one currency, one spelling, one number format — "ducats" in
thousands (`40,000`) everywhere a crown is asked to pay or is told what it
holds. Every money figure in the game prints with thousands separators.

## Proof

### Before (the issue's table)

| Where | Text |
|-------|------|
| Bar plaque | `40,000` |
| College summary | `40000 ducats` |
| Court header | `£40,000` |
| Hire / spy rows | `1,000 cash + 2 paper`, `2,000 cash and 4 paper` |

| Where | Text now |
|-------|----------|
| Bar plaque | `40,000` under its `TREASURY` caption; tooltip `Treasury 40,000 ducats · +123 per turn` |
| College summary | `3 slots · 0 at study · 40,000 ducats · 45 techs known` |
| Court header | `21 courts in contact  ·  treasury 40,000 ducats` |
| Hire / spy rows | `1,000 ducats + 2 paper`, `2,000 ducats and 4 paper` |

### After (headless probe on the patched tree)

```
bar plaque:      40,000
bar tooltip:     Treasury 40,000 ducats · +123 per turn before the auction
college:         3 slots · 0 at study · 40,000 ducats · 0 techs known
court header:    21 courts in contact  ·  treasury 40,000 ducats
hire row:        1,000 ducats + 2 paper
spy note:        Train one at the capital — 2,000 ducats and 4 paper
market press:    Bid ×3  ·  19,500 ducats
worker row:      Recruit 1,000 ducats · Paper ×10
ledger summary:  20,000 ducats   ·   labour 0 / 6   ·   food need 6   ·   strikes 0
battle line:      — 19,500 ducats spent
gift press:      Grant Aid · 2,000 ducats
land deed:       750 ducats
```

One word (ducats), one grouping (thousands), one formatter
(`MoneyText.ducats`). `£` and `cash` leave the player-facing text; the wiki's
live rules pages say ducats too ([DR-20261122-13](dr-20261122-09)).

### Suites

```
[x] test_generated_world_rules ... test_the_crowns_money_reads_one_way_everywhere
[x] test_research_rules ......... test_the_college_head_groups_the_purse_in_ducats
[x] test_economy_screen ......... the worker row's grouped price
[x] test_panel_parts_rules ...... the worker row's grouped price
[x] test_ledgers ............... the empty spy network prices the hire in ducats
[x] test_diplomacy_rules ....... the aid refusal names its 1,000-ducat step
```

## Notes

The bar plaque keeps the bare grouped number under its `TREASURY` caption (74 px
wide, and the caption already names the purse); the word lives in its tooltip.
The word was a product call — the wiki used "cash", "ducats" and "pounds" on
different pages — so the pages are aligned with the game rather than the other
way round. No price, floor, order, gate or save key changed.
