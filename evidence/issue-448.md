# Evidence — issue #448

- Issue: https://github.com/waigore/empires-of-the-sea/issues/448
- PRs: https://github.com/waigore/empires-of-the-sea/pull/465 (merged, squash
  `8079b31`)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2 — the shared desktop/mobile
  core path (no platform code touched). Captured at desktop 1280×720 and at
  phone size 914×520, which takes the compact chrome.

## Expected

Each worker tier has an icon of its own, distinct in silhouette and colour from
the other tiers; the icons appear on the ledger WORKERS screen and read clearly
on desktop and mobile; they fit the 16th–18th c. colonial / Age of Sail look
(`REQ-P1-02`) and are not placeholder or emoji; the game stays playable on
desktop and mobile. No rules change, so no wiki rules follow-up.

## Proof

### One plate per rank, one metal per rank

Four medallions cut on the shell's brass frame (`assets/art/icons/ledger.png`,
the same frame as every commodity, civilian, hull and regiment plate) and struck
in the tier's own metal — wrought iron, copper, blued steel, gold — so the rank
reads by silhouette **and** by colour (`REQ-P1-08`):

![the four worker-tier plates](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-448-set.png)

### The ledger WORKERS tab, desktop (1280×720)

Each row leads with its tier's 32 px medallion: grey sickle, copper pail, blue
anvil, gold mace. The label, count, labour figure and Recruit/Disband columns
keep their alignment.

![desktop ledger workers tab](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-448-desktop.png)

### The ledger WORKERS tab, phone (914×520, compact chrome)

On the taller phone row the marks grow to 34 px and stay inside the sheet edge;
all four tiers fit with no overlap and nothing is hover-only.

![phone ledger workers tab](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-448-phone.png)

### Logs

Tier-1 PR gate on the merged commit — 7 impacted suites, the 80 % patch-coverage
gate, docs-lint, arch-lint, build and the smoke flow:

```text
$ python tools/select_impacted_tests.py --base origin/main   # CI, strict map
Suites (7): test_court_ui_parts test_economy_screen test_map_canvas
            test_market_economy_rules test_mobile_layout test_ui_rules
            test_yarn_plates_rules

$ gd-tools test --coverage --parallel 4 --timeout 240 <7 suites>
[OK] All 479 test(s) passed.                              # tests job: 1m34s

$ gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
scripts/ui/ledger_workers.gd     9/9   (100%)
scripts/ui/worker_tier_art.gd   15/16  ( 94%)
TOTAL                           24/25  ( 96%)
Patch coverage gate: PASS (96% vs 80% required)

$ python3 tools/lint_docs_words.py
All 36 docs ≤ 500 words.

$ python3 tools/lint_arch.py --require-rules-tests
arch-lint OK (RUB-P3-01…05).

$ godot --headless --path . --script res://tools/e2e_smoke.gd
e2e_smoke: all asserts passed                             # e2e-smoke job: 30s
```

New assertions in `test_ui_rules.gd` (they run as part of the suite above):

```text
test_every_worker_tier_ships_a_medallion   one plate per tier, art id follows the roster name
test_no_two_worker_tiers_share_a_plate     each tier resolves a file of its own
test_each_worker_tier_strikes_its_own_metal the four marks measure as four different
                                           metals on the identical brass frame
test_an_unknown_tier_has_no_plate          off-roster tiers fall back to no mark
```

`test_economy_screen` proves every WORKERS row wears its tier's plate at the
dense desktop size; `test_mobile_layout` proves the 34 px marks stay inside the
sheet edge on a 914×411 phone.

## Notes

- **Art:** `tools/art/unit_medallions.py` grew a `workers` family. The metal is
  not left to the model: each plate's hue and saturation are set to the tier's
  `TIER_INK` target while the render's own light and shadow are kept, so a
  drifting render can never hand two ranks the same colour. The family also
  takes a tighter fit (the mark sits beside a label in a dense row) and a lower
  dark gate, because iron and blued steel are darker than the brass subjects the
  key was tuned for. Prompts live in `tools/art/unit-medallions.md`.
- **Presentation:** `WorkerTierArt` caches one texture per tier and returns
  `null` for an off-roster tier or a missing file, so the row keeps its width
  instead of collapsing; `LedgerWorkers.tier_marks()` exposes the rows' marks to
  tooling instead of tests walking row children (`REQ-P3-02`).
- **Also fixed here:** `test_recruiting_a_peasant_through_the_ledger` still
  expected the instant pay that #463 replaced with a Build/work order; the test
  now asserts the queue semantics the rules and the wiki hold. #463's own changed
  paths select other suites, so nothing caught it until a PR routed through
  `test_economy_screen`.
- **Rules:** untouched — `WorkerPool`, `PlayerEconomy` and the encyclopaedia's
  worker mechanics are unchanged, so `workers-and-population` needs no edit
  (the issue asks for one only after user confirmation).
