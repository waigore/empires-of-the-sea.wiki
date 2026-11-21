# Evidence — issue #1135

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1135
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1173 (merged,
  `4274ff30`) and https://github.com/waigore/empires-of-the-sea/pull/1199
  (merged, deed-chain follow-up)
- Platform(s) exercised: Linux, headless runs — the 200-turn bench campaign
  (`--ai=bench`, seed 1500, no winner) and the full-AI observer
  (`--ai=full`, 39 resolved turns), both on the merged tree.

## Expected

A court holding the coin for an offer makes it, or the bank names the army
aim it waits on; at least one embassy and one Minor or Tribe deed land in a
200-turn campaign.

## Proof — the bank's face lifted (200-turn bench)

```text
7 embassies accepted:
  t44  England - Guarani    t49  England - Tlaxcala
  t118 Spain   - Denmark    t131 Spain   - Genoa
  t143 Spain   - Denmark    t168 Spain   - Denmark
  t193 Spain   - Denmark
4 of the 7 are by the subject (Spain), and 4 are Minor-Nation embassies —
the deed-chain fix (#1199) opened Minor chains the bank used to shut.
The old run had exactly one embassy in 200 turns.
Banked refusals name the aim: "the court is banking for its army (the host
line X of Y)".
funded_pct moved 50.08 -> 63.68 on the merged tree.
```

## Proof — the full-AI run

Treaty 18 and trade 7 actions across six courts; peace 27 — the one
diplomacy order goes to peaceful offers again instead of only wars.

## Honest gaps

- **No deed has landed in any run.** The last step of the walk is still
  blocked: the merchant costs 2,000 gold **and 4 paper**, and the subject's
  paper stock never reaches 4 sheets in a whole campaign (its works go to
  cloth, lumber and cast iron instead). A hire the purse cannot pay is
  refused by the catalog before the carve-out is reached. Deeds held read 0
  in every run.
- The at-war/banked merchant hire is locked by unit tests only (see
  evidence/issue-1139's notes — same paper gap).
- Status: left on todo. The embassy half and the named-aim half are met; the
  deed half needs the paper gap fixed — a separate follow-up outside this
  issue's six fixes.
