# Evidence — issue #886

- Issue: https://github.com/waigore/empires-of-the-sea/issues/886
- PRs: https://github.com/waigore/empires-of-the-sea/pull/889 (merged)
- Platform(s) exercised: Linux desktop, `gl_compatibility` (the renderer an
  Android export runs), 1280x720 and 872x392 point sizes. **No physical Android
  device was available to this run.**

## Expected

After Begin, the map chart and HUD are visible and the campaign is playable
(MENU alone is not the only interactive chrome).

## What the screen was

The opening parchment (`FadeLayer/Fade`) is opaque and sits **above** the HUD
(layer 3 vs. layer 2); the only chrome above it is the pause menu's MENU seal
(layer 5). Its lift was a tween created at the very **end** of
`MapScreen._ready()` — after world generation, the region mount, `build_hud`,
diplomacy sync and view wiring. Any fault before that point, or a tree left
paused, stranded the whole campaign behind a blank parchment with only MENU
clickable.

Reproduced on the pre-fix tree: with a stale editor class cache,
`MapPlaySetup.build_hud` threw `Nonexistent function 'set_nation' in base
'GDScript'`, `_ready` aborted before `intro()`, and the frame below is what the
player got. That is the reported "solid yellow screen; only MENU works", symptom
for symptom.

![before: the stranded opening parchment](images/issue-886-before-stranded.png)

```text
SCRIPT ERROR: Invalid call. Nonexistent function 'set_nation' in base 'GDScript'.
          at: build_hud (res://scripts/map/map_play_setup.gd:34)
          GDScript backtrace (most recent call first):
              [0] build_hud (res://scripts/map/map_play_setup.gd:34)
              [1] _ready (res://scripts/map_screen.gd:180)
```

## What changed

`OpeningPlate` owns the parchment now:

- `lift()` is idempotent and uses a **pause-immune** tween
  (`Tween.TWEEN_PAUSE_PROCESS`), so a paused tree cannot hold it up;
- the node arms an 8 s **deadline** (`PROCESS_MODE_ALWAYS`) that lifts the plate
  anyway and warns, so a fault before `intro()` costs the opening frame, not the
  campaign;
- `MapPlaySetup.intro` lifts the plate **first**, before the camera framing and
  the region briefing.

## Proof

Same fault, fixed tree: `intro()` deliberately left un-lifted (the "fault before
`intro`" case). The deadline lifts the plate and the campaign is there —
chart, cartouche, chips, END TURN:

![after: the deadline lifts the plate](images/issue-886-after-revealed.png)

```text
WARNING: OpeningPlate: the map screen never lifted the opening frame — lifting it on its deadline (issue #886)
     at: push_warning (core/variant/variant_object.cpp:…)
     GDScript backtrace (most recent call first):
         [0] _on_deadline (res://scripts/map/opening_plate.gd:59)
```

Suites and drives:

```text
gd-tools test tests/test_map_screen.gd                       158 passed, 0 failed (142 s)
CI tier-1 on PR #889 (impacted suites + 80% patch gate)      tests pass (4m22s)
godot --headless --path . --script res://tools/e2e_smoke.gd   all asserts passed
```

Tier-1 on the PR ran the selection the change earns (10 suites: audio, civilian
turn, diplomacy, generated world, ledgers, map screen, map view, menu flow,
mobile layout, panel parts) and the patch-coverage gate, all green.

Three new cases in `tests/test_map_screen.gd` pin the invariant:

- the plate lifts when its node cannot process (mirrors a paused tree),
- a plate nobody lifts is lifted on its deadline,
- the mounted screen opens on a lifted plate.

A healthy open is unchanged: parchment while the chart mounts, then the same
0.9 s fade. Verified on `gl_compatibility` at 1280x720 and at the phone's
872x392 point size (compact HUD).

## Notes

The device-side trigger is not proven: the issue carries no log and no device was
available here. The deadline does not hide it — it logs the missed lift by name,
so the next device run says which step faulted, and the chart is shown whatever
state the mount reached.