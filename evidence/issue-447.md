# Evidence — issue #447

- Issue: https://github.com/waigore/empires-of-the-sea/issues/447
- PRs: [#457](https://github.com/waigore/empires-of-the-sea/pull/457),
  [#466](https://github.com/waigore/empires-of-the-sea/pull/466),
  [#467](https://github.com/waigore/empires-of-the-sea/pull/467),
  [#468](https://github.com/waigore/empires-of-the-sea/pull/468)
- Platform(s) exercised: headless rules suites (desktop + mobile share the same
  resolvers; no new input path)

## Expected

Each fielded Great Power leader's published primary bonus from
[leader-bonuses](leader-bonuses) / [DR-20261113-18](dr-20261113-18) applies in
its resolver; one bonus per key; setup/HUD copy names the real effect.

| leaderKey | Effect |
|-----------|--------|
| `napoleon` | +25% land strength, attacker and defender |
| `gustavus` | +15% land strength when attacking |
| `frederick` | +15% land strength when defending (table / substring) |
| `isabella` | GP–Tribe first contact opens at relation 60.0 |
| `henry` | ship reveal charts one further orthogonal land ring, `fullyVisible` |
| `de_ruyter` | +15% naval combat strength (resolver and dossier odds) |
| `victoria` | funding RP × 1.15, before the spy boost |
| `reserve` / unknown | none |

## Proof

### Where each row lives

| Domain | Code | Suite |
|--------|------|-------|
| Land (both sides / attack / defence) | `ArmyModifiers.modifiers`, `ArmyCommand.medals` | `test_battle_rules`, `test_land_battle_rules` |
| Naval | `NavalCombat._battle`, `NavalStrength.zone` | `test_naval_rules` |
| Fog ring | `VisibilityModel.reveal_sea_zone(zone, extra_rings)` | `test_map_data_rules` |
| Tribe first contact | `TribeContact.apply`, `MapPlayDiplomacy.sync_first_contact` | `test_tribe_contact` |
| Research funding | `ResearchTurn.funded_rp` / `points_for` / `preview` | `test_research_rules` |
| Setup copy | `LeaderCatalog.bonus_label` | `test_tables_rules`, `test_game_setup` |

### Key figures asserted

```text
land        napoleon attack 1.25 / defence 1.25; gustavus attack 1.15 / defence 1.0;
            frederick attack 1.0 / defence 1.15; reserve 1.0
            fallback medals: gustavus attack 2, defence 0; frederick defence 2
naval       one carrack 2.75 → de Ruyter's side 3.1625 (×1.15); a land leader 2.75
fog         ship reveal of the fixture's zone 0: 2 strict coastal tiles → 5 with
            the extra ring; the tile one step further inland stays FOGGED
diplomacy   first contact score 60.0 for the Tribe-lean key, 50.0 otherwise
research    medium funding 300 → funded 345 (×1.15); +15% spy 396;
            + Industrial Funding 20% (shares add) 465; phase without spy 414
labels      every default crown's setup line names its own effect; reserve reads
            "no bonus" (never "no land-combat bonus")
```

### CI

All four PRs ran the tier-1 impacted suites plus the 80% patch-coverage gate in
CI (`tests`, `e2e-smoke`, `docs-lint`, `arch-lint`, `build`). The four PRs are
split only to keep each selection inside the 5-minute tier-1 budget; together
they cover every changed path.

## Notes

- One primary bonus per key: no key adds a second domain; a key without a row in
  a domain leaves it at the published value (asserted for every key).
- Wiki was already updated by DR-20261113-18 (the issue's acceptance asks for no
  further wiki follow-up); this page is the proof record only.
