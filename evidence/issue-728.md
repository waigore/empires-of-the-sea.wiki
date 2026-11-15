# Evidence — issue #728

- Issue: https://github.com/waigore/empires-of-the-sea/issues/728
- Parent: [#725](issue-725) (full proof, screenshots and drive log)
- PRs:
  - https://github.com/waigore/empires-of-the-sea/pull/745 (consent answered, save/load)
  - https://github.com/waigore/empires-of-the-sea/pull/757 (Quick Battle with no plate)
- Suites: `test_auto_mode` 18/18; tier-1 impacted set green (9 suites).
  - wiki: auto-mode, game-setup, quick-battle (this commit)
- Platform(s) exercised: macOS desktop (headless drive + suites). A load is
  proved through `SaveCodec` on a mounted screen.

## Expected

No Auto interruption for consent or battles: consent/dialogue auto-resolve,
battles are Quick Battle with no plate; saving works and a load clears Auto; the
wiki gains an Auto mode section; regression tests for these edges.

## Proof

- **Consent answered, not held** — a waiting call to arms is answered at once,
  the alliance is honoured (war is declared on the aggressor) and the ladder is
  left clear (`test_a_waiting_call_to_arms_is_answered_not_held`); a rival
  proposal is declined and the calendar is never left suspended
  (`test_a_rival_proposal_is_declined_without_stopping_the_turn`).
- **Quick Battle, no plate** — every crown battle resolves on the standing plan
  and no land or sea plate is queued (`test_battles_never_open_a_plate`); the
  drive's 12 turns report `0 land plates` on every turn.
- **Save allowed, load clears** — a save taken while the seat is held loads with
  `auto_active` and `auto_armed` false and the pace at 1×
  (`test_a_load_leaves_auto_off`). The seat is derived state: `SaveCodec.capture`
  never writes it.
- **Wiki** — [Auto mode](../auto-mode) is a new page covering arm/disarm timing,
  read-only play, pacing, auto-resolve, Quick Battle and save/load, and stating
  it is not the debug full-AI observer. [game-setup](../game-setup) and
  [quick-battle](../quick-battle) cross-link it.
- **Desktop + mobile** — the plaque, pace seal and log are proved at both
  geometries; see the screenshots in [issue-725](issue-725) and
  `test_mobile_layout` (45/45).
