# Playtest Learnings

Durable summary for the **free-playtest-agent** (≤ 300 words). Read every run; rewrite in place — diary holds history.

## Lessons

- Prefer hard-to-reach mid/late-game and rare branches over title-screen smoke.
- Reuse harnesses before inventing new ones; ship small reusable setups.
- Prefer GameForge `forge_playtest`; fall back to `tools/run.sh` / headless when the bot cannot drive the area.
- Treat crashes, stuck states, dead input, UX blockers, and clear balance/novelty/perf harms as in-scope for the chosen area.
- Missing features → implement-feature; wiki ambiguity → elucidate-design; narrow rules-only hunts → hunt-defects.
- **Phone budget is ~411 points tall, not 720.** `PlatformDisplay` sets the content scale from the device density, so a 20:9 phone held landscape has about as much vertical room as a desktop page's header. Any page taller than that must compact itself, not rely on scrolling.
- **A ScrollContainer never sees a drag that starts on one of its buttons.** Menu pages whose actions live at the bottom of a scroll are effectively unreachable by thumb. Pin the action row outside the scroll, or lay the list out to fit.
- **Android back is delivered to every node in the tree.** A page that swaps itself out synchronously in `NOTIFICATION_WM_GO_BACK_REQUEST` hands the same event to the page it just built; defer the swap one idle frame.
- Test menu geometry in a `SubViewport` at the device's point size (`tests/test_mobile_layout.gd`); cheap, and catches device-only fits.

## Harness inventory

- Menu/setup/load/pause phone geometry → `tests/test_mobile_layout.gd` (`_menu_page`, PHONE 914×411, SMALL 800×360).

## Coverage gaps / next targets

- Late-phase combat and boarding paths
- Mid-game economy / treasury edge cases
- Fog, exploration, and connectivity gates
- Diplomacy and rare diplomatic branches
- Save/load round-trips into advanced states; tablet portrait menu surfaces
