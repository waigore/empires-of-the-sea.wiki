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

## 2026-11-09 — phone-landscape menu surfaces (Android APK)

- **Rules:** [game setup](game-setup), [turn-time-mapping](turn-time-mapping) (unchanged — UI only)
- **Method:** live Android debug APK on a 1080×2400 emulator at 2.625 density (≈914×411 design points), `adb` taps/swipes + screenshots across title → setup → map → pause → load.
- **Found:** five phone-only defects. (1) Title page centred its column in a viewport it overflowed: SETTINGS halved, QUIT and the version line off-screen, page opened mid-way down its own scroll. (2) NEW GAME clipped its heading and hid SET SAIL below the fold; the only way to reach it was a drag that had to start in the 16-point gutter, because a ScrollContainer never receives a drag that begins on one of its buttons. (3) Load page buried BACK under five slots, same dead drag. (4) Pause menu fitted only by luck at 411 points. (5) Android back from NEW GAME quit the app instead of returning to the title: the back request reaches every node in the tree, so the synchronously built title page received the same event and called `quit()`.
- **Fixed:** [PR #138](https://github.com/waigore/empires-of-the-sea/pull/145) — compact menu arrangement below 620 points, pinned action rows outside the scroll (SET SAIL, BACK, pause doors), two-up slot grid, centred-column fix, deferred back swap. Re-verified on the same emulator.
- **Harness:** none; regression lives in `tests/test_mobile_layout.gd` (menu-page cases at 914×411 and 800×360).
