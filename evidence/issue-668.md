# Evidence — issue #668

- Issue: https://github.com/waigore/empires-of-the-sea/issues/668
- PRs: https://github.com/waigore/empires-of-the-sea/pull/679 (merged)
- Platform(s) exercised: Linux desktop (Godot 4.7.2, Vulkan/llvmpipe) 1280x720; phone profile 411x731 rendered from the same scene; touch parity covered by `tests/test_mobile_layout.gd`

## Expected

The college offers a clear path into a full-screen tech-tree modal; every
advance is laid out left to right with readable prerequisite lines; selecting an
advance lights its ancestor path (nodes and edges); the player can set the
research goal from the selection; hover on desktop and tap on touch both show a
short effect description; the chart pans on desktop and mobile. The old TREE
list is no longer the tree view, and the wiki's TREE section is updated.

## What changed

- The college's `TREE` tab is replaced by a **TECH TREE ›** door beside the
  slots heading (the tab strip now carries `AVAILABLE` and `KNOWN` only).
- **THE TECH TREE** is a full-screen sheet on its own canvas layer:
  `TechTreeLayout` (pure) puts each advance in the column of its longest
  prerequisite chain and orders a column by the barycentre of its parents;
  `TechTreeCanvas` draws the right-angle prerequisite roads, owns the selection
  and the pan; `TechTreeNode` paints one advance's medallion, name and standing;
  `TechTreePanel` owns the reading and the goal door.
- Selecting an advance lights its whole ancestor cone — nodes and every edge
  between them — in gold; the reading under the chart prints era, branch, RP
  cost, standing and the catalog's `effect_text`.
- One press of the goal door aims the queue (`ResearchState.goal`) and the same
  door clears it; a hover previews without aiming; a tap selects and reads.
- The chart pans by drag (thumb or held button), wheel, or two fingers; `back`
  sets it aside before the college under it.
- No tech, cost, prerequisite, slot, funding, RP rate, phase, AI decision or
  save key moves.

## Screenshots

Desktop 1280x720 — Safety Lamp aimed: the whole road from the roots is lit gold,
the reading names the effect and the goal door reads **Clear the goal**:

![desktop, Safety Lamp aimed](issue-668-desktop.png)

Phone 411x731 — the same sheet at the phone profile: header, road line, legend,
chart and reading all fit, the chart pans for the rest of the graph:

![phone profile](issue-668-phone.png)

## Logs

```
impact map complete (622 paths)
tier 1: 11 suites — test_ai_rules, test_civilian_turn_rules, test_ledgers,
test_map_lenses, test_map_screen_crown_orders, test_map_view_rules,
test_mobile_layout, test_panel_parts_rules, test_research_rules,
test_town_ledger, test_yarn_plates_rules

gd-tools test --coverage --parallel 4 --timeout 240 … (see CI run on PR #679)

test_research_rules: 142 tests, all passed — including
  test_the_chart_places_every_advance (113 nodes)
  test_selecting_an_advance_lights_its_whole_road (cone + gold ring)
  test_the_reading_names_what_an_advance_grants (effect text, cost, standing)
  test_a_hover_previews_without_aiming
  test_the_chart_aims_the_queue_and_can_clear_it
  test_back_sets_the_chart_aside_before_the_college
  test_every_prerequisite_sits_left_of_its_dependent

e2e smoke: all asserts passed, including
  the college offers the chart
  the chart opens over the college
  the chart places every advance
  a tapped advance reads what it grants
  the reading carries the goal door
  the chart aims the queue at the tapped advance
  the chart closes back to the college

docs lint: 40 docs ≤ 500 words
```

## Notes

- Acceptance: the chart door replaces the TREE list; layout is left to right by
  depth with drawn prerequisite roads; the ancestor path lights; the goal door
  aims and clears; hover and tap both read the effect; the chart pans on both
  profiles; the wiki's TREE section and DR are updated (DR-20261115-15
  supersedes DR-20261115-08).
- A pre-existing `Lambda capture at index 0 was freed` line on the *phone*
  profile appears when a docked ledger opens; it reproduces on the economy
  ledger and the muster roll, which this change does not touch.
