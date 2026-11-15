# Evidence — issue #694

- Issue: https://github.com/waigore/empires-of-the-sea/issues/694
- PRs: https://github.com/waigore/empires-of-the-sea/pull/701 (merged)
- Platform(s) exercised: desktop (bake script + caption unit tests + e2e smoke); mobile export path wired in Android CI (`export_android_debug.sh` calls bake)

## Expected

Exported desktop and mobile builds show main-menu caption `version X.Y.Z · <short-sha> · yyyyMMdd-HHmm` (UTC). Editor/dev with empty bake shows version only. Wiki N/A (chrome only).

## Proof

### Format unit tests (`tests/test_tables_rules.gd`)

- Empty identity → `version 0.1.0`
- Baked `a1b2c3d` + `20261115-0804` → `version 0.1.0 · a1b2c3d · 20261115-0804`

### Bake script

```text
$ tools/bake_build_identity.sh
Baked BuildIdentity git_sha=<short> commit_utc=yyyyMMdd-HHmm

$ grep 'const GIT_\|const COMMIT_' scripts/platform/build_identity.gd
const GIT_SHA: String = "<short>"
const COMMIT_UTC: String = "yyyyMMdd-HHmm"
```

### CI

- PR #701 required checks green (tests, build, e2e-smoke, docs-lint, arch-lint, skills-isolation)
- Squash-merged to `main` 2026-11-15

## Notes

Caption formatting is platform-agnostic once `BuildIdentity` is baked into the export. Android debug CI bakes before `--export-debug` and restores placeholders afterward. Local desktop/mobile exports run `tools/bake_build_identity.sh` first (see `docs/android-build.md`). Acceptance checkboxes on #694 are satisfied for code + export bake path; wiki follow-up N/A.
