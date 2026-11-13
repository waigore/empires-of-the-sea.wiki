# Evidence — issue #452

- Issue: https://github.com/waigore/empires-of-the-sea/issues/452
- PRs: https://github.com/waigore/empires-of-the-sea/pull/473 (merged — numeric
  strength, fogged `*`, `???`, observation clock + save), https://github.com/waigore/empires-of-the-sea/pull/478
  (merged — the dossier no longer names an unread rival's hulls)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2 — shared map/dossier code, no
  platform branch touched. Frames captured at desktop size (1280×720, camera
  ×1.4) from the same `MapScreen` the phone layout mounts.

## Expected

Own fleets print their real weighted strength (and hull badge) on the map; no
gold gauge capped at 20. A rival under the crown's fog is drawn but not read:
`*` and no hull badge on the marker, `???` in the dossier. The read comes only
once she has been in view across a turn boundary; leaving view clears it. The
watch rides the save. Own fleets are always read
(wiki: [ships-and-naval § Sighted strength](https://github.com/waigore/empires-of-the-sea/wiki/ships-and-naval),
[fog-and-exploration § Naval strength intel](https://github.com/waigore/empires-of-the-sea/wiki/fog-and-exploration),
DR-20261113-20).

## Proof

Seeded Old World campaign, Spain, turn 1. One United Provinces squadron in the
Canal de la Mancha, brought under the crown's fog on this turn.

### The map marker

![unread: the rival's plate flies * and no hull badge](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-452-map-unread.png)

![read: after the turn boundary the plate prints 8.6 with a 2-hull badge](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-452-map-read.png)

### The fleet dossier

![unread: ??? hulls and ??? strength, no hull pool and no odds](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-452-dossier-unread.png)

![read: 2 ships · 1 Frigate · 1 Carrack, the strength formula and the hull pool](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-452-dossier-read.png)

### The leak #478 closed

#473 shipped the fogged strength line but left the composition line printing the
rival's count, types and upkeep beside it — a hull pool the published rule says
the fogged dossier withholds:

![before: ??? strength next to '2 ships · 1 Frigate · 1 Carrack · upkeep 4 food'](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-452-leak-before.png)

The dossier now prints `??? hulls — the fog has not yet given up her muster.`
until the watch closes (top two dossier frames above).

### Observation clock and save

| Case | Result |
|------|--------|
| first sighting, same turn, repeated refreshes | still unread |
| sighted turn N, still in view at N+1 | read, and read only once |
| seen N, absent at N+1, back at N+2 | read only after a fresh boundary |
| leaves view | read cleared, clock restarted |
| `NavalIntel.to_dict()` → `from_dict()` | same `seen`/`revealed` sets |
| save without a watch (legacy) | resumes with every rival unread |

### Logs

```
$ gd-tools test tests/test_naval_intel.gd tests/test_save_codec.gd tests/test_fleet_orders.gd --parallel 2
Total 80 · Passed 80 · Failed 0 · Skipped 0

$ gd-tools test tests/test_fleet_orders.gd tests/test_naval_intel.gd --parallel 2   (on #478)
Total 67 · Passed 67 · Failed 0 · Skipped 0

$ gd-tools test tests/test_fleet_orders.gd --test test_an_unread_rival_dossier_keeps_her_muster
Total 1 · Passed 1 · Failed 0

$ python tools/lint_arch.py
arch-lint OK (RUB-P3-01…05).

$ gd-tools test tests/test_mobile_layout.gd      (on merged main, phone sheets)
Total 39 · Passed 39 · Failed 0

$ python tools/lint_docs_words.py
All 36 docs ≤ 500 words.
```

## Notes

- Code: `scripts/rules/naval_intel.gd` (the watch), `scripts/rules/naval_strength.gd`
  (`fogged()`), `scripts/map/ship.gd` (`_strength_plate`, hull badge gated on
  `strength_known`), `scripts/map/map_play_fleets.gd` (`refresh_visibility`,
  `strength_read`, `show_dossier`), `scripts/ui/fleet_strength_section.gd`,
  `scripts/ui/fleet_panel.gd` (`_muster_line`), `scripts/save/save_codec.gd`.
- No gold `GAUGE_MAX` bar remains anywhere (`grep GAUGE_MAX scripts ui` is
  empty); the plate prints a whole number at fit zoom and one decimal at the
  closer chart.
- Zone odds weigh only read squadrons; an unread rival sharing the water leaves
  `This zone: <ours> of ours against a strength not yet read.`
- Wiki follow-up from the issue is done: the rule is published in both pages
  above and in DR-20261113-20, and `docs/fleets.md` carries the player-facing
  wording.
- Mobile: the phone sheet mounts the same `FleetPanel`/`Ship` code; the layout
  suite (39 cases, incl. the fleet dossier dock and selection) passes on the
  merged main. A manual touch pass on a device was not run in this environment.
