# Evidence — issue #694

- Issue: https://github.com/waigore/empires-of-the-sea/issues/694
- PRs: https://github.com/waigore/empires-of-the-sea/pull/701
- Platform(s) exercised: desktop (bake script + caption unit tests); mobile export path wired in Android CI (`export_android_debug.sh` calls bake)

## Expected

Exported desktop and mobile builds show main-menu caption `version X.Y.Z · <short-sha> · yyyyMMdd-HHmm` (UTC). Editor/dev with empty bake shows version only. Wiki N/A (chrome only).

## Proof

### Logs

```text
$ tools/bake_build_identity.sh
Baked BuildIdentity git_sha=51ae72d commit_utc=20261115-1638

$ grep const scripts/platform/build_identity.gd
const GIT_SHA: String = "51ae72d"
const COMMIT_UTC: String = "20261115-1638"

Expected menu caption after bake:
version 0.1.0 · 51ae72d · 20261115-1638

Restored empty BuildIdentity placeholders

$ gd-tools test tests/test_tables_rules.gd
                  Test Results                  
┏━━━━━━━┳━━━━━━━━┳━━━━━━━━┳━━━━━━━━━┳━━━━━━━━━━┓
┃ Total ┃ Passed ┃ Failed ┃ Skipped ┃ Duration ┃
┡━━━━━━━╇━━━━━━━━╇━━━━━━━━╇━━━━━━━━━╇━━━━━━━━━━┩
│   148 │    148 │      0 │       0 │    0.98s │
└───────┴────────┴────────┴─────────┴──────────┘
Run artifacts: 
/Users/waigore/Documents/GitHub/eots_all/5/.gd-tools/artifacts/1b79a279094f4f0f9
d56b67aeee889e5/artifacts.json
[OK] All 148 test(s) passed.
```

### Format unit tests

- Empty identity → `version 0.1.0`
- Baked `a1b2c3d` + `20261115-0804` → `version 0.1.0 · a1b2c3d · 20261115-0804`

## Notes

Caption formatting is platform-agnostic once `BuildIdentity` is baked into the export. Android debug CI bakes before `--export-debug` and restores placeholders afterward. Local desktop/mobile exports run `tools/bake_build_identity.sh` first (see `docs/android-build.md`).
