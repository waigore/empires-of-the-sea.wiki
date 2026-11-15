# Evidence — issue #671

- Issue: https://github.com/waigore/empires-of-the-sea/issues/671
- PRs: https://github.com/waigore/empires-of-the-sea/pull/683 (merged — the fix)
  · https://github.com/waigore/empires-of-the-sea/pull/684 (closed, superseded by #683)
- Platform(s) exercised: desktop sheet (1200×900) and phone sheet (420×1000),
  Godot 4.7.2 headless + virtual display; no physical device this run.

## Expected

From the issue: a resource row that is **ours**, **level ≥ 1** and **not connected**
offers a **Build road** control on the province dossier, desktop and mobile. Pressing
it assigns a vacant Engineer to the shortest owned-land road that links the estate,
and the estate is linked when the work completes (or the progress is visible). The
control is absent or disabled with a clear reason when the estate is linked, foreign,
no idle Engineer musters, or no legal path exists. No rules change and no wiki change.

## Proof

### Screenshots

Phone sheet, no idle Engineer — the control is offered but greyed:

![Build road greyed with no idle Engineer](images/issue-671-phone-no-engineer.png)

Phone sheet, one idle Engineer — the control is live:

![Build road live with an idle Engineer](images/issue-671-phone-engineer-idle.png)

Desktop sheet:

![Build road on the atlas dossier](images/issue-671-desktop-engineer-idle.png)

### Logs

The plan the row prints, from the same fixture used for the screenshots (a level-2
timber estate two tiles off the crown network):

```text
row (0, 2) level 0 plan {  }                    # bare tile: no Build road, it has no yield to lose
row (2, 1) level 2 plan { "needed": true, "gap": 2, "route": [(1, 0), (2, 0)],
                         "engineer": false,
                         "reason": "No idle Engineer musters — train one at the capital." }
```

Suites on `main` at `d5a5c53` (`#683`):

```text
gd-tools test tests/test_road_works_rules.gd tests/test_panel_parts_rules.gd \
  tests/test_mobile_layout.gd
134 passed, 0 failed                                    (37.9 s, 3 suites)
```

## Notes

- **Acceptance 1 — offered on desktop and mobile.** The row's `Build road` sits on
  the same estate line that already prints `no road`; `ProvinceResources` sizes it
  30 px on the atlas sheet and 40 px on a phone sheet (`HudLayout.is_compact`), so it
  is a thumb target in both (`REQ-P1-05`, `REQ-P1-07`).
- **Acceptance 2 — the Engineer and the link.** `RoadWorks.dispatch` sends the nearest
  idle Engineer onto the first tile of the shortest owned-land route (one order per
  tile, one turn each) and the toast reads "lays the first of N road tiles" or "lays
  the last road tile — linked next turn". The estate yields the turn the last tile
  completes; `test_road_works_rules` covers the empty and multi-tile routes, and the
  dossier reads its gap from the same BFS the crown-road lens draws for a province
  town, so the two readings cannot disagree (`REQ-P3-02`).
- **Acceptance 3 — absent or disabled with a reason.** A linked estate, a foreign
  one and a bare one carry no control at all (`RoadWorks.plan` returns
  `needed: false`); a missing Engineer or a missing owned-land route greys the button
  with the plan's own reason (`REQ-P2-03`). `test_panel_parts_rules` pins both states.
- **Acceptance 4 — rules and wiki unchanged.** Connectivity, the road's cost
  (1 lumber + 1 cast iron, one turn) and the Engineer's `build_road` gate are the
  wiki's own; the change is UI dispatch over `CivilianWork`. The only documentation
  edit is `docs/improvements.md` (repo doc), not a wiki mechanics change.
- **Run note.** A parallel resolve run reached the same reading independently and
  opened #684; #683 merged first, so #684 was closed rather than landed. The
  evidence above is read from `main` at `d5a5c53`, not from the closed branch.
