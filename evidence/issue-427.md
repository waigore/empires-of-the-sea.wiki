# Evidence — issue #427

- Issue: https://github.com/waigore/empires-of-the-sea/issues/427
- PRs: https://github.com/waigore/empires-of-the-sea/pull/437 (merged),
  https://github.com/waigore/empires-of-the-sea/pull/439 (legibility follow-up)
- Platform(s) exercised: macOS arm64, Godot 4.7.2 — the shared desktop/mobile
  core path (no platform code touched). Overlay plate captured at desktop size
  (1280×720) and at phone-plate size (390×240).

## Expected

Every playable regiment type has its own battle miniature, all in one period
style; different types are distinguishable at a glance on the plate in both
the Battle Simulator and live Quick Battle; the field clearly labels the
regiment types so it is obvious who is fighting what; labels are readable on
desktop and mobile with no hover-only UX.

## Proof

### Every type has its own miniature

29 miniatures, one per `RegimentCatalog` id, painted by
`tools/art/regiment_miniatures.py` on one palette, one key light, one ink edge
and one scale (a gun draws lower than a man, a rider taller):

![the 29 regiment miniatures](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-427-miniatures.png)

### The line stands in type blocks and is named under itself

Simulator plate, tall (532×600): the attacker's line reads
"Culverin · 2 Guards · Knights / 2 Musketeers · 2 Pikemen", the garrison's
"2 Bowmen · Field Artillery / 2 Halberdiers · Hussars / Siege Guns" — in the
order the blocks stand, so each block answers a named type.

![simulator plate with named lines](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-427-plate-sim.png)

The same field in the live Quick Battle overlay (1280×720, aftermath): the
attacker keeps "Guards · Musketeers", the garrison "Culverin · Musketeers",
each on a dark nameplate that reads over grass, haze and sunlit stone.

![quick battle overlay](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-427-quick-battle.png)

Live simulator screen (Town streets, stone fort): the garrison's named line on
the wall, the attacker's in the field.

![battle simulator screen](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-427-simulator.png)

### Mobile plate

Phone-width plate (390×240): both nameplates stay inside the frame, wrap
instead of running into each other, and stay legible with no hover.

![phone-width plate](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-427-phone.png)

### Logs

Tier-1 suites (impacted) with coverage, full suite, e2e smoke, arch-lint,
docs-lint and the patch-coverage gate:

```text
$ gd-tools test --coverage --parallel 4 --timeout 240 \
    tests/test_quick_battle_overlay.gd tests/test_land_battle_rules.gd
[OK] All 230 test(s) passed.

$ gd-tools test --parallel 4 --timeout 240          # full suite, local
[OK] All 3099 test(s) passed.

$ godot --headless --path . --script res://tools/e2e_smoke.gd
e2e_smoke: all asserts passed

$ python3 tools/lint_arch.py --require-rules-tests
arch-lint OK (RUB-P3-01…05).

$ python3 tools/lint_docs_words.py
All 35 docs ≤ 500 words.

$ gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
scripts/ui/battle_plate.gd          3/3   (100%)
scripts/ui/quick_battle_field.gd    8/9   (89%)
scripts/ui/regiment_miniatures.gd 101/115 (88%)
Patch coverage gate: PASS (88% vs 80% required)

$ python3 tools/select_impacted_tests.py --base origin/main
tests/test_land_battle_rules.gd
tests/test_map_canvas.gd
tests/test_quick_battle_overlay.gd
tests/test_yarn_plates_rules.gd
```

## Notes

- **Art:** 29 sprites under `assets/art/battle/regiments/`; `KITS` in the
  generator gives each type its body (foot / horse / gun), headgear, coat and
  arm, so no two share a silhouette. Sprites are painted on one scale, so a gun
  draws lower than a man; faction colour remains a view tint.
- **Plate:** `BattlePlate.draw_soldier` draws the type's miniature;
  `QuickBattleField` groups the line by type and prints the composition under
  it. Both surfaces share the one view, so the simulator and the live plate
  behave alike.
- **Labels:** `RegimentMiniatures.caption` reads the types from the battle
  record's own condition entries, so the plate still only paints the record
  (REQ-P2-03). Rows wrap to two on the map overlay and three on the tall
  simulator, and elide rather than overrun the other side's caption.
- **Wiki follow-up:** [quick-battle](https://github.com/waigore/empires-of-the-sea/wiki/quick-battle)
  § the plate now documents the per-type miniatures and the named line,
  cross-linked to [military-units](https://github.com/waigore/empires-of-the-sea/wiki/military-units).
- **Rules:** untouched — no resolver, `BattleScenario` or catalog change.
