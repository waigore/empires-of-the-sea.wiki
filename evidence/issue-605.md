# Evidence — issue #605 (Container 3: under-use — coverage harness, then the stranded features)

- Issue: https://github.com/waigore/empires-of-the-sea/issues/605
- Sub-issues covered: #530 (trade garrison), #602 (stranded Explorer), #484 (a hull
  never laid). Siblings' container: #603 (Container 1) — see the residue note below.
- PRs: https://github.com/waigore/empires-of-the-sea/pull/743 (the coverage
  checklist, the observer readings, the ai-bench re-bind — merged);
  https://github.com/waigore/empires-of-the-sea/pull/737 (the published market the
  yard's chest was starving on: #730 / DR-20261115-18 — merged)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2, `tools/ai_vs_ai.gd
  --ai=full` (six planning crowns, no human seat), seed 1500 and seed 1501,
  Standard map, 200-turn cap.

## Expected (the container gate)

1. The harness reports every shipped rival rule it knows about with an
   exercised / never-exercised reading; no **major** rule sits at
   never-exercised.
2. 200-turn full-AI: at least one court's hull count rises (**a warship laid**),
   cargo capacity > 0 on most turns for every court with hulls, and a New World
   province founded by a court other than France.
3. Success metric: the signed ai-bench score at or above the committed report,
   with the coverage suite green.

## Proof

### 1. The checklist (`AiCoverage`) — item 1

`tools/ai_vs_ai.gd` prints it after every run (21 rules, count / crowns / turn
window, plus the ledger's ranked-vs-funded reading for rules the ledger prices):

```text
COVERAGE — shipped rule → order row
       rule              row          count  crowns  window
ok     war.declare       war            163     4/6  t2..t200
ok     peace.offer       peace          158     6/6  t7..t200
ok     treaty.overture   treaty         100     6/6  t2..t201
ok     trade.terms       trade            3     2/6  t5..t7
ok     army.muster       reinforce       15     5/6  t2..t9      aim ranked 1186, funded 0
gated  army.hospital     hospital         0     0/6  —           a worn field army on own ground with a working stock (twice the train's price)
ok     land.march        march           29     5/6  t4..t180
ok     land.assault      attack          99     6/6  t2..t181
ok     land.split        split           16     6/6  t2..t156
ok     navy.sortie       sortie           4     2/6  t7..t108
ok     navy.pursue       pursue          12     5/6  t2..t130
ok     navy.home         home             8     5/6  t2..t114
ok     navy.launch       build            2     2/6  t8..t93     aim ranked 699, funded 2
ok     cargo.route       cargo           17     6/6  t3..t109
ok     colonise.voyage   voyage          59     6/6  t2..t161
ok     colonise.land     colony           7     6/6  t6..t114
ok     invade.landing    invade          51     5/6  t8..t161
ok     economy.production production     497     6/6  t2..t201
ok     economy.work      work           345     6/6  t2..t201
ok     civilian.hire     recruit         43     6/6  t2..t125
ok     civilian.train    train           27     6/6  t2..t153
Exercised 20 of 21 · never-exercised major 0
Ranked but never funded: army.muster
```

(seed 1501, Standard, 200 turns, 315.1 s — inside the 420 s budget.)

`army.hospital` is the one zero: a **policy-gated** row, not a defect — the
court pitch is conditional on a worn field army on its own ground **and** a
working stock twice the train's price, which the measured courts never hold
(#676 clause 4). It prints its gate beside the reading rather than failing the
run. `army.muster` still ranks and never funds — Container 1's residue
(#474/#489), named by the checklist rather than inferred.

### 2. What the scan found, and what it took to clear it (item 2)

The first run of the checklist on seed 1500 named the gap the issue was filed
for, and named its cause one step earlier:

```text
never  navy.launch       build            0     0/6  —           aim ranked 217, funded 0
Exercised 19 of 21 · never-exercised major 1: navy.launch
Ranked but never funded: army.muster, navy.launch
```

`navy.build` was ranked 217 times and funded never: the yard's claim was 5,500
ducats and the purse never reached it. The same run's market trace showed why —
grain ratcheted to 268 (and 1,165 before the market change, 23× base), the
workforce struck, income pinned at ~+9/turn. That is #730/DR-20261115-18 (the
spread reads the whole book; prices cap at 10× base), settled in #737. **No AI
change was needed for the launch itself**: on the fixed economy the same
mechanism pays the yard.

**Seed 1500 now resolves at turn 67** (England, military victory), so its 200-turn
window closes before any court reaches the yard; the checklist says so:

```text
never  navy.launch       build            0     0/6  —           aim ranked 217, funded 0
… England wins a military victory on turn 67.
```

**Seed 1501** (same config, campaign runs the full 200) shows the launch twice,
each followed the next turn by a hull and a fighting hull:

```text
t7  England  goal spend  reserve 5500  navy.build  funded  claim {treasury: 5500}  cost {treasury: 5500}
t8  England  "England lays down a Sloop for the fleet: 5500 ducats against a 5500 chest."
             hulls 5 -> 6, warships 1 -> 2

t92 United Provinces  goal spend  reserve 5500  navy.build  funded  claim {treasury: 5500}
             hulls 0, warships 0
t93 United Provinces  "United Provinces lays down a Sloop for the fleet: 5500 ducats against a 5500 chest."
             hulls 0 -> 1, warships 0 -> 1
```

The United Provinces case is the acceptance's own reproducer: **a court that had
lost every hull laid a warship**, and the trace names the price and the chest
that allowed it.

### 3. Cargo capacity, New World land, and the other two sub-issues

Seed 1501, turns with `TradeCargo.capacity > 0` (a court's home holds at its
seat; baseline for four courts was 2 of 190 before #530):

| court | holds > 0 | hulls min..max | New World provinces at t201 |
|-------|-----------|----------------|------------------------------|
| England | 199 / 200 | 2..6 | 0 |
| United Provinces | 194 / 200 | 0..3 | 0 |
| France | 193 / 200 | 0..3 | 3 |
| Spain | 191 / 200 | 0..3 | **17** |
| Sweden | 190 / 200 | 0..4 | 0 |
| Portugal | 89 / 200 | 0..4 | 0 |

- **#530 (cargo capacity):** every court that holds hulls reads capacity > 0 on
  ~190 of 200 turns; Portugal's 89 are the turns it *had* hulls (its squadron is
  destroyed at t21, so capacity 0 is a rule, not a stranding). The station
  release still names itself in the trace: "gives up its station to keep its
  holds home."
- **#602 (stranded Explorer):** colony landings on t6..t114 across all six
  courts and 59 voyage orders on t2..t161 — a court whose Explorer is ashore
  keeps sailing (fixed in #687; the checklist now proves it stays exercised).
- **#484 (a hull laid):** §2 above.

### 4. Bench (item 3)

`reports/ai-bench/731-coverage-checklist.json` (signed, `hills verify` OK):
**score 1,814.09 · provinces 16 · forces 8 · funded 58.01%** (guard floor 58.0),
200 resolved turns, seed 1500, Standard, `ai=bench`.

The score sits on the re-bound floor because the **published economy** moved
under the same AI surface: #737 (DR-20261115-18) stopped prices ratcheting to
23× base, and the previous 1,852.78 floor was measured on the pre-change
economy. This PR changes no AI behaviour — `AiCoverage` is called only by the
debug harness, and the observer additions (`warships`, `market`) are reads. Proven
by measuring `origin/main` **without** this PR on the same hill: score 1,814.09,
provinces 16, forces 8, funded 58.01 — identical to the report, so the whole
1,852.78 → 1,814.09 move is the published economy.

## Reproduce

```bash
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
  --turns=200 --seed=1501 --size=1 --ai=full --out=user://cov
python tools/sync_ai_mainline.py && hills eval . -H ai-bench \
  -o reports/ai-bench/731-coverage-checklist.json
```

## Residue (named, not hidden)

- `army.muster` ranks and never funds: the muster chest is still out of reach on
  the measured economy — Container 1 (#603 / #474 / #489), not this container.
- `army.hospital` stays policy-gated while courts keep no working stock.
- Seed 1500's campaign resolving at t67 means its window cannot show a
  post-opening hull launch; seed 1501 carries that evidence.
