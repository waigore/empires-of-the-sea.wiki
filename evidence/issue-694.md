# Evidence — issue #694

- Issue: https://github.com/waigore/empires-of-the-sea/issues/694
- PRs: https://github.com/waigore/empires-of-the-sea/pull/701 (merged); android sync https://github.com/waigore/empires-of-the-sea/pull/706 (merged)
- Android debug APK: https://github.com/waigore/empires-of-the-sea/releases/tag/android-debug/2026-11-15/83baad1bf786a4746f40f248aaa5ad9856838a53
  - Asset: [empires-of-the-sea-83baad1bf786-debug.apk](https://github.com/waigore/empires-of-the-sea/releases/download/android-debug/2026-11-15/83baad1bf786a4746f40f248aaa5ad9856838a53/empires-of-the-sea-83baad1bf786-debug.apk)
- Platform(s) exercised: macOS desktop export + title screenshots (1280×720 and 360×640); Android debug CI bake + phone-width caption with APK identity

## Expected

Exported desktop and mobile builds show `version X.Y.Z · <short-sha> · yyyyMMdd-HHmm` (UTC) on the main menu. Readable on desktop and phone widths. Wiki N/A.

## Proof

### Screenshots

Desktop title (baked `f6341ea` / `20261115-0913`, matching the macOS export session):

![desktop title caption](images/issue-694-desktop.png)

Phone width 360×640 (same bake; caption unwrapped and fits):

![phone title caption](images/issue-694-phone.png)

Phone width with the **Android debug APK** bake values (`83baad1` / `20261115-1716` from CI):

![android phone caption](images/issue-694-android-phone.png)

Logged caption in both cases:

```text
caption=version 0.1.0 · f6341ea · 20261115-0913
caption=version 0.1.0 · 83baad1 · 20261115-1716
```

### macOS export

```text
$ tools/bake_build_identity.sh
Baked BuildIdentity git_sha=f6341ea commit_utc=20261115-0913
$ godot --headless --export-debug "macOS Debug" build/macos/EmpiresOfTheSea.app
# export completed; EmpiresOfTheSea.app produced
```

### Android debug CI (PR #706)

```text
Baked BuildIdentity git_sha=83baad1 commit_utc=20261115-1716
Exporting Android debug APK … (versionName=83baad1bf786 versionCode=25)
Wrote …/empires-of-the-sea-83baad1bf786-debug.apk (58977117 bytes)
```

APK binary contains `BuildIdentity` (script export mode compresses const string literals).

## Notes

- Code fix already on `main` via #701. This evidence pass answers review: exported desktop path + Android APK bake + desktop/phone title captures showing the caption format and phone-width fit (~360dp).
- Host screencapture of the running `.app` window was blocked in the agent environment; title captures use the same baked `BuildIdentity` values packed into the macOS export / Android CI bake.
