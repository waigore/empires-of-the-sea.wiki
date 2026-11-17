# Evidence — issue #887

- Issue: https://github.com/waigore/empires-of-the-sea/issues/887
- PRs: https://github.com/waigore/empires-of-the-sea/pull/895 (merged — wired the
  mark and the launcher layers) · https://github.com/waigore/empires-of-the-sea/pull/911
  (the painted carrack that replaced the flat mark — **merged**)
- Platform(s) exercised: Linux desktop (Godot 4.7.2 image import and the app
  icon pipeline). **No physical Android device or display server was available
  to this run**, so the launcher layers were verified as rendered assets and
  against the safe-zone geometry, not on a device.

## Expected

A professional app icon depicting a carrack under sail, in the game's Age of
Sail presentation, that reads at launcher sizes; wired as the project icon and
as the Android launcher layers, with the platforms showing it.

## What the first pass shipped, and why it was replaced

PR #895 replaced the geometric placeholder with a **flat vector** ship — cream
sails on navy, thin gold rules. It was wired correctly, but it read as clip art
and did not match the game's own plates: every shell/tech/goods icon is a
painted brass medallion on an espresso field. That inconsistency is what the
owner rejected.

![before: the flat vector mark](images/issue-887-before-flat.png)

## What shipped now

A painted carrack at golden hour inside a thick beveled gold ring, on the same
dark plate as the rest of the UI. Master art
`assets/art/branding/app_icon.png` (1024); the brief sits in
`tools/art/app-icon.md`. `tools/art/app_icon.py` derives every shipped size from
it (project icon, legacy 192 launcher icon, adaptive foreground/background, and
a one-colour themed glyph), so no layer can drift by hand.

![the project icon at 512 px](images/issue-887-icon-512.png)

### It reads at launcher size

48 px, upscaled 8× with nearest-neighbour so the silhouette is judged, not the
interpolation: the hull, three masts and the gold ring still read.

![48 px legibility check](images/issue-887-icon-48-nearest.png)

### Adaptive layers

Foreground (medallion cropped inside its rim) over the dark plate, with the 66%
safe zone drawn in red and the full 108 dp canvas in white. The ship sits
entirely inside the safe circle, so no launcher mask clips it.

![adaptive composite and safe zone](images/issue-887-adaptive-safe-zone.png)

As a round launcher mask would show it:

![adaptive icon under a circular mask](images/issue-887-adaptive-round.png)

Themed (monochrome) layer — a white ring and carrack glyph for Android's
themed icons:

![monochrome themed layer](images/issue-887-monochrome.png)

## Wiring proof

```text
$ gd-tools test tests/test_branding_rules.gd
Total  Passed  Failed  Skipped  Duration
    5       5       0        0    0.11s
[OK] All 5 test(s) passed.
```

The suite now checks the raster icon (1024 square, real art, placeholder colour
gone), `project.godot`'s `config/icon`, the four launcher layers at their sizes,
clear corners on the adaptive foreground, and every `launcher_icons/*` slot in
both Android presets pointing at an existing file.

Other checks on the PR:

```text
gdlint tests/test_branding_rules.gd          Success: no problems found
python3 tools/lint_arch.py                   arch-lint OK (RUB-P3-01…05)
python3 tools/lint_docs_words.py             All 44 docs ≤ 500 words
python3 tools/select_impacted_tests.py --check-complete
                                             impact map complete (776 paths)
```

## Notes

- `config/icon` now points at `icon.png`; the retired `icon.svg` and the two
  launcher SVG sources are gone, and the pipeline doc records the generation
  prompt so a replacement stays in the same family.
- Desktop window icon and Android launcher are wired through the same files
  Godot exports; the only unexercised step is looking at them on a real
  desktop shell / device, which this run had no display for.