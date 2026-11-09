# Playtest Diary

Compact session log for **free-playtest-agent**. Newest first. See [Playtest Learnings](playtest-learnings) for the ≤300-word summary.

## Template

```markdown
## YYYY-MM-DD — <area>
- **Rules:** [Page](slug)
- **Method:** forge_playtest … | live | headless | harness `<path>`
- **Found:** …
- **Fixed:** PR … | diary-only
- **Harness:** `<path>` | none
```

## Entries

## 2026-11-10 — New World exploration: landfall, chart, prospect, fog pass

- **Rules:** [Fog and Exploration](fog-and-exploration), [Civilian Units](civilian-units), [Ships and Naval](ships-and-naval)
- **Method:** `forge_playtest target=godot policy=explorer duration=60 seed=1500` reported "Nothing happens" — the bot cannot drive a turn-based map. Fell back to a headless drive, `tests/playtest_new_world.gd`: board the Explorer at Madrid → Passage → landfall at Tenochtitlan → Trade Consulate with the Aztec → 2-turn survey → march → prospect. Regressions added in `tests/test_map_screen.gd` and `tests/test_civilian_field_rules.gd`.
- **Found:** (1) the end-of-turn fog pass ran only for the region on screen, so a rival coast charted in the New World never decayed while the Old World was displayed and distant New World water never refogged — knowledge leaked, then stayed leaked; (2) a civilian could be ordered into a province the crown had never charted, though the rules want a fogged-or-better destination province; (3) tapping uncharted land silently cleared the selection — the "Uncharted land" hint was hover-only, so touch players saw a dead map.
- **Fixed:** [PR #149](https://github.com/waigore/empires-of-the-sea/pull/149) — one fog pass per region driven by `visibility_by_region` with per-region fleet and civilian rosters (only the shown map repaints), destination-province gate on civilian marches, tap toast for uncharted land.
- **Harness:** `tests/playtest_new_world.gd` (new; opt-in, documented in `docs/testing.md`).

## 2026-11-09 — phone-landscape menu surfaces (Android APK)

- **Rules:** [game setup](game-setup), [turn-time-mapping](turn-time-mapping) (unchanged — UI only)
- **Method:** live Android debug APK on a 1080×2400 emulator at 2.625 density (≈914×411 design points), `adb` taps/swipes + screenshots across title → setup → map → pause → load.
- **Found:** five phone-only defects. (1) Title page centred its column in a viewport it overflowed: SETTINGS halved, QUIT and the version line off-screen, page opened mid-way down its own scroll. (2) NEW GAME clipped its heading and hid SET SAIL below the fold; the only way to reach it was a drag that had to start in the 16-point gutter, because a ScrollContainer never receives a drag that begins on one of its buttons. (3) Load page buried BACK under five slots, same dead drag. (4) Pause menu fitted only by luck at 411 points. (5) Android back from NEW GAME quit the app instead of returning to the title: the back request reaches every node in the tree, so the synchronously built title page received the same event and called `quit()`.
- **Fixed:** [PR #145](https://github.com/waigore/empires-of-the-sea/pull/145) — compact menu arrangement below 620 points, pinned action rows outside the scroll (SET SAIL, BACK, pause doors), two-up slot grid, centred-column fix, deferred back swap. Re-verified on the same emulator.
- **Harness:** none; regression lives in `tests/test_mobile_layout.gd` (menu-page cases at 914×411 and 800×360).
