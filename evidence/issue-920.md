# Evidence — issue #920

- Issue: https://github.com/waigore/empires-of-the-sea/issues/920
- PR: https://github.com/waigore/empires-of-the-sea/pull/923
- Platform(s) exercised: asset pipeline (`tools/art/app_icon.py`) + headless
  Godot asset suite; the same PNGs feed the macOS dock icon and the Android
  launcher / adaptive layers
- Status: **ready for review** — code and assets are on the PR; this page
  flips to `resolved` semantics when #923 merges.

## Expected (from the issue)

- Desktop app icon has transparent pixels outside the gold medallion.
- Mobile (Android / iOS) launcher icons have no opaque dark plate outside the
  medallion; only a separate adaptive *background* layer may stay solid if the
  platform requires one.
- Regenerated via `tools/art/app_icon.py` (with docs) so the plate cannot be
  reintroduced for desktop or mobile derived icons.

## What changed

`tools/art/app_icon.py` used to composite the medallion onto an opaque
`PLATE = (26, 16, 9, 255)` square and save `icon.png` / `launcher_main_192.png`
as **RGB**. Both are now written as RGBA on a transparent field (soft shadow +
medallion only). `launcher_background_432.png` stays an opaque plate because it
is the adaptive background the OS composites *behind* the foreground — the
exception the issue allows. `launcher_foreground_432.png` was already
transparent and is byte-identical.

## Proof

### Screenshots

Left: the shipped icon as it was — an opaque `#1a1009` plate around the gold
ring. Right: the regenerated icon — alpha 0 outside the medallion, so the dock
surface shows through. The lower strip previews both at 56 px dock size.

![before and after on a light dock background](issue-920-before-after.png)

### Logs

Pixel census of the regenerated assets (`evidence/issue-920-pixels.txt`):

```text
icon.png: mode RGBA 1024x1024 corner alphas=[0, 0, 0, 0] transparent_px=223119 centre_alpha=255
assets/art/branding/launcher_main_192.png: mode RGBA 192x192 corner alphas=[0, 0, 0, 0] transparent_px=6031 centre_alpha=255
assets/art/branding/launcher_foreground_432.png: mode RGBA 432x432 corner alphas=[0, 0, 0, 0] transparent_px=121922 centre_alpha=255
assets/art/branding/launcher_background_432.png: mode RGBA 432x432 corner alphas=[255, 255, 255, 255] transparent_px=0 centre_alpha=255
icon.png: opaque samples outside the 505 px medallion radius = 0 of 3867
```

Asset suite (`gd-tools test tests/test_branding_rules.gd`, the only suite the
impact map selects for this change) — three new cases cover icon corners,
legacy launcher corners, and the adaptive background staying opaque:

```text
┃     8 │      8 │      0 │       0 │    0.12s │
[OK] All 8 test(s) passed.
```

## Notes

- Regeneration is the tool's own output; nothing hand-edited.
- `tools/art/app-icon.md` documents the transparent-field rule and warns that
  `tests/test_branding_rules.gd` fails if the corners go opaque again, so the
  plate cannot quietly return for either desktop or mobile derived icons.
- iOS has no export preset in `export_presets.cfg`; when one is added it should
  reuse `icon.png`, which now carries alpha.
