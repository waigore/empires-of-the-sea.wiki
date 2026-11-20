# Evidence — issue #1127

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1127
- PR: https://github.com/waigore/empires-of-the-sea/pull/1132 (merged)
- Platform(s) exercised: headless Linux desktop build (`tools/ai_vs_ai.gd`)

## Expected

A court whose Explorer lands in the New World still sends the Merchant whose
deeds found the colony. Colonising must not end because the charting unit is
ashore (wiki: civilian-units § Overseas deployment; ai-architecture
§ Colonisation voyages; #497, #602).

## Proof

### The voyage itself

Same seed, same first turns, then the claim sails. `tools/ai_vs_ai.gd
--ai=full --turns=200 --seed=1500 --size=1`, `origin/main` `00cfa334` against
this tree (the full trace is in [issue-1127-trace.txt](issue-1127-trace.txt)):

```text
BEFORE  t3  United Provinces musters a Merchant.
        t5  United Provinces's voyage crosses the Passage.
        t6  United Provinces's Explorer lands at Tucapel.
            colonise.new_world blocked (the Explorer is ashore with no crown land)
        t9  — (the Merchant never sails; it waits at the harbour all run)

AFTER   t3  United Provinces musters a Merchant.
        t5  United Provinces's voyage crosses the Passage.
        t6  United Provinces's Merchant boards at Ámsterdam.
            United Provinces's Explorer lands at Tucapel.
        t9  United Provinces's Merchant lands at Tucapel.
```

Every court, `colonise.new_world` blocked "the Explorer is ashore with no crown
land" (court-turns):

| Court | before (`00cfa334`) | after |
|-------|--------------------|-------|
| France | 196 | 11 |
| England | 137 | 45 |
| Spain | 54 | 55 |
| Portugal | 13 | 14 |
| United Provinces | 8 | 10 |
| Sweden | 4 | 4 |

The after column is not zero everywhere because a claim needs a Merchant to
send: five crowns never hire one in this run — the hire reads `at war: no new
crew` (DR-20261116-15) or `the bank holds the purse` (#1059). Those gates are
the published policy, not this fix. United Provinces, the one crown that
already has a Merchant, sails it.

### New World colonies

New World provinces at the end of each run (`world-model`: colonies = owned New
World provinces):

```text
BEFORE  t200, no winner:  United Provinces 1, Spain 5, Sweden 2, France 0,
                          England 0, Portugal 0
AFTER   t57, France wins: France 3, Spain 0, Sweden 2, England 0,
                          Portugal 0, United Provinces 0
```

The after run resolves early (France's military victory at t57), so the two
runs are a comparison of behaviour, not of score: any behaviour change moves
the AI's seeded draws. Every run's New World provinces come from the storm —
no court signs a deed in either run (`deeds 0`), so the deed path that
`civilian-units` § Merchant describes is still the next step for the claim
(see Notes).

### Rule coverage

The full-AI run exercises `colonise.voyage` and `colonise.land` (6/6 crowns
each). `navy.home` / `navy.launch` stay unexercised — that is #1126, not this
issue.

### Suites

```text
tests/test_ai_rules.gd              748 passed
tests/test_civilian_turn_rules.gd   246 passed
tests/test_generated_world_rules    253 passed
tests/test_map_screen.gd            156 passed
(plus test_ai_observer, test_battle_rules, test_diplomacy_rules,
 test_map_view_rules, test_naval_rules, test_panel_parts_rules)
```

New cases: the claim crew boards when the Explorer is ashore; a second claim
does not; the Builder sails for a deed in the New World; the muster holds the
claim crew at the harbour and drops the old "no civilian abroad" gate; the
ledger keeps the expedition alive for a claim still to sail and names the
strand again once it has; the voyage line names the crew that sailed.

### Bench

`hills eval . -H ai-bench` on this tree (`reports/ai-bench/1127-claim-crew.json`):
score **4297.83** (baseline 1904.52), funded **70.94** (floor 58), subject 31
provinces, early win at t101. `python tools/check_ai_bench_report.py` passes.

## Notes

- The crew the next voyage carries is one reading, `VoyageRead.voyage_kind`:
  Builder on crown ground (a purchased deed counts, `holds_ground`), Merchant
  once an Explorer of the court is ashore there, Explorer while nobody has
  landed. The planner boards it and the muster holds it at the harbour, so the
  two cannot name different crews.
- Wiki follow-up done: [ai-architecture](ai-architecture) § Colonisation
  voyages and `docs/ai.md` § Colonisation now name the claim's Merchant.
- Open gap, not this issue: the claim lands but signs no deed in either run
  (`deeds 0`), because the province it reaches is not charted enough for
  `AiMerchantWork.buyable_tiles`, and no rules path turns a deed into a
  province (`world-model` names conquest, purchase or foundation). Until then a
  crown's New World land comes from the storm.
