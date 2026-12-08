# HANDOFF — LyricStage (Ayoub edition)

_Updated 2026-12-08_

## Repo & distribution

- GitHub: `DALI951/lyricstage-ayoub` (private), default branch `main`, collaborator: **ayoubadala9-dev** (write).
- Releases are built by `.github/workflows/release.yml` on a `v*` tag: Windows **Setup exe** + **Portable exe**, `lyricstage-extension.zip`, `README.txt`, `SHA256SUMS.txt` and the **Android APK** (`lyricstage-android-v<tag>.apk`).
- Pushing to `main` also builds (artifacts only, no release) — useful as a compile check.
- Local deliverable folder also exists at `C:\Users\Dali\Documents\LyricStage-Ayoub\` (v2.4.2 portable build, superseded by the release once v2.4.3 is published).

## State

- Version `2.4.3` on every surface (package.json, package-lock, mobile/pubspec, extension/manifest, client/index.html).
- Desktop: `SOLO_EDITION` true, `ApiKeyGate.jsx` first-run screen, account/cloud-DB/Drive/GitHub-sync/phone-pairing UI deleted from `SettingsModal.jsx`, those server routes return 404, `cloud/` PHP API removed, auto-updater hard-disabled, personal literals scrubbed.
- Mobile: personal defaults scrubbed (`lyricstage-sync` repo, `modali.powerpme.com` DB URL), phone updater now watches `DALI951/lyricstage-ayoub` releases, onboarding still has "Skip for now (Start Offline)".
- `npm test`: 22 pass, 1 skipped (OAuth test skipped by design). `npm run build` green.

## Next

- **v2.4.3 is live:** https://github.com/DALI951/lyricstage-ayoub/releases/tag/v2.4.3 (Setup 136.9 MB, Portable 126.3 MB, APK 63.4 MB, extension zip, README, SHA256SUMS).
- Tell Ayoub to accept the collaborator invite, then download from the repo's Releases page.
- Subsequent versions: bump version everywhere, tag `vX.Y.Z`, push the tag, done.

## Blocked

- Nothing.

## Watch-outs

- Private repo ⇒ release assets need him to be logged in as a collaborator to download; the in-app phone updater cannot read private releases without a token (it will just report "no update").
- No release signing keystore is configured, so the APK is debug-signed and the exes are unsigned (SmartScreen warning).
- Electron single-instance lock: the built app cannot run while Dali's own LyricStage is running — smoke-test with `--user-data-dir=<temp>`.
