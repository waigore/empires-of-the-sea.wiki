# Evidence — issue #1164

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1164
- PR: feat/realm-views (this run's fix PR)
- Platform(s) exercised: macOS desktop (Godot 4.7.2, 1400×900 plate), phone
  layout (430×880 plate), headless suite (`gd-tools test`, 2024 tests across the
  impacted suites), headless e2e smoke (296 asserts) and auto, and the opt-in
  drive `playtests/playtest_raise_line.gd` (32 checks).

## Expected

From the issue: **THE CROWN'S PROVINCES** becomes a first-class **Realm** screen
with three toggleable views (Economy, Defence, Connectivity); Towns / Walls /
Hospitals fold into those views and their separate sheets and doors go; the Old
World / New World switch leaves the bar for the map's top-left corner, smaller.

The three readings are defined so no figure is invented: economic output is the
harvest at today's sell price, the defence figure is the battle's own defender
terms (garrison × dominant terrain + emplaced battery), and connectivity is
owned-land province hops from the seat with the crown-road and same-chart flags.
Design record: [DR-20261120-12](dr-20261120-12).

## Proof

### The screen (desktop, 1400×900)

| View | Shot |
|---|---|
| Economy — estates, developed, room to raise, units, value at today's sell | ![economy](issue-1164-economy.png) |
| Defence — one figure, its terms, the lens's band | ![defence](issue-1164-defence.png) |
| Connectivity — hops, crown road, the seat's chart | ![connectivity](issue-1164-connectivity.png) |

Three chip rows read `CHART · VIEW · ORDER`; the count line names the view and
the order it is printed in (`Defence, ordered by figure.`).

### The screen (phone, 430×880)

| View | Shot |
|---|---|
| Economy | ![phone economy](issue-1164-phone-economy.png) |
| Defence | ![phone defence](issue-1164-phone-defence.png) |

### The chrome move

![the chart pill on the map](issue-1164-map-phone.png)

`REALM` is the bar's first command seal; the chart pill (`OLD`) sits on the
map's own top-left corner, under the cartouche and clear of the phone's news
lane, which the layout now starts below it.

### What the readings say (from the shots)

- Madrid (the seat): `5 estates · 4 developed · 1 to raise`,
  `8 units gathered · 400 ducats at today's sell · 8 farm`.
- Madrid (defence): `Defence 32`, `Town 4 · 21 strength ×1.00 plains`,
  `Fort 1 Wood · 1 guns emplaced`, chip `WALLED`.
- Every other holding reads `OPEN`, 0 strength, its own ground
  (`×1.10 scrub forest`, `×1.15 hills`, `×1.05 desert`) — the battle's own
  `TERRAIN_DEFENCE` multipliers, not a second table.

### The suite

| Case | Proves |
|---|---|
| `test_ledgers.test_the_realm_reads_three_views_over_one_holding` | the three readings off one fixture: developed/headroom, value at the sell price, the figure from strength × multiplier + battery, hops 0 at the seat |
| `test_ledgers.test_a_cut_off_overseas_province_reads_no_road_and_no_hops` | an overseas holding reads no crown road, `-1` hops and the other chart |
| `test_ledgers.test_the_economy_view_orders_by_value_and_by_kind` | ordering by total value and by one resource kind |
| `test_ledgers.test_the_painted_rows_keep_the_chosen_order` | the order survives grouping (the row is painted sorted) |
| `test_ledgers.test_connectivity_orders_near_first_and_unreached_last` | hops asc, an unreached province last |
| `test_mobile_layout.test_the_chart_pill_goes_inert_with_a_single_region` | the pill stands on the chart (below the bar, at the left corner), stays small, and is inert on a one-chart world |
| e2e smoke `smoke_sheets._province_ledger` | the seal opens the realm on the live screen; the economy view prices the harvest, the defence view prints the figure and the town, the connectivity view reads the seat |

### The drive

`playtests/playtest_raise_line.gd` (rewritten for this change, 32 checks, 0
failures) opens the realm on a live chart, reads the seat on all three views,
presses the province dossier's **Upgrade Town** order (`Builder raises the town
of Hull to level 2.` — one Builder on the step) and then holds the estates card
to the line under its press (`Raised 2 of 11 estates. The next waits: No idle
Builder musters…`).

### Wiki alignment (revision)

The first pass left three live rules pages describing the removed sheets as
current product. They now read the realm instead:

- [combat](combat) § Regiment condition — the ward is read on the **Defence**
  view (`Hospital 2`), the dossier's ward order is the one press.
- [siege-mechanics](siege-mechanics) § Fort Levels — the fort, its guns and the
  ground are read on the **Defence** row, the dossier's fort order is the one
  press.
- [extraction-and-improvements](extraction-and-improvements) § Town
  manufacturing bonus — the estates and their **economic output**
  (`Σ output × WorldMarket.sell_price`) are read on the **Economy** view; the
  town level and its raise sit on the Defence row and the dossier's
  `upgrade_town` order, with a new acceptance criterion stating it.
- [civilian-units](civilian-units) § One press files what the realm can raise —
  the towns / walls / wards batches went with their sheets; the estates ledger
  keeps the one **Raise all ready (n)** press and the realm sheet raises
  nothing.

Historical records ([DR-20261115-12](dr-20261115-12),
[DR-20261116-01](dr-20261116-01), [DR-20261116-02](dr-20261116-02),
[design-changelog](design-changelog)) keep their own wording, as a record of
what shipped then; [DR-20261120-12](dr-20261120-12) supersedes them.

### Removed

`TOWN / WALL / HOSPITAL` sheets and their map hooks are gone; `B` and `V` no
longer open anything; the province dossier's own orders are the one raise path.
`tools/lint_arch.py` (P3 size and reach bars) and `tools/lint_docs_words.py`
are green on the branch.
