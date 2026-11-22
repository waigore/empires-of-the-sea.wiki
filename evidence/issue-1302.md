# Evidence — issue #1302

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1302
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1327 (merged, squash `3fef7b14`)
- Platform(s) exercised: headless Godot 4.7.2 on macOS 27.2 (arm64); desktop 1440×900 for the chrome shots

## Expected

An Auto campaign's crown must end with the techs, works and income its rivals
have (option 1 of the issue), and the Auto action log must name the economy
passes the seat spends, in the same shape as its marches and sails.

## Actual (before)

On `main`, the seat's household was switched off: an AFK crown reached the
campaign's end with **0 techs**, **+0 ducats a turn** and a store it never sold.
A twelve-turn probe (`tools/_tmp_auto_compare.gd`, seed 1500, Small chart,
infinite mode) printed the crown's court beside every rival's:

```
--- after turn 12 (before, main 5924916d) ---
  Spain                5000 ducats ·  0 techs ·  2 crews ·   8 regiments ·  121 stock
  England               580 ducats ·  4 techs ·  8 crews ·   3 regiments ·  109 stock
  France               1184 ducats ·  3 techs ·  6 crews ·   5 regiments ·   69 stock
  Portugal              961 ducats ·  4 techs ·  8 crews ·   1 regiments ·   69 stock
  United Provinces      575 ducats ·  3 techs ·  4 crews ·   4 regiments ·   51 stock
  Sweden               2482 ducats ·  8 techs ·  8 crews ·   5 regiments ·   44 stock
```

The crown's purse sat at the floor and never hired, sold or studied.

## Proof

### After

`feat/auto-household` (PR #1327), the same probe and the same seed:

```
--- after turn 12 (after, PR #1327 — merged as `3fef7b14`) ---
  Spain                1155 ducats ·  4 techs ·  9 crews ·   7 regiments ·   55 stock
  England              2014 ducats ·  4 techs ·  8 crews ·   2 regiments ·  122 stock
  France               1100 ducats ·  3 techs ·  6 crews ·   5 regiments ·   69 stock
  Portugal              765 ducats ·  4 techs ·  8 crews ·   1 regiments ·   65 stock
  United Provinces     1163 ducats ·  3 techs ·  4 crews ·   6 regiments ·   34 stock
  Sweden               2453 ducats ·  8 techs ·  7 crews ·   5 regiments ·   44 stock
```

The crown now studies (4 techs by turn 8, as its rivals do), hires crews, sells
its store and sets its runs — its household plays like a rival's, not like a
frozen office.

`playtests/playtest_auto_mode.gd` (seed 1500, twelve seated turns) prints the
log line by line; every turn names the household:

```
turn  2 · 19236 ducats ·  -300 a turn ·  1 techs ·   5 regiments · 0 land plates
    Studies Merchant Companies
    Studies Saw Mill
    Studies Crop Rotation
    Sets 3 runs and 2 work orders
    Hires — Explorer
    Trades at the mart — 2 bids, 3 offers
...
turn  8 · 7911 ducats ·  -300 a turn ·  4 techs ·   5 regiments · 0 land plates
    Studies Sheep Ranching
    Studies Wind Saw Mill
    Sets 2 runs and 3 work orders
    Hires — Explorer
    Trades at the mart — 2 bids, 3 offers
```

### Screenshots

The Auto plate over the chart (seed 1500, three seated turns) prints the newest
household despatches — `Sets 2 runs and 2 work orders`, `Hires — Explorer`,
`Trades at the mart — 2 bids, 1 offer` — beside its marches and sails:

![the Auto plate names the household](images/issue-1302-plate.png)

The LOG seal's sheet (four seated turns) holds the kept log oldest first, with
the studies, the ledger work, the hires and the mart of each turn:

![the whole Auto log](images/issue-1302-sheet.png)

### Logs

```
$ gd-tools test --coverage --timeout 240 --parallel 4 tests/test_auto_mode.gd
28 passed, 0 failed — [OK] All 28 test(s) passed.
$ gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
Patch coverage gate: PASS (93% of 87 changed lines)

$ gd-tools test --timeout 240 --parallel 4 tests/test_ai_observer.gd \
    tests/test_ai_rules.gd tests/test_auto_mode.gd tests/test_battle_rules.gd \
    tests/test_civilian_turn_rules.gd tests/test_market_economy_rules.gd \
    tests/test_mobile_layout.gd
2110 passed, 0 failed

$ godot --headless --path . --script res://tools/e2e_auto.gd   → all asserts passed
$ godot --headless --path . --script res://tools/e2e_smoke.gd  → all asserts passed
$ python3 tools/lint_arch.py                                   → arch-lint OK
```

## Notes

- **Acceptance 1 — the crown ends with its rivals' techs, works and income.**
  The seat's first tick plans the crown's turn through the published economy
  pass and books the orders the player's presses would (`book_orders`); the
  twelve-turn probe reads 4 techs, 9 crews and a working mart against 3–8 techs
  for the rivals, where `main` reads 0 techs and 2 crews.
- **Acceptance 2 — the log names the economy passes.** `MapPlayAuto.describe
  household` words each kind filed — `Studies`, `Recruits`, `Sets … runs and …
  work orders`, `Hires — …`, `Trades/Bids/Offers at the mart` — and a tick that
  files nothing says so; both screenshots above are a live Auto run.
- **Nothing is paid twice.** The seat files orders only; extraction,
  consumption, production and the market clearing stay the crown's own
  `resolve_turn`, asserted in `test_auto_mode` (no consumption, no clearing, no
  harvest leaves the household pass).
- Wiki: [auto-mode](auto-mode) § The crown's household (new), § Pacing,
  § Drawing on the same planners, with [DR-20261122-17](dr-20261122-17) on
  `master`.
