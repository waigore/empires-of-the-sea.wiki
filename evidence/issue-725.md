# Evidence — issue #725

- Issue: https://github.com/waigore/empires-of-the-sea/issues/725
- Sub-issues: [#726](issue-726) shell · [#727](issue-727) drive · [#728](issue-728) edges
- PRs:
  - https://github.com/waigore/empires-of-the-sea/pull/745 — the AI takes the crown's seat, paced and watchable (#726 shell + #727 drive)
  - https://github.com/waigore/empires-of-the-sea/pull/751 — the court is read-only while the AI holds its seat (#726)
  - https://github.com/waigore/empires-of-the-sea/pull/757 — the crown's battles fight quietly while the AI holds its seat (#728)
- Platform(s) exercised: macOS desktop (headless drives + suites, GL screenshots);
  the phone layout is proved at the compact viewport the mobile suite mounts
  (914×411) — no physical device run this pass.

## Expected

Mid-campaign **Auto mode**: a toggle seats the normal AI on the human Great Power
so the player can AFK and watch; snap in/out any time; game-affecting input
blocked while Auto runs; the chart stays pannable and the panels browsable
(read-only); actions paced and logged; Quick Battle and auto-answered consent so
AFK never stalls; saving allowed and a load clears Auto.

## Proof

### The chrome (desktop, 1460×900)

![Auto running: AUTO plaque, pace seal and the crown's action log](issue-725-auto-desktop.png)

- Top centre: the **AUTO** plaque, its state line ("the AI holds your seat") and
  the pace seal beside it (`|| PAUSE` when paused, `1x / 2x / 3x` when running).
- Left rail under the cartouche: the **Auto action log** — "Crews work the
  crown's orders.", "Docks the expedition", "Sails home — Madrid", "Auto declines
  a rival's proposal.", "Boards an army — Madrid".
- The turn's gold door reads **AUTO** and is inert: the driver presses the turn.
- Nothing overlaps: the despatch lane starts below the seat's chrome.

### The prompt (arming and discharging)

![The AUTO plate asking to give the seat back](issue-725-auto-confirm.png)

Pressing the plaque asks first; the confirming verb is `ENABLE` when arming and
`DISABLE` when discharging, and `CANCEL` changes nothing.

### The compact layout (914×411)

![The phone layout: plaque, pace and log](issue-725-auto-phone.png)

The plaque and pace keep 44-point targets; the log drops to its last four lines
at the foot of the chart, between the minimap and the zoom pair.

### The seat actually plays (headless drive)

`playtests/playtest_auto_mode.gd` arms Auto inside a live campaign and spends the
driver's ticks; the crown's own court plans, spends its own purse and never opens
a battle plate:

```text
seed 1500 · crown 0 · Auto mode at 3x
seat held: true · turn 2
turn  2 · 20000 ducats ·   5 regiments · 0 land plates
    Auto — the AI takes the crown's seat after this turn.
    The AI takes the crown's seat.
    Auto declines a rival's proposal.
    Turn 2 — the AI holds the crown's seat.
    Crews work the crown's orders.
    Docks the expedition
    Sails home — Madrid
turn  5 · 20000 ducats ·   5 regiments · 0 land plates
    Crews work the crown's orders.
    Crosses the Passage
turn  6 · 15000 ducats ·   6 regiments · 0 land plates
    Raises a regiment — Madrid
    Lands an army — Tikal
turn  8 ·  5000 ducats ·   8 regiments · 0 land plates
    Raises a regiment — Madrid
    Sails home — Madrid
turn 12 ·  5000 ducats ·   8 regiments · 0 land plates
ended: turn 13 · 5000 ducats · 8 regiments · campaign over: false
```

The treasury falls from 20,000 to 5,000 as the seat pays for its own musters and
expedition — the crown's real ledger, not a shadow one — and no land or sea
plate was ever queued.

### Suites

```text
tests/test_auto_mode.gd            18/18 passed
tests/test_mobile_layout.gd        45/45 passed  (bar geometry, phone + desktop)
tier-1 impacted sets               green on all three PRs (11, 9 and 12 suites)
python tools/lint_arch.py          arch-lint OK
python tools/lint_docs_words.py    all 41 docs ≤ 500 words
```

`test_auto_mode.gd` proves: arming waits for the turn's close and disarm gives
the court back at the next boundary; the pace seal cycles PAUSE → 1× → 2× → 3×;
one tick stages the crown's passes and the turn resolves only once they drain;
the rival passes never plan the crown's seat twice and the seat spends the
crown's own ledger; a waiting call to arms is answered (the alliance honoured,
war on the aggressor), a rival proposal is declined, and the calendar is never
left suspended; no battle plate opens; the chart still selects but raises no
order; the ledger and college raise none either; a save taken during Auto loads
with the seat in hand.

## Notes

- Wiki: [Auto mode](../auto-mode) is new; [game-setup](../game-setup) and
  [quick-battle](../quick-battle) cross-link it.
- The AUTO control rides the chart's top centre rather than the cartouche: the
  measured bar row has no room for another door without stacking (the layout
  suite asserts both geometries).
- The seat keeps the crown's own household (income, works, upkeep) and leaves
  works, studies, trades and war declarations to the player — recorded in the
  wiki's "Drawing on the same planners" section.
